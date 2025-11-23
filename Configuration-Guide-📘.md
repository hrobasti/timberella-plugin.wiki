Everything configurable lives in `plugins/Timberella/`. Missing keys are merged automatically on reload, so you only edit the values that matter to your server.

## 🔌 Core Switches
| Key | Default | What it governs |
| --- | --- | --- |
| `enable_timber` | `true` | Sequential log breaking + module listeners. Disabling it reverts to vanilla block breaks. |
| `enable_leaves_decay` | `true` | Batched flood-fill cleanup around felled logs (runs even if players lack permissions). |
| `enable_replant` | `true` | Master toggle for automatic sapling/propagule returns (also requires `replant.enabled`). |

### Update & Watcher Settings
| Key | Default | Notes |
| --- | --- | --- |
| `check_updates` | `true` | Talks to Modrinth/Hangar for new versions. |
| `update_provider` | `0` | `0` both, `1` Modrinth, `2` Hangar. |
| `update_include_prereleases` | `false` | Opt-in to beta/alpha notifications. |
| `update_check_interval_hours` | `24` | Minimum 1 hour. |
| `config_watch_enabled` | `true` | Enables the async file watcher. |
| `config_watch_interval_seconds` | `5` | Poll interval (min 1). Increase on resource-limited hosts. |
| `metrics_enabled` | `true` | Controls the embedded bStats helper. Set to `false` to opt out entirely. |

## ⚙️ Core Behaviour Knobs
- `include_diagonals` – Choose between 6-face (off) and 26-face (on) adjacency when scanning logs.
- `break_interval_ticks` – Delay between scheduled log breaks (default 2 ticks).
- `max_blocks` – Hard cap per felling session (default 1024). Acts as a safety net even if species limits are looser.

## 🌳 Species Safety (`species_limits`)
Each species entry exposes `enabled`, `max_blocks`, `max_horizontal_radius`, and `max_vertical_radius`. Set `max_blocks: -1` to inherit the global cap.

| Species | Block Cap | Horiz. Radius | Vert. Radius | Why these numbers? |
| --- | --- | --- | --- | --- |
| `mangrove` | 128 | 9 | 32 | Covers logs + roots; muddy roots stay intact. |
| `jungle` | Global | 8 | 32 | Supports 2×2 megatrees without touching neighbors. |
| `spruce` | Global | 5 | 30 | Keeps tall spikes tidy. |
| `oak` | Global | 6 | 24 | Fits both standard and fancy crowns. |
| `pale_oak` | Global | 5 | 16 | Matches 1.21’s compact pale oaks. |
| `dark_oak` | Global | 6 | 12 | Focused, village-friendly canopy. |
| `birch` | Global | 2 | 12 | Prevents long, chained rows from firing. |
| `acacia` | Global | 8 | 12 | Handles flat, sprawling savanna trees. |
| `cherry` | Global | 9 | 12 | Fits jagged petals. |
| `mushroom_brown` | Global | 4 | 12 | Captures full caps without leaking. |
| `mushroom_red` | Global | 2 | 12 | Same as above for red caps. |
| `warped` | Global | 6 | 32 | For Nether fungi. |
| `crimson` | Global | 6 | 32 | For Nether fungi. |

> ⚠️ Keep mushroom-related materials enabled in `categories.logs` so the limits can detect them.

### Adding Your Own Species
1. **Allow the materials** – Flip the relevant entry in `categories.logs/woods/...` to `true`.
2. **Create a node** – Add `my_species:` under `species_limits` with your desired caps.
3. **Map leaves** – Extend `leaf_mappings.yml` so the new logs only prune their own leaves.
4. **Reload** – `/timberella reload` rebuilds caches instantly.

## 🪓 Tools & Durability
```
tools:
  allowed_axes: [STONE_AXE, ..., NETHERITE_AXE]
  min_remaining_durability: 10
  durability_mode: first|all
  durability_multiplier: 0.5
```
- `durability_mode = all` applies `round(broken_blocks * durability_multiplier)` extra hits after the vanilla break.
- Keep `allowed_axes` short if you want Timberella to feel like an upgrade path.

## 🍃 Leaves & Mappings
```
leaves_decay:
  decay_radius: 5
  batch_interval_ticks: 2
  batch_size: 20
  max_distance: 4
```
- Flood-fill starts the moment logs finish breaking. `decay_radius` defines how aggressively the search expands, while `max_distance` is the non-negotiable safety bubble (3D distance, min 1).
- Each removal fires `BlockBreakEvent`, so protection plugins still apply.
- Values below the documented minimum are clamped automatically to keep the scheduler stable.

`leaf_mappings.yml` maps logs to their leaf sets:
```
log_to_leaves:
  OAK_LOG:
    - OAK_LEAVES
  STRIPPED_OAK_WOOD:
    - OAK_LEAVES
```
- Keys accept any Bukkit `Material`. Unknown entries are ignored with a fine-level log.
- `/timberella reload` re-reads the mapping, so no restart is required when tweaking species groupings.
- Leave a material unmapped to let Timberella fall back to the generic (all leaves) cleanup.

## 🌱 Replant Settings
```
replant:
  enabled: true
  saplings:
    - OAK_SAPLING
    - MANGROVE_PROPAGULE
```
- The plugin looks for the lowest log in the felled set, validates the soil beneath, and respawns the sapling there. Mangrove propagules respect waterlogged soil; muddy roots stay intact but count as valid ground.

## 🧩 Categories & Files
- `categories.*` act as boolean allowlists for logs, stripped logs, woods, fences, etc. Disabling a material removes it from detection and replant logic.
- Important files:
  - Config + locales → `plugins/Timberella/`
  - Leaf mappings → `plugins/Timberella/leaf_mappings.yml`
  - Player toggles → `plugins/Timberella/toggles.yml`
  - Version + language templates → part of the plugin JAR (`version.properties`, `lang/*.yml`)
