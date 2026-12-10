---
name: dc-init
description: Bootstrap a new DomainCraft project from a scenario (shop, saas, crm, blog) with domaincraft init, then validate and generate. Invoke as /dc-init when the user wants to start a new project or escape a blank domain.yaml.
license: Apache-2.0
disable-model-invocation: true
---

# Bootstrap a DomainCraft project

Run when the user wants a new project and there is no usable `domain.yaml` yet.

## Preferred path

```bash
domaincraft init --scenario <shop|saas|crm|blog> --name "<Project Name>" \
  --domain domain.yaml --bridge csharp-rest --output generated
```

- Interactive (no `--scenario`): the CLI shows the scenario menu; pick one. If `--bridge` is omitted, it offers to generate after writing the file.
- Non-interactive: pass `--scenario` and `--bridge`. The CLI writes the starter model and runs `generate` immediately.
- `--name` sets `project.name`. `--output` sets the generation directory. `--force` overwrites an existing `domain.yaml` (default: refuse).
- `--domain` chooses where the model is written; the default is `domain.yaml`.

## After init

1. Open the generated `domain.yaml` with the user. It is a starting model, not the final product — ask which entities and fields to change.
2. For every edit: `domaincraft validate` first (see `validate-first`), then `domaincraft generate`.
3. Load the bridge skill that matches the generated stack (`domaincraft-csharp`, `domaincraft-ts`, `domaincraft-react`) before writing any logic. Business logic goes into custom files only (see `hook-authoring`).

## Rules

- Do not invent entities the scenario template does not have. Extend the starter model deliberately, one validated change at a time.
- Do not probe the machine for SDKs or services. If the generated stack's own artifact (docker compose, benchmark, tests) fails, report the exact command and output.
- If the `init` command is unavailable (older core), fall back to writing a minimal valid `domain.yaml` by hand using `domaincraft-core` + `domain.schema.json` as the contract, then validate before generating.
