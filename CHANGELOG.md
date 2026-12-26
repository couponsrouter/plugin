# Changelog

What changed in the plugin. Changes to the documentation alone aren't listed. Dates are in UTC.

## [1.3.1] - 2026-12-26

- Several stores in one question. `find_coupons` takes up to eight in `merchants` and gives the best code at each, so comparing stores needs one call instead of one per store.
- After a test on a product link, the link opens that item with the code applied, not the store's home page.
- Codes a store states on its own website are now given, marked as published by the store.
- When there is no code, the answer names what the store's own website offers instead: a sign-up discount, a student discount, or free shipping over an amount. We say that we haven't tested those.
- Codes that take off the same amount are grouped. With a cart total, the answer says roughly what comes off that cart.
- Asking by another address of the same store works, such as `oldnavy.com`.
- Fixed: a code whose own description says it has ended is no longer given.

## [1.3.0] - 2026-12-26

- Codes from somewhere else can be tried. `search_coupons_live` takes up to eight in `codes`, with a store or a product link, and tries them in a real cart. Only those that take money off are called working. When we find nothing for a store, the answer says so and mentions this.
- Stores outside the United States can be looked up. Each one is checked for its own country and in its own currency.
- Lookups now also give codes that a coupon site or shoppers reported working in the last 72 hours. They carry the label `recently_used` and the time they last worked. The answers now match the website.
- Asking about a marketplace, or about a kind of store we don't cover, gets a clear answer instead of a search.
- Asking again while a live check is still running no longer uses another one. Most live checks now finish in under ten seconds.
- Offers that may only be shown on our website are never quoted. The answer links to the store's page instead.
- The `find-coupons` Skill says how to talk about each label.
- Answers now have one layout: the code and what it takes off, then a link that opens the store, then what was tested and when. Every code comes with its own link. With a product link, the answer starts with the price with and without the code.
- Fixed: an item with many sizes was sometimes called sold out when only a later size was in stock.
- Fixed: in Codex the plugin installed, but its tools never connected, because Codex CLI rejects a field we had in `mcp.json`.
- The Skill asks to be read before the lookup tools are used. Before, it was often skipped, so its advice had no effect.

## [1.2.1] - 2026-12-24

- Every manifest now connects to `https://couponsrouter.com/mcp/listed/v1`, the address used in Claude's directory. There, a coupon site saying that a code works doesn't count as proof.
- Added `server.json`. The server is in the [MCP Registry](https://registry.modelcontextprotocol.io/?q=couponsrouter) as `com.couponsrouter/coupons`.

## [1.2.0] - 2026-12-24

First public release.

- An MCP server with four tools: `find_coupons`, `search_coupons_live`, `check_coupon` and `report_coupon_result`.
- Two Skills: `find-coupons` and `apply-coupon`.
- A `/couponsrouter:coupon` shortcut for Claude Code.
- Manifests for Claude Code, Codex and Gemini CLI.

[1.3.0]: https://github.com/couponsrouter/plugin/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/couponsrouter/plugin/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/couponsrouter/plugin/releases/tag/v1.2.0
