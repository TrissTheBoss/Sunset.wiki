# Architecture

Sunset is a two-crate Rust workspace:

- **`sunset-core`** — the authoritative world model, pure Rust with no windowing
  or GPU: a namespaced block registry, 16×16×64 chunks, a sparse world, and
  authored fixtures. This is the durable game-state model that gameplay,
  simulation, and (later) persistence/protocol will share.
- **`sunset`** — the application adapter (Bevy 0.20.1): window, input, the free
  camera, chunk meshing, and the HUD.

Geometry is meshed from the same block/chunk representation gameplay uses; faces
are culled against air, including across chunk boundaries.

Repository layout:

- [`crates/sunset-core`](https://github.com/TrissTheBoss/Sunset/tree/main/crates/sunset-core)
- [`crates/sunset`](https://github.com/TrissTheBoss/Sunset/tree/main/crates/sunset)
