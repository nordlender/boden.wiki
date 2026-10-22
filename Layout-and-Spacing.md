# Layout & Spacing

The October 2026 UI rework ([PR #375](https://github.com/nordlender/boden/pull/375)) made the site roomier — more padding on buttons, fields, cards and pages — while keeping the shop grid as tight as before. It also replaced per-page hand-picked padding with a small set of spacing tokens and shared layout primitives, so new UI comes out consistent by default.

This page is the overview. The full reference (every fragment, every rule) lives in the repo at [`docs/spacing.md`](https://github.com/nordlender/boden/blob/main/docs/spacing.md); colors are covered in [[Styling & Theme Tokens|Styling-and-Theme-Tokens]] and control/icon sizes in [`docs/sizing.md`](https://github.com/nordlender/boden/blob/main/docs/sizing.md).

## Principles

The rework was based on design research (Refactoring UI, Nielsen Norman Group, Material Design, and the Atlassian / Shopify Polaris / GOV.UK design systems):

1. **Start roomy, then remove.** It's easier to see where space should be taken away than where it's missing. New UI uses the default (roomy) tokens and tightens only on purpose.
2. **Proximity groups things.** Space *inside* a group must be clearly smaller than space *between* groups (Gestalt proximity), so each step of the token scale reads as a different level.
3. **A constrained scale.** Pick from a few named steps instead of hand-typing `p-3`/`p-4`/`p-5` per file.
4. **Density is a deliberate choice.** Dense is fine where density is the point: the shop grid, data tables, unit notes, the file explorer tree, and very small elements like badges and legend dots.

## Spacing tokens

Defined in `src/styles/global.css` as `--ui-space-*` and aliased to Tailwind's `--spacing-*`, so any spacing utility accepts them (`p-card`, `gap-region`, `px-gutter`, `mb-stack`, ...). The larger steps grow on screens 640px and wider, so phones keep their density.

| Token | Mobile → ≥640px | Use for |
|---|---|---|
| `snug` | 8px | Tightly related pieces: label ↔ field, title ↔ subtitle |
| `controls` | 12px | Between adjacent buttons/controls |
| `stack` | 20px | Sibling items in a group: form fields, list rows |
| `card` | 20px → 24px | Padding inside cards, panels, dialogs |
| `region` | 24px → 32px | Between blocks in a page body: an add panel and its table, two related tables |
| `section` | 32px → 48px | Page header ↔ body, other major breaks |
| `gutter` | 16px → 32px | Page side padding |

Plain Tailwind numbers are still fine for small, local spacing inside a component.

## Control sizes

Buttons are **32 / 40 / 48px** tall (`sm` / `md` / `lg`), pinned with `min-h` so bordered and filled buttons match exactly. Inputs use the same heights (`inputSmClasses` 32px, `inputClasses` 40px), so a field and the button next to it always line up. `md` is the default, `sm` is for dense rows and tables, `lg` for a page's main call to action. 24px is the hard floor for anything clickable (WCAG 2.5.8).

## Building a page

| Need | Use |
|---|---|
| Page wrapper (gutter, padding, title/description/actions header, vertical rhythm) | `ui/Page.astro` |
| Surface panel | `ui/Card.astro` |
| Error / warning / info box | `ui/Callout.astro` |
| "Add new item/set/units" panel | `ui/AddPanel.astro` |
| "← Back to …" link | `ui/BackLink.astro` (in `Page`'s `before-title` slot) |
| Headings, card shells, action rows, empty states, menus | `src/lib/layout-styles.ts` |
| Form fields, labels, hints, inline errors | `src/lib/form-styles.ts` |
| Tables (real `<table>` and CSS-grid tables) | `src/lib/table-styles.ts` |
| Buttons, `<details>` triggers, filter chips | `src/lib/button-styles.ts` |

`Page`'s `width` prop sets the page's centred max width: `narrow` (single forms and results — order lookup, order detail, blind count, checkout success, 404), `medium` (reading-width pages — reservation, confirm, My orders, product create/edit, pickup days), `wide` (the default — admin and moderator hubs, lists and tables, the product page), `full` (the shop grid).

## Key conventions

- **Headings:** page title → card title (when the title lives inside the page's main card) → section title → small uppercase "eyebrow" labels, which are only for groups *inside* a card or panel.
- **Forms:** member and moderator forms use the regular label style; dense admin forms (wizard, units, pickup days) use the compact one — never mixed within a form.
- **Actions:** dialog, popover and panel forms end with a right-aligned Cancel → primary row; a page's main submit is a large, left-aligned primary button.
- **Lists:** empty lists use one of two empty states (inside a card, or framed when there's no card). In a table panel, the title, toolbar, header and rows share one left edge.
- **Radius:** `rounded-xl` for standalone surfaces, `rounded-lg` for a box nested in one, `rounded-md` for controls, `rounded-full` for pills.

## Pitfalls

- **Naming a spacing token.** Every token becomes a value for *all* spacing utilities (`w-*`, `size-*`, `inline-*`, `block-*`, ...). A token briefly named `block` turned the existing `inline-block` class into a 24–32px-wide box (it stretched the pickup-day color dots into pills). Never reuse an existing utility suffix as a token name, and check the built CSS after adding one.
- **Callouts are live regions.** `ui/Callout` announces itself to screen readers by default, which is right for "this just happened" messages. Pass `live={false}` for static notices and anything containing form controls.
- **`ItemLine` slots.** Content under a whole item row (a set's component list) goes in `ItemLine`'s `below` slot, which indents itself to the name. Inline pieces like badges in the default slot need `self-start`, or they stretch to the row's width.

## Follow-ups

- [#376](https://github.com/nordlender/boden/issues/376) — the units table still keeps its own copy of the grid-table styles instead of using `table-styles.ts`.
