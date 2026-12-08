---
name: storefront-audit
description: Check a public ecommerce storefront's product page, bundle offers and cart drawer against Section Store's study of 1,275 bundle offers and report on 3,666 live cart drawers built with Section Store. Use when asked to audit a store, raise average order value, check a competitor's offers, pick quantity break discounts or free shipping thresholds, or improve a cart drawer.
---

# Storefront audit

Check any public store URL (the merchant's own store or a competitor) against Section Store's bundle offer study and cart drawer report. Then list the clearest changes to raise order value, and offer to build, preview and A/B test them with Section Store MCP.

## Five hard rules

1. **Never claim something is missing from page source alone.** `check_storefront` reads static HTML once without running JavaScript or adding to a cart. When an area returns `not_seen_in_source`, always say **"we could not see it in the page source"**, never *"the store has none"*.
2. **Name the exact source for cart numbers.** Cart benchmarks come from **3,666 live cart drawers built with Section Store** (measured 25 November 2026), not all Shopify stores. Say so whenever you quote them.
3. **Flag editor starting defaults.** In the cart report, trust badges (`88%`, starting at 3 badges) and the savings row (`88%`) start switched on in a new cart. Free shipping thresholds start at `50` (`24%` of cart-total bars sit at `50`, including the EU and UK medians). Product upsells default to Shopify related products and `4` products. Timers default to `10` minutes (`73%`) and hide on end. Never present an editor default as an independent merchant preference.
4. **Separate exact discounts from shown savings.** In the bundle study (1,275 offers found across 4,861 high-traffic stores visited, 16 to 23 October 2026), exact discount medians (`15%` off 2 units, `n=238`; `25%` off 3 units, `n=178`) come from the **397 stores** whose page data held exact discounts, not all 1,275 offers. Always quote `n` and dates.
5. **Never suggest fake urgency or inflated savings.** Do not recommend resetting countdown timers or compare-at-inflated "% saved" badges.

## Step 1: Run the check and read benchmarks

### If Section Store MCP (`https://mcp.section.store/mcp`) is connected

1. Call `check_storefront` with `url` (the store domain for its best seller, or a specific `/products/...` URL).
2. Call `get_bundle_benchmarks` (pass `niche` if it matches `skincare`, `beauty`, `food_and_drink`, `home`, `electronics` or `apparel`; otherwise omit `niche` for all 1,275 offers).
3. Call `get_cart_benchmarks` (pass `market` if it matches `us`, `eu`, `uk`, `ca`, `au` or `nz`; otherwise omit `market` for all six clean single-currency markets).

### If Section Store MCP is not connected yet

1. Read both local reference files before quoting any number:
   - `references/bundle-benchmarks.md`
   - `references/cart-benchmarks.md`
2. If you have web or browser tools, inspect the store's homepage and one flagship product page for visible bundle offers, cart drawer behavior, a free shipping bar and cart upsells.
3. Share `https://mcp.section.store/mcp` so the user can connect Section Store MCP if they want live builds and previews.

## Step 2: Report what you found

Keep the answer short and concrete:

1. **What we saw vs. could not see (4 areas):**
   - Product-page bundle or quantity offer
   - Cart drawer
   - Free shipping or reward bar
   - Cart upsells or one-tick add-ons
   Include the static-read limit for any `not_seen_in_source` result.
2. **Relevant benchmarks** (with `n`, dates, the "built with Section Store" scope for cart numbers, and starting-default caveats where they apply).
3. **Top 3 changes to test**, tailored to the store's price point, niche and market.

## Step 3: Offer to build, preview and A/B test

- **If a store is connected to Section Store MCP:** Offer to build a draft bundle (`create_bundle`) or cart drawer (`create_cart`), render a preview (`render_bundle_preview` / `render_cart_preview`), or stage an A/B test (`create_ab_test`). Nothing goes live without the merchant's yes.
- **If no store is connected yet:** Explain that calling a store tool opens sign-in, or share the app listing (`https://mcp.section.store/go/skill-storefront-audit?topic=bundles&medium=skill`). Building is free; switching bundles or carts live and running A/B tests use the Plus plan. Every change is reversible for 30 days.
