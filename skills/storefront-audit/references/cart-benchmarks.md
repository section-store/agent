# Cart drawer benchmarks (3,666 live carts built with Section Store)

- **Source:** Section Store report on **3,666 live cart drawers built with Section Store** (one live cart per active, installed, non-test, paid-plan store; 3,553 on active Plus subscriptions)
- **Measured:** 25 November 2026
- **Published report:** https://section.store/pages/shopify-cart-drawer-report
- **Scope rule:** Always state these figures come from **3,666 live cart drawers built with Section Store**, not all Shopify stores. Groups under 20 carts and mixed-currency countries (ZA, SE, CO, DK, CL, MX) are left out.

## Editor starting defaults (read before quoting)

Several common numbers match what a new cart starts with in Section Store's editor:

- **Savings row (`88%`) and trust badges (`88%`, starting at 3 badges):** switched on by default in a new cart.
- **Free shipping threshold of `50`:** `24%` (`n=352/1,456`) of cart-total free shipping bars sit at `50`, including the EU (`€50`) and UK (`£50`) medians. `50` is the editor's starting amount.
- **Product upsells (`71%` turned on):** start switched off. When turned on, they default to Shopify auto-picked related products and a limit of `4` products.
- **Countdown timer (`26%` turned on):** starts switched off. When turned on, it defaults to `10` minutes (`73%` keep `10` minutes) and hides when it ends (`68%`).

## Cart blocks switched on (`n = 3,666` carts built with Section Store)

| Block | Share | Carts (`n`) | Note |
|---|---|---|---|
| Savings row under total | 88% | 3,240 | On in a new cart |
| Trust badges (median 3 badges) | 88% | 3,237 | On in a new cart (starts with 3) |
| Product upsells | 71% | 2,621 | |
| Reward bar (free shipping, discount or free gift) | 48% | 1,775 | |
| Discount code box | 32% | 1,183 | |
| Announcement bar | 31% | 1,152 | |
| Countdown timer | 26% | 962 | |
| Order note | 11% | 418 | |
| One-tick order add-on (such as shipping protection) | 9% | 339 | |
| Express checkout buttons | 2% | 79 | |

## Reward bar (`n = 1,775` carts with bar on; `48%`)

- **Unlock mode:** Cart total `89%` (`n=1,584`), item count `11%` (`n=191`; median first threshold is `2` items, `54%` at 2 items, `n=103/190`).
- **Tiers per bar:** 1 tier `70%` (`n=1,245`), 2 tiers `16%` (`n=283`), 3 tiers `10%` (`n=171`), 4 tiers `3%` (`n=47`).
- **Reward types used (non-exclusive):** Free shipping `87%` (`n=1,543`), free gift `22%` (`n=388`), order discount `13%` (`n=237`).
- **First tier type:** Free shipping `82%` (`n=1,447`), free gift `9%` (`n=167`), order discount `8%` (`n=145`).
- **Top ladders:** `free_shipping` (`66%`, `n=1,165`), `free_shipping > free_gift` (`8%`, `n=137`), `free_gift` (`3%`, `n=47`), `free_gift > free_shipping` (`3%`, `n=46`), `order_discount > order_discount > order_discount` (`2%`, `n=42`), `free_shipping > free_gift > free_gift` (`2%`, `n=36`), `free_shipping > order_discount` (`2%`, `n=35`).
- **Order discount tiers:** `89%` (`n=415/468`) use percent off; median **`15%`** (middle half `10%–20%`, `n=415`).

## Free shipping thresholds by market (cart-total bars, `n = 1,456`)

Use these as a sanity check, not a rule. Set each store's threshold just above its own average order value.

| Market | Currency | Median | Middle half (p25–p75) | `n` |
|---|---|---|---|---|
| United States (`us`) | USD (`$`) | **$60** | $50–$100 | 241 |
| Euro area (`eu`) | EUR (`€`) | **€50** *(equals editor default)* | €50–€75 | 453 |
| United Kingdom (`uk`) | GBP (`£`) | **£50** *(equals editor default)* | £40–£85 | 167 |
| Canada (`ca`) | CAD (`C$`) | **C$75** | C$50–C$107.5 | 63 |
| Australia (`au`) | AUD (`A$`) | **A$100** | A$80–A$150 | 134 |
| New Zealand (`nz`) | NZD (`NZ$`) | **NZ$100** | NZ$76.75–NZ$120 | 20 |

## Product upsells, timers and add-ons

- **Product upsells (`n=2,621`, `71%`):** Shopify related products `71%` (`n=1,858`, editor default), manual rules `21%` (`n=551`), Shopify complementary products `8%` (`n=212`). Auto-recommend limit median is `4` (`n=2,070`, editor default). Hide products already in cart: `34%` (`n=884/2,621`).
- **Countdown timer (`n=962`, `26%`):** Median `10` minutes (`73%` at 10 minutes, `n=703/962`, editor default). End action: hide `68%` (`n=655`, editor default), repeat `15%` (`n=146`), show message `10%` (`n=97`), clear cart `7%` (`n=64`).
- **One-tick order add-ons (`n=339`, `9%`):** `95%` (`n=323/339`) show one add-on (`67%` product photo, `26%` shield-check icon across `357` items).
- **Layout (`n=3,666`):** `99.6%` (`n=3,650`) slide from the right; `13%` (`n=462`) use a floating style; `39%` (`n=1,432`) match the store's color preset.
