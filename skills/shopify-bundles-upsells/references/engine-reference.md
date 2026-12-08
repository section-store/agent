# Section Store bundle engine reference

Use this reference when configuring advanced settings in `create_bundle` or `update_bundle`. Call `get_bundle(id, include_style: true)` to inspect any bundle's full style and `variant_picker` fields.

## 1. Starter templates vs. library templates

- **Saved library templates (`library_template` + `look`):** Best starting point when matching a proven visual look. `look: "store"` (default) recolors to the merchant's store look with 4.5:1 text contrast and fills gift/kit/add-on slots from their catalog; `look: "original"` preserves the template's palette. Any `changes` passed in the same call merge on top.
- **Six basic starter templates (`template`):** `volume_discount`, `bxgy`, `mix_and_match`, `complete_the_bundle`, `subscription`, `quantity_picker`.
- **Replacing vs. patching deals:**
  - In `create_bundle`, sending `changes.options` **without** `short_id` replaces the template's deal list in order. Omitting `changes.options` keeps the template's deals intact.
  - In `update_bundle`, address existing deals by `short_id`, add with `new: true`, delete with `remove: true`.

## 2. Deal mechanics & nuances

- **`volume_discount`:** `minimum_quantity`, `discount_type` (`percentage_off`, `amount_off` per unit, `fixed_amount` for total pack, `none`), `discount_value`. Different variants of the same product count together toward the tier.
- **`bxgy_discount`:** `customer_buy_quantity`, `customer_get_quantity`. Free units are the **same product** and repeat for every full set. To give a **different product** free, use `free_gifts_section` or `progressive_gifts`.
- **`mix_and_match`:** One item in `items` must have `product_source: "current_product"`. Companion items can use `selected_products` (up to 20), `selected_collections` (1 collection), `all_products`, or `auto_recommendations` (1–10 items). Only complete sets receive the discount. Set `style.mix_and_match_items_always_visible: true` to show item cards even on unselected deals.
- **Mixed mechanics in one bundle:** Different deals inside one bundle can use different `discount_strategy` values (e.g., Deal 1 single unit `volume_discount`, Deal 2 `bxgy`, Deal 3 `mix_and_match` kit).

## 3. Gifts, progressive gifts, add-ons, subscriptions & timer

- **Per-deal gifts (`options[].free_gifts_section`):**
  - `kind: "product"` requires a real `product_gid` (adds a free cart line automatically; skips out-of-stock items). Set `show_value: true` to show struck-through retail value.
  - `kind: "text"` needs only `label_text` (optional `icon: "truck"` and `value_amount`): **display promise only**, adds nothing to checkout.
- **Progressive gifts (`progressive_gifts`):** Up to 4 gift tiles displayed under the deals. Each gift has `unlock_at` (1-based deal index) and stays unlocked for every higher deal.
- **Checkbox add-ons (`checkbox_upsells`):** Tick-box companion products under the deals with their own discount, optional `selected_by_default`, and `visibility` (all deals or `selected_offers` via `offer_short_ids`).
- **Subscribe & Save (`subscription`):** Requires the product to already have Shopify selling plans from a subscription app. Supports `checkbox`, `radio_buttons`, or `radio_buttons_vertical` layouts and `recurring_cycle_limit`.
- **Countdown bar (`countdown_bar`):** Only renders when root `ends_at` (ISO 8601) is set and in the future; auto-hides when `ends_at` passes. Use `{{timer}}` in `text`.

## 4. Pricing, text variables & checkout rules

- **Text variables** (work in titles, subtitles, badges): `{{saved_total}}`, `{{saved_percent}}`, `{{product}}`, and `{{product_title}}` in mix-and-match item titles.
- **Pricing display (`pricing`):** `show_prices_per_item`, `per_label`, `show_both_prices`, `show_prices_without_decimals`, `pricing_rounding_enabled` + `pricing_rounding_mode` (`round`, `ceil`, `floor`, `ceil_99`: checkout charges the rounded price), `round_set_prices`. Keep `use_product_compare_at_price: false` unless explicitly requested.
- **Discount rules:** Each bundle creates a Shopify automatic discount (Shopify Function). `discount_items_from_block_only: true` by default. `combine_with_other_discounts` defaults to `false` (meaning it stacks with order, product, and shipping discounts); setting it `true` restricts stacking to only the explicitly enabled `combines_with_*` flags.

## 5. Custom swatches (`variant_picker`)

Sending `variant_picker.option_groups` switches `style.product_variant_selector_type` to `custom_swatches`:
- Round color dots example:
  ```json
  {
    "option_groups": [
      {
        "name": "Color",
        "presentation": "buttons",
        "visual": "color",
        "include_option_name": false,
        "button_size": 32,
        "border_radius": 100,
        "media_border_radius": 100,
        "values": [
          { "name": "Black", "color": "#1a1a1a" },
          { "name": "Sand", "color": "#d8c7a8" }
        ]
      }
    ]
  }
  ```
- Use `"name": "*"` as a fallback group for any option without its own group (clean dropdowns for Size/Count). Set `style.product_variant_selector_row_image_enabled: true` to show the chosen variant's photo beside each row.

## 6. Visual cloning with `render_bundle_preview`

- When matching a screenshot, pass `reference_image` (data URL or PNG) to `render_bundle_preview`.
- The server renders at the screenshot's real CSS width, returns a side-by-side comparison PNG, and calculates `size_fit.suggested_changes`.
- Apply `size_fit.suggested_changes` via `update_bundle`, fix remaining color/spacing/badge differences with native settings first (`custom_css` last), and re-render with the same `reference_image` (up to 5 rounds).
- Call `show_bundle` **once** at the end for the merchant's interactive in-chat card.

## 7. Theme placement & limits

- Works on every Shopify theme via the Section Store app embed (places the widget above the quantity selector or Add to cart) or the manual Bundle block in the theme editor.
- **Hard limits:** Does not apply real free-shipping discounts; does not unlock tiers by spend; does not target by customer tag or market; one live bundle per product page; settings JSON capped at 128 KB; subject to Shopify's cap on active automatic discounts.
