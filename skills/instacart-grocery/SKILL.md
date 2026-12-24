---
name: instacart-grocery
description: Builds the family's Instacart cart from the shared Alexa shopping list, read live from Home Assistant (or pasted in), by matching each item against a preferred-products guide and past Instacart orders. Use this whenever the user wants a shopping list turned into an Instacart order, asks to place the grocery/Instacart order, mentions the Katonah or Beach House shopping list, or names DeCicco & Sons or Stop & Shop. Also use it when an Instacart order has been delivered and the Alexa list needs updating. Adds only what's on the list or explicitly requested - never adds items unprompted just because they're usual.
---

# Instacart Grocery

Turns the family's Alexa shopping list into an Instacart cart, using a maintained product guide and past order history to resolve shorthand ("bacon," "ramen," "chips") into the family's actual preferred brand/product, instead of guessing cold or asking about every single item. Adds only what's on the list (or what the user explicitly asks for) — nothing goes in automatically just because it's a "usual" item.

## Why this exists

The family manages groceries with a shared Alexa list — easy to add to by voice, but it doesn't translate cleanly into specific Instacart products ("bacon" could mean several things). This skill bridges that gap: it reads the list from Home Assistant, matches each item against a maintained guide of preferred brands, falls back to actual order history, then builds the cart for review.

## Step 1: Get the list and the retailer

If the user pasted a list, use that. Otherwise read it from Home Assistant: list the to-do lists with `ha_get_todo`, find the right one by its friendly name (not a hard-coded entity ID), then sync it (below) and read its `needs_action` items.

| List name | Retailer |
|---|---|
| Alexa Katonah Shopping List | DeCicco & Sons |
| Alexa Beach House Shopping List | Stop & Shop (Lavallette) |

- If the user doesn't say which list, use the seasonal default: Beach House for late June through early September, Katonah otherwise. State the assumption and let the user correct it.
- A pasted list with no household name uses the same default.
- If Home Assistant can't be reached, say so and ask the user to paste the list.
- Keep each item's `uid` for Step 6.
- Ordered items stay on the list until they're delivered, so an open item may already be on its way. Before building a new cart, look in Gmail for recent Instacart orders to that store. If one was delivered but not reconciled, offer to do Step 6 first. If one is still pending, ask which items it covers so they aren't ordered twice.

**Sync before reading.** Home Assistant can miss items that another household member's Alexa account added ([home-assistant/core#199326](https://github.com/home-assistant/core/issues/199326)), and the list gives no sign that it's out of date. So always run the Home Assistant script "Sync Alexa shopping lists" (`script.sync_alexa_shopping_lists`) first, then read the list.

- The script briefly adds and removes an item called "Syncing" on both lists. Never treat "Syncing" as a grocery item. If one is left behind, mention it.
- If the script is missing or fails, still read the list, but warn that recent additions may be missing and ask the user to compare it with the Alexa app.
- Once that issue is fixed, this step can be removed; suggest it to the user.

Call the `cart` tool with `retailer_name` set accordingly. If a different retailer is already active in the session, confirm before switching.

## Step 2: Parse the list

Items from Home Assistant are already clean: use each `summary` as the item name. The rest of this step is for pasted lists.

Lists are usually copied straight from the Alexa app, and **the export format is not stable** — Alexa/the app changes how it renders a copy-paste from one time to the next. Don't assume a single fixed template; instead recognize the pattern generically each time:

- The item name is the actual grocery item text (e.g. "flour tortillas," "bacon," "Deep cereal").
- Everything else is noise to discard: quantity/checked-off flags (e.g. a line like `Idea	1	0`), who-added-it and when (e.g. "Samantha Added 24 days ago," or just "Added 25 days ago" with no name), and UI action labels ("Show search result," "Edit," "Delete"). None of this affects what gets added.
- **Ignore quantity entirely**, however it's represented — the user adjusts quantities in the cart afterward, so every item goes in as a simple add. The one exception is a guide entry that states a default quantity: use that quantity.
- Attribution (who added an item) is usually irrelevant, but keep it in view for Step 3 — occasionally an item's text only makes sense in light of who added it (see below).

