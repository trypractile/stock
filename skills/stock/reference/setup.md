# Setup

Run this once per business. It builds the Sheet, then fills in products and opening stock.
Do the steps in order. Tell the owner what you are doing in one line per step, not more.

## Step 1: ask four things

Ask these one at a time, in plain words:

1. **Business name.**
2. **Where do you keep stock?** Offer the default: `For sale` (what the online store can sell), `Reserve` (held back), `Market box` (packed for a market). They can rename, drop or add. Six places at most. Each place gets a kind: `sale`, `reserve`, `market` or `other`. Keep one place of kind `sale`. Only make a `market` place if they sell at markets or events.
3. **How do you group products?** By range, by design, by type. One word or two per group. This is what "sold per group" will use.
4. **Where is your product list?** In order of preference:
   - Their online store, if a store connector is available to you. Read products, variants, skus and current stock yourself. Do not ask the owner for a login or an export.
   - A Sheet or file they already have. Ask them to point to it.
   - They tell you. Fine for a small range.

## Step 2: make the Sheet

Create a Google spreadsheet called `Stock log - <business name>` in the owner's Drive. Tell them where it is.

Set the spreadsheet time zone to the owner's (ask the country if you do not know). If you can, set the locale to match too, for example `en_NZ`.

Make eight tabs, in this order, with the first row frozen (first three rows on `Sales`):

`Stock`, `Sales`, `By group`, `Movements`, `Products`, `Bundles`, `Places`, `Settings`

## Step 3: headers for the tabs people type in

Write these as plain values in row 1.

**Movements** `A1:M1`

```
entry | date | sku | place | qty | reason | channel | ref | bundle | unit_price | note | void | logged
```

**Products** `A1:J1`

```
sku | name | group | type | status | min_stock | unit_cost | sell_price | note | store_id
```

**Bundles** `A1:D1`

```
bundle_sku | component_sku | qty | note
```

**Places** `A1:C1`

```
place | kind | note
```

Then write the places from step 1 into `Places!A2:C7`.

## Step 4: formulas

Write each formula into the one cell named. They fill down and across by themselves. Write them exactly. Do not put anything else in the cells below or beside them.

### Stock

Row 1:

| cell | content |
|---|---|
| A1 | `sku` |
| B1 | `name` |
| C1 | `group` |
| D1 | `=IF(Places!A2="","",Places!A2)` |
| E1 | `=IF(Places!A3="","",Places!A3)` |
| F1 | `=IF(Places!A4="","",Places!A4)` |
| G1 | `=IF(Places!A5="","",Places!A5)` |
| H1 | `=IF(Places!A6="","",Places!A6)` |
| I1 | `=IF(Places!A7="","",Places!A7)` |
| J1 | `total` |
| K1 | `min` |
| L1 | `flag` |

Row 2:

A2
```
=IFERROR(FILTER(Products!A2:A,Products!A2:A<>"",Products!D2:D<>"bundle"),"")
```
B2
```
=MAP(A2:A,LAMBDA(s,IF(s="",,XLOOKUP(s,Products!A:A,Products!B:B,""))))
```
C2
```
=MAP(A2:A,LAMBDA(s,IF(s="",,XLOOKUP(s,Products!A:A,Products!C:C,""))))
```
D2, and the same in E2, F2, G2, H2 and I2 with `D$1` changed to `E$1`, `F$1`, `G$1`, `H$1`, `I$1`
```
=MAP($A2:$A,LAMBDA(s,IF(OR(s="",D$1=""),,SUMIFS(Movements!$E:$E,Movements!$C:$C,s,Movements!$D:$D,D$1,Movements!$L:$L,"<>yes"))))
```
J2
```
=MAP(A2:A,LAMBDA(s,IF(s="",,SUMIFS(Movements!E:E,Movements!C:C,s,Movements!L:L,"<>yes"))))
```
K2
```
=MAP(A2:A,LAMBDA(s,IF(s="",,XLOOKUP(s,Products!A:A,Products!F:F,""))))
```
L2
```
=MAP(A2:A,J2:J,K2:K,LAMBDA(s,t,m,IF(s="",,IF(t<0,"CHECK: below zero",IF(t=0,"Out",IF(AND(m<>"",t<=m),"Nearly out",""))))))
```

### Sales

Rows 1 to 3:

