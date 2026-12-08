# Bundle AOV playbook and benchmark data

## 1. Mechanic-to-product matrix

| Store / product profile | Best mechanics | Why | Avoid |
|---|---|---|---|
| Consumables & replenishables (skincare, supplements, coffee, snacks, pet treats) | **Quantity breaks** (`1-2-3`, `1-2-4`, `1-3-6`), **Subscribe & Save**, **BXGY** (`Buy 2 Get 1`) | Shoppers already know they will use more than one; sharing one shipping box funds the tier discount | Over-complex multi-step builders on a single hero SKU |
| Multi-flavor, multi-scent, multi-color basics (drinks, tees, socks, lip balms) | **Mix & Match** or **Quantity breaks with per-unit variant pickers** | Removes "stuck with 3 of the same color/flavor" friction | Forcing one variant across all units |
| One-off / high-ticket hero items (jackets, footwear, furniture, electronics, devices) | **Complete the bundle / Kit** or **Checkbox add-ons** (care kit, case, spare parts, accessories) | Nobody wants 3 winter coats, but they readily add a $15 to $35 companion | Multi-unit quantity breaks (`Buy 3 save 20%`) |
| Brand-sensitive / luxury or thin-margin catalogs | **Free gifts on Tier 2+**, **Progressive gifts to unlock**, **Curated kits** | Preserves headline unit price while lifting perceived value and AOV | Slashing unit prices 30 to 40% |

## 2. Contribution profit math (the "don't go broke selling more" check)

```text
Contribution Profit = Bundle Revenue - Total COGS - Fulfillment & Payment Fees
```

Because outbound shipping and pick/pack are paid **once per order**, a moderate tier discount often **doubles profit dollars** while keeping blended margin intact:
- Example: $40 item, $10 COGS (25%), $4 flat shipping/processing -> 1 unit profit = **$26** (65% margin).
- 3-pack at 15% off ($102 total): $30 COGS, ~$5.50 shipping/processing -> 3-pack profit = **$66.50** (65.1% margin, **2.5x cash profit**).
- **Floor check:** If the merchant has thin margins (under ~50% gross), stick to the conservative p25 ladder (**10% at 2 units, 15% at 3 units**) or use a low-COGS free gift instead of cutting price.

## 3. Section Store benchmark study (1,275 offers)

Always cite sample sizes (`n`) and capture dates (`16 to 23 October 2026`). Always distinguish exact checkout discounts (`397` stores) from displayed widget savings (`1,275` offers found across `4,861` high-traffic stores we visited).

- **Offer type split (`n=1,275`):** Quantity breaks `44%` (`556`), product bundle/kit `21%` (`263`), BXGY `11%` (`137`), add-on upsell `7%` (`95`), quantity + subscription `7%` (`90`), mix & match `4%` (`54`), subscription only `3%` (`42`), free gift tiers `2%` (`30`).
- **Choice count on quantity breaks (`n=556`):** 3 choices `62%` (`342`), 2 choices `18%` (`102`), 4 choices `15%` (`86`).
- **Common unit ladders (`n=553`):** `1, 2, 3` (`37%`), `1, 2` (`14%`), `1, 2, 4` (`7%`), `1, 2, 3, 4` (`7%`), `1, 3, 6` (`5%`), `1, 3, 5` (`4%`). Tier 1 is 1 unit in `91%` (`505/553`).
- **Exact checkout discounts (`397` stores, `1,010` choices, not all `1,275`):**
  - 1 unit: `0%` median (`n=394`)
  - 2 units: `15%` median, middle half `10%–26.3%` (`n=238`)
  - 3 units: `25%` median, middle half `15%–37.6%` (`n=178`)
  - 4 units: `37.5%` median, middle half `20%–50%` (`n=57`)
  - 6 units: `30%` median, middle half `15%–53.2%` (`n=27`)
  - 3 units cheaper per unit than 2 in `90%` (`122/135`).
- **Badges & pre-selection:**
  - Popular-style badge on `52%` (`283/548`) of 2+ tier ladders; placed on a middle tier `82%` of the time.
  - "Best value" badge placed on the final tier `88%` (`133/152`).
  - Pre-selected default (`n=296`): 2 units `40%`, 1 unit `37%`, 3 units `14%`.
- **Gifts, savings display & compliance:**
  - `85%` (`90/106`) of tier gifts and `73%` (`52/71`) of free-shipping lines sit on Tier 2+, not Tier 1.
  - Per-unit pricing appears on `53%` (`295/556`) of quantity breaks.
  - **Honest savings:** `40%` (`81/202`) of widgets showing a "% saved" inflated savings by 10+ points via compare-at pricing. Keep `use_product_compare_at_price: false` by default (EU Directive 98/6/EC Art. 6a requires price cuts to calculate from the lowest 30-day prior price).
  - **Honest urgency:** `26` of `36` readable timers reset at midnight or per visit (prohibited under EU Directive 2005/29/EC Annex I pt. 7 and UK DMCC Act 2024 Sch. 20 para. 7). Section Store's `countdown_bar` only counts down to a real `ends_at`.

## 4. A/B testing discipline

- When a product already has a live bundle, test changes via `create_ab_test` (up to 4 versions, A–D) rather than replacing live offers blindly.
- Section Store measures conversion rate, AOV, and **revenue per visitor** (winner called after 7 days, 500 visitors, and 20 paid orders per version). Test one meaningful hypothesis at a time (e.g., 15%/25% vs. 10%/20%, or discount-only vs. free gift on tier 2).
