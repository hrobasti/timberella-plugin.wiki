| Node | Default | Purpose | Suggested Usage |
| --- | --- | --- | --- |
| `timberella.use` | `true` | Allows Timberella to trigger when eligible blocks are broken. | Leave enabled for everyone unless you run a whitelist. |
| `timberella.toggle` | `true` | Lets players opt in/out via `/timberella toggle`. | Consider restricting to trusted players if grief is a concern. |
| `timberella.admin` | `op` | Grants access to `/timberella reload`, `/timberella toggle <player>`, and other administrative flows. | Assign to staff or automation bots only. |
| `timberella.update.notify` | `op` | Receives the in-game reminder whenever a newer version is detected. | Grant to moderators or technical staff responsible for rolling out updates. |

## Player Toggles
- Player opt-outs are stored in `plugins/Timberella/toggles.yml`.
- Toggling is instantaneous and persists across restarts.
- Admins can forcibly re-enable Timberella for a player if needed via `/timberella toggle <player>`.

## Tips
- Use a permissions plugin (LuckPerms, etc.) to scope `timberella.toggle` to individual worlds if necessary.
- For guest worlds or creative plots, deny `timberella.use` entirely to avoid large-scale breaking.
