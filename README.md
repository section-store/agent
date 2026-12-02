# Section Store agent skills and MCP

Connect Claude, ChatGPT, Cursor, Claude Code or Gemini CLI to Section Store.

Your assistant can check a public storefront, quote real bundle and cart drawer benchmarks, build draft bundles and cart drawers, render previews and set up A/B tests. Nothing goes live without your yes.

- **Remote MCP server:** `https://mcp.section.store/mcp` (Streamable HTTP)
- **Official MCP Registry:** `store.section/section-store`
- **Claude connector:** https://claude.ai/directory/section-store
- **ChatGPT plugin:** https://chatgpt.com/plugins/plugin_asdk_app_6ad0fb4aa8788191984b1c96486fcaaa
- **App listing:** https://apps.shopify.com/section-factory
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
| [`storefront-audit`](./skills/storefront-audit/SKILL.md) | Checks a public store URL and compares its product page and cart drawer with Section Store's bundle study and cart drawer report. |
| [`offer-cloner`](./skills/offer-cloner/SKILL.md) | Rebuilds a cart drawer or bundle from a screenshot or link in your store's colors, checks the rendered preview and offers an A/B test. |

## MCP tools

### Public tools (no sign-in needed)

| Tool | What it returns |
|---|---|
| `check_storefront` | Reads a public storefront's page source (best seller or one product URL) and reports visible bundle offers, cart drawer, free shipping bar and upsells. |
| `get_bundle_benchmarks` | Numbers from 1,275 bundle offers found across 4,861 high-traffic stores we visited (16 to 23 October 2026). Includes offer types, tier ladders, exact discounts from 397 stores and six niche cuts. |
| `get_cart_benchmarks` | Numbers from 3,666 live cart drawers built with Section Store (25 November 2026). Includes block adoption, reward bar ladders, free shipping medians for six markets and editor starting defaults. |

### Connected store tools (29 tools, OAuth via Shopify)

| Area | Tools |
|---|---|
| Bundles and quantity breaks | `list_bundles`, `get_bundle`, `create_bundle`, `update_bundle`, `set_bundle_status`, `duplicate_bundle`, `delete_bundle`, `render_bundle_preview`, `show_bundle` |
| Cart drawer | `list_carts`, `get_cart`, `create_cart`, `update_cart`, `set_cart_status`, `duplicate_cart`, `delete_cart`, `render_cart_preview` |
| A/B testing | `list_ab_tests`, `get_ab_test`, `create_ab_test`, `update_ab_test`, `start_ab_test`, `end_ab_test`, `delete_ab_test` |
| Store and undo | `get_store`, `search_products`, `search_docs`, `list_changes`, `undo_change` |

## Safety

- New bundles and carts start off (except a Plus store's first cart).
- Any change to a live bundle, live cart or A/B test runs in two steps. The first call saves nothing and returns a preview, a list of changes and a `confirm_token`. Nothing changes until you agree.
- Every assistant change can be undone for 30 days with `list_changes` and `undo_change`.

## License

MIT
