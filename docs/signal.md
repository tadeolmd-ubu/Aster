# Module: signal

Signal handling and notification helpers that provide an expressive way to send and receive signals between tasks.

## File Structure

| File | Purpose |
|------|------|
| `mod.rs` | Entry point that reexports the public signals, sender, and receiver helpers. |
| `sender.rs` | Helper that sends and manages outgoing signal notifications for the application. |
