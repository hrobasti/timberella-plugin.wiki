All commands are provided by `/timberella` and require at least one of the permission nodes listed below.

| Command | Description | Permission | Notes |
| --- | --- | --- | --- |
| `/timberella reload` | Reloads `config.yml`, merges new defaults, reloads locales, and refreshes cached material sets. | `timberella.admin` | Runs synchronously; ensure players expect a short hitch. |
| `/timberella version` | Prints the currently running plugin version. | `timberella.use` (default true) | Helpful for support tickets. |
| `/timberella toggle` | Toggles Timberella for the executing player. | `timberella.toggle` | Persists in `toggles.yml`. |
| `/timberella toggle <player>` | Admin-only toggle for another player. | `timberella.admin` | Sends localized feedback to both admin and target. |

## Command Behavior
- All responses leverage MiniMessage formatting; colors are defined per locale.
- Tab completion suggests subcommands (`reload`, `version`, `toggle`) based on the sender's permissions and autocompletes player names for `/timberella toggle <player>` when the sender has `timberella.admin`.
- `/timberella reload` also re-evaluates the config watch flag, ensuring future external edits are respected.