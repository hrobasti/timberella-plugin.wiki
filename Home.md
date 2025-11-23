# Getting Started 🌱

Timberella targets Paper 1.21.x and Java 21+. This page keeps the first install silky smooth and highlights the knobs you should tweak right away.

## ✅ Prerequisites
- Paper or a compatible fork that already runs on **Java 21**
- Access to upload plugins + restart/reload the server
- (Optional) RCON/console access for quick troubleshooting

## 🚀 Installation Flow
1. **Deploy** – Drop the latest Timberella JAR into `plugins/`.
2. **Boot once** – The plugin creates `config.yml`, `lang/en_US.yml`, `lang/de_DE.yml`, and `leaf_mappings.yml`.
3. **Tune essentials** – Open `plugins/Timberella/config.yml` and review:
   - Module switches: `enable_timber`, `enable_leaves_decay`, `enable_replant`
   - Tool limits: `tools.allowed_axes`, `min_remaining_durability`
   - Safety limits: `max_blocks`, `species_limits.*`
4. **Apply** – Run `/timberella reload` (needs `timberella.admin`) or restart the server.

## 🎚️ First Tweaks to Consider
- **Durability economy** – Align `tools.min_remaining_durability` with your repair costs (default 10).
- **Mandatory replanting** – Keep `enable_replant` true for greener servers or switch it off for sandbox worlds.
- **Creative-heavy servers** – Lower `max_blocks` so mega builds are never flattened by accident.

## 🔁 Updating
1. Replace the old JAR with the new release.
2. Restart server.
3. Timberella merges any missing defaults automatically, leaving your custom values intact.

## 🧰 Quick Troubleshooting
- `/timberella version` confirms the plugin loaded correctly.
- Players need `timberella.use` plus an allowed axe/material to trigger felling.
- If nothing happens, double-check that the log type stays enabled under `categories.*` and that the player has not opted out via `/timberella toggle`.