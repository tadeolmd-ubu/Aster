# Module: signal

Signal sender and receiver implementation that coordinates the flow of messages between actors.

## File Structure

| File | Purpose |
|------|------|
| `mod.rs` | Signal module entry point, exports sender and receiver implementations |
| `sender.rs` | Implements a durable sender that queues messages when send buffers are full |
