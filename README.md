# Market Data Processor (MDP)

High-performance C++20 lock-free market data processor with SPSC ring buffers, real-time order book maintenance, strategy signal generation, and Google Benchmark performance suite.

![C++20](https://img.shields.io/badge/C%2B%2B-20-blue)
![CMake](https://img.shields.io/badge/CMake-3.28%2B-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Platform](https://img.shields.io/badge/platform-macOS%20arm64%20%7C%20Linux-lightgrey)
![CI](https://github.com/blank648/market-data-processor/actions/workflows/ci.yml/badge.svg)
![Coverage](https://img.shields.io/badge/coverage-96.2%25-brightgreen)

## Performance Summary

| Metric | Value |
|---|---|
| Ring Buffer Sequential Push+Pop | **323.8M items/sec** (~3.1 ns/op) |
| Ring Buffer Burst (4096 ticks) | **467.3M items/sec** |
| Cross-Core SPSC Throughput | **25.7M items/sec** |
| Tick Parser Throughput (10K batch) | **4.26M ticks/sec** |
| Tick Parser Single-Tick Latency | **410 ns** |
| Pipeline Throughput (50 kHz, 3 symbols) | **150,001 book_ticks/sec** (0.00% drop rate) |
| Test Suite & Coverage | **107 CTest cases**; **96.2% lines, 92.3% functions** |
| Sanitizer Verification | **ASan, UBSan, TSan — Zero violations in `mdp::`** |

All throughput and latency figures above are taken directly from [`benchmarks/baseline_results.json`](benchmarks/baseline_results.json) (Apple M-series arm64, Release `-O3 -march=native`).

---

## Architecture

MDP is a pipelined market data processing system built around dedicated `std::jthread` stages communicating exclusively via lock-free single-producer / single-consumer (SPSC) ring buffers. There are no mutexes, condition variables, or shared mutable state on the hot path.

The repository exposes two execution topologies:

- **Core 4-stage in-memory pipeline** (used by `mdp-health` and benchmarks): `FeedSimulator` -> `TickParser` -> `Normalizer` -> `BookProcessor`.
- **Full service (`mdp-processor`)**: `PostgresFeedReader` -> `TickParser` -> `Normalizer` -> `BookProcessor`, fanning out via dedicated SPSC ring buffers to `DbWriter` (snapshot persistence) and `SignalEngine` -> `SignalDbWriter` (strategy alerts), both writing to PostgreSQL.

```mermaid
flowchart TD
    subgraph pipeline["MDP Pipeline — Zero mutexes on hot path"]
        direction TB
        Feed["FeedSimulator / PostgresFeedReader<br/>std::jthread — Synthetic GBM+OU or PG poll"]
        Parser["TickParser<br/>std::jthread — Price validation & sequence numbers"]
        Norm["Normalizer<br/>std::jthread — Per-symbol deduplication"]
        Book["BookProcessor<br/>std::jthread — OrderBook per symbol"]
        DbW["DbWriter<br/>std::jthread — Snapshot persistence"]
        SigE["SignalEngine<br/>std::jthread — Strategy evaluation"]
        SigW["SignalDbWriter<br/>std::jthread — Alert persistence"]

        Feed -- "TickRingBuffer16K (16,384)" --> Parser
        Parser -- "TickRingBuffer4K (4,096)" --> Norm
        Norm -- "TickRingBuffer4K (4,096)" --> Book
        Book -- "RingBuffer&lt;MarketSnapshot, 4096&gt;" --> DbW
        Book -- "SnapshotRingBuffer4K (4,096)" --> SigE
        SigE -- "SignalRingBuffer4K (4,096)" --> SigW
    end

    PG[("PostgreSQL 16")]
    DbW -- "Snapshots" --> PG
    SigW -- "Signals" --> PG
```

*`TickRingBuffer16K = RingBuffer<MarketTick, 16384>` (~640 KiB tick storage); `TickRingBuffer4K = RingBuffer<MarketTick, 4096>` (~160 KiB tick storage).*

**Stage responsibilities:**

| Stage | Thread Role | Key Operation |
|---|---|---|
| `FeedSimulator` | Producer | GBM mid-price + OU spread model, configurable tick rate (Hz) |
| `PostgresFeedReader` | Producer | Polls PostgreSQL feed table using high-watermark tracking |
| `TickParser` | Consumer + Producer | Validates price bounds and assigns monotonic sequence numbers |
| `Normalizer` | Consumer + Producer | Deduplicates identical consecutive ticks per symbol |
| `BookProcessor` | Consumer + Producer | Maintains one `OrderBook` per symbol; fans out snapshots |
| `SignalEngine` | Consumer + Producer | Evaluates book snapshots and emits trading `Signal` events |
| `DbWriter` | Consumer | Persists `MarketSnapshot` records to PostgreSQL |
| `SignalDbWriter` | Consumer | Persists generated `Signal` alerts to PostgreSQL |

---

## Design Decisions

For the complete formal rationale, memory-ordering proofs, and code-level analysis, see [docs/DESIGN.md](docs/DESIGN.md).

- **SPSC Ring Buffer over `std::queue` + mutex.** Each inter-stage queue has structurally one writer and one reader. Eliminating locks avoids kernel/mutex overhead, dynamic `std::deque` heap allocation, and core serialization, yielding deterministic $O(1)$ hot-path operations (`323.8M` sequential push+pop/sec; `25.7M` cross-core SPSC items/sec).
- **`alignas(64)` cache-line isolation for `head_` and `tail_`.** The producer mutates `head_` and reads `tail_`, while the consumer does the reverse. Padding each index to its own 64-byte cache line eliminates false-sharing invalidation stalls between cores.
- **`memory_order_acquire` / `memory_order_release` instead of `seq_cst`.** Correctness requires only a `release` store on the thread's own index paired with an `acquire` load on the peer's index, avoiding unnecessary full memory barriers (`MFENCE`/`LDAR`) on every hot-path operation. Off-path monitoring helpers (`empty()`, `full()`, `size()`) use `seq_cst` for a globally consistent view.
- **CRTP `ThreadBase` with `std::jthread` + `std::stop_token`.** All pipeline stages inherit `ThreadBase<Derived>`, resolving `run(std::stop_token)` at compile time with zero virtual dispatch overhead and guaranteeing RAII cooperative cancellation and joining on destruction.
- **GBM mid-price with Ornstein-Uhlenbeck spread.** `FeedSimulator` separates mid-price dynamics (Geometric Brownian Motion) from mean-reverting spread dynamics (Ornstein-Uhlenbeck), enforcing `ask > bid > 0` mathematically and eliminating crossed-book rejections (`0.00%` drop rate in 500 ms health checks).
- **Atomic monotonic counters with `memory_order_relaxed`.** Component statistics (`ticks_processed_`, `ticks_dropped_`, etc.) are single-writer `std::atomic<uint64_t>` counters sampled externally via `MetricsCollector::snapshot()`, avoiding mutexes or fence overhead while guaranteeing race-free observation.
- **Crossed-book rejection in `OrderBook`.** Updates where `bid >= best_ask` or `ask <= best_bid` are rejected and logged rather than silently clamped, preserving book invariants and surfacing upstream feed or sequencing anomalies immediately.

---

## Project Structure

```text
market-data-processor/
│
├── CMakeLists.txt                  # Root build configuration (C++20, sanitizers, PostgreSQL)
├── Dockerfile                      # Multi-stage Ubuntu 24.04 Release build + minimal runtime
├── docker-compose.yml              # PostgreSQL 16 + mdp-health demo service
├── cmake/
│   └── FetchDependencies.cmake     # Declarative dep pinning (gtest, gbench, spdlog, json, libpqxx)
│
├── src/
│   ├── core/                       # Header-only primitives
│   │   └── include/core/
│   │       ├── MarketTick.hpp      # 40-byte POD tick struct, trivially copyable
│   │       ├── MarketSnapshot.hpp  # Book snapshot struct passed to DB & strategy stages
│   │       ├── RingBuffer.hpp      # Lock-free SPSC ring buffer template (alignas(64))
│   │       └── ThreadBase.hpp      # CRTP base class with std::jthread lifecycle management
│   │
│   ├── feed/                       # Market data ingestion sources
│   │   ├── include/feed/
│   │   │   ├── FeedConfig.hpp      # Symbols, tick_rate_hz, volatility configuration
│   │   │   ├── FeedSimulator.hpp
│   │   │   ├── IFeedSource.hpp     # Abstract interface for pluggable feed sources
│   │   │   └── PostgresFeedReader.hpp
│   │   └── src/
│   │       ├── FeedSimulator.cpp   # GBM + OU spread price model, rate control
│   │       └── PostgresFeedReader.cpp
│   │
│   ├── processing/                 # Validation and deduplication
│   │   ├── include/processing/
│   │   │   ├── TickParser.hpp
│   │   │   └── Normalizer.hpp      # NormalizerStats with relaxed atomic counters
│   │   └── src/
│   │       ├── TickParser.cpp      # Price bounds validation and sequence numbering
│   │       └── Normalizer.cpp      # Per-symbol last-price deduplication cache
│   │
│   ├── book/                       # OrderBook + BookProcessor
│   │   ├── include/book/
│   │   │   ├── BookTypes.hpp       # OrderSide, PriceLevel, TopOfBook, BookDelta
│   │   │   ├── IOrderBook.hpp      # Order book interface
│   │   │   ├── OrderBook.hpp       # std::map<double, Level> bid/ask sides
│   │   │   └── BookProcessor.hpp
│   │   └── src/
│   │       ├── OrderBook.cpp       # apply(), snapshot(), crossed-book guard
│   │       └── BookProcessor.cpp   # Multi-symbol OrderBook manager & snapshot fan-out
│   │
│   ├── strategy/                   # Trading signal generation
│   │   ├── include/strategy/
│   │   │   ├── Signal.hpp          # Signal data model
│   │   │   └── SignalEngine.hpp
│   │   └── src/
│   │       └── SignalEngine.cpp    # Evaluates MarketSnapshots and emits Signals
│   │
│   ├── infra/                      # Logging, metrics, and PostgreSQL writers
│   │   ├── include/infra/
│   │   │   ├── Logger.hpp          # spdlog factory wrapper
│   │   │   ├── MetricsCollector.hpp
│   │   │   ├── DbWriter.hpp
│   │   │   └── SignalDbWriter.hpp
│   │   └── src/
│   │       ├── DbWriter.cpp        # Persists snapshots to PostgreSQL via libpqxx
│   │       └── SignalDbWriter.cpp  # Persists strategy signals to PostgreSQL
│   │
│   └── tools/                      # Standalone executables
│       ├── health_check.cpp        # mdp-health CLI: human-readable + --json mode
│       └── processor_main.cpp      # mdp-processor full 7-stage PostgreSQL service
│
├── tests/                          # GoogleTest suite (107 CTest cases across 2 executables)
│   ├── core_tests.cpp              # RingBuffer, MarketTick, ThreadBase unit tests
│   ├── book_tests.cpp              # OrderBook, BookProcessor, edge cases
│   ├── feed_tests.cpp              # FeedSimulator and configuration tests
│   ├── processing_tests.cpp        # TickParser and Normalizer tests
│   ├── strategy_tests.cpp          # SignalEngine unit tests
│   ├── infra_tests.cpp             # MetricsCollector unit tests
│   ├── integration_test.cpp        # Full pipeline integration tests
│   ├── extended_tests.cpp          # Additional boundary & concurrency tests
│   └── bridge_integration_test.cpp # Live PostgreSQL bridge tests (bridge_integration_tests)
│
├── benchmarks/                     # Google Benchmark suite (9 benchmark families)
│   ├── ring_buffer_bench.cpp       # Sequential, burst, SPSC concurrent
│   ├── tick_parser_bench.cpp       # Throughput + single-tick latency
│   ├── normalizer_bench.cpp        # Unique path + dedup path
│   ├── pipeline_bench.cpp          # End-to-end throughput + BookSnapshot latency
│   ├── baseline_results.json       # Committed performance baseline
│   └── benchmark_chart.png         # Generated throughput chart
│
├── scripts/
│   └── plot_benchmarks.py          # Generates benchmark_chart.png from baseline_results.json
│
└── docs/
    └── DESIGN.md                   # Technical design rationale
```

---

## Build Instructions

### Docker Quick Start

To build the Release binary and launch a PostgreSQL 16 container alongside the processor health check without installing local C++ toolchains:

```bash
docker compose up --build
```

### Prerequisites

- macOS arm64 (Apple Silicon) or Linux x86-64
- Clang >= 17 or GCC >= 14 with C++20 support
- CMake >= 3.28
- PostgreSQL client libraries (`libpq`): `brew install libpq` on macOS or `sudo apt-get install libpq-dev` on Ubuntu/Debian
- Internet access on first configure (`FetchContent` downloads third-party C++ libraries)

### Debug — AddressSanitizer + UndefinedBehaviorSanitizer

```bash
cmake -B build-debug -S . -DCMAKE_BUILD_TYPE=Debug
cmake --build build-debug --parallel
```

### Release — Fully Optimised (`-O3 -march=native`)

```bash
cmake -B build-release -S . -DCMAKE_BUILD_TYPE=Release
cmake --build build-release --parallel
```

### TSan — ThreadSanitizer (data race detection)

```bash
cmake -B build-tsan -S . -DCMAKE_BUILD_TYPE=Tsan
cmake --build build-tsan --parallel
```

> **Note:** TSan and ASan are mutually exclusive build types. The TSan build uses `-O1` so the sanitizer can instrument memory accesses effectively. Do not combine `-DCMAKE_BUILD_TYPE=Debug` with manual `-fsanitize=thread` flags.

---

## Running Tests

The test suite comprises two CTest executables totaling **107 test cases**: `unit_tests` (in-memory unit and pipeline integration tests across 8 source files) and `bridge_integration_tests` (PostgreSQL integration tests; set `MDP_TEST_DB_CONN` to override the default connection string).

```bash
# Release (fastest — used for CI)
cd build-release && ctest --output-on-failure && cd ..

# Debug (ASan + UBSan — used for development)
cd build-debug && ctest --output-on-failure && cd ..

# TSan (data race detection — requires native arm64 or Linux, not virtualised macOS)
cd build-tsan && ctest --output-on-failure 2>&1 | tee tsan_output.txt && cd ..
```

> **TSan on macOS:** TSan requires a fully native macOS arm64 environment. Running inside a virtualised or emulated arm64 environment (e.g., GitHub Actions macOS runners) will segfault at test binary startup due to missing Mach-O interceptor signatures. This is a platform constraint, not a code defect.

---

## Running Benchmarks

```bash
# Run the full benchmark suite (Release build only)
./build-release/benchmarks/mdp-benchmarks

# Filter to a specific stage
./build-release/benchmarks/mdp-benchmarks --benchmark_filter="BM_Pipeline"

# Write results to JSON for baseline comparison
./build-release/benchmarks/mdp-benchmarks \
    --benchmark_out=benchmarks/baseline_results.json \
    --benchmark_out_format=json \
    --benchmark_min_time=1.0s
```

### Experimental Methodology & Reproducibility

- **Hardware & OS:** Apple M-series arm64 (`12` logical CPUs reported in [`benchmarks/baseline_results.json`](benchmarks/baseline_results.json), L1d 64 KiB, L1i 128 KiB, shared L2 4 MiB).
- **Build & Harness:** CMake `Release` (`-O3 -march=native`), Google Benchmark `v1.8.4`, minimum run time `1.0s` for timed latency/SPSC/pipeline runs.
- **Visualization:** Regenerate the throughput summary chart from JSON via:
  ```bash
  python3 scripts/plot_benchmarks.py
  ```

### Performance Baseline — Apple M-series (arm64, Release)

![Benchmark Chart](benchmarks/benchmark_chart.png)

| Benchmark | Result | Notes |
|---|---|---|
| RingBuffer sequential push+pop | **323.8M items/s** | Single-threaded baseline, 3.11 ns real time |
| RingBuffer burst (4096 ticks) | **467.3M items/s** | Fill then drain a full 4K buffer |
| RingBuffer SPSC concurrent | **25.7M items/s** | Producer + consumer on separate cores (38.9 ns/item) |
| TickParser throughput (10K batch) | **4.26M ticks/s** | End-to-end parse + sequence assignment |
| TickParser single-tick latency | **410.3 ns** | Push-to-pop round trip, single tick |
| Normalizer unique ticks (1K batch) | **4.00M ticks/s** | All-forward path, zero deduplication |
| Normalizer duplicate ticks (1K batch) | **43.3k items/s** | All-dedup path, identical consecutive ticks |
| Pipeline @ 10 kHz (3 symbols) | **30,002 book_ticks/s** | Full 4-stage pipeline under live load (0.00% drop rate) |
| Pipeline @ 50 kHz (3 symbols) | **150,001 book_ticks/s** | High-rate 4-stage pipeline load (0.00% drop rate) |
| BookSnapshot latency (100k batch) | **2.79 ms / 100k ops** | 358.7 batch ops/s (~27.9 ns amortized per snapshot) |

The cross-core SPSC benchmark (~25.7M items/s vs ~323.8M sequential) quantifies the hardware cost of cross-core cache-line ownership transfer and `acquire`/`release` synchronization, establishing the practical throughput ceiling for an inter-thread SPSC hop.

---

## Health Check CLI

The `mdp-health` tool spins up the core 4-stage pipeline for 500 ms, collects a `MetricsCollector` snapshot, and reports pipeline health. It is intended for smoke testing deployments or CI health gates.

### Human-Readable Mode (default)

```bash
./build-release/src/tools/mdp-health
```

```text
=== MDP Health Check ===
Runtime          : 500ms
Feed published   : 15141 ticks
Feed dropped     : 0
Parser processed : 15141 ticks
Parser rejected  : 0
Norm forwarded   : 15141 ticks
Norm deduplicated: 0
Books active     : 3
Book ticks       : 15141
--- Derived ---
Feed drop rate   : 0.00%
Parser reject    : 0.00%
Norm dedup rate  : 0.00%
Status           : HEALTHY
```

### JSON Mode (`--json` flag)

```bash
./build-release/src/tools/mdp-health --json
```

```json
{
  "book": {
    "books_active": 3,
    "ticks_processed": 15141
  },
  "derived": {
    "feed_drop_rate": 0.0,
    "norm_dedup_rate": 0.0,
    "parser_reject_rate": 0.0
  },
  "feed": {
    "ticks_dropped": 0,
    "ticks_published": 15141
  },
  "normalizer": {
    "ticks_deduplicated": 0,
    "ticks_forwarded": 15141,
    "ticks_reordered": 0
  },
  "parser": {
    "ticks_processed": 15141,
    "ticks_rejected": 0
  },
  "snapshot_time_ns": 351744789657916
}
```

The JSON output is written to `stdout`, cleanly separated from any `spdlog` output on `stderr`. This makes it directly pipeable to `jq`, monitoring agents, or CI health-gate scripts.

---

## Correctness & Concurrency Guarantees

- **SPSC Invariant & Memory Ordering:** Every `RingBuffer` enforces a strict single-producer / single-consumer ownership invariant by construction: at runtime, exactly one thread calls `try_push()` and one distinct thread calls `try_pop()`. Happens-before synchronization between slot writes and reads is established solely via `memory_order_release` stores and `memory_order_acquire` loads on cache-line-isolated (`alignas(64)`) indices, with no CAS loops and no mutexes on the hot path.
- **Relaxed Monotonic Counters:** Per-stage telemetry counters (`ticks_processed_`, `ticks_dropped_`, etc.) are `std::atomic<uint64_t>` values updated by a single writer and sampled externally by `MetricsCollector::snapshot()` with `memory_order_relaxed`.
- **Sanitizer Verification:** Continuous ASan + UBSan builds in CI and native ThreadSanitizer runs confirm zero memory violations, undefined behavior, or data races within `mdp::` code (any TSan reports on native macOS are confined to Apple system internals such as `libdispatch` / `_os_unfair_lock`).
- **Domain Invariant (`best_ask > best_bid > 0`):** Guaranteed constructively in `FeedSimulator` by coupling a Geometric Brownian Motion mid-price with an Ornstein-Uhlenbeck mean-reverting spread, and enforced defensively in `OrderBook::apply()` by rejecting crossed quotes.

---

## Known Limitations & Trade-offs

See [docs/DESIGN.md](docs/DESIGN.md#7-known-limitations--future-work) for extended discussion:

- **`std::map<double, Level>` book storage ($O(\log n)$):** Chosen for iterator stability and simplicity across tens of price levels; scaling to deep exchange books (thousands of levels) would benefit from a flat array or `flat_map`.
- **Post-`stop()` book inspection:** `BookProcessor::book(symbol)` is not safe for concurrent reads under live load; supporting simultaneous strategy reads outside the pipeline would require double-buffered snapshots or a reader-writer lock.
- **Single-process execution without network transport:** Stages communicate within a single address space via SPSC queues rather than over UDP multicast / shared-memory IPC, and synthetic feeds substitute for native wire protocols (e.g., ITCH 5.0 or SBE).
- **Feed mode separation:** `mdp-health` and benchmarks exercise the synthetic `FeedSimulator`, whereas `mdp-processor` ingests live rows via `PostgresFeedReader` polling.

---

## Dependencies

Third-party C++ libraries are fetched automatically via CMake `FetchContent` (`cmake/FetchDependencies.cmake`). Only the PostgreSQL client library (`libpq`) must be installed on the host system.

| Library | Version | Purpose | Provisioning |
|---|---|---|---|
| [GoogleTest](https://github.com/google/googletest) | v1.14.0 | Unit + integration testing framework | `FetchContent` |
| [Google Benchmark](https://github.com/google/benchmark) | v1.8.4 | Micro-benchmark framework with JSON output | `FetchContent` |
| [spdlog](https://github.com/gabime/spdlog) | v1.14.1 | Structured async logging (`std::format` mode) | `FetchContent` |
| [nlohmann/json](https://github.com/nlohmann/json) | v3.11.3 | JSON serialisation for `MetricsCollector` and health CLI | `FetchContent` |
| [libpqxx](https://github.com/jtv/libpqxx) | v7.9.2 | C++ PostgreSQL client for feed reader and DB writers | `FetchContent` |
| PostgreSQL (`libpq`) | system | Underlying C client library required by `libpqxx` | System package |

---

## License

MIT License — see [LICENSE](LICENSE) for full text.

Copyright © 2026 Market Data Processor Project. All rights reserved.
