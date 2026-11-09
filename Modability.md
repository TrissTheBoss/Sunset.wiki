# Modability

Sunset is built so that **content** (data) is separated from **game logic**
(typed Rust algorithms). Every content family is addressed by a *dense index*
plus a *namespaced id*, and lives in a runtime registry so that new entries —
including mod content — can be registered without touching the core simulation,
renderer, or save logic.

This follows PRD §4.4: *"Use data-driven registries for content and properties
where appropriate; implement algorithms in typed Rust."*

> **Important:** this is the *data-driven registry* form of modability. It is
> **not** a plugin ABI (`dlopen`) or a scripting language — both are explicitly
> out of scope for the current milestones (PRD §4.1). Mods are Rust code compiled
> into the binary that call `register_*` at startup, exactly like the core
> content does.

---

## The `Registry<T>` pattern

`sunset_core::registry::Registry<T>` (see
[`crates/sunset-core/src/registry.rs`](https://github.com/TrissTheBoss/Sunset/blob/main/crates/sunset-core/src/registry.rs))
is the single pattern every content family uses:

| Method | Purpose |
| --- | --- |
| `register(name, entry) -> u32` | Assign a dense index under a namespaced name |
| `get(index)` / `find(name)` | Look up by index or by name |
| `iter()` | Iterate `(index, entry)` |

Registries are lazily initialised with the core content and held behind an
`RwLock`, so mods can register additional entries at startup. The durable
identity (in saves) is always the **namespaced id**, never the dense index.

---

## Core content families (`sunset-core`)

| Family | Registration entry point | Definition |
| --- | --- | --- |
| Blocks | `block::register_block(BlockDef) -> BlockState` | `BlockDef { id, color, shape, opacity, end_axis, end_color }` |
| Items | `item::register_item(ItemDef) -> Item` | `ItemDef { id, max_stack, block }` |
| Recipes | `recipe::register_recipe(Recipe)` | `Recipe { pattern, output }` |

Block items are derived automatically from blocks (one item per block state);
`register_item` adds *non-block* items (tools, sticks, …).

### Adding a block

```rust
use sunset_core::block::{register_block, BlockDef, Shape, Opacity};

register_block(BlockDef {
    id: "mymod:block",
    color: [150, 100, 50],          // fallback colour when no texture is loaded
    shape: Shape::FullCube,          // None | FullCube | SlabBottom | SlabTop
    opacity: Opacity::Opaque,        // Opaque | Transparent
    end_axis: None,                  // Some(Axis::X|Y|Z) for orientable blocks
    end_color: [0, 0, 0],
});
```

Meshing, collision, and save identity pick the new block up automatically —
adding a block does **not** require editing input handling, the renderer, or the
save scheme (the PRD §4.4 extension test).

### Adding an item and a recipe

```rust
use sunset_core::item::{register_item, ItemDef};
use sunset_core::recipe::{register_recipe, Recipe};

register_item(ItemDef { id: "mymod:item", max_stack: 64, block: None });

register_recipe(Recipe {
    pattern: [[Some(planks), None, None], [None, None, None], [None, None, None]],
    output: (mymod_item, 4),
});
```

---

## UI content (`sunset` crate, `widgets` module)

The UI follows the same namespaced-id + runtime-registry shape, but lives in the
`sunset` crate (PRD §4.1 puts "UI widgets" with the application, not
`sunset-core`). See
[`crates/sunset/src/widgets.rs`](https://github.com/TrissTheBoss/Sunset/blob/main/crates/sunset/src/widgets.rs).

| Family | Registration entry point |
| --- | --- |
| UI textures | `widgets::register_texture(name, image)` |
| UI widgets (buttons) | `widgets::register_button(Button) -> usize` |

### Custom textures

```rust
widgets::register_texture("mymod:button", my_button_image);
```

The texture is packed into the UI atlas **automatically** and becomes
addressable by name from any widget — no manual atlas or UV wiring.

### Custom buttons

```rust
widgets::register_button(Button {
    id: "mymod:settings",
    texture: "mymod:button",            // auto-applied
    hover_texture: Some("mymod:button_hover"),
    x: 8.0, y: 8.0, width: 100.0, height: 20.0,   // GUI px (scale 1)
    label: Some("Settings"),            // centred, drawn from the font
    on_click: |ctx| ctx.open_screen = Some(Screen::Inventory),
});
```

A registered button is **drawn and hit-tested automatically**. Its callback is a
pure function that returns a `UiContext` of *effects* the main loop applies, so
widgets never reach into the window, GPU, or simulation state (PRD §4.3 — "the
renderer and UI cannot directly edit authoritative state"):

```rust
pub struct UiContext {
    pub quit: bool,
    pub toggle_fullscreen: bool,
    pub open_screen: Option<Screen>,
    pub close_screen: bool,
}
```

`Widget` is an enum with `Button` as the first variant, so more widget kinds
(labels, panels, images) extend it without changing the registry or the render
loop.

---

## Deferred (out of scope for now)

- A plugin ABI / dynamic library loading (`dlopen`).
- A scripting language for content logic.
- External mod data files (JSON/pack parsing) — registries are currently
  populated in Rust at startup.

These are deliberate deferrals per PRD §1.1 and §4.1; the registry foundation is
what makes them possible later without a rewrite.
