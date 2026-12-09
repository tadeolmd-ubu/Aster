# Module: process

Process module that defines the application entry point, command-line parsing, and project model validation.

## File Structure

| File | Purpose |
|------|------|
| `enumerator.rs` | Process repository enumerator that yields module and file entries. |
| `mod.rs` | Application setup, command-line parsing, and main entry point. |
| `model.rs` | Repository, module, and file model definitions used by the process. |
| `snapshot.rs` | Snapshot writer that serializes the in-memory project model. |
