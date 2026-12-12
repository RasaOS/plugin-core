# plugin-core

**Version:** 0.1.0 · `rasa.plugin.core` · public · template

The template every RasaOS **plugin** forks from (canon SA-038). A plugin is
code that runs outside the model (`nature: code`): a bridge to an outside
service, an MCP server, a sidecar. Brains call it; markdown structure belongs
in a domain, role or module instead.

| Path | What it is |
|---|---|
| `rasa.json` | `kind: plugin`, `nature: code`. |
| `content/plugin.json` | The kernel-side plugin manifest: `mode` (0 = sidecar), `sidecar`, `kernel_access.service_token` (name + fewest scopes), `environment[]` (secrets marked `secret: true`, never committed). The kernel registry flags any Element with this file as a plugin. |
| `content/skills/core-plugin/` | The skill telling brains how to call it. |
| `bin/check-manifest` | Every file under `content/` is registered in `rasa.json`. |

A fork adds its runtime: `src/`, `Dockerfile`, `deploy/compose.yaml`, `test/`
(see `RasaOS/plugin-firebase` for a working Mode 0 sidecar).

## Making a plugin

1. Copy to `RasaOS/plugin-<name>`. Rename `core` → `<name>` in `rasa.json`, `content/plugin.json`, and the skill (`<name>-plugin`). Drop `rasa.template`.
2. Write the runtime and its tests; fill `plugin.json`.
3. Gate: `bin/check-manifest` and `<schema checkout>/bin/validate rasa.json` pass. Tag `v<VERSION>`.
