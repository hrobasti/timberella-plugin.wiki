All settings are stored in `plugins/Timberella/config.yml`. The plugin merges missing defaults automatically, so you can focus on values that matter to your server.

## Module Toggles
| Key | Default | Description |
| --- | --- | --- |
| `enable_timber` | `true` | Master switch for sequential tree felling. When disabled, players still break a single block but post-actions may still run. |
| `enable_leaves_decay` | `true` | Enables the batched flood-fill removal of leaves around felled logs; runs even if players lack `timberella.use`. |
| `enable_replant` | `true` | Global gate for automatic sapling/propagule replanting (also requires `replant.enabled`). |

## Update Checks
| Key | Default | Description |
| --- | --- | --- |
| `check_updates` | `true` | Enables contact to Modrinth/Hangar to determine whether a newer Timberella build exists. |
| `update_provider` | `0` | Chooses which provider(s) to query (`0` both, `1` Modrinth only, `2` Hangar only). |
| `update_check_interval_hours` | `24` | Hours between automatic re-checks while the server stays online. Minimum value is `1`. |
| `update_include_prereleases` | `false` | When `true`, beta/alpha builds from Modrinth/Hangar also trigger notifications. |

## Core Behavior
- `include_diagonals`: toggles 6-face vs. 26-face adjacency during log searches.
- `break_interval_ticks`: delay between scheduled block breaks (default 2 ticks).
- `max_blocks`: hard cap for logs processed in one operation (default 1024).
- `config_watch_enabled`: enables the asynchronous watcher that reloads when the file changes on disk.
- `metrics_enabled`: governs whether the embedded bStats client starts. Set to `false` to opt out of anonymous telemetry entirely.

## Tools & Durability
```
tools:
  allowed_axes: [STONE_AXE, ..., NETHERITE_AXE]
  min_remaining_durability: 10
  durability_mode: first|all
  durability_multiplier: 0.5
```
- When `durability_mode = all`, Timberella computes `round(broken_blocks * durability_multiplier)` and applies the extra cost after the vanilla hit.

## Leaves Decay
```
leaves_decay:
  decay_radius: 5        # min 0
  batch_interval_ticks: 2  # min 1 tick
  batch_size: 20          # min 1
  max_distance: 4         # min 1
```
- Flood-fill begins immediately after felling. The radius defines the initial seed volume; from there, adjacent leaves are explored (diagonal behavior matches the log search option).
- Every leaf removal fires a `BlockBreakEvent`, so protection plugins remain effective.
- Leaf decay respects only this module toggle; permission-less players still trigger cleanup as long as their block break qualifies.
- Regardless of radius, each branch of the flood-fill stops once it ventures more than `leaves_decay.max_distance` blocks away (3D distance, default 4, minimum 1) from the originating log block, keeping even tightly packed trees of the same species intact.
- Values lower than the stated minimums are automatically clamped to keep the scheduler stable.
- Use `decay_radius` to decide how aggressively the algorithm explores neighboring leaves, and `max_distance` to set the non-negotiable safety bubble that protects adjacent trees, even if the radius is higher.

### Leaf Mappings (`leaf_mappings.yml`)
Timberella only decays leaves that match the species of the felled logs. The mapping lives in `plugins/Timberella/leaf_mappings.yml` and is auto-copied from the JAR on first startup. Example:

```
log_to_leaves:
  OAK_LOG:
    - OAK_LEAVES
  STRIPPED_OAK_WOOD:
    - OAK_LEAVES
    - OAK_LEAF_CARPET
```

- Keys accept any valid `Material` name (logs, stripped logs, woods, hyphae, etc.). Values are the leaf blocks you want removed when those logs are felled.
- Unknown materials are ignored with a `FINE` log entry, so typos do not break the plugin.
- `/timberella reload` re-reads the file along with `config.yml`, so you can adjust mappings without restarting.
- The first felled log determines which mapping bucket applies; only logs that point to the same leaf set are allowed to propagate the decay flood-fill, so neighboring species stay untouched.
- Leave a log unmapped to make Timberella fall back to the generic behavior (all leaves in range).

## Replant
```
replant:
  enabled: true
  saplings:
    - OAK_SAPLING
    - ...
    - MANGROVE_PROPAGULE
```
- Timberella determines the lowest log within the felled set and validates the soil beneath it.
- Mangrove propagules support waterlogged placement; the block underneath must still be within `MANGROVE_SOILS`.

## Categories
- `categories.*` entries act as boolean allowlists for each material family (logs, stripped logs, woods, fences, etc.).
- Disabling a material removes it from both detection and replant logic.

## Advanced Notes
- `version.properties` stores the plugin version that is injected into `plugin.yml` via Gradle.
- `lang/*.yml` files provide MiniMessage strings; include `<prefix>` placeholder for consistent formatting.

## File Locations
- Configs & locales: `plugins/Timberella/`
- Leaf mappings: `plugins/Timberella/leaf_mappings.yml`
- Player toggle store: `plugins/Timberella/toggles.yml`
