# Boden

Boden is a gear-rental web shop for a climbing club. Members browse the
catalogue and request a rental online, then pick the gear up in person — a
moderator retrieves it, checks it out, and later checks it back in. Login
and membership status come from [bloc](https://bloc.net) (osiklatring.no's
membership backend), not a separate account system.

Built with [Astro](https://astro.build) + [Tailwind CSS](https://tailwindcss.com),
[Drizzle ORM](https://orm.drizzle.team) over SQLite, and
[auth-astro](https://github.com/nowaythatworked/auth-astro) with a custom
bloc OAuth provider.

For setup instructions, scripts, and project structure, see the
[README](https://github.com/nordlender/boden#readme). This wiki covers the
architecture, features, and workflow behind the code.

## Terminology

Two concepts are used consistently throughout the code, docs, and this
wiki — don't substitute one for the other:

- **Product** — a category-level listing an admin creates (e.g. "Edelrid
  Harness"). Holds shared info (title, description, category) and the
  option rows (e.g. Size, Color) that define its variants.
- **Item** — one specific permutation of a product's options (e.g. "Edelrid
  Harness, Green, M"). Items are what actually get rented — orders always
  reference items, never products directly.

## Wiki overview

### Architecture
- **Domain Model & Order Lifecycle** — roles and the order lifecycle from
  request to return.
- **Database Schema** — the current schema and design rationale.
- **Styling & Theme Tokens** — the semantic color-token system and rules
  for using it.
- **Auth & Roles** — bloc OAuth login and the moderator/admin role gate.

### Features
- **Cart & Checkout** — the cookie-based cart and reservation flow.
- **Moderator Flow** — retrieve, confirm, and review pages for handing out
  and checking in gear.
- **Dynamic Wizard** — the admin product/item creation wizard.
- **Rentable Sets** — bundling multiple items into one rentable set.
- **Bloc API Integration** — how Boden talks to bloc for membership and
  auth data.

### Workflow
- **Contributing** — worktrees, branching, and PR conventions.
- **Task Tracking** — how work items are tracked as GitHub issues.

*Pages marked in-progress reflect features still being built; check the
page itself for current status.*
