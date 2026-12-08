---
name: offer-cloner
description: Rebuild a cart drawer or product-page bundle (quantity breaks, BOGO, mix and match, free gift tiers) from a screenshot or URL onto a merchant's store, adapted to their brand colors, visually checked via preview renders and staged as an A/B test with Section Store MCP.
---

# Offer cloner

Turn a screenshot, URL or description of a cart drawer or product-page bundle into a native Section Store cart or bundle inside the merchant's store. Nothing goes live without the merchant's yes.

Requires the **Section Store MCP server** (`https://mcp.section.store/mcp`). If the store is not connected yet, calling `get_store` opens sign-in (and links to `https://mcp.section.store/go/skill-offer-cloner?topic=bundles&medium=skill` if the app is not installed).

## Six hard rules

1. **Call `get_store` first.** Check currency, language, Plus status, existing bundles and the live cart drawer before building.
2. **Ask one color question first.** Before copying from a screenshot, link or another store, ask whether to copy that design's colors or keep the store's own colors. Build the rest the same either way.
3. **Never invent IDs.** Always look up product, variant and collection IDs with `search_products`.
4. **Settings before CSS.** Use native schema settings for colors, sizes, spacing, borders, badges and `cart_width_on_desktop`. Use `custom_css` only for what no setting covers so the merchant can keep editing in the app.
5. **Render, compare and patch.** After each change, call `render_cart_preview` or `render_bundle_preview`, compare the rendered image against the reference and fix differences (up to 5 rounds).
6. **Confirm live changes and checkout discounts.** Confirm reward thresholds and discounts before changing what checkout charges. Never send `confirm_token` until the merchant sees the preview and change list and says yes.

## Workflow

### Step 1: Read the store and the reference
1. Call `get_store` (plus `list_carts` or `list_bundles`).
2. Read the layout from the screenshot or URL:
   - **Cart drawer:** desktop width, floating vs. full-height, reward bar tiers and thresholds, announcement or timer bar, line-item layout, product upsells, one-tick order add-on, trust badges, savings row and checkout button.
   - **Bundle:** offer type, tier count and unit ladder, discounts, badges, default selected tier, per-unit price and card layout.
3. Ask the single color question and confirm thresholds or discounts if not given.
4. Look up real products or collections with `search_products`.

### Step 2: Draft or A/B test
- **If a live cart or bundle already runs on that product:** Offer an A/B test with `create_ab_test` instead of changing the live version outright. Edit version B with `update_cart` or `update_bundle` (`version: "B"`) and inspect it with `render_cart_preview` or `render_bundle_preview`.
- **If building fresh:** Call `create_cart` or `create_bundle`. New items start off (except a Plus store's first cart).

### Step 3: Check the rendered preview
1. Call `render_cart_preview` or `render_bundle_preview`.
2. Compare typography, spacing, borders, radius, contrast, badges and `cart_width_on_desktop` against the reference. Patch and re-render up to 5 rounds.
3. When a bundle is ready for the merchant to inspect, call `show_bundle` once so they can click through it in chat.

### Step 4: Two-step launch and 30-day undo
1. Call `set_cart_status`, `set_bundle_status`, `start_ab_test` or a live edit without `confirm_token` first to get the preview, change summary and `confirm_token`.
2. Show the merchant the preview, the exact changes and any `rewards.tell_merchant` note.
3. Call again with `confirm_token` only after they agree. Remind them every assistant change can be undone for 30 days with `list_changes` and `undo_change`.
