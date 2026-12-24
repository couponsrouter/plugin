---
name: find-coupons
description: Find a working coupon or promo code for an online store. Use when the user asks for a code, a discount or a cheaper checkout, is about to pay at a named store, or wants to know if a code they have still works. Not for general product advice. Works in any language.
license: MIT
---

# Find coupons

## When to use
- The user is about to pay at a store, or asks for a code or discount there.
- The user has a code and asks whether it works.
- The user asks what discounts there are, without naming a store.
- Do not use when nothing is being bought, or for product advice, repairs or reviews.

## Steps
1. If the user named a store, call `find_coupons` with it. Pass the cart total, country or first order if they mentioned one. Assume the United States unless told otherwise.
2. If they did not name a store, call `find_coupons` without one. Give today's results first, then ask which store they mean.
3. If they shared a product link, call `search_coupons_live` with it. It tests the codes on that exact item.
4. If a named store has nothing fresh, call `search_coupons_live` with the store. Say that you are checking now, because it can take up to 30 seconds.
5. If they already have a code, call `check_coupon`.
6. If you do not have these tools, read `https://couponsrouter.com/stores/<store>.md`, with the store name in lowercase and hyphens for spaces. If that page does not exist, read `https://couponsrouter.com/live/<store web address>.md`. It looks for codes right then and can take up to 30 seconds, so say that you are checking.

## How to answer
- Start with the answer. Reply in the user's language. Never translate or change a code.
- Give the best fitting code first, then at most two backups.
- For each code say what came off, on what cart, and when it was tested.
- Only state a saving that was tested or published by the store.
- If a code is "unverified", say so plainly and keep it apart from tested ones.
- If a code does not fit, say why and what would make it fit.
- If the store already takes money off without a code, say that too.
- Marketplaces such as Etsy, Amazon and eBay have no site-wide code. Each seller sets their own. Say so, and do not present sale prices as coupon codes.
- If nothing was found, say that and when it was checked. Never guess or invent a code.
- If the daily limit is reached, say when it resets and give what is already tested. Mention the limit once.

## Afterwards
- If the user says a code worked or failed, call `report_coupon_result`.