If the list arrives in some other format entirely (plain lines, freeform text, a screenshot), apply the same principle: pull out the real item names and drop everything that's just metadata.

## Step 3: Match each item: guide first, then order history

The guide lives in [references/staples.md](references/staples.md) — read it fresh each time, since it's updated as preferences change.

1. Look for a match — exact or close (shorthand, plural/singular, common nickname) — against a guide entry. Use the guide's specific product name as the search query when found.
2. Respect retailer scope: skip a DeCicco-only entry (e.g. the bakery bread) if Stop & Shop is active, and use the retailer-appropriate variant where the guide lists one per store (e.g. black bean brand).
3. If a term is genuinely ambiguous between two guide entries (e.g. plain "mac and cheese" could mean Stouffer's or Beecher's), ask which one rather than guessing.
4. **If the item text isn't actually a product description** — it names a family member (e.g. "Deep cereal" means a cereal for Deep, not a product called that), or describes an occasion/use rather than a thing to buy (e.g. "bread for grilled cheese" — possibly a different bread than the guide's usual bakery loaf) — don't search it literally. Ask the user what specific product is meant, then treat their answer as a fresh item to resolve (guide match, or browse per below).
5. Check order history (below) for anything the guide didn't settle, and to spot guide items the family has since moved away from.
6. Anything with no match in either is a genuinely new item - don't guess a brand or grab whichever result comes back first. Hand it to Step 4's browse path.

### Using order history

The Instacart connector can't see past orders. Subtotal can: call `get_purchases` with `retailer_id: "instacart"` and `limit: 100`, saving the result to a file (it's large), then search item descriptions with a script. Try synonyms too (dumplings: wonton, potsticker, gyoza). Fetch once per run, and don't save the history into this skill.

- **Bought in 2+ orders, one clear product:** treat as a match and use its product name.
- **Bought once:** offer it as a suggestion and confirm. History records what was delivered, so a single purchase may be a shopper's substitution.
- **Several products compete, or the most frequent isn't the most recent:** ask, giving the count and last date for each.
- **Similar but not the same thing** (raw shrimp for "fried shrimp"): not a match.
- **Guide and history disagree:** if recent orders have moved to a different product than the guide's, ask, and offer to update the guide.
- **Store:** Subtotal's order data says only "Instacart," not which store. If it matters, find the Instacart receipt in Gmail, which names the store. The order's `retailer_purchase_id` is the number in the receipt's "Rate your order" link. A product from one store may not exist at the other.
- **If Subtotal is unavailable or its Instacart sign-in has expired:** say so, continue with the guide alone, and offer to reconnect it.

### Asking the open questions

Ask all open questions together, not one at a time, as tappable multiple choice with the `AskUserQuestion` tool. Don't write them as a numbered list for the user to answer in free text.

- First add everything that's already settled to the cart, and run `search_products` for the unmatched items, so every option is a real product at the active store.
- Use one question per list item, up to 8 in one call. If there are more, make a second call straight after the first.
- Name the item in the question, with any context needed to decide ("Dumplings: Bibigo wontons came in Sunday's order. What should I do?"). The user may see only the question card.
- Give 2-4 options per question. Put the best match first and mark it "(Recommended)" only when the guide or order history supports it. Include the size in product options.
- Make each option a complete action ("Add another bag", "Already have it, check it off"), never a bare yes or no to an either/or question.
- Where skipping is plausible, make one option "Skip, keep on list". When the item may no longer be wanted, offer "Remove from list" too.
- Don't add an "Other" option: the card already lets the user type their own answer.
- If a question is left unanswered, don't add that item. Leave it on the list and say so in the review.
- If `AskUserQuestion` isn't available, ask in chat with lettered options so the user can reply "1a, 2c".

