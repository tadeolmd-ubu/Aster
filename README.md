# Aster

System monitoring and process analysis UI that aggregates data from multiple sources

## Overview

| Technology |
|------|
| Rust |

| Technology | File |
|------|------|
| Rust | lib.rs |
| Rust | main.rs |

## Project Info

| Field | Value |
|------|------|
| Version | 0.1.0 |
| Edition | 2024 |

## Project Structure

```
Aster/
├── .gitignore
├── ARCHITECTURE.md
├── Cargo.lock
├── Cargo.toml
├── LICENSE
├── README.md
├── ROADMAP.md
├── VISION.md
├── aster-core
│   ├── Cargo.toml
│   └── src
│       ├── lib.rs
│       ├── monitor
│       │   ├── collector.rs
│       │   └── mod.rs
│       ├── process
│       │   ├── enumerator.rs
│       │   ├── mod.rs
│       │   ├── model.rs
│       │   └── snapshot.rs
│       ├── signal
│       │   ├── mod.rs
│       │   └── sender.rs
│       └── system
│           ├── cpu.rs
│           ├── memory.rs
│           └── mod.rs
├── aster-ui
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── docs
    ├── aster-core-src.md
    ├── aster-core.md
    ├── aster-ui-src.md
    ├── aster-ui.md
    ├── monitor.md
    ├── process.md
    ├── repository.md
    ├── signal.md
    ├── src.md
    └── system.md
```

## Modules

| Module | Files | Description |
|------|------|------|
| [aster-core](docs/aster-core.md) | 1 | Process and system monitoring facade that collects metrics from multiple sources. |
| [src](docs/aster-core-src.md) | 1 | Rust |
| [monitor](docs/monitor.md) | 2 | Collector that aggregates metric data from the monitored systems. |
| [process](docs/process.md) | 4 | Model and snapshot helpers used by the process enumerator. |
| [signal](docs/signal.md) | 2 | In-process signal sender used for cancellation and shutdown signaling. |
| [system](docs/system.md) | 3 | Low-level CPU and memory usage collectors. |
| [aster-ui](docs/aster-ui.md) | 1 | Web application that aggregates data from the monitoring facade and displays it to users. |
| [src](docs/aster-ui-src.md) | 1 | Rust |
