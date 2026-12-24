# CouponsRouter plugin

Find coupon codes that were tested in a real cart, from inside your AI assistant. Free, no account.

It connects your assistant to CouponsRouter and adds two Skills. There are no codes in this repository.

| Part | What it does |
|---|---|
| [MCP server](mcp.json) | Look up a store, look for codes now, check a code you already have, report whether a code worked |
| [`find-coupons`](skills/find-coupons/SKILL.md) | Tells your assistant when to look and how to answer without guessing |
| [`apply-coupon`](skills/apply-coupon/SKILL.md) | For assistants that can fill a cart: apply the code, check that the total went down, stop before the order |
| [`/coupon`](commands/coupon.md) | A shortcut in Claude Code: `/couponsrouter:coupon allbirds.com 120` |

## Install

| Tool | How |
|---|---|
| Claude Code | `/plugin marketplace add couponsrouter/plugin`, then `/plugin install couponsrouter@couponsrouter` |
| Codex | `codex plugin marketplace add couponsrouter/plugin`, then `codex plugin add couponsrouter@couponsrouter` |
| Claude | [Add it from Claude's directory](https://claude.ai/directory/couponsrouter) |
| ChatGPT | [Step by step](https://couponsrouter.com/install/chatgpt/) |
| Only the Skills | `npx skills add https://couponsrouter.com` |

MCP server: `https://couponsrouter.com/mcp/listed/v1` (streamable HTTP, no sign-in). Any other tool that speaks MCP can use this address.

## What we receive

What your assistant sends to answer you: the store or product link, the country, a cart total or a code if you mention one, and whether a code worked. The tools don't ask for your conversation, name or email. They can't sign in, place orders or change anything in your accounts. [Privacy](https://couponsrouter.com/privacy/)

## Questions

Run by Pop Maker LLC. Write to contact@couponsrouter.com.

## License

MIT
