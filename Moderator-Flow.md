# Moderator Flow

Page-by-page moderator flow, from order review through retrieval to return. See [[Domain Model and Order Lifecycle|Domain-Model-and-Order-Lifecycle]] for how this fits the overall order status diagram.

## Step 0 — Review order (`/moderator/review/[id]`, route not finalized) — planned

A moderator-facing page to accept or deny a **requested** order before retrieval. Distinct from the retrieve/confirm flow below — this review step happens earlier, and is design-only so far.

Design goal: very user-friendly, scannable at a glance. Good/bad values indicated with color, not just raw text.

Fields sourced from the bloc session profile (`session.bloc`), already autofilled — immutable, Yes/No — on the member's checkout form. Decision on record: these are submitted as part of the checkout form itself, a snapshot of the session value at the moment the member places the order, not something the review page re-fetches live from bloc later (this is a different call from the separate decision that name/email/mobile stay session-only, never persisted).

- **`hasUnpaidFees`** → Yes/No. **Yes → red.** Same flag that triggers the member-facing checkout warning ("you have an unpaid fee...").
- **`userIsMember`** → Yes/No. **Yes → green, No → red** (opposite polarity from `hasUnpaidFees` — green/red both mean "good/bad for this field," not "true/false").

**Known bloc API defect**: `hasUnpaidFees` and `userIsMember` currently come back `null`/empty from every bloc method that exposes them, confirmed against a real logged-in account — an external defect, reported to bloc by the project owner. See [[Bloc API Integration|Bloc-API-Integration]]. Until fixed, this page cannot show real values for either field. Don't mistake a `null` for "no data submitted yet" once order persistence exists — it may just be bloc still not returning real values.

**Open, unresolved:**
- Exact route not decided (`/moderator/review/[id]` is a placeholder).
- Order persistence itself needs columns on `orders` for `hasUnpaidFees`/`userIsMember`, read from the submitted checkout form at insert time — not re-derived from a live bloc session at review time.
- More fields (order contents, requested quantities, member name/contact, the accept/deny controls themselves) still need to be listed out.

The schema already supports a reject outcome (`orders.status` includes `'rejected'`, plus `rejectedAt`/`rejectedReason` columns) — this page's "deny" action has schema support today, nothing to add there.

## Step 1 — Retrieve order (`/moderator/retrieve`) — built

The moderator types in an order code. The form POSTs to `src/pages/api/moderator/retrieve.ts`, which looks up `orders.orderCode` and redirects to the hub at `/moderator/retrieve/[id]` (or back to the form with `?error=not_found`).

## Step 2 — Order summary (`/moderator/retrieve/[id]`) — planned

Shows the full order: member details, requested items with quantities. Button links to the confirm page.

## Step 3 — Confirm retrieval (`/moderator/confirm/[id]`) — planned

Moderator enters the actual quantity retrieved per line item (may be less than requested if stock ran short), then confirms. Sets `status: 'active'` and stamps `activatedAt`.

## Return — planned

Member returns items on-site; moderator marks the order returned (`status: 'returned'`, stamps `returnedAt`).
