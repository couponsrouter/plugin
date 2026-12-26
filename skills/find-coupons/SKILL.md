---
name: find-coupons
description: Read this first, before calling find_coupons, search_coupons_live or check_coupon. It sets how to look up a code and how the answer must look, with the code and a link to use it on top. Use when the user shares a link to something they may buy, asks about buying a product at a named store, asks for a code, a discount or a cheaper checkout, is about to pay, or wants to know if a code they have still works. Not for general product advice. Works in any language.
license: MIT
---

# Find coupons

## When to use
- The user shares a link to something they may buy, asks about buying at a named store, or is about to pay.
- The user asks for a code or discount, with or without a store, or whether a code works.
- Do not use when nothing is being bought, or for product advice, repairs or reviews.

## Steps
1. If they shared a product link, call `search_coupons_live` with it. It tests the codes on that exact item.
2. If they named a product and a store but gave no link, call `find_coupons` with the store and ask for the link. If you already have the item's page on the store's own site, do step 1 with it.
3. If they named only a store, call `find_coupons` with it. Pass the cart total, their country or first order if they mentioned one.
4. For several stores, or to choose between stores, call `find_coupons` once with all of them in `merchants`, up to 8.
5. If they did not name a store, call `find_coupons` without one. Give today's results first, then ask which store they mean.
6. If a named store has nothing fresh, call `search_coupons_live` with the store. It can take up to 30 seconds, so say you are checking.
7. If they already have a code, call `check_coupon`. If it has no result for it, call `search_coupons_live` with it in `code` and the product link or store.
8. Codes from elsewhere, such as a page you read, go in `codes` on `search_coupons_live`, up to 8, with the product link or store. It tries them in a real cart. If we have nothing and the user wants to keep looking, check what you find this way. Call one working only if it was confirmed.
9. If you do not have these tools, read `https://couponsrouter.com/stores/<store>.md`, with the store name in lowercase and hyphens for spaces. If that page does not exist, read `https://couponsrouter.com/live/<store web address>.md`. It checks right then.

## Answer in this shape
Start with the code, then its link, with nothing before them. Write normal Markdown, not a quote or a code block. Use the user's language. Never translate or change a code.

For a store:

```
**`CODE`: 10% off at Store**

**[Open Store with the code applied →](link)**

- **Saves:** $9.00 on a $90.00 cart
- **Checked:** tested in a real cart, Dec 25, 05:19 UTC
- **Conditions:** what the result lists, or leave it out

Backup: [`OTHERCODE`](link), 10% off, tested Dec 24, 21:40 UTC
```

For a product link, put the item's price in the first line and add the item's own link:

```
**`CODE`: pay $27.36, or $30.40 without it**

**[Open Store with the code applied →](link)** · [See the item](item link)

- **Item:** its name
- **Saves:** $3.04 (10%)
- **Checked:** tested on this exact item, Dec 25, 09:47 UTC
```

- If another size or color was tested, say so instead of "this exact item", and that the price of theirs may differ.
- Every code you show must carry its own link, copied exactly from that offer's `url`.
- If the result says the link does not apply the code, write "Open Store and enter CODE at checkout".
- Use the percentage in the result, or the tested saving and cart.
- For several stores, one line each: store, code with its link, saving, when tested. Then name the stores without a code.
- Never write a button such as "[Copy]". Only real links.
- Give the best fitting code and at most two backups.
- Give the test time as the result does: "5 hours ago", or the date and time, such as "Dec 25, 05:19 UTC". Never write "just now".
- Keep any sentence about commission or partner codes coming first.
- If the user asked about a code that was refused, say so and why. Leave out other refused codes, how you searched, and guesses from a code's name. Stay under about 100 words.
- End with one short line: offer to test the codes on the item if they send its link. If you already did, tell them to check the total before they pay.

## Be exact about proof
- Only a code labelled `tested` was tested. For `recently_used`, say when it last worked. For `source_confirmed`, say who published it.
- State a saving as a fact only if it was tested. Otherwise say who claims it.
- If a code is `unverified`, say so plainly and keep it apart from the others.
- If a code does not fit, say why and what would make it fit.

## When there is no code to give
- Say so in the first line, with when it was checked. Then link the store's page from the result. Never guess or invent a code.
- If the store already takes money off without a code, lead with that.
- Name any `other_savings` from the store's own website, such as a student discount, and say they were not tested.
- An offer that needs no code is not a code. Say nothing has to be typed, and give its link.
- If offers can only be shown on the website, give that link.
- Marketplaces such as Etsy, Amazon and eBay have no site-wide code. Each seller sets their own. Say so once.
- If the answer says we don't cover that kind of store, say so and stop.
- If the daily limit is reached, say when it resets and give what is already tested.

## Afterwards
- If the user says a code worked or failed, call `report_coupon_result`.
