# Changelog

What changed in the plugin. Changes to the documentation alone aren't listed. Dates are in UTC.

## [1.2.1] - 2026-12-24

- Every manifest now connects to `https://couponsrouter.com/mcp/listed/v1`, the address used in Claude's directory. There, a coupon site saying that a code works doesn't count as proof.
- Added `server.json`. The server is in the [MCP Registry](https://registry.modelcontextprotocol.io/?q=couponsrouter) as `com.couponsrouter/coupons`.

## [1.2.0] - 2026-12-24

First public release.

- An MCP server with four tools: `find_coupons`, `search_coupons_live`, `check_coupon` and `report_coupon_result`.
- Two Skills: `find-coupons` and `apply-coupon`.
- A `/couponsrouter:coupon` shortcut for Claude Code.
- Manifests for Claude Code, Codex and Gemini CLI.

[1.2.1]: https://github.com/couponsrouter/plugin/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/couponsrouter/plugin/releases/tag/v1.2.0
