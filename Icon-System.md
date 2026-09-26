# Icon System

Two libraries, for two different needs:

- **`astro-icon`** (`^1.2.0`) + **`@iconify-json/tabler`** (`^1.2.38`, the full 6,232-icon Tabler set) — static icons, referenced by name and inlined at build time as `<svg>` with a `<symbol>`+`<use>`.
- **`morphicons`** (`^1.7.1`) — zero-runtime-dependency stroke-icon morphing for the handful of two-state icons (checkbox on/off, chevron open/closed) that the [[Dynamic Wizard|Dynamic-Wizard]] needs to actually *animate* between states rather than hard-swap.

## Centralizing icon choices

Two files keep icon choice swappable in one place rather than scattered through components:

- **`src/lib/icons.ts`** — maps each semantic name (`"product"`, `"select"`, ...) to a Tabler icon name (or a small object of state variants).
- **`src/components/icons/AppIcon.astro`** — thin wrapper around `astro-icon`'s `<Icon>`; wizard components import `AppIcon` and pass the *semantic* name, never a raw `tabler:whatever` string. Also where shared defaults (size, stroke-width) live.

```ts
export const icons = {
  product: 'tabler:package',
  attribute: 'tabler:tag',
  image: 'tabler:photo',
  dropdown: { closed: 'tabler:chevron-down', open: 'tabler:chevron-up' },
  select: { unchecked: 'tabler:square', checked: 'tabler:square-check' },
} as const;
```

## Icon mapping (as implemented)

| Icon | Meaning | Tabler icon(s) |
|---|---|---|
| Product | marks a product reference on an item row | `tabler:package` |
| Sub-category | inherited from the item's product | `tabler:category` |
| Attribute | section label inside the details box | `tabler:list-details` |
| Image | image cell / "set image" action | `tabler:photo` |
| Details toggle | row's expand/collapse toggle | `list-details` (closed) / `circle-chevron-up` (open) — morphed |
| Select (per-row checkbox) | two states only, no indeterminate | `square` (unchecked) / `square-check` (checked) — morphed |
| Select-all menu trigger | table header's select-all control | `tabler:square-chevron-down` (fixed trigger, not tri-state) |
| Select-all: None / All / Invert | options inside that menu | `tabler:circle-dashed` / `tabler:circle-asterisk` / `tabler:circle-half-2` |
| Dropdown chevron | generic dropdown trigger (also the Set button) | `chevron-down` (closed) / `chevron-up` (open) — morphed |
| Delete | "Delete n item(s)" button | `tabler:trash` |
| Edit | inline edit trigger next to an attribute value | `tabler:pencil` |
| Search | main-section search bar | `tabler:search` |
| Split order | reservation page: split a mixed-availability item into its own order | `tabler:arrows-split-2` |

A `{type_icon}` for a per-item "Type" field existed in an earlier design and was removed along with the field itself (see [[Dynamic Wizard|Dynamic-Wizard]]'s "What's inherited from the product") — never shipped in `icons.ts`.

## Morphing

Three places actually needed animated two-state icons, not a hard swap:

- **`Dropdown.astro`** — chevron morphs on the native `<details>` element's `toggle` event (captured at the document level, since `toggle` doesn't bubble); one listener serves every Dropdown instance on the page.
- **`SelectIcon.astro`** — per-row checkbox, click-toggled; the first real (if still local-only) interactivity in the wizard. No state escapes the button yet — "N selected" counts and bulk actions still need real wiring.
- **`DetailsToggle.astro`** — the details-box expand/collapse button.

`morphicons` needs `IconNode` data (`[tag, attrs][]`), not iconify names — `src/lib/icon-nodes.ts` hand-picks the handful of entries needed (chevron down/up, square/square-check) out of Tabler's own node data rather than pulling in an 11MB package for four icons. `icons.ts` dropped its `dropdown`/`select` entries once both components moved to morphicons.

`SelectMenu.astro`'s header trigger is deliberately *not* morphed — it's a fixed dropdown trigger, not a two-state icon.

## Open questions

- Whether to switch to Tabler's filled icon set for selected state (would need re-verifying morph quality — morphicons expects stroke-based `fill="none"` shapes).
- Sizing/stroke-width defaults for dense table rows (Tabler defaults to stroke-width 2 at 24×24; a thinner stroke at 18–20px may read better).
- A harmless dev-server warning (`Failed to load icons from "src/icons": ENOENT`) — astro-icon looks for an optional local custom-SVG directory we don't have; not blocking anything.
