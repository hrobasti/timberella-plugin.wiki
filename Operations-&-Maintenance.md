## Routine Tasks
- **Reload Config**: `/timberella reload` merges new defaults, reloads locales, refreshes cached materials, and re-evaluates the config watcher flag.
- **Version Check**: `/timberella version` reports the running version; compare with Modrinth/Hangar releases.
- **Player Support**: Use `/timberella toggle <player>` when someone needs Timberella temporarily disabled or re-enabled.
- **Leaf Mappings**: Edit `plugins/Timberella/leaf_mappings.yml` to adjust which leaves decay per species and run `/timberella reload` to apply it live.

## Update Checker
- Runs immediately when the server finishes loading and then repeats on the interval defined by `update_check_interval_hours` (default 24h).
- Provider modes: `0` = Modrinth + Hangar, `1` = Modrinth only, `2` = Hangar only.
- `update_include_prereleases` decides whether beta/alpha builds should trigger notifications (default `false`).
- Successful checks log the localized `update_available` message to console, and players with `timberella.update.notify` receive the same message on join.
- Failures only emit a `FINE` log entry; gameplay never blocks on update lookups.

## Config Watcher
- Polls every ~5 seconds asynchronously when `config_watch_enabled = true`.
- Automatically re-runs `reloadAndMergeConfig()` on the main thread when it detects filesystem changes.
- Set the flag to `false` if you prefer manual reloads or want to avoid frequent disk reads on shared hosts.

## Performance Tips
- Reduce `leaves_decay.batch_size` or increase `batch_interval_ticks` on large SMP servers to smooth out bursts.
- Lower `max_blocks` if players frequently build complex wooden structures that should not be felled entirely.
- Keep `tools.allowed_axes` tight to limit Timberella activation to mid/high-tier axes.

## Telemetry (bStats)
- Timberella loads the embedded `Metrics.java` helper on startup and only transmits aggregated usage stats (language, module toggles, max block limit, etc.).
- Set `metrics_enabled = false` to disable telemetry entirely; the client is never initialized in that case.
- The helper originates from [bStats-Metrics](https://github.com/Bastian/bStats-Metrics) and is licensed under MIT. A copy of the license ships in `licenses/mit.txt` and is referenced in `THIRD_PARTY_LICENSES.md`.

## Troubleshooting
| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| Tree does not fall | Player lacks `timberella.use`, tool not allowed, or log type disabled. | Grant permission, update `tools.allowed_axes`, or enable material in `categories.*`. |
| Leaves remain in protected regions | Ensure region plugins listen to `BlockBreakEvent`; Timberella already fires one per leaf. | Update protection plugins if they ignore leaf events. |
| Neighboring tree loses leaves | `leaf_mappings.yml` groups multiple species or the origin tree is mis-mapped. | Review the mapping so each log points only to its own leaf blocks; reload afterward. |
| Saplings refuse to plant | Soil not whitelisted, mangrove water conditions not met, or `replant.enabled` false. | Check soil block, whitelist sapling, and confirm global toggle. |
| Config reload loop | Frequent external edits while watch is on. | Disable watcher or coordinate edits. |

## File Locations
- Configs & locales: `plugins/Timberella/`
- Player toggle store: `plugins/Timberella/toggles.yml`
- Leaf mappings: `plugins/Timberella/leaf_mappings.yml`
- Third-party license copies: `plugins/Timberella/licenses/`

## Deployment Checklist
1. Upload new JAR and remove the old one.
2. Confirm `version.properties` matches the release.
3. Run `/timberella version` and check server logs for startup summary lines.
4. Test a sample tree with an allowed axe, confirming log breaking, leaves decay, and replant logic.
