# Section Store agent skills and MCP

Connect Claude, ChatGPT, Cursor, Claude Code or Gemini CLI to Section Store.

Your assistant can check a public storefront, quote real bundle and cart drawer benchmarks, browse 42 saved top-store bundle templates, build or replicate bundles and cart drawers, search and fill theme sections, render previews and set up A/B tests. Nothing goes live without your yes.

- **Remote MCP server:** `https://mcp.section.store/mcp` (Streamable HTTP)
- **Official MCP Registry:** `store.section/section-store`
- **Claude connector:** https://claude.ai/directory/section-store
- **ChatGPT plugin:** https://chatgpt.com/plugins/plugin_asdk_app_6ad0fb4aa8788191984b1c96486fcaaa
- **App listing:** https://mcp.section.store/go/agent-repo?topic=bundles&medium=skill&ref=github.com
- **Docs:** https://section.store/pages/mcp

## Install

### Skills (`skills.sh`, Claude Code, Cursor, Codex, Gemini CLI)

```bash
npx skills add section-store/agent
```

### Claude Code plugin marketplace (skills + MCP server)

```text
/plugin marketplace add section-store/agent
/plugin install section-store@section-store-agent
```

### Claude Code (MCP server only)

```bash
claude mcp add --transport http section-store https://mcp.section.store/mcp
```

### Gemini CLI

```bash
gemini extensions install https://github.com/section-store/agent
```

### Claude web, Claude Desktop and ChatGPT

- **Claude:** Open the [Section Store connector](https://claude.ai/directory/section-store) and click **Connect**.
- **ChatGPT:** Open the [Section Store plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ad0fb4aa8788191984b1c96486fcaaa) and click **Connect**.
- **Cursor and other MCP clients:** Add `https://mcp.section.store/mcp` as an HTTP MCP server. See [`mcp.json`](./mcp.json).

## Skills included

| Skill | What it does |
|---|---|
| [`shopify-bundles-upsells`](./skills/shopify-bundles-upsells/SKILL.md) | Designs, inspires (from 42 saved top-store templates, 1,275-offer benchmarks or live competitor stores), replicates from screenshots and A/B tests Shopify bundles, quantity breaks, BOGO, mix and match, kits, free gifts and product-page upsells with AOV and margin guardrails. |
| [`storefront-audit`](./skills/storefront-audit/SKILL.md) | Checks a public store URL and compares its product page and cart drawer with Section Store's bundle study and cart drawer report. |
| [`offer-cloner`](./skills/offer-cloner/SKILL.md) | Rebuilds a cart drawer or bundle from a screenshot or link in your store's colors, checks the rendered preview and offers an A/B test. |

## MCP tools

### Public tools (5 tools, no sign-in needed)

| Tool | What it returns |
|---|---|
| `list_bundle_templates` | Lists 42 saved bundle templates modeled on top stores across 5 mechanics and 10 categories (ranked best fit first once a store is connected). |
| `show_bundle_templates` | Renders 1 to 4 chosen templates as live, clickable bundle widgets right in chat (on the store's real products with a Store look / Template look switch and Build this one button, or on sample products before sign-in). |
| `check_storefront` | Reads a public storefront's page source (best seller or one product URL) and reports visible bundle offers, cart drawer, free shipping bar and upsells. |
| `get_bundle_benchmarks` | Numbers from 1,275 bundle offers found across 4,861 high-traffic stores we visited (16 to 23 October 2026). Includes offer types, tier ladders, exact discounts from 397 stores and six niche cuts. |
| `get_cart_benchmarks` | Numbers from 3,666 live cart drawers built with Section Store (25 November 2026). Includes block adoption, reward bar ladders, free shipping medians for six markets and editor starting defaults. |

### Connected store tools (42 tools, OAuth via Shopify)

| Area | Tools |
|---|---|
| Bundles and quantity breaks | `list_bundles`, `get_bundle`, `create_bundle`, `update_bundle`, `set_bundle_status`, `duplicate_bundle`, `delete_bundle`, `render_bundle_preview`, `show_bundle` |
| Cart drawer | `list_carts`, `get_cart`, `create_cart`, `update_cart`, `set_cart_status`, `duplicate_cart`, `delete_cart`, `render_cart_preview` |
| Theme sections | `search_sections`, `get_section`, `get_store_content`, `get_store_style`, `get_products`, `list_themes`, `render_section_preview`, `install_section`, `check_section`, `update_section`, `add_section_to_product`, `upload_photo`, `list_files` |
| A/B testing | `list_ab_tests`, `get_ab_test`, `create_ab_test`, `update_ab_test`, `start_ab_test`, `end_ab_test`, `delete_ab_test` |
| Store and undo | `get_store`, `search_products`, `search_docs`, `list_changes`, `undo_change` |

## Safety

- New bundles and carts start off (except a Plus store's first cart).
- Any change to a live bundle, live cart or A/B test runs in two steps. The first call saves nothing and returns a preview, a list of changes and a `confirm_token`. Nothing changes until you agree.
- Every assistant change can be undone for 30 days with `list_changes` and `undo_change`.

## License

MIT
