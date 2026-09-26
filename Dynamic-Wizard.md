# Dynamic Wizard

The admin tool for creating and managing products and items (`/admin/items`), replacing an earlier, more rigid wizard built around systematic option-permutation generation. Components (table, panels, button strip, Add Item panel) are built — see `src/components/wizard/` and `src/pages/wizard-test.astro`.

## Why

The old wizard's rigid, systematic-permutation approach was judged too hard for a not-very-tech-savvy admin to reason about, and too inflexible to extend with new intuitive features. The dynamic wizard also needs to support bulk adding/editing details across many items at once.

## What it is

Instead of starting with products, the admin starts with **items**. An admin adds as many items as they want, freeform (name, optional image, stock count), then creates a product and assigns items to it afterward — or never. Items don't reference products until assigned; it's a one-way relationship (`items.productId`, nullable).

### Main section

A search bar (should match both products and items — e.g. searching "Rain Jacket" should surface every item belonging to a Rain Jacket product, not implemented yet) sits above two panels:

- **Unassigned items** — no product yet.
- **Assigned items** — grouped/joined against their product.

Each row: `{select checkbox} | image | item id | item name | {sub-category icon, assigned only} | {product icon, assigned only} | in_stock / total_stock | {details toggle}`. The table header carries column labels and a select-all control (a fixed dropdown: None / All / Invert — not a tri-state indicator that mirrors row selection).

Button strips above each panel:
- **Unassigned**: `Set | Add item | Delete n item(s)`
- **Assigned**: `Set | Delete n item(s)`

**Add item** opens a panel beneath the buttons (image optional, auto-generated id, required name) and disables other buttons/selection until saved or canceled — the id counter must not increment until the item is actually confirmed.

**Set** is a dropdown: `Set image` (still a visual-only stub) and `Set product` — the same action covers both assigning an unassigned item and reassigning an already-assigned one; there's no separate assign/unassign button.

### Sidebar

Shows properties of the currently selected item(s); includes an image-drop panel.

## What's inherited from the product

An earlier design gave items their own per-item **Type** field, independent of product — removed. Everything classification/description-shaped about an item now comes from whichever product it's assigned to:

- **Category / Sub-category** — only sub-category currently gets its own table column; category isn't surfaced at the item level yet.
- **Description** — shown in the item's details box, not set in the Add Item panel; matters mainly on the customer-facing product page.
- **Attributes** — labeled key/value list, also shown in the details box.

None of this exists until an item is assigned to a product; an unassigned item's details box says so explicitly rather than showing blank fields.

## Details button

The row's expand/collapse toggle opens a box directly beneath the row (within the table — later rows shift down, it's not a floating popover), showing a bigger image, description, and attributes. Morphs between two icon states while open/closed (see [[Icon System|Icon-System]]).

## Implementation notes

Wired to real data via `src/lib/wizard.ts` and `src/pages/api/wizard/*.ts` — every write action (Add item, Set product, Delete, single/bulk attribute edits) is a plain HTML form POSTing to an `/api/wizard/*` route that redirects back, matching the form-post convention used elsewhere in the app rather than a client-side JSON API. Row selection uses real checkboxes associated with their panel's form via the `form=` attribute (not DOM nesting), since HTML forms can't nest and each row already has its own per-attribute edit forms.

**Not yet done**: no auth check on `/admin` routes in this code path yet (though the role-gate middleware exists and just needs merging in — see [[Auth and Roles|Auth-and-Roles]]); "Set image" is still a visual-only stub; the Add Item panel's button currently links to the form instead of toggling it open/closed in place.

For the underlying schema (products, items, attribute template/value split), see [[Database Schema|Database-Schema]].
