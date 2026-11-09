# Sunset

Sunset is a free, lifetime, pure-Rust reimplementation of the Minecraft Java
Edition client and integrated single-player game, working toward 100% vanilla
parity with **Java Edition 26.3**.

**Current status: M3 — First survival progression, plus a textured HUD and
container UI.** Items, drops, crafting, tools, a furnace, a chest, and
health/damage/death are in place, with a data-driven block/item/recipe registry
and a modular UI (custom textures + buttons). The renderer is a raw `winit` +
`wgpu` path (the former Bevy adapter was removed for performance).

## Start here

- [Getting Started](Getting-Started) — build, run, and controls
- [Milestones](Milestones) — roadmap and current progress
- [Architecture](Architecture) — how the code is organized
- [Modability](Modability) — how content is registered and extended
- [Development Process](Development-Process) — how changes are committed

## Source documents (in the repository)

- [PRD](https://github.com/TrissTheBoss/Sunset/blob/main/PRD.md) — requirements and milestone definitions
- [Core Philosophy](https://github.com/TrissTheBoss/Sunset/blob/main/CORE_PHILOSOPHY.md)
- [Parity Matrix](https://github.com/TrissTheBoss/Sunset/blob/main/PARITY_MATRIX.md)
- [Progress](https://github.com/TrissTheBoss/Sunset/blob/main/PROGRESS.md)
- [Changelog](https://github.com/TrissTheBoss/Sunset/blob/main/CHANGELOG.md)
