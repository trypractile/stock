# Website sales

Pulls sales from the owner's online store into the log. Read only. This never changes the store.

## What you need

A connector to the owner's store (for example Shopify) that can list orders with their line items. It must be the owner's own connector, signed in by them. Never ask for a login, a key or an export file.

If you have no store connector, say so in one line and offer two other ways:

- The owner pastes or attaches an orders list and you log it like an invoice, with channel `website`.
- Skip website sales and use a count of the `sale` place now and then to catch them.

## Steps

1. Read `Settings!B6` (`website_synced_to`). If it is blank, ask the owner what date to start from. It must be on or after the opening count, or sales will be taken off twice.
2. Ask the store for orders made after that point, oldest first. Leave out cancelled orders.
3. Read `Movements!H2:H` once, so you know which order numbers are already logged. Skip any order whose number is there.
4. For each order line:
   - Match the line to a product in this order: the store's variant id against `Products!J` (`store_id`), then the line's sku against `Products!A`, then the exact product and variant name against `Products!B`. If none matches, do not log it. Put it on the "could not match" list. If it is a new product, offer to add it.
   - If the matched product is a bundle, split it into its parts as in the Bundles section of the main skill.
   - Row: date = the order date, `sale`, minus qty, `ref` = the order number, `unit_price` = the price paid per unit after discounts if the store gives it.
   - Place: the place of kind `sale`.
   - Channel: `website` for online orders. For orders taken in person on the store's point of sale, use the channel in `Settings!B8` (`pos_channel`). If that is blank, ask once: "Sales rung up in person: are those walk-ins or markets?" Save the answer in `Settings!B8`. If the owner says it varies, ask per batch.
5. Custom sale lines with no product on them cannot be logged. Count them and their value and tell the owner: "9 custom sales worth $225 had no products on them. A count of that place will catch what they were."
6. Refunds: if an order was refunded and the goods came back, add a `sale` row with plus qty and the note "return". If you cannot tell whether goods came back, list it and ask.
7. Preview. For more than about 15 rows, show totals per product and the number of orders, not every row. Offer the full list.
8. On yes, save as one entry. Then write the date and number of the last order into `Settings!B6`.
9. Tell the owner: how many orders, how many units, anything skipped and why.

## Keeping the store and the Sheet in step

The store's own stock number and the Sheet's `sale` place should match. They drift when stock is sold or moved outside the store. After a website pull, if you can read the store's stock levels, compare them to the `sale` place column in `Stock` and list any that differ. Do not change either side. Ask the owner which is right, then fix the Sheet with a count, or let them fix the store.
