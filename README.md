# Aster

Aster is a distributed system that collects and monitors application metrics across hosts. It exposes Prometheus targets and supports the OpenTelemetry collector protocol.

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
└── aster-ui
    ├── Cargo.toml
    └── src
        └── main.rs
```

## Modules

| Module | Files | Description |
|------|------|------|
| [aster-core](docs/aster-core.md) | 1 | Metrics collector and exporter for Prometheus and OpenTelemetry. |
| [src](docs/aster-core-src.md) | 1 | Rust entry point that sets up the application. |
| [monitor](docs/monitor.md) | 2 | Implements the metrics collection, processing, and exposure logic. |
| [process](docs/process.md) | 4 | Defines models for processes, snapshots, and enumerators used by monitors. |
| [signal](docs/signal.md) | 2 | Implements signal senders that notify applications about events. |
| [system](docs/system.md) | 3 | Implements system metric collectors and exposes the CPU and memory metrics. |
| [aster-ui](docs/aster-ui.md) | 1 | Simple UI entry point that runs the dashboard application. |
| [src](docs/aster-ui-src.md) | 1 | Rust entry point that sets up the UI application. |
