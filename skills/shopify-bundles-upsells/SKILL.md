---
name: shopify-bundles-upsells
description: Create, design, price, replicate (from a screenshot or store URL), or A/B test Shopify bundles, Shopify upsells, quantity breaks, volume discounts, buy more save more, BOGO (buy X get Y), mix and match, kits, checkbox product add-ons, free gift tiers, and subscribe-and-save offers to increase Shopify AOV. Includes 42 saved top-store bundle templates and live benchmarks from 1,275 Shopify bundle offers via Section Store MCP.
---

# Bundle builder

Help merchants design, replicate, and launch high-converting product-page bundles in Section Store. Maximize contribution profit and AOV without breaking checkout or publishing anything without the merchant's yes.

Uses the **Section Store MCP server** (`https://mcp.section.store/mcp`). Five discovery tools (`list_bundle_templates`, `show_bundle_templates`, `get_bundle_benchmarks`, `check_storefront`, `get_cart_benchmarks`) work with zero sign-in. Building or editing on a store triggers Shopify OAuth automatically (app install: `https://mcp.section.store/go/skill-shopify-bundles-upsells?topic=bundles&medium=skill`).

## 1. Start where the merchant is

- **If they already brought an offer, screenshot, or competitor URL:** Skip menus. Read their store context (if connected) and the reference, clarify at most 1 or 2 missing details (target product, color choice), and build.
- **If they are open-ended** ("help me add bundles", "how do I raise AOV?"): Read context silently first (`get_store`, `list_bundles`, `search_products` when connected; or ask for their store URL / niche as a guest), then ask **one crisp question**:
  > Do you already have a specific bundle or store/screenshot you want to replicate, or would you like 2 or 3 tailored ideas from our saved top-store templates and benchmark data?
- **When giving inspiration**, draw from three sources and present **2 or 3 contrasting mechanics** suited to their product (never three identical ladders):
  1. **42 saved top-store templates:** Call `list_bundle_templates` (automatically ranked best fit first on a connected store; filterable by `mechanic`, `category`, `feature`, `query`). Full index: `references/bundle-templates.md`.
  2. **Live market benchmarks:** Call `get_bundle_benchmarks` (1,275 bundle offers found across 4,861 visited stores, 16 to 23 Oct 2026; exact discount medians from 397 stores). Always quote sample sizes and capture dates.
  3. **Live competitor scouting:** If they name aspirational brands or want fresh ideas beyond the 42 templates, call `check_storefront` on those URLs (or inspect live pages if your environment can browse).
- **Show ideas visually in chat.** Whenever pitching 2 or 3 bundle ideas, **always call `show_bundle_templates`** with each idea's template `key`, matched `product_id`, short `title`, one-line `summary`, and your proposed safe `changes` (discounts or companion products). That renders live, clickable widgets right in chat with a Store look / Template look switch and a Build this one button (and sample previews for guests) without saving unused draft bundles. In clients without interactive cards, share each `preview_url`.

## 2. AOV and margin guardrails

Read `references/aov-playbook.md` when advising on offer structure, pricing, or margins. Keep these boundaries firm:

- **Fit the mechanic to the product.** Never pitch a 3-pack quantity break on a one-off high-ticket item (jackets, furniture, mattresses, single devices). Use kits (`complete_the_bundle` / `mix_and_match`) or `checkbox_upsells` add-ons for one-off items. Use quantity breaks, BXGY, or subscribe-and-save for consumables and repeat-buy basics. Use mix-and-match for multi-flavor, multi-scent, or multi-color lines.
- **Protect contribution profit, not just AOV.** Before recommending deep discounts (25%+), ask for rough gross margin or shipping cost. Multi-unit orders share outbound shipping, so modest 10 to 15% (2 units) and 20 to 25% (3 units) ladders often double profit dollars. For thin margins or luxury brands, favor **free gifts**, **progressive gifts to unlock**, or **curated kits** over heavy percentage cuts.
- **Watch cannibalization.** Don't discount pairs shoppers already buy together at full price. Anchor tier 1 at 1 unit full price (91% of quantity breaks do), pre-select the profit-optimal middle tier (`selected_by_default`), and keep gifts or free-shipping callouts off tier 1.
- **Keep pricing and urgency honest.** Leave `use_product_compare_at_price` off unless the merchant asks (counting from compare-at inflates displayed savings and risks EU Directive 98/6/EC Art. 6a issues). Only enable `countdown_bar` for a real promotion with a genuine `ends_at`.

## 3. Section Store engine guardrails

Read `references/engine-reference.md` when configuring swatches, mix-and-match sources, progressive gifts, subscriptions, or rounding. Respect these hard platform limits:

- **Read before writing.** When connected, call `get_store`, `list_bundles`, and `search_products` first. Never invent product, variant, or collection GIDs.
- **One bundle per product page.** If an active bundle already targets that product, propose an A/B test (`create_ab_test`, edit `version: "B"`) instead of colliding with or overwriting a live offer.
- **Free shipping inside a bundle is text-only.** A `"Free shipping"` text gift or benefit line adds no shipping discount at checkout. Only write it when the tier total genuinely clears the store's shipping threshold or live cart drawer reward bar, and note how checkout grants it.
- **Tiers unlock by quantity, never by spend.** Spend thresholds belong in the Cart Drawer reward bar, not a product-page bundle. Bundles also do not target by customer tag or market.
- **Start from a saved template when one fits, but never copy its raw discounts blindly.** Pass `library_template` (a key from `list_bundle_templates`) and `look` (`"store"` to adapt colors and corners at 4.5:1 contrast, or `"original"` to keep the template's own look) to `create_bundle`. Because the 42 templates come from real stores, some carry steep source-store discounts (50%+ off) or reversed tier order. Use `library_template` for its proven visual layout, and set or confirm the merchant's own quantities, tier order, and discounts via `changes.options` to match their margins.
- **Ask the one color question when copying.** Before building from a saved template, screenshot, or store link, ask whether to match the merchant's store colors or keep the reference's colors.
- **Confirm discount stacking changes.** `combine_with_other_discounts` defaults to stacking with order, product, and shipping discounts. Confirm before restricting it because unticking categories can block cart rewards or promo codes.
- **Settings before CSS.** Use native schema settings and `variant_picker` custom swatches first so the merchant can keep editing visually in the app. Use `custom_css` only for visual details no setting covers.

## 4. Visual check and safe launch

1. **Verify visually.** After `create_bundle` or `update_bundle`, call `render_bundle_preview` and inspect the PNG. When replicating a screenshot, **always pass `reference_image`** so Section Store renders both side by side at the exact same CSS width and returns `size_fit.suggested_changes`. Patch differences and re-render up to 5 rounds.
2. **Show the live widget once.** When the bundle is ready for the merchant, call `show_bundle` once so they can click through the real widget in chat (in clients without interactive cards, share `preview_url`).
3. **Never publish without explicit approval.** New bundles start off. Any live edit, `set_bundle_status` on, or `start_ab_test` uses the two-step `confirm_token` flow: show the preview and change list first, and only send `confirm_token` after the merchant says yes. Remind them every assistant change can be undone for 30 days with `list_changes` and `undo_change`.
