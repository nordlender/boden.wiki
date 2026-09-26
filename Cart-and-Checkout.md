# Cart & Checkout

## Cart (cookie-based, no database)

The cart cookie stores only `{ itemId, quantity }[]` — no database row is created until checkout. `src/lib/cart.ts` joins that against `items`/`products` on read to build a display shape (`CartItem`: product title/slug, image, attribute values, `stockCount` vs. `inStock` — the latter accounting for other requested/active orders via `src/lib/stock.ts`). Cart entries pointing at an item that no longer exists, is archived, or whose product is unpublished are silently dropped when reading the cart for display.

```ts
export type CartEntry = { itemId: number; quantity: number };

export function getCart(cookies): CartEntry[]        // JSON.parse the 'cart' cookie, [] on failure
export function setCart(cookies, cart)                // httpOnly, sameSite=lax, 1 week
export function addToCart(cookies, itemId, quantity = 1)      // adds to existing quantity
export function updateCartQuantity(cookies, itemId, quantity) // sets outright; <= 0 removes the line
export function removeFromCart(cookies, itemId)
export async function getCartItems(cookies): Promise<CartItem[]>  // joins against items/products for display
```

## Reservation & checkout

Placing an order is a three-step flow, not a single "place order" action:

1. **`/cart`** — review cart lines, adjust quantity, remove. Links to `/reservation`.
2. **`/reservation`** — pick a pick-up (`fromDate`) and return (`toDate`) date. A live `POST /api/reservation/availability` preview flags any cart line that's unavailable for the chosen range; the member may split an unavailable item into its own order (`splitItemIds`) rather than changing dates. The form also displays (read-only, from the bloc session) name/email/mobile and the `hasUnpaidFees`/`userIsMember` flags.
3. **`POST /api/orders/create`** — re-validates the date range and re-checks availability **inside the insert transaction** (the live preview is advisory only; this is the actual enforcement point, closing the race between two members submitting overlapping requests concurrently). Generates a random 6-character `orderCode` per order and one shared `checkoutToken` per submission, then redirects to `/checkout/success?receipt=<checkoutToken>`.

```ts
// src/lib/orders.ts (signatures)
export async function createOrder(input: {
  userId: string; note: string | null; cartEntries: CartEntry[]; fromDate: string; toDate: string;
}): Promise<
  | { ok: true; orderId: number; orderCode: string; checkoutToken: string }
  | { ok: false; error: 'empty_cart' }
  | { ok: false; error: 'unavailable'; unavailableItemIds: number[] }
>;

// Splits cartEntries into up to two orders (sharing one date range and one
// checkoutToken) when the member moved some items into their own order via
// the reservation page's split action.
export async function createSplitOrders(input: CreateOrderInput & { splitItemIds: number[] }): Promise<CreateSplitOrdersResult>;
```

`/checkout/success` looks orders up by `checkoutToken`, not by order code — every order from one submission, split or not, shares a token, so a single query returns the whole group. It refuses to render if any matched order doesn't belong to the signed-in user (no enumerating another member's orders by guessing tokens).

## Product detail page

`/products/[slug]` (not `/items/[slug]`) — a slug-routable, customer-facing page is a **product** (title/description/attribute template), with items as its unlabeled variants underneath. This page is statically pre-rendered (`getStaticPaths` over published product slugs); a client-side script keeps image/stock/attributes/quantity-cap in sync on variant change, including a `?item=<id>` preselect from an item-card link, since there's no per-request server render to do that there.

## Item images

There is currently **no upload endpoint**. The wizard's "Add item" panel takes a plain `imageUrl` text field (products have a `thumbnailImageUrl` the same way) — an admin pastes a URL rather than uploading a file. `/public/uploads` and `/public/product` hold manually-seeded fixture images checked into the repo, not anything the app wrote. A real upload flow is a known gap, not yet built.
