---
name: safe-rename
description: Use when renaming an entity, field or project in a DomainCraft domain.yaml — declare old_name, regenerate, and apply the migration so custom files and database columns keep their data.
license: Apache-2.0
---

# Safe rename

A rename is a data-preserving migration, not a text search. DomainCraft tracks the previous model in `.domaincraft/snapshot.json`; declare the old name so the compiler can move files and columns instead of dropping them.

## Entity rename

```yaml
entities:
  Item:
    old_name: Product   # previous entity name
    fields: ...
```

The table name follows the entity plural, so `Product → Item` also renames the table. Generated `SchemaRenames.g.cs` emits `RenameTable` / `RenameColumn` statements.

## Field rename

```yaml
fields:
  title: string [required, old_name:label]
```

Without `old_name`, EF Core would drop the old column and add a new one — data loss. With it, a `RenameColumn` is emitted.

## Order of operations

1. Add `old_name` in the same change as the rename.
2. `domaincraft validate` — must pass (see `validate-first`).
3. `domaincraft generate --domain domain.yaml --bridge <id> --prune` — non-interactive/CI form: deletes or renames orphaned files and rewrites renamed identifiers in developer-owned files. Interactive runs ask for confirmation instead.
4. Read the ACTION REQUIRED reports: type changes, field renames, and stale namespaces in custom files. Apply the manual fixes they name.
5. `--prune` runs the bridge's database migrations when the schema diff is non-empty (best effort). If it warns that no SDK/DB was available, apply migrations in docker at startup with `Database:SchemaMode=migrate`, or run `domaincraft generate --migrate` explicitly.

## Guardrails

- Never hand-write SQL `ALTER TABLE` for a rename the compiler can emit.
- Never bulk-replace identifiers in generated files; they are overwritten on the next run.
- Without `--prune`, non-interactive runs keep the previous snapshot and only warn. Re-run with `--prune` later rather than deleting files by hand.
- Community bridges never auto-run migrations. Use `--migrate` explicitly for them.

Verify with the project's own artifact after the rename (tests, benchmark or the running API). If rows are missing, stop and report — do not "fix" it with another model edit.
