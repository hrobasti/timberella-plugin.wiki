This guide walks you through everything required to deploy, configure, and maintain Timberella on a Paper 1.21.x server.

## 1. Requirements Checklist
- Paper or compatible fork running **Minecraft 1.21.x** (Spigot/vanilla are unsupported).
- **Java 21** runtime.
- Ability to upload plugins and execute commands in console or in-game (recommended: operator permissions or LuckPerms).

## 2. Installation Flow
1. Download the latest `timberella-paper-<version>.jar` release.
2. Drop the JAR into `plugins/`.
3. Start the server once. Timberella creates:
   - `plugins/Timberella/config.yml`
   - `plugins/Timberella/lang/<locale>.yml`
   - `plugins/Timberella/leaf_mappings.yml`
   - `plugins/Timberella/toggles.yml`
4. Edit `config.yml`, `leaf_mappings.yml` and languages for your needs.
5. Run `/timberella reload` after any edits to apply the changes instantly (console or with permission `timberella.admin`).

## 3. Core Configuration
All configuration lives in `plugins/Timberella/config.yml`. Timberella merges new defaults automatically during reloads so you only maintain the values you change.

### General Section
| Key | Default | What it controls |
| --- | --- | --- |
| `language` | `en_US` | Locale file inside `lang/`. Missing keys fall back to English. |
| `chat-prefix-label` | `Timberella` | Text inside the colored `[ ]` prefix (`<prefix_label>` placeholder). |
| `startup-banner-enabled` | `true` | Prints the MiniMessage startup banner in console. |
| `config-watch-enabled` | `true` | Keeps the async file watcher running (auto merges new config/lang changes every ~5s). |
| `config-watch-interval-seconds` | `5` | Interval for the watcher (minimum 1 second). |
| `update-check.enabled` | `true` | Contacts Modrinth/Hangar for new releases. |
| `update-check.provider` | `0` | Source mode: `0` = Modrinth + Hangar, `1` = Modrinth only, `2` = Hangar only. |
| `update-check.interval-hours` | `24` | Poll interval (minimum 1 hour). |
| `update-check.include-prereleases` | `false` | Whether beta/alpha builds qualify as latest. |
| `update-check.filter-by-server-version` | `true` | Prefer versions tagged for the server’s current Minecraft release. |
| `update-check.notify-console` / `update-check.notify-op-join` | `true` | Console summary + join reminders for ops or players with `timberella.update.notify`. |
| `update-check.notify-console-always-shown` | `false` | When true, always logs provider summaries even if no update exists (previous behavior). |
| `metrics-enabled` | `true` | Opt-out switch for bStats telemetry. |

### Module Switches
| Key | Default | Notes |
| --- | --- | --- |
| `enable-timber` | `true` | Sequential log breaking module. Disabling restores vanilla behavior. |
| `enable-leaves-decay` | `true` | Flood-fill cleanup around felled logs (global, not per-player). |
| `enable-replant` | `true` | Attempts to replant approved saplings at the lowest felled log position. |

### Behaviour Knobs
- `sneak-mode` → `0` (only sneaking), `1` (only not sneaking), `2` (always). Choose when Timberella should activate.
- `include-diagonals` → true/false for tree detection adjacency.
- `break-interval-ticks` → delay between scheduled block breaks (default 2 ticks).
- `max-blocks` → hard cap per felling session (default 1024) to prevent mega grief incidents.

### Species Limits (`species-limits.*`)
Each species (e.g., `mangrove`, `cherry`, `mushroom-brown`) exposes:
- `enabled` – toggle species-specific limits.
- `max-blocks` – override block count (set `-1` to inherit global limit).
- `max-horizontal-radius` / `max-vertical-radius` – Chebyshev radius that prevents the flood-fill from jumping to neighboring crowns.

### Categories and Materials
`categories.logs`, `categories.stripped-logs`, `categories.woods`, etc. serve as boolean allowlists. Unknown materials are ignored safely, so you can share configs between versions. Keep only the materials your server wants to support.

### Replant Section
```
replant:
  enabled: true
  saplings:
    - OAK_SAPLING
    - MANGROVE_PROPAGULE
```
- Add or remove saplings to match your gameplay policy. Mangrove propagules automatically respect waterlogged soil.

### Leaves Decay Section
```
leaves-decay:
  decay-radius: 5
  max-distance: 4
  batch-interval-ticks: 2
  batch-size: 20
```
- `decay-radius` controls how far the search spreads.
- `max-distance` is the safety bubble: leaves farther away remain untouched.
- Batch settings keep TPS impact predictable.

## 4. Localization
- Locale files live in `plugins/Timberella/lang/<locale>.yml` and use MiniMessage formatting.
- `<prefix>` and `<prefix_label>` are injected automatically, along with placeholders documented inside each section (`<player>`, `<current_ver>`, `<timber>`, etc.).
- Bundled locales: en_US, de_DE, ar_SA, es_ES, fr_FR, it_IT, ja_JP, ko_KR, nl_NL, pl_PL, pt_PT, tr_TR, uk_UA, zh_CN.
- `/timberella reload` hot-reloads both config and locale changes. Missing keys silently fall back to English.

## 5. Commands & Permissions
| Command | Permission | Default | Description |
| --- | --- | --- | --- |
| `/timberella reload` | `timberella.admin` | op | Reloads config, locales, mappings, watchers, and update checker. |
| `/timberella version` | `timberella.use` | true | Shows current plugin version (console + player). |
| `/timberella toggle` | `timberella.toggle` | true | Player toggle for the timber module. |
| `/timberella toggle <player>` | `timberella.admin` | op | Force toggle for another player. |

Use LuckPerms (or equivalent) to delegate without giving full operator access.

## 6. Monitoring & Maintenance
- **Update checks:** Set `update-check.enabled`, `update-check.provider`, `update-check.filter-by-server-version`, and `update-check.notify-*` keys to control Modrinth/Hangar polling. Logs list each provider’s response.
- **Config watcher:** Leave `config-watch-enabled` true so external edits auto-merge; after large edits, run `/underwatertrees reload` manually to confirm.
- **Metrics:** `metrics-enabled` toggles participation. Global opt-out remains available in `plugins/bStats/config.yml`.

## 7. Troubleshooting FAQ
| Symptom | Resolution |
| --- | --- |
| Trees aren’t falling | Ensure the player has `timberella.use`, the axe is listed in `tools.allowed-axes`, and the log material is enabled in `categories.*`. |
| Saplings fail to replant | Confirm `enable-replant` and `replant.enabled` are true, soil beneath the lowest felled log is valid, and the sapling type exists in `replant.saplings`. |
| Leaves keep other crowns | Increase `max-blocks` and `decay-radius`, but double-check `max-distance` to avoid touching neighbors unintentionally. |
| Nothing happens after config edit | Run `/timberella reload` or wait for the watcher interval; verify there were no syntax errors in `config.yml`. |
| Players get spammed with updates | Set `update-check.notify-op-join` to false or remove the permission from non-admin staff. |

## 8. FAQ Snippets
- **Can I disable Timberella per-world?** Use your permission manager to remove `timberella.use` in worlds where the plugin should stay off, or wrap listeners via a region plugin. Timberella itself runs server-wide.
- **Can I run without the watcher?** Yes. Set `config-watch-enabled` to false if you prefer manual reloads. Just remember to run `/underwatertrees reload` after every edit.
- **What happens if bStats is disabled globally?** Timberella respects the global `plugins/bStats/config.yml` opt-out and will log that metrics are turned off.

Keep this guide handy when rolling Timberella out to new servers or automation pipelines.
