# CLAUDE.md — plugin-core

You are in **`rasa.plugin.core`**, the template every RasaOS plugin forks from
(canon SA-038). It holds no runtime.

## Rules

1. **Code, not brain.** A plugin is software. Prompts, rules and field knowledge go in a domain, role or module; the plugin ships one skill that tells brains how to call it.
2. **Fewest powers.** The service token asks for the fewest scopes; secrets are named in `environment[]`, never committed.
3. **Keep it generic.** Anything about one service belongs in a fork.
4. **One version everywhere:** `VERSION`, `rasa.json`, the top `CHANGELOG.md` heading, the README `**Version:**` line.
5. **Gate:** `bin/check-manifest` and the schema validator pass before every commit.