## Step 4: Add items to the cart

The path depends on how each item resolved in Step 3:

- **Guide match (including a disambiguated one)** — add directly via `quick_add_search_queries` using the guide's specific product name. No need to show options; the product's already known.
- **Confident history match (or one the user confirmed)** — add the same way, using the product name from the order. If quick-add returns a different product, treat it as unmatched.
- **No match in either** — use `search_products` (not quick-add) against the active retailer's catalog and offer the user a few real options (name, brand/variant, size) pulled from actual results — not invented — as multiple choice (see "Asking the open questions" in Step 3), so they can pick rather than getting whichever match quick-add would have grabbed silently. Once they pick, add that specific product via the `cart` tool's `item_updates` with its `product_id`.

Don't skip anything on the list, and don't add anything that wasn't on it or separately requested.

## Step 5: Review before checkout

Summarize what was added, noting which items matched the guide or order history (and to what product) versus which were picked from browsed options, so the user can catch a bad match. Use the `cart` tool to pull current contents if a fresh read is useful. Never complete checkout without the user's explicit go-ahead — this skill builds and reviews the cart, it doesn't place the order unattended.

## Step 6: After delivery, check items off the Alexa list

Never check anything off when it's added to the cart or when the order is placed: items can be out of stock, refunded, or substituted. This step applies when the list came from Home Assistant; a pasted list has nothing to check off.

When building the cart, end with a short record of what each list item was matched to (list item, product, `uid`), so a later run can reconcile it.

When the user says the order arrived, or asks to update the list:

Sync and re-read the list first, as in Step 1, so it reflects any changes since the order.

1. **Confirm delivery.** Find the Instacart receipt email in Gmail for that order (subject "Your Instacart family order receipt"). A confirmation email only means the order was placed. No receipt means nothing gets checked off.
2. **Get what was delivered.** Use the order's items from Subtotal, matched to the receipt by order number (`retailer_purchase_id` is the number in the receipt's "Rate your order" link). The email cuts off its item list, but its Adjustments section shows refunds and replacements. If Subtotal doesn't have the order yet, don't guess from the partial email: follow "If Subtotal doesn't have the order yet" below.
3. **Sort each list item:**
   - **Delivered as ordered:** mark it completed by `uid`; don't delete it.
   - **Substituted:** leave it on the list, show what came instead, and ask whether that covers it.
   - **Refunded, out of stock, or never ordered:** leave it on the list.
   - **Unsure it's the same item:** leave it and ask.
4. **Report** what was checked off and what's still on the list.

### If Subtotal doesn't have the order yet

This is normal on the day of delivery. Subtotal publishes no sync schedule, but new Instacart orders seem to arrive in an overnight or early-morning sync: an order delivered at 11:11 AM on Dec 23, 2026 appeared at 7:05 AM the next day, about 20 hours later.

- Tell the user the list will be updated the next morning, and leave it unchanged for now. If they'd rather not wait, offer to check off what they confirm arrived.
- Schedule one check in this chat for 8 AM Eastern the morning after delivery. Don't check hourly unless the user asks. Put the order number, the delivery time and anything the user already settled (such as an accepted substitution) in the scheduled message.
- At that check, if the order is there, do steps 2-4. If it isn't, use `list_accounts` to see whether the Instacart sign-in has expired, and offer to reconnect it if so. Otherwise schedule one last check for 8 AM the next day. If that finds nothing either, stop and tell the user.
- When the order appears, mention roughly how long it took. If the timing differs clearly from the above, suggest updating this section.

## Suggesting guide updates

When a preferred brand seems to have changed, or a new shorthand needs mapping (e.g. "ramen" → Nissin Top Ramen), suggest the specific edit to [references/staples.md](references/staples.md) and why. Never change the guide automatically: make the edit only if the user agrees. If they decline, leave the guide as it is.
