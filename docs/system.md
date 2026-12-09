# Module: system

System abstractions that manage CPU and memory resources.

## File Structure

| File | Purpose |
|------|------|
| `cpu.rs` | Implements the CPU abstraction, which manages the available cores. |
| `memory.rs` | Implements the Memory abstraction, which tracks allocated pages. |
| `mod.rs` | Exports the system module and defines its public entry points. |