| cell | content |
|---|---|
| A1 | `From` |
| B1 | leave blank. A from date goes here when asked. |
| C1 | `To` |
| D1 | leave blank. A to date goes here when asked. |
| E1 | `Leave the dates blank for all time. Type dates like 2026-12-01.` |
| A2 | `(used)` |
| B2 | `=IF(B1="",DATE(2000,1,1),B1)` |
| C2 | `(used)` |
| D2 | `=IF(D1="",DATE(2100,1,1),D1)` |
| A3:O3 | `sku`, `name`, `group`, `website`, `market`, `walk_in`, `wholesale`, `other`, `total sold`, `samples and gifts`, `written off`, `received`, `on hand now`, `sell-through`, `sales value` |

The words in D3 to H3 must match the channel names exactly. The formulas read them.

Row 4:

A4
```
=IFERROR(FILTER(Products!A2:A,Products!A2:A<>"",Products!D2:D<>"bundle"),"")
```
B4
```
=MAP(A4:A,LAMBDA(s,IF(s="",,XLOOKUP(s,Products!A:A,Products!B:B,""))))
```
C4
```
=MAP(A4:A,LAMBDA(s,IF(s="",,XLOOKUP(s,Products!A:A,Products!C:C,""))))
```
D4, and the same in E4, F4, G4 and H4 with `D$3` changed to `E$3`, `F$3`, `G$3`, `H$3`
```
=MAP($A4:$A,LAMBDA(s,IF(s="",,0-SUMIFS(Movements!$E:$E,Movements!$C:$C,s,Movements!$F:$F,"sale",Movements!$G:$G,D$3,Movements!$L:$L,"<>yes",Movements!$B:$B,">="&$B$2,Movements!$B:$B,"<="&$D$2))))
```
I4
```
=MAP($A4:$A,LAMBDA(s,IF(s="",,0-SUMIFS(Movements!$E:$E,Movements!$C:$C,s,Movements!$F:$F,"sale",Movements!$L:$L,"<>yes",Movements!$B:$B,">="&$B$2,Movements!$B:$B,"<="&$D$2))))
```
J4
```
=MAP($A4:$A,LAMBDA(s,IF(s="",,0-SUMIFS(Movements!$E:$E,Movements!$C:$C,s,Movements!$F:$F,"sample",Movements!$L:$L,"<>yes",Movements!$B:$B,">="&$B$2,Movements!$B:$B,"<="&$D$2))))
```
K4
```
=MAP($A4:$A,LAMBDA(s,IF(s="",,0-SUMIFS(Movements!$E:$E,Movements!$C:$C,s,Movements!$F:$F,"write_off",Movements!$L:$L,"<>yes",Movements!$B:$B,">="&$B$2,Movements!$B:$B,"<="&$D$2))))
```
L4
```
=MAP($A4:$A,LAMBDA(s,IF(s="",,SUMIFS(Movements!$E:$E,Movements!$C:$C,s,Movements!$F:$F,"received",Movements!$L:$L,"<>yes",Movements!$B:$B,">="&$B$2,Movements!$B:$B,"<="&$D$2)+SUMIFS(Movements!$E:$E,Movements!$C:$C,s,Movements!$F:$F,"opening",Movements!$L:$L,"<>yes",Movements!$B:$B,">="&$B$2,Movements!$B:$B,"<="&$D$2))))
```
M4
```
=MAP($A4:$A,LAMBDA(s,IF(s="",,SUMIFS(Movements!$E:$E,Movements!$C:$C,s,Movements!$L:$L,"<>yes"))))
```
N4
```
=MAP(A4:A,I4:I,M4:M,LAMBDA(s,sold,onhand,IF(s="",,IF(sold+onhand<=0,,sold/(sold+onhand)))))
```
O4
```
=MAP($A4:$A,LAMBDA(s,IF(s="",,SUMPRODUCT((Movements!$C:$C=s)*(Movements!$F:$F="sale")*(Movements!$L:$L<>"yes")*(Movements!$B:$B>=$B$2)*(Movements!$B:$B<=$D$2)*(0-N(+Movements!$E:$E))*N(+Movements!$J:$J)))))
```

`on hand now` is always today's stock, whatever dates are set.
`sales value` only counts sales that have a unit price. It is a rough guide. The accounts are the truth for money.

### By group

| cell | content |
|---|---|
| A1:E1 | `group`, `total sold`, `on hand now`, `sell-through`, `sales value` |

A2
```
=IFERROR(UNIQUE(FILTER(Sales!C4:C,Sales!C4:C<>"")),"")
```
B2
```
=MAP(A2:A,LAMBDA(g,IF(g="",,SUMIF(Sales!C4:C,g,Sales!I4:I))))
```
C2
```
=MAP(A2:A,LAMBDA(g,IF(g="",,SUMIF(Sales!C4:C,g,Sales!M4:M))))
```
D2
```
=MAP(A2:A,B2:B,C2:C,LAMBDA(g,sold,onhand,IF(g="",,IF(sold+onhand<=0,,sold/(sold+onhand)))))
```
E2
```
=MAP(A2:A,LAMBDA(g,IF(g="",,SUMIF(Sales!C4:C,g,Sales!O4:O))))
```

