| Node | Default | Purpose | Suggested usage |
| --- | --- | --- | --- |
| `timberella.use` | `true` | Allows Timberella to trigger whenever eligible logs are broken. | Leave on for survival worlds; disable in creative hubs or guest areas. |
| `timberella.toggle` | `true` | Lets players opt in/out via `/timberella toggle`. | Keep it open for trusted communities, or restrict it if griefing is a concern. |
| `timberella.admin` | `op` | Grants `/timberella reload`, `/timberella toggle <player>`, and other admin flows. | Assign to staff, automation bots, or CI scripts only. |
| `timberella.update.notify` | `op` | Shows in-game alerts when the update checker finds a new build. | Give it to moderators or whoever deploys plugin updates. |

## 🙋 Player Toggles
- Opt-outs live in `plugins/Timberella/toggles.yml` and persist between restarts.
- `/timberella toggle <player>` lets staff override someone’s preference if a grief report comes in.

## 💡 Tips
- Use LuckPerms or another permissions plugin to scope any of the nodes to specific worlds or contexts.
- For build showcases or redstone museums, deny `timberella.use` entirely so structures never collapse.
