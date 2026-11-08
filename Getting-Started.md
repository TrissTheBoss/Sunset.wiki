# Getting Started

## Prerequisites

- Rust stable toolchain (see
  [`rust-toolchain.toml`](https://github.com/TrissTheBoss/Sunset/blob/main/rust-toolchain.toml)).
- A desktop OS with a GPU.

## Build and run

```sh
cargo run -p sunset -- --dev-fixture building-yard
```

This opens a window showing a small authored block world centered on the origin.

> **Note:** on the current development machine (16 GiB RAM), compiling Bevy needs
> a low-memory profile and a large-stack `rustc`. See the repo
> [README](https://github.com/TrissTheBoss/Sunset/blob/main/README.md) →
> "Building on this machine".

## Controls (M0 debug camera)

| Input | Action |
| --- | --- |
| Mouse look | Look around (while cursor captured) |
| `W` `A` `S` `D` | Move |
| `Space` / `Left Shift` | Move up / down |
| `Left click` | Capture cursor |
| `Esc` | Release cursor |

## Limitations

- Authored `sunset:*` block colors stand in for target textures (no visual parity yet).
- No login, launcher, networking, or asset import.
- Free debug camera, not yet the playable player controller.