### Bundles

E1: `can_make`

E2
```
=MAP(A2:A,B2:B,C2:C,LAMBDA(b,c,q,IF(OR(b="",c="ANY",N(q)<=0),,INT(IFERROR(XLOOKUP(c,Stock!A:A,Stock!J:J),0)/q))))
```

### Settings

| row | A | B | C |
|---|---|---|---|
| 1 | `setting` | `value` | `what it is` |
| 2 | `sheet_version` | `1` | `Made by the stock tool. Do not change.` |
| 3 | `business_name` | the name | `Your business name` |
| 4 | `currency` | e.g. `NZD` | `Currency for prices` |
| 5 | `next_entry` | `=MAX(Movements!A:A)+1` | `The number the next entry will get. Works itself out.` |
| 6 | `website_synced_to` | blank | `The last website order pulled in` |
| 7 | `below_zero` | `=COUNTIF(Stock!L2:L,"CHECK*")` | `How many products show less than zero. Should be 0.` |
| 8 | `pos_channel` | blank | `Which channel in-person store sales count as` |

## Step 5: make it easy to read

If your tools allow formatting:

- Bold the header row on every tab (row 3 on `Sales`).
- Show `Sales` column N from row 4 and `By group` column D from row 2 as a percent with no decimals.
- Show `Movements` column B, and `Sales!B1:D2`, as dates in the form `yyyy-mm-dd`.
- Hide row 2 on `Sales`.

If your tools cannot format, skip this. Everything still works.

## Step 6: products

Write the products into `Products` from row 2.

- `store_id`: if the products came from the online store, the store's own id for that exact variant. Website sales are matched on this first, so fill it whenever you can. Many small stores have no skus at all. That is fine: the id does the matching.
- `sku`: use the store's sku if the product has one. If not, make a short one in capitals with no spaces, like `MUG-FERN`, and show the owner the list before saving. Every sku must be different.
- `name`: the name the owner uses when they talk.
- `group`: from step 1.
- `type`: `item`, or `bundle` for sets and multi-buys.
- `status`: `active`.
- `min_stock`, `unit_cost`, `sell_price`: fill what you know. Blank is fine. `min_stock` is the number at or below which the Sheet flags `Nearly out`. Ask the owner for one number to use for everything if they do not want to set each one.

If the store has a lot of products (more than about 50), do not load them one by one in chat. Read them all, build the list, and show the owner a summary first: how many products, how many per group, how many have no sku, and which look like bundles. Then save. One-off items, where each piece is unique, get a row each with a stock of one.

One row per thing that is counted on its own. If a product comes in sizes or colours that are counted apart, each gets its own row and sku.

Then bundles: for each, one row per part in `Bundles`. For a pick-your-own bundle, one row with `ANY` as `component_sku`, the number of items as `qty`, and a note saying what they pick from.

Show the owner the product list and the bundle list before you save them.

## Step 7: opening stock

Stock starts as entry 1, reason `opening`, dated today.

- If you read stock numbers from the store, those are the numbers for the place of kind `sale`. Show them and ask if they look right.
- For each other place, use the best number the owner already has, in this order: a stock sheet or file they keep, what they ordered minus what they put in the store, or their rough figure. Do not make them count everything before they can start.
- Mark every number that is not a real count: put `Estimate` in the note. Tell the owner once, plainly: the totals are only as good as these numbers, and the first count of each place will correct them. A count never loses history. It just logs the gap.
- If they have no number at all for a place, leave it at zero and say so.
- Preview, get a yes, then write the rows to `Movements` from row 2 down, the same way as any other entry (see "How to save an entry" in the main skill). Write to the exact range. Do not use a tool that inserts rows.

## Step 8: check and hand over

1. Read `Stock!A1:L` and check it lists every item with the opening numbers.
2. Read `Sales!A3:O` and check it lists every item with zeros sold.
3. Read `Settings!B5`. It should say 2. If it says 1, a formula was pushed out of place: write it again. Read `Settings!B7`. It should say 0.
4. Read `Movements!A1:M3`. Row 1 must be the headers and row 2 the first opening row.
5. If any cell shows an error such as `#REF!`, `#NAME?` or `#ERROR!`, a formula went in wrong. Fix it before handing over.

Then tell the owner, in a few lines: where the Sheet is, that they never need to type in it, and three things to try. Use the examples from `help`.
