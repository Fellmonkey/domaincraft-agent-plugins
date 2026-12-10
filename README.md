# DomainCraft agent plugins

Agent skills for [DomainCraft](https://fellmonkey.github.io/domaincraft-site/) — a domain-driven compiler. One `domain.yaml` compiles into a backend API, a typed TypeScript client, React glue, an admin panel and an Appwrite schema.

The plugin ships eight skills in one install:

| Skill | What it does |
|-------|--------------|
| `domaincraft-core` | Model `domain.yaml`: entities, fields, relations, features, auth, permissions; CLI workflow and the JSON contract. |
| `domaincraft-csharp` | Generated ASP.NET Core API: architecture, docker compose, Generation Gap hooks. |
| `domaincraft-ts` | `ts-core` / `ts-client`: types, Zod, query DSL, JWT client, permissions. |
| `domaincraft-react` | `react-rest`: TanStack Query hooks, auth flow, UI recipes. |
| `domaincraft-vue` | `vue-rest`: Vue Query composables, auth flow, UI recipes. |
| `validate-first` | `domaincraft validate` before every `generate`; fix exactly the reported error. |
| `hook-authoring` | Where business logic lives: `overwrite: false` files and C# hooks. |
| `safe-rename` | `old_name` + `--prune` migrations so renames keep files and data. |
| `dc-init` | `/dc-init` — bootstrap shop/saas/crm/blog, then validate and generate. |

## Install — Claude Code

```bash
claude plugin marketplace add DomainCraft/domaincraft-agent-plugins
claude plugin install domaincraft@domaincraft
```

Skills are then invoked as `/domaincraft:<skill>`, e.g. `/domaincraft:dc-init`.

## Install — Cursor, Codex, Gemini, OpenCode, and 75+ other agents

```bash
npx skills add DomainCraft/domaincraft-agent-plugins
```

The CLI discovers the skills through `skills.sh.json` and installs them into the current project. Add `-g` for user-wide installation. Requires Node.js 22.20+.

## Local development

```bash
claude --plugin-dir ./domaincraft-agent-plugins/plugins/domaincraft
claude plugin validate ./domaincraft-agent-plugins
```

The four workflow skills (`validate-first`, `hook-authoring`, `safe-rename`, `dc-init`) are intentionally thin: they point at the model/bridge skills for the full contract instead of duplicating it. Update the content in `plugins/domaincraft/skills/`; the marketplace and `npx skills add` both read that one tree.

## License

Apache-2.0. See `LICENSE`.
