# Amazon to Xero integration: why doesn't Xero show your Amazon sales, how do you connect them, and what does it cost? (full plan table)

Xero has no native Amazon integration. Your bank feed shows the lump sum Amazon pays out roughly every 14 days, and none of the sales, fees, refunds or tax inside it. Getting that detail into Xero means using a connector app from the Xero App Store, and Link My Books is one of the few built for sellers who sell beyond Amazon. Its US price table starts at **$20 a month for 15 orders on one channel**, the published UK entry point is **£26 a month excluding VAT for 500 orders**, and the trial runs **14 days without a card**.

Below is the whole plan matrix, the six-step connection (including the region rule most guides leave out), what a settlement actually looks like once it lands in Xero, and where the cheaper and pricier alternatives fit.

## Why the payout in your bank feed is useless as a bookkeeping entry

Amazon bundles a fortnight of trading into a single deposit. Behind that number sit hundreds or thousands of lines: product sales, shipping charged to customers, promotional discounts, refunds, FBA fulfilment, storage, advertising, seller commission, and for UK sellers the VAT Amazon collected on your behalf.

You can't build a margin report from a total. You can't file a VAT return from one either. Three routes get you out:

- **Spreadsheet and a manual journal.** Download each settlement report, split the lines yourself, post a journal. Fine for a quiet month, painful at 500 orders.
- **Xero's own import.** Xero will take a CSV of invoices or bills, but it won't split a settlement into sales, fees, refunds and tax for you. You're still doing the classification.
- **A connector app.** It reads each settlement report through Amazon's Selling Partner API, splits the lines onto separate accounts and posts one summary invoice or journal whose total equals the deposit, so reconciling in Xero is a single match.

The Xero App Store's Amazon collection is all third-party apps: A2X, Synder, Link My Books, Taxomate, Dext Commerce, PayTraQer, Expandly and a handful more. None of them is made by Xero or Amazon.

