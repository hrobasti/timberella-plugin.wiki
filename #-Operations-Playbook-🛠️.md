## 🔄 Routine Tasks
- **Reload config** – `/timberella reload` merges new defaults, reloads locales, refreshes cached material sets, and re-checks the watcher flag.
- **Check the running build** – `/timberella version` prints the plugin version for quick comparisons with Modrinth/Hangar.
- **Player support** – `/timberella toggle <player>` lets staff temporarily opt players in/out; Timberella remembers the choice in `toggles.yml`.
- **Leaf tuning** – Edit `plugins/Timberella/leaf_mappings.yml` to refine species decay and reload to apply immediately.

## 🔔 Update Checker
- Fires once on startup, then repeats every `update_check_interval_hours` (default 24).
- Provider selector: `0` Modrinth+Hangar, `1` Modrinth, `2` Hangar. Flip `update_include_prereleases` if you want beta alerts.
- Successful checks log a localized `update_available` message; players with `timberella.update.notify` receive the same ping on join.
- Failures only produce a fine-level log entry—gameplay never blocks on the lookup.

## 👀 Config Watcher
- Enabled via `config_watch_enabled`. Polls every `config_watch_interval_seconds` (min 1s).
- Detects file changes and runs the same logic as `/timberella reload` on the main thread.
- Disable it on hosts with strict I/O limits or when you prefer manual rollout windows.

## ⚡ Performance Playbook
- Trim `leaves_decay.batch_size` or bump `batch_interval_ticks` if leaf removal causes tiny lag spikes on busy SMP servers.
- Lower `max_blocks` (or species-specific limits) on creative-heavy servers to keep mega builds safe.
- Keep `tools.allowed_axes` tight so only mid/high-tier tools trigger mass felling.
- When a particular biome misbehaves, adjust just that species—e.g., shrink `mangrove.max_horizontal_radius` for swamp hubs or set `mushroom_*` to `enabled: false` if you prefer vanilla growth.

## 📊 Telemetry (bStats)
- Timberella ships the single-file `Metrics.java` helper from bStats (MIT license, copy inside `licenses/`).
- Only aggregate stats (language, toggles, etc.) are sent. Set `metrics_enabled = false` to skip initialization entirely.

## 🧪 Troubleshooting
| Symptom | Likely cause | Quick fix |
| --- | --- | --- |
| Tree stays intact | Missing `timberella.use`, tool not listed, or material disabled. | Grant permission, update `tools.allowed_axes`, enable material under `categories.*`. |
| Leaves untouched in protected areas | Region plugins ignore `BlockBreakEvent`. | Update the protection plugin—Timberella already fires one event per leaf. |
| Neighboring tree loses leaves | `leaf_mappings.yml` groups multiple species. | Split the mapping so each log points only to its own leaves; reload. |
| Saplings don’t return | Soil not whitelisted, mangrove water rules unmet, or `replant.enabled` false. | Check soil entry, whitelist the sapling, confirm toggles. |
| Config reload loop | Watcher detects constant edits. | Disable watcher or coordinate deployments. |

## 📂 Key File Paths
- Configs + locales → `plugins/Timberella/`
- Player toggles → `plugins/Timberella/toggles.yml`
- Leaf mappings → `plugins/Timberella/leaf_mappings.yml`
- Third-party licenses → `plugins/Timberella/licenses/`
