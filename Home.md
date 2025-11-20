Timberella targets Paper 1.21.x and Java 21+. Follow the steps below for a clean rollout.

[[https://github.com/hrobasti/timberella-plugin/blob/main/img/timber_01.gif|alt=demonstration]]

## Prerequisites
- Paper (or compatible fork) already running on Java 21
- Sufficient permissions to upload plugins and restart/reload the server
- Optional: RCON/console access for troubleshooting

## Installation Steps
1. **Deploy** – Copy the latest Timberella release JAR into your server's `plugins/` directory.
2. **Boot** – Start the server once; Timberella will generate `config.yml`, `lang/en_US.yml`, and `lang/de_DE.yml`.
3. **Initial Tuning**
   - Open `plugins/Timberella/config.yml`.
   - Enable/disable modules (`enable_timber`, `enable_leaves_decay`, `enable_replant`) according to your policy.
   - Adjust `tools.allowed_axes`, durability limits, and `max_blocks` to suit your gameplay balance.
4. **Reload** – Use `/timberella reload` (requires `timberella.admin`) or restart the server to apply changes.

## Recommended First Changes
- Set `tools.min_remaining_durability` to match your server's economy (default 10).
- Decide whether replanting should be mandatory by leaving `enable_replant` true or false.
- If players mostly build custom trees, reduce `max_blocks` to avoid large accidental fells.

## Updating
1. Download the new JAR.
2. Replace the old file in `plugins/`.
3. Restart. The config watcher automatically merges new default keys without overwriting existing values.

## Troubleshooting Checklist
- Use `/timberella version` to confirm the plugin loaded.
- Ensure players have `timberella.use` to trigger tree felling.
- When nothing happens: verify the axe is in `tools.allowed_axes` and the log type is enabled within `categories.*`.