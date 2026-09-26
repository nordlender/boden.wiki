# Domain Model & Order Lifecycle

See [[Home]] for the Product/Item terminology this page assumes.

## Roles

| Role | What they can do |
|---|---|
| `member` | Browse catalogue, manage cart, choose reservation dates, place orders, view own order history |
| `moderator` | Everything a member can do + review/accept-reject, retrieve, confirm handoff, and mark returns **(in progress — order-code retrieve is built, the rest is still planned, see [[Moderator Flow\|Moderator-Flow]])** |
| `admin` | Everything a moderator can do + manage products/items via the wizard (`/admin/items`), set pickup-day availability (`/admin/pickup-days`) |

Role assignment is **not** an in-app admin feature today: it's a temporary comma-separated bloc-user-id allowlist in env vars (`ADMIN_USER_IDS` / `MODERATOR_USER_IDS`) until bloc ships a real role endpoint — see [[Auth and Roles|Auth-and-Roles]].

## Order lifecycle

```
member browses catalogue, adds items to cart
  → cart lives in a cookie only — no database row yet

member goes to /reservation, picks pick-up/return dates
  → live availability check against existing requested/active orders
  → may split off a mixed-availability item into its own order
  → submits → POST /api/orders/create
  → status: requested
  → order code (6 chars, read aloud at pick-up) + checkout token
    (groups every order from one checkout, split or not) generated
  → redirected to /checkout/success?receipt=<checkoutToken>

moderator reviews order on Review Order page (before retrieval) (planned)
  → sees member bio, hasUnpaidFees / userIsMember flags, requested items
  → clicks "Accept" or "Reject"
  → status: requested (accept — unchanged, proceeds to retrieval below)
  → status: rejected  (reject — moved to archive, rejectedReason recorded)

moderator enters order number into Retrieve Order form (built)
  → sees Moderator Order Summary (items, quantities, user bio) (planned)
  → clicks "Go to confirm"

moderator fetches items from storage (planned)
  → Confirm Order page: enters actual quantity retrieved per item
  → clicks "Confirm"
  → status: active  (rental is now live)

member returns items on-site
  → moderator marks order as returned (planned)
  → status: returned  (moved to archive)
```

Cart → reservation → order-creation is implemented today
(`src/lib/orders.ts`, `src/pages/api/orders/create.ts`). The review,
retrieve, and confirm steps are further along in design than in code —
see [[Moderator Flow|Moderator-Flow]] for the page-by-page breakdown.

## Order statuses

`orders.status` is one of: `requested` → `active` → `returned`, or `requested` → `rejected`. A reject records `rejectedAt`/`rejectedReason`; a confirm at retrieval stamps `activatedAt`.

For the underlying tables (`orders`, `orderItems`, `pickupAvailableDays`, etc.) see [[Database Schema|Database-Schema]].
