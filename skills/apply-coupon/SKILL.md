---
name: apply-coupon
description: Apply a coupon code in a cart you are filling for the user, and check that the total really went down before they pay. Use when you control a browser or a shopping tool and the user wants a code applied at checkout. Never places the order.
license: MIT
---

# Apply a coupon

## Before you start
- You need a cart you can see and change, and a code from the user or from `find-coupons`.
- Never create an account, enter payment details or place the order. The user does that.

## Steps
1. Open the cart. Write down the total before any code, and any discount the store already gives.
2. Enter the code exactly as written and apply it once.
3. Read the new total. The saving is the old total minus the new total, not the amount the store prints next to the code.
4. If the total went down, stop there. Tell the user the code, both totals and any condition you can see.
5. If the total did not change, remove the code. Say what the store said.
6. If a new code replaced a better automatic discount, remove it and say so.
7. Try at most three codes. Do not try variations of a code or codes you made up.

## Afterwards
- Ask before you leave the cart in a different state than you found it.
- If you have the `report_coupon_result` tool, report whether the code worked. It takes the code's offer id from the lookup and whether it worked.
