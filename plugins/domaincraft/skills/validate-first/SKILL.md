---
name: validate-first
description: Use before every DomainCraft generation or model edit — require `domaincraft validate` to pass before `domaincraft generate`, and fix exactly the reported errors. Use when an agent is about to change domain.yaml or run generate.
license: Apache-2.0
---

# Validate first

`domaincraft generate` is a compiler run. A broken model must fail at `validate`, not halfway through rendering. Never generate before validation passes.

## Non-negotiable order

1. Write or edit `domain.yaml`.
2. Run `domaincraft validate --domain <path>`.
3. If it fails, fix **exactly the reported error** and go back to step 2. One fix → one validate.
4. Only after `✓ Schema valid (N entities)` run `domaincraft generate`.

Do not combine several model fixes in one pass. That is how duplicate field names and conflicting column definitions get in.

## What to do on failure

- Read the error as a contract violation, not as a suggestion. Fix the named entity, field or relation.
- Common causes: a field name declared twice; a scalar `XxxId` field beside `relation(Xxx)` (the relation already creates the FK); `on_delete:set_null` on a required field; a permission role absent from `auth.roles`; an auth entity without `email` and `password`; `database` or `api_style` nested under `project:`.
- Re-run `validate` after **each** fix. Stop and ask the user if the same error survives two fixes.

## What not to do

- Do not probe the machine (`dotnet --list-sdks`, `node --version`, `docker ps`) to work around a validation error. There is nothing to probe — the model is wrong.
- Do not generate to "see what happens". A failed validation means the compile did not start.
- Do not add fields, migrations or infrastructure the tool already generates.
- Do not edit generated files to work around a model error.

## Done means

`validate` prints `✓ Schema valid`, then `generate` completes. If generation fails for a reason unrelated to the model, report the exact command and output; do not silently change the model.
