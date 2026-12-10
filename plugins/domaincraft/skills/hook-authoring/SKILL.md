---
name: hook-authoring
description: Use when writing business logic for a DomainCraft project — where to put code so regeneration does not erase it. Covers Generation Gap hooks in C#, overwrite:false custom files, and the TypeScript generated-code boundary.
license: Apache-2.0
---

# Hook authoring

DomainCraft regenerates code on every `generate`. Business logic lives in files the tool scaffolds once (`overwrite: false`), never in regenerated files.

## The one rule

`*.g.cs` is regenerated — do not edit. Plain `.cs` is yours. In the TypeScript bridges, everything under the generated output directory is regenerated; your code lives outside it.

## C# services

Generated `src/Application/Generated/<Entity>Service.g.cs` owns CRUD. Your `src/Application/Services/<Entity>Service.cs` (scaffolded once) overrides `protected virtual` hooks:

- `OnBeforeCreateAsync(entity, ct)`, `OnBeforeUpdateAsync(entity, ct)`, `OnBeforeDeleteAsync(entity, ct)` — validate or mutate before save. Return `HookResult.Fail("reason")` to abort with HTTP 400; no exception needed.
- `OnAfterCreateAsync`, `OnAfterUpdateAsync`, `OnAfterDeleteAsync` — post-commit side effects.
- `OnCreateOverrideAsync(entity, ct)`, `OnUpdateOverrideAsync(id, entity, ct)`, `OnUpdatePartialOverrideAsync(id, entity, ct)`, `OnDeleteOverrideAsync(id, entity, ct)` — return `HookResult.Handled()` to replace the EF Core flow entirely (e.g. write to a queue) while the matching `OnAfter*` still runs.

`HookResult.Success()` continues. Resolve external dependencies through the service's `Services` locator rather than changing the constructor. The generated partial is always overwritten; your overrides survive.

## Auth

`src/Application/Services/AuthService.cs` is scaffolded once. Override `OnBeforeRegisterAsync(authEntity, ct)` to enforce invite rules or a registration allowlist (`Fail` → HTTP 400). Registration uses the default role; it must never escalate to Admin. Bootstrap the first admin through `/setup`, which only succeeds while no user exists.

## TypeScript

`ts-core`, `ts-client` and `react-rest` emit types, Zod schemas, query DSL, permissions and hooks. Do not hand-write fetch calls, validation rules, query-string serialization or permission checks the client already provides typed. Import from the generated modules; put screens and app-specific state outside the generated directory.

## Workflow

1. Model change → `domaincraft validate`.
2. `domaincraft generate` — regenerated files change, custom files survive.
3. Implement logic only in custom files; use the hook shapes above, not copied CRUD.
4. Run the project's own artifact (its benchmark, tests or `docker compose`) to verify.

If a hook name is missing in a generated service, read that service's `*.g.cs` declaration — it is the authority. Ask the user rather than guessing a new signature.
