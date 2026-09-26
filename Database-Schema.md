# Database Schema

Current schema (Drizzle ORM over SQLite), condensed from `src/db/schema.ts` and `docs/schema.md` in the repo. This is schema **v3** — it replaced an earlier design built around systematic option-permutation generation (Size × Color, etc.), which no longer exists. See [[Dynamic Wizard|Dynamic-Wizard]] for the admin tool that replaced it.

## Core tables

- **`categories`** / **`subcategories`** — one level of nesting (e.g. Protection → Cams). Sub-category slugs are unique per-category, not globally.
- **`products`** — the category-level listing (title, description, category/subcategory, status). Deliberately never references `items` directly — the customer-facing direction is always queried `product → items`, not through a column on `products`. `status` is `hidden`/`published`: "hidden" is a deliberate, permanent admin choice (still fully visible/manageable in admin/moderator views), not a "draft" that expires.
- **`productLinks`** — external links per product (manufacturer page, manual PDF, ...).
- **`productAttributeKeys`** — the attribute *template*: field names (e.g. "Weight", "Minimum Breaking Strength") shared by every item under a product. No values live here.
- **`items`** — created freeform by an admin (name, optional image, stock count), optionally assigned to a product afterward. `productId` is nullable with `onDelete: 'set null'` — deleting a product must never delete items that past orders may reference. `archived` is a soft-delete boolean (items referenced by `orderItems` can't be hard-deleted). "In stock right now" is never stored — always computed as `stockCount` minus quantities on currently requested/active orders (`src/lib/stock.ts`).
- **`itemAttributeValues`** — each item's own value per attribute key (unique per `itemId`+`attributeId`). Two items under the same product share the same *keys* but hold their own *values*.
- **`users`** — bloc user id as primary key, email, name. Role is **not** stored here — see [[Auth and Roles|Auth-and-Roles]].
- **`orders`** — one rental request, potentially covering multiple items. `orderCode` (6-char, read aloud at pick-up) and `checkoutToken` (shared by every order from one checkout submission, split or not) are both distinct from the internal auto-increment `id`. `status` enum: `requested` / `active` / `returned` / `rejected`. Has a CHECK constraint that `toDate >= fromDate`.
- **`orderItems`** — `requestedQuantity` (CHECK > 0) and `retrievedQuantity` (set by moderator at confirm step; CHECK NULL or >= 0), unique per `(orderId, itemId)`.
- **`pickupAvailableDays`** — which pick-up dates have a moderator confirmed available. Row existence is the only signal; no row just means nobody's confirmed yet, not that pick-up is refused.

Foreign keys are indexed throughout, and `relations()` are defined for every table (needed for Drizzle's relational query API, used across the moderator/admin pages).

## Design decisions worth knowing

- **Sub-categories are a dedicated table**, one level deep, not a self-referencing `parentId` — matches the app's existing convention of dedicated child tables and the stated requirement (Protection → Cams) never needs more than one level.
- **Attributes are a template/value split**, not purely product-level or purely item-level: field *names* live once per product (`productAttributeKeys`), each item stores its *own value* per field (`itemAttributeValues`). A composite-FK mechanism to make SQLite itself enforce that an item's attribute values always match its *current* product was drafted and deliberately dropped — keeping this consistent across a reassignment ("Set product") is the application's job, not the database's. See the "Set product" work item below.
- **Product status is `hidden`/`published`**, not `draft`/`published` — "hidden" doesn't imply abandoned, unlike the old `draft` state.

### Open question (unresolved)

The old `draft`-expiry sweep (auto-delete an untouched draft product after 7 days) no longer has anywhere to attach: a `hidden` product is a deliberate, permanent choice, not something abandoned. Recommendation on record: drop the sweep entirely rather than port it to `hidden`. If a real "abandoned half-built product" cleanup is still wanted under the new wizard, it needs its own definition — not decided yet.

## Known application-layer work items (schema supports these, application code must enforce them)

- **"Set product" reassignment** must, as one transaction: delete the item's existing `itemAttributeValues` rows, update `items.productId`, then insert a stub row (`value: ''`) for every attribute key of the new product.
- **Fanning out new template fields**: when a `productAttributeKeys` row is added to a product with existing assigned items, stub out an `itemAttributeValues` row for each existing item.
- **UI cue** for a product with zero attribute-key rows (nothing to inherit) — a hint near an item's Details-expand button.
- **Attribute editing entry points**: single-item via the Details box; bulk via a "Set attributes" action from the Set dropdown, guarded so it refuses to apply across items whose products don't share the same attribute template.
- **`items.slug`** is derived from `name` at save time (slugify + disambiguate on collision) — there's no permutation-based naming to derive it from anymore.
- Bulk "auto-generate names" for items (from product title + attribute values) is a recorded idea, not yet built.

## Historical note

`docs/schema-legacy-fixes.md` in the repo records an earlier round of schema fixes (relations, constraints, soft delete, order codes, FK indexes, DB-level timestamp defaults) against the pre-v3 schema. It's fully applied and superseded by the schema above, but a few of its item numbers are still cited elsewhere (e.g. item 6 on derived-vs-stored stock, item 9 on `rejectedAt`/`rejectedReason`) — kept for that reason, not as a guide to the current schema.
