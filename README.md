# Stock

A running stock count for small product businesses. Free and open source.

You talk to Claude. Claude keeps the log. The numbers live in a Google Sheet in your own Google Drive.

It is made for shops that sell in more than one place: a website, markets, walk-ins and wholesale. Most stock tools only see the website.

## What it does

- **One log of every stock movement.** Stock on hand is added up from the log by the Sheet. Nobody types a total, so nobody can type a wrong one.
- **Every sale has a channel.** Website, market, walk-in, wholesale or other. You can see what sold where.
- **Places.** Keep "for sale" stock apart from "reserve" stock, and move between them in one line.
- **Bundles.** Sell a set and each part comes off stock. Pick-your-own deals work too.
- **Markets by counting.** Tell Claude what you packed and what came back. The gap is what sold, per product. Nothing to tap at the stall.
- **Wholesale and samples.** Paste in the invoice or the order. Claude reads it, shows you what it will log, and logs it.
- **Stocktakes.** Count a shelf. Claude logs the gap and keeps the history.
- **Reports.** Sold per product and per group, sell-through, best and worst sellers, and what is nearly out.
- **Safe by design.** Claude shows you every entry before saving. "Undo that" takes back the last one. Nothing is ever deleted.

## What it does not do

- No forecasting and no reorder suggestions.
- No purchase orders, raw materials or manufacturing.
- It never changes your online store or your accounts. It only reads.
- It is not an accounting record. Your accounts are the truth for money.

## What you need

- Claude, on a paid plan.
- Google Drive and Google Sheets connected to Claude.
- Optional: your online store connected to Claude, to pull in website sales.

## Install

**In Claude Code or the Claude desktop app (Code or Cowork):**

```
/plugin marketplace add trypractile/stock
```

```
/plugin install stock@practile
```

**In Claude chat (claude.ai):** download this repo as a ZIP, unzip it, zip the folder `skills/stock`, and upload that under Settings, then Capabilities, then Skills.

## First run

Type:

```
/stock setup
```

Claude asks four questions, builds the Sheet, and loads your products and a first count. It takes about ten minutes for a small range.

## Every day

Say it in your own words. Some examples:

| You say | What happens |
|---|---|
| "Sold 2 Fern mugs to a walk-in" | Logs a walk-in sale |
| "Packing for Saturday's market: 10 of each mug" | Moves them to the market box |
| "Back from the market. 3 Fern and 5 Tui came back, the rest sold" | Works out and logs what sold |
| "Move 20 Wave mugs from Reserve to For sale" | Moves stock between places |
| "40 Kowhai mugs arrived, put them in Reserve" | Logs new stock |
| "Log this invoice" (with the invoice pasted in) | Logs a wholesale sale |
| "Gave 2 cards to a stockist as samples" | Logs free stock going out |
| "Counted the shelf: 12 Fern, 9 Tui, the rest are right" | Logs a stocktake |
| "Pull in website sales" | Reads new orders from your store |
| "What sold this month?" | Sold per product, by channel |
| "What's nearly out?" | Products at or under their minimum |
| "Undo that" | Takes back the last entry |

## The Sheet

| Tab | What it is | Who writes it |
|---|---|---|
| Stock | What you have, by place | Formulas |
| Sales | What sold, by channel, with sell-through | Formulas |
| By group | The same, per group | Formulas |
| Movements | The log. One row per movement | Claude |
| Products | Your product list | Claude, or you |
| Bundles | What is in each bundle | Claude, or you |
| Places | Where you keep stock | Claude, or you |
| Settings | A few settings | Claude |

You can read and share the Sheet like any other. Do not type in Stock, Sales or By group.

**Sell-through** is the share of stock that sold: sold, divided by sold plus what is left.

## Your data

Everything stays in your own Google Drive. This tool has no server and collects nothing.

## How it works

It is a Claude skill: a set of plain-language instructions in [`skills/stock`](skills/stock). There is no code to run. Read it, change it, make it yours.

## Licence

MIT. Free to use, copy and change. It comes as is, with no warranty. Check the numbers against a real count now and then.

Made by [Practile](https://trypractile.com) in Aotearoa New Zealand.
