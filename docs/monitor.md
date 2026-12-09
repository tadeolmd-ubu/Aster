# Module: monitor

Application-wide metric collector and exporter that sends Prometheus metrics.

## File Structure

| File | Purpose |
|------|------|
| `collector.rs` | Collector implementation that aggregates application metrics from internal sources. |
| `mod.rs` | Module entry point that sets up the application monitoring infrastructure. |