> **Short version for most readers:** selling on Amazon only, under 500 orders a month, one channel: Link My Books **Lite at $35/month** (or **$20** if you're under 15 orders). Adding Shopify, eBay or a second store: **Plus**, which allows 2 channels. 👉 [Compare the plans and price your order volume](https://linkmybooks.com/pricing?fpr=li-1b8bfa)

## Link My Books pricing: the full plan table

Link My Books charges on two axes: monthly order volume and how many sales channels you connect. The official US price table has 13 order bands across four tiers, which is 52 combinations. Here is all of it.

| Orders/month | Lite | Plus | Pro | Premium |
| --- | --- | --- | --- | --- |
| 15 | $20 | $27 | $39 | $45 |
| 50 | $21 | $28 | $40 | $53 |
| 100 | $23 | $29 | $41 | $64 |
| 200 | $24 | $32 | $43 | $80 |
| 500 | $35 | $43 | $55 | $92 |
| 1,000 | $47 | $55 | $68 | $104 |
| 2,500 | $56 | $65 | $78 | $114 |
| 5,000 | $68 | $77 | $90 | $126 |
| 7,500 | $90 | $101 | $114 | $152 |
| 10,000 | $112 | $124 | $137 | $174 |
| 15,000 | $154 | $166 | $182 | $218 |
| 20,000 | $198 | $213 | $229 | $266 |
| 25,000 | $239 | $257 | $274 | $310 |

All figures are USD per month. UK billing is quoted in GBP and excludes VAT, which is why a 500-order plan shows up as £26 rather than a dollar figure. The published table is monthly only; no annual discount appears in it, so confirm on the calculator before you assume one exists.

**What the four tiers actually change:**

| Plan | Channels | History included | Entry price | Start here |
| --- | --- | --- | --- | --- |
| Lite | 1 | 3 months | $20/mo (15 orders) | [Open a Lite plan](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Plus | 2 | 12 months | $27/mo (15 orders) | [Open a Plus plan](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Pro | 5 | 18 months | $39/mo (15 orders) | [Open a Pro plan](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |
| Premium | 10 | 24 months | $45/mo (15 orders) | [Open a Premium plan](https://linkmybooks.com/pricing?fpr=li-1b8bfa) |

Two things in that table matter more than the price differences. **Channel count is a hard cap, not a soft one.** On Lite you connect one sales channel. If you sell on Amazon and Shopify, Lite is not a cheaper way to start; it's the wrong product. And **history depth** decides how far back the app will pull settlements, which is the first thing your accountant will ask about in month one.

One catch worth knowing before you pick a band: the plan steps up automatically when your rolling average order count goes past the limit. Growing into a higher tier is not something you opt into. Pick a band with a little headroom if your Q4 is much bigger than your January.

## What separates the four tiers, beyond order volume

Every plan includes unit-cost COGS, a P&L by channel, unlimited users (your accountant logs in free), a bookable onboarding call, and read-only access to Amazon. The app writes only to your accounting software; it can't touch listings, prices or refunds.

Higher tiers buy channels and history. That's it. A 200-order Amazon-only seller gets the same reconciliation quality on the $24 Lite plan as a $92 Premium user at the same volume.

## How the Amazon to Xero integration actually connects

The setup is two OAuth handshakes and a mapping wizard. No API keys to copy.

1. **Pick Amazon as the sales channel** in Link My Books. One channel at a time, even if you'll add more later.
2. **Name the connection and choose an Amazon region.** Name it something your accountant will recognise ("Amazon UK Sales"), then select the region from the dropdown.
3. **Authorise on Amazon.** You're redirected to Seller Central to grant access, then bounced back.
4. **Choose Xero** as the ledger and authorise the organisation you want the data in.
5. **Confirm** the connection screen shows both Amazon and Xero linked.
6. **Complete the Accounts & Taxes Setup Wizard.** This maps sales, refunds and fees to accounts in your Xero chart of accounts.

Step 2 is where most guides wave their hands, and it's the one that saves the most time. **Connecting a region connects every marketplace inside it at once.** Authorise the Europe region and Amazon.co.uk, Amazon.de and Amazon.fr all come in together. You're not repeating the flow per storefront. The same applies to North America. One Amazon merchant ID counts as one channel even when you sell across every marketplace in that region, so a pan-European Amazon business still fits on the single-channel Lite plan.

Step 6 is not optional and not cosmetic. The wizard is where the app learns which Xero account receives FBA fees, which receives advertising, and how your products group by tax rate. Skip it, or rush it, and every settlement posted afterwards carries the same mapping error. Fixing a mapping after 20 settlements are in means reversing and reposting them.

👉 [Start the 14-day trial and run the setup wizard on your own data](https://linkmybooks.com?fpr=li-1b8bfa)

## What one settlement looks like once it's in Xero

For each payout, Link My Books posts a summary entry rather than an invoice per order. Sales land on your income account, refunds and Amazon fees on their own lines, tax on the codes you set in the wizard. The entry total matches the bank deposit to the penny, so the reconciliation is one click in Xero's bank rec screen.

That summary approach is deliberate: 800 individual Xero invoices per fortnight is not bookkeeping anyone wants to review. The trade-off is that you don't get an order-level audit trail in Xero. You get the settlement-level one, which is what Amazon's own reports and any VAT inspection will be built from.

Multi-currency settlements post to Xero in the original foreign currency, not converted at the app's rate, provided your Xero plan has multi-currency switched on. If you sell in USD or EUR and report in GBP, that matters for both your margin numbers and your FX gain or loss lines.

There's also a paid add-on for deferred revenue, which separates Amazon transactions that release later and recognises the revenue in the right period. Useful if you run accrual reporting or have a year-end that falls mid-settlement cycle. Most sole-trader sellers won't need it.

## Selling on more than Amazon

Link My Books covers Amazon, eBay, Shopify, Etsy, TikTok Shop, Walmart, WooCommerce and Square, all posting into one Xero organisation from one dashboard. If you're an Amazon seller with a Shopify store that grew out of the Amazon business, that's the strongest argument for it over an Amazon-only tool: one reconciliation model, one set of accounts, one subscription.

The channel limit bites here. Two channels needs Plus, which at 500 orders is $43 a month instead of $35. Five channels needs Pro at $55. It's an $8 jump per tier, so the honest advice is to buy the channel count you'll have in six months rather than the one you have today.

## UK VAT: four things to confirm before you connect

Link My Books applies UK VAT, US sales tax and Australian GST rules per transaction, and its setup wizard groups products by tax rate and separates domestic from export sales. Those are the mechanics the app advertises. Whether your specific VAT position is handled correctly depends on how you configure the wizard, so walk through these four with your accountant first:

- **Marketplace Facilitator VAT.** On orders where Amazon collects and remits the VAT itself, the sale should post as zero-rated. Record it as standard-rated and you pay that VAT twice.
- **The August 2024 billing change.** Amazon's UK seller fees moved from its Luxembourg entity to its UK branch on 1 August 2024. Fees before that date are reverse-charged; fees after carry normal UK input VAT. Settlements that straddle the change need both treatments.
- **Cross-border orders.** Sales shipped outside the UK are zero-rated, not standard-rated.
- **VAT return figures.** Your quarterly numbers need to split into HMRC Box 1, 4, 5, 6 and 7 the way Xero submits them under Making Tax Digital. Check a completed quarter against your old spreadsheet before you trust the new one.

If you sell only in the US, this section doesn't apply; the app records marketplace facilitator tax on a separate line so it stays out of your sales income.

## Amazon to Xero apps compared

Prices as published, with currencies kept as each vendor quotes them. No annual discounts assumed.

| App | Entry price | What you get at that price | Notes |
| --- | --- | --- | --- |
| Link My Books | $20/mo (Lite, 15 orders); $35/mo at 500 orders; £26/mo ex VAT in GBP | 1 channel, 3-month history, COGS, unlimited users | 8 sales channels; 14-day trial, no card; 600+ reviews on the Xero App Store |
| A2X | $29/mo | 200 orders, 1 merchant ID | COGS from the $59 Starter plan (1,000 orders); prices above Mini rise from 14 November 2026 |
| Taxomate | $19/mo, or $16/mo billed yearly | 200 orders, single channel | Posts each payout as one summarised invoice |
| Synder | $65/mo (Basic) or $52/mo billed yearly | 500 transactions | Per-transaction or summary sync; 15-day trial; needs a Professional selling plan; no Vendor Central |
| TrueBooks | £9.99/mo + VAT | 200 orders | Xero only, built around UK VAT; 30-day trial, no minimum contract |

The annual arithmetic is where the gaps show. At 500 orders a month, Link My Books Lite is $420 a year. Synder Basic at the same volume is $780 on monthly billing, or $624 if you pay yearly. TrueBooks at £9.99 plus VAT is roughly £120 a year, but that's a 200-order ceiling on a single-channel, Xero-only product. A2X's $29 covers 200 orders, and the price above that band changes in November, so check before you annualise it.

## Who shouldn't buy Link My Books

Three cases where something else fits better:

**You sell on Amazon UK only, under 200 orders a month, and want the cheapest compliant option.** TrueBooks at £9.99 plus VAT a month, with a 30-day trial and no minimum contract, is about a third of the price. You give up the other seven sales channels and you're locked to Xero.

**You want a Xero invoice for every single order.** Synder's per-transaction mode creates one invoice per order with Smart Rules routing fee types to different accounts. If your accountant insists on order-level detail rather than settlement-level summaries, that's the trade you're making, at $65 a month for 500 transactions.

**You're already running A2X and your accountant likes its reports.** Both apps do the same core job. Moving means re-mapping accounts, re-posting history and making sure nothing lands in Xero twice.

The case where Link My Books is the straightforward pick: Amazon plus at least one other channel, one Xero organisation, and an accountant who wants one reconciliation per payout rather than one per order.

## How to choose, and two things to check before you pay

Match the tier to your channel count first, then to your order band:

- Amazon only, any region, under 500 orders → **Lite at $35/month** ($20 if you're under 15 orders).
- Amazon plus Shopify, eBay or Etsy, under 500 orders → **Plus at $43/month**.
- Three to five channels, or an accountant running several clients through one login → **Pro at $55/month** at 500 orders.
- More than five channels or 24-month history for audit work → **Premium**.

Then two checks, both cheap and both easy to skip:

**Confirm your order band against a peak month, not an average one.** Automatic tier upgrades are real, and a December that doubles your volume will move you up a price step mid-quarter.

**Find out whether another app is already posting Amazon sales to Xero.** If a previous connector is still live, or if your bookkeeper has been keying sales manually, you'll double-count revenue until one of them stops. Turn off the old posting before the first Link My Books settlement goes in, and if you're migrating, check that the settlements already in Xero get marked as done rather than re-sent.

The trial imports 90 days of your real settlements, so both checks can be run before you spend anything. 👉 [Start the 14-day free trial on Link My Books](https://linkmybooks.com?fpr=li-1b8bfa)
