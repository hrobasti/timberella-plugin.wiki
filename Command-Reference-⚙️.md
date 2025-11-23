`/timberella` ships a tiny, purpose-built command suite. Every entry below includes the permission you need plus quick notes for moderators.

| Command | What it does | Permission | Extra notes |
| --- | --- | --- | --- |
| `/timberella reload` | Reloads `config.yml`, merges missing defaults, refreshes locales, and re-caches materials. | `timberella.admin` | Executes on the main thread; expect a micro hitch. |
| `/timberella version` | Prints the running version to chat + console. | `timberella.use` *(default true)* | Handy for support tickets and update checks. |
| `/timberella toggle` | Lets a player opt in or out of Timberella. | `timberella.toggle` | Preference is stored in `plugins/Timberella/toggles.yml`. |
| `/timberella toggle <player>` | Admin override for someone else’s toggle flag. | `timberella.admin` | Sends localized feedback to both parties. |

## 💡 Command Behavior
- Responses use MiniMessage strings from your active locale, so you can style colors per language.
- Tab completion suggests `reload`, `version`, and `toggle` depending on the sender’s permissions, and autocompletes player names for the admin toggle form.
- `/timberella reload` re-checks the config watcher flag, so external edits will still auto-merge after the reload.