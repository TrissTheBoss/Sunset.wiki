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

## Local Minecraft textures

Sunset loads real block textures from a local Minecraft installation (the
client jar under `.minecraft`). It auto-detects `%APPDATA%\.minecraft`, or point
it elsewhere with the `SUNSET_MINECRAFT_DIR` environment variable. Without an
installation it falls back to authored flat colors. Textures are read-only;
nothing is bundled or written back.

## Limitations

- Textures are loaded, but full models/shaders/post-effects are not yet; visual
  parity remains unverified.
- No login, launcher, or networking.
- No pause menu yet (save is manual via `F5`).
