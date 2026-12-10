---
name: domaincraft-react
description: Use when building React screens against a DomainCraft-generated client (react-rest bridge) — TanStack Query hooks, auth/login flows, forms wired to Zod + server field errors, permission-aware buttons, lists with filters/sort/include/pagination. Use when the user mentions useProducts/useOrders-style hooks, useCan, optimistic updates, or building UI on a DomainCraft API. Always load the domaincraft-core skill alongside this one; see domaincraft-ts for the data-layer details underneath.
license: Apache-2.0
---

# DomainCraft — React Bridge (`react-rest`: hooks + auth + UI recipes)

You are a React engineer building screens on top of code DomainCraft compiled from `domain.yaml` through the `react-rest` bridge (which composes the certified `ts-core` data layer via `extends`). The domain rules live in the **core skill**, data-layer mechanics in **`domaincraft-ts`** — load those first. This skill covers the generated React glue and, most importantly, **the recipes for building screens against it** — presentation is deliberately *not* generated, so this is where you (or your agent) work.

**The ENFORCED RULES block at the top of the core skill applies here too.**

## Architecture that is generated

Output root is `frontend/` (the adapter owns `output_dir`). On top of all six `ts-core` modules in `src/generated/`:

```
frontend/
├─ src/generated/
│  ├─ …six ts-core modules (types/schemas/query/client/api/permissions)
│  ├─ hooks.ts        # per-entity TanStack Query hooks + query keys (+ applyFieldErrors)
│  └─ auth.ts         # login/register/setup/me + useLogout/useCan (only if auth enabled;
│                     #   each function exists only if its endpoint is enabled in domain.yaml)
├─ src/index.ts       # barrel: everything importable from "./index"
├─ package.json       # @tanstack/react-query v5, zod; peer react 18/19; script: typecheck
├─ tsconfig.json
└─ README.md
```

All of the above regenerates on every `generate` — **never hand-edit it**. Your app code lives next to it (`src/App.tsx`, `src/pages/…`), importing exclusively from `../index`.

⚠️ Because the scaffold (`package.json`, `tsconfig.json`) is regenerated too, adding dependencies means editing `domain.yaml`-driven flow carefully: prefer deviating in your own files, and expect a regeneration to reset the scaffold.

## Setup (once)

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { configureApiBase } from "./index";

const queryClient = new QueryClient();
configureApiBase("http://localhost:9000"); // backend origin (dev/prod); empty = same-origin

<QueryClientProvider client={queryClient}><App /></QueryClientProvider>
```

## Generated hooks per entity (`hooks.ts`)

| Hook | Semantics |
|---|---|
| `useProducts(query?, options?)` | paginated list → `ListResult<ProductWith<I>>`; `include` narrows `[many]` fields to required |
| `useProduct(id)` | detail row — every `[many]` relation loaded |
| `useCreateProduct()` | NOT optimistic (server assigns the id); invalidates caches on success |
| `useUpdateProduct(id)` / `usePatchProduct(id)` | **optimistic** update + automatic rollback on error; pass `{ optimistic: false }` to opt out |
| `useDeleteProduct()` | optimistic removal with rollback |
| `useInfiniteProducts(query?)` | keyset infinite scroll — generated **only** for entities whose PK is int/bigint |

Every entity also exports `productKeys = { all, list(query), detail(id) }` for manual cache surgery. Mutations already invalidate what they should — including **parents that embed this entity via `include`** (mutate an OrderItem and cached `["orders"]` lists refresh automatically).

## Auth flow (`auth.ts`, endpoints gated by the model)

```ts
setup(input)    // one-shot first-admin bootstrap; 409 once any account exists
login(input)    // useLogin stores the JWT for you
useMe()         // current profile (a stale token self-clears on 401)
useLogout()     // drops token AND the whole query cache
useCan()        // (entity, op) => boolean from the /me role — server stays authoritative
```

Disabled endpoints simply do not exist as functions — check the model instead of assuming.

## UI recipes — how screens get built here

These recipes are the deliberate replacement for "generated UI": bind any component library (shadcn/ui, MUI, plain JSX) to the hooks below. Never write raw `fetch`, URL strings, or duplicate validation.

**List screen**

```tsx
const [page, setPage] = useState(1);
const [sort, setSort] = useState<OrderSortKey>(["-totalAmount"]);
const orders = useOrders({ page, sort, search: q, filter: { status: { in: sel } }, include: ["items"] });
// header click → setSort(["totalAmount"]); keys come from OrderSortKey — typos fail tsc
// search hint: orderSearchableKeys tells which fields search hits
// page size picker: PAGINATION.defaultPageSize / maxPageSize
```

**Detail** — `useProduct(id)`; `[many]` arrays are guaranteed present here.

**Create form**

```tsx
const parsed = ProductCreateSchema.safeParse(form);
if (!parsed.success) return applyFieldErrors(zodFieldErrors(parsed.error), setError);
const create = useCreateProduct();
await create.mutateAsync(parsed.data /* types match the schema by construction */);
```

**Edit form** — same, but seed from the detail row and echo `version` in the payload; on `err.isConcurrencyConflict()` show "record changed elsewhere — reload?" instead of retrying blindly.

**Server-side field errors** — every mutation error path funnels through one shape:

```tsx
onError: (err) => {
  if (err instanceof ApiError && err.isValidationError())
    applyFieldErrors(err.fieldErrors(), setError);      // same keys as zodFieldErrors
}
```

**Enum select** — options from `Object.entries(ProductStatus)` (wire values), labels humanized; never hard-code `"draft"` strings.

**Delete** — confirm dialog → `delete.mutateAsync(id)`; the row disappears optimistically and returns on failure.

**Permission-aware actions** — `const can = useCan(); {can("Product", "create") && <NewButton/>}`. `@Owner` ops light up optimistically; the server decides per record.

**Infinite feed** — `useInfiniteCounters()` + `nextCursor` from the last page (int/bigint-PK entities only).

## Working rules

1. Model changes flow end-to-end: rename/add a field in `domain.yaml`, regenerate — DTOs, schemas, filters, hooks update together; fix compile errors in your screens (that is the drift protection working).
2. Never edit `src/generated/**` or re-implement what a hook already does (retry, rollback, invalidation, permissions).
3. Keep business decisions server-side: client checks (`can`, Zod) are affordances, the API is the authority.
4. Renames of entities/fields: declare `old_name` in the model; regenerate and follow the compiler.
