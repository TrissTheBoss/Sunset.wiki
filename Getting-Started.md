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

## Controls

| Input | Action |
| --- | --- |
| Mouse look | Look around (while cursor captured) |
| `W` `A` `S` `D` | Walk |
| `Space` | Jump |
| `Left click` | Break the targeted block (or capture cursor) |
| `Right click` | Place the selected hotbar block |
| `1` … `9` | Select a hotbar slot |
| `F5` | Save world + player state |
| `Esc` | Release cursor |

## Limitations

- Authored `minecraft:*` block colors stand in for target textures (no visual parity yet).
- No login, launcher, networking, or asset import.
- No pause menu yet (save is manual via `F5`).
