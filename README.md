# CouponsRouter plugin

![CouponsRouter: discount codes, tested in real carts. An example receipt shows a $100.00 cart going down to $80.00.](.github/banner.png)

[![Release](https://img.shields.io/github/v/release/couponsrouter/plugin?color=7d1735)](https://github.com/couponsrouter/plugin/releases) [![License: MIT](https://img.shields.io/badge/license-MIT-7d1735)](LICENSE) [![MCP Registry](https://img.shields.io/badge/MCP_Registry-com.couponsrouter%2Fcoupons-7d1735)](https://registry.modelcontextprotocol.io/?q=couponsrouter)

Ask your AI assistant for a coupon code before you pay. It answers with codes and their proof: what a code took off when we tried it in a real cart, when it last worked, and which ones the store refused. Found a code somewhere else? It can try that one too. Free, no account.

> **You:** I'm about to pay at Example Store. My cart is $136. Any code that works?
>
> **Your assistant:** Yes. `SAMPLE20` took $27.20 off a $136.00 cart when it was tested 3 hours ago. It's for first orders only. Two other codes were refused today: one has expired, and one needs a bigger cart.

The store and the code in this example are made up. There are no codes in this repository.

**[Install](#install)** · [What to ask](#what-to-ask) · [Tools](#tools) · [Labels](#what-the-labels-mean) · [Limits](#limits) · [Privacy](#what-we-receive) · [Problems](#if-something-doesnt-work)

## Install

### Claude

[Add it from Claude's directory](https://claude.ai/directory/couponsrouter). It works on all plans.

### Claude Code

```
/plugin marketplace add couponsrouter/plugin
/plugin install couponsrouter@couponsrouter
```

### Codex

```
codex plugin marketplace add couponsrouter/plugin
codex plugin add couponsrouter@couponsrouter
```

### Gemini CLI

```
gemini extensions install https://github.com/couponsrouter/plugin
```

### ChatGPT

It isn't in the directory yet. You can [add it yourself](https://couponsrouter.com/install/chatgpt/) in a few steps.

### Cursor, VS Code and other apps that use MCP

Add this address as a remote server. The transport is streamable HTTP. Choose no authentication.

```
https://couponsrouter.com/mcp/listed/v1
```

<details>
<summary>Cursor: <code>~/.cursor/mcp.json</code></summary>

```json
{
  "mcpServers": {
    "couponsrouter": { "url": "https://couponsrouter.com/mcp/listed/v1" }
  }
}
```

</details>

<details>
<summary>VS Code: <code>.vscode/mcp.json</code></summary>

```json
{
  "servers": {
    "couponsrouter": { "type": "http", "url": "https://couponsrouter.com/mcp/listed/v1" }
  }
}
```

</details>

### Only the Skills

```
npx skills add couponsrouter/plugin
```

Without the server, the Skill reads the public store pages on couponsrouter.com instead.

Start a new chat or session after you install. We ran the Claude Code, Codex, Gemini CLI and Skills commands ourselves. The Cursor and VS Code settings follow the documentation of those apps.

## What to ask

- What coupon codes work today?
- I'm about to pay at Gymshark. Any code that works?
- Is this code still good at Allbirds?
- Any code for this? (and paste a product link)
- I found SAMPLE20 on a blog. Does it work at Allbirds?
- Which beauty stores do you cover?

In Claude Code there is also a shortcut: `/couponsrouter:coupon allbirds.com 120` looks for codes that fit a $120 cart.

## What you get

| Part | What it does |
|---|---|
| [MCP server](mcp.json) | Four tools that look up, test and check codes |
| [`find-coupons`](skills/find-coupons/SKILL.md) | A Skill that tells your assistant when to look and how to answer without guessing |
| [`apply-coupon`](skills/apply-coupon/SKILL.md) | A Skill for assistants that can fill a cart: apply the code, check that the total went down, stop before the order |
| [`/coupon`](commands/coupon.md) | The shortcut in Claude Code |

## Tools

| Tool | What it does | What it changes |
|---|---|---|
| `find_coupons` | Codes for a store with their proof, strongest first. With up to eight stores, the best code at each. With no store named, today's best tested codes from different stores | Nothing |
| `search_coupons_live` | Looks right now, in up to 30 seconds. With a product link, it tests codes in a cart that holds that item. With codes your assistant already has, it tries those too | Uses one of the day's live checks. The cart is ours, never yours |
| `check_coupon` | Says whether one code works at one store, from our latest checks, and why not if it was refused | Nothing |
| `report_coupon_result` | Tells us that a code worked or failed | Adds one report to that code |

Every input, status and error is in the [full reference](https://couponsrouter.com/developers/#reference).

<details>
<summary>Call it without an app</summary>

```sh
curl https://couponsrouter.com/mcp/listed/v1 \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"find_coupons",
                 "arguments":{"merchant":"Allbirds","cart_total":120}}}'
```

The answer comes as text and as structured data. One offer looks like this, with a made-up code:

```json
{
  "code": "SAMPLE20",
  "label": "tested",
  "verified_at": "2026-12-22T10:20:00Z",
  "tested_saving": "27.20 USD",
  "tested_cart": "136.00 USD",
  "conditions": ["first order only"]
}
```

</details>

## Codes from somewhere else

We don't have every code. Your assistant may read one on a page, or you may have one in an email. It can pass yours and up to eight others to `search_coupons_live`, with the store or a product link. We put them in a real cart at that store and say what came off, or why the store refused. Nothing is ordered.

This works at stores that let us use a cart. If a store doesn't, the answer says the codes aren't confirmed.

## What the labels mean

| Label | What it means |
|---|---|
| `tested` | We put it in a real cart in the last 72 hours and the total went down |
| `source_confirmed` | The store or a partner published it |
| `recently_used` | A coupon site or shoppers reported it working in the last 72 hours |

Only `tested` means we tried the code ourselves. These are the same codes, labels and times you see on [couponsrouter.com](https://couponsrouter.com/stores/).

The saving is the difference between two cart totals, with and without the code. It isn't the number printed next to the code. [How we test](https://couponsrouter.com/how-we-test/)

A tested code worked in our cart at the time shown. Stores can change or end a code at any time, so check the total before you pay.

## What it doesn't do

- It doesn't sign in, pay or place an order. It can't see your accounts or your cart.
- It doesn't make up codes. If nothing works, it says so.
- It doesn't cover every store. Here are the [stores we check](https://couponsrouter.com/stores/). For others it can look on the spot. Most of the stores we check every day sell to the United States, and you can ask about stores in other countries too.
- Marketplaces such as Amazon, Etsy and eBay have no code for the whole site. Each seller sets their own.
- It doesn't look for codes at stores that sell tobacco, vapes, alcohol, cannabis, weapons, adult products, gambling or prescription drugs.

## Limits

Each network can look up 10 stores and run 5 live checks a day. Asking about the same store again that day is free. The count starts over at midnight US Eastern time.

Need more? Write to contact@couponsrouter.com.

## What we receive

What your assistant sends to answer you: the store or product link, and the country. If you mention them, also a cart total, codes to try, or that it's your first order. When you say whether a code worked, it sends that too. The tools don't ask for your conversation, name or email.

If a code your assistant sends works and is new to us, we keep the code, what it saved and the name of the app, not who you are. Other shoppers may then see the code, and we take it down once it stops working. A code it sends as your own is only tested, not shared.

For each call we record the tool, the store, the result and how long it took. We delete these records after 90 days. We don't store IP addresses, and we don't sell data. [Privacy](https://couponsrouter.com/privacy/) · [How we make money](https://couponsrouter.com/disclosure/)

## If something doesn't work

| What you see | What to do |
|---|---|
| The tools don't show up | Start a new chat or session. In Claude Code, Codex and Gemini CLI, `/mcp` shows whether `couponsrouter` is connected |
| "Failed to connect" | Try again. Some apps give up after a few seconds on a slow connection |
| ChatGPT asks for OAuth settings | Set authentication to none. There is no sign-in |
| The daily limit is reached | It starts over at midnight US Eastern time |
| The store refused a tested code | Check its conditions: a first order, a minimum, or only some items. Then tell your assistant it failed, so it can report it |

Still stuck? [Open an issue](https://github.com/couponsrouter/plugin/issues/new/choose).

## Update or remove

| App | Update | Remove |
|---|---|---|
| Claude Code | `claude plugin marketplace update couponsrouter`<br>`claude plugin update couponsrouter@couponsrouter` | `claude plugin uninstall couponsrouter@couponsrouter` |
| Codex | `codex plugin marketplace upgrade couponsrouter` | `codex plugin remove couponsrouter@couponsrouter` |
| Gemini CLI | `gemini extensions update couponsrouter` | `gemini extensions uninstall couponsrouter` |

Start a new session after an update. What changed is in the [changelog](CHANGELOG.md).

## What's in this repository

```
skills/                 the two Skills
commands/               the /coupon shortcut for Claude Code
mcp.json, .mcp.json     where the server is
plugin.json             plugin manifest
.claude-plugin/         manifest and marketplace for Claude Code
.agents/plugins/        marketplace for Codex
gemini-extension.json   manifest for Gemini CLI
server.json             our entry in the MCP Registry
assets/                 logo
```

The website, the server and the codes aren't in here.

## Also listed on

[Claude's directory](https://claude.ai/directory/couponsrouter) · [MCP Registry](https://registry.modelcontextprotocol.io/?q=couponsrouter) · [Glama](https://glama.ai/mcp/connectors/com.couponsrouter/coupons) · [skills.sh](https://www.skills.sh/couponsrouter/plugin)

## Help

- A code didn't work, or a store is missing: [contact us](https://couponsrouter.com/contact/)
- The plugin doesn't work: [open an issue](https://github.com/couponsrouter/plugin/issues/new/choose)
- A security problem: [how to report it](SECURITY.md)
- You want to change something: [contributing](CONTRIBUTING.md)

Run by Pop Maker LLC. Write to contact@couponsrouter.com.

## License

[MIT](LICENSE) for the files in this repository. Our codes and test results come under the [terms of use](https://couponsrouter.com/terms/).
