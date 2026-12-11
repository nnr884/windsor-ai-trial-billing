# Windsor.ai 30 day free trial: what's included, is a credit card required, and what happens on day 31? (All six plans and prices)

The Windsor.ai 30 day free trial costs nothing, never asks for a credit card, and gives you 1 user, 10 data sources, 15 accounts and 5 destination tasks with 30 days of data history. When the 30 days run out, no card gets charged. The account steps down to the Forever Free plan, which keeps 1 data source and 1 account running at $0, and anything above that line is paused rather than deleted.

Two limits inside the trial matter more than the headline numbers: backfilling historical data requires Basic or above, and hourly refreshes require Standard or above. A trial account can connect 10 platforms, but it cannot pull three years of Google Ads history into BigQuery, and it refreshes once a day.

What follows covers the trial's real capacity, the day-31 downgrade in detail, how to add two weeks without hunting for a promo code, and how to work out which of the six plans your account will land on before you pay for anything.

> **Quick verdict.** Use the trial to run one complete pipeline end to end. Finish with a single source and Forever Free covers you at $0. Up to 3 sources with a daily refresh is Basic at $19/month billed annually ($23 month to month). Four or more sources, or an hourly refresh, means Standard at $99/month annually. [👉 See all six plans and current prices](https://windsor.ai/pricing/?fpr=li-353182)

## All six Windsor.ai plans at a glance

Prices below are the current official rates, with annual billing shown first because that is the number most people compare.

| Plan | Price (annual · monthly) | Data sources · accounts | Destination tasks and refresh | Sign up |
| --- | --- | --- | --- | --- |
| Free | $0 · $0 | 10 · 15 during trial, then 1 · 1 | 5 tasks, daily | [ Choose plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Basic | $19 · $23 | 3 · 75 | 5 tasks, daily | [ Choose plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Standard | $99 · $118 | 7 · 75 | Unlimited tasks, daily or hourly | [ Choose plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Plus | $249 · $299 | 10 · 200 | Unlimited tasks, daily or hourly | [ Choose plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Professional | $499 · $598 | 14 · 500 | Unlimited, down to every 15 minutes | [ Choose plan](https://windsor.ai/pricing/?fpr=li-353182) |
| Enterprise | Custom quote | Up to 200 · up to 50,000 | Unlimited | [ Choose plan](https://windsor.ai/pricing/?fpr=li-353182) |

The parameters that decide the tier sit outside that table, so here they are separately.

| Plan | Users | Backfill | Data history | What else changes |
| --- | --- | --- | --- | --- |
| Free | 1 | Not available | 30 days | All 350+ connectors and every destination included |
| Basic | Unlimited | Available | Up to 10 years | Entry point for historical loads |
| Standard | Unlimited | Available | Up to 10 years | Most popular plan; adds hourly syncs |
| Plus | Unlimited | Available | Up to 10 years | Room for 10 platforms and 200 accounts |
| Professional | Unlimited | Available | Up to 10 years | Auto-add accounts, 15-minute refresh |
| Enterprise | Unlimited | Available | Up to 10 years | SSO, white-labeling, custom connectors, dedicated account manager, invoice payment |

Every paid tier includes the full connector library, Windsor MCP for querying data inside Claude or ChatGPT, external authentication links, and live chat support. No connector costs extra on any plan, including Free.

## What the trial actually covers, and the two things it doesn't

The trial capacity is generous for evaluation and tight for production. Ten data sources means ten different platform types (Google Ads counts as one, Facebook Ads as a second, and so on). Fifteen accounts is a running total across all of those platforms. A single Google Ads manager account holding 12 client accounts, plus one Facebook ad account and one GA4 property, already uses 14 of the 15 accounts while occupying only 3 of the 10 source slots. Accounts run out first for most advertising setups; source slots run out first for brands testing a wide channel mix.

Five destination tasks means five scheduled syncs, each writing one table to a destination like BigQuery, Snowflake, Google Sheets or Looker Studio. BI tools such as Looker Studio and Power BI pull through BI syncs, which are unlimited on every plan including Free, so reporting dashboards don't consume the task allowance. Warehouse loads do.

The exclusions are documented but easy to miss at signup:

- **Backfilling needs Basic.** Loading months or years of past data into a warehouse isn't part of the trial. Forever Free doesn't include it either.
- **Hourly scheduling needs Standard.** The trial refreshes daily. If your use case is intraday budget monitoring, the trial will not show you that workflow at all.

Neither restriction blocks the main thing a trial is good for, which is proving that a connector authenticates, returns the fields you need, and lands cleanly in your destination. [👉 Start the free 30-day trial without a card](https://windsor.ai/?fpr=li-353182)

## Day 31: what changes, what survives

Nothing is charged and nothing is shut down. The account moves to the Forever Free level: 1 user, 1 data source, 1 account, 5 destination tasks, 30 days of data history, permanently free. Compare that with the trial's 10 sources and 15 accounts and you can see the only real change is the source and account cap.

Data sources and accounts above the limit are paused, not deleted, and you can switch which ones stay active. That detail matters if you connect Google Ads, Meta and LinkedIn during the trial and then decide the Meta data is the one you want to keep flowing. You pick the survivor from the dashboard rather than reconnecting from scratch.

Destination tasks stay at 5 after the downgrade, so any warehouse or Sheets sync you built during the trial keeps its slot. What disappears is the ability to schedule a backfill, which was never available on Free to begin with.

The practical consequence: a trial account is not a small production account. If three or more platforms feed your reporting, day 31 is the point where the account becomes a demo unless you upgrade. Plan the decision for around day 25 rather than day 31.

## How to stretch the trial to six weeks

There is one documented extension mechanism, and it involves no coupon. Referring a friend adds two weeks of extra capacity to your account, and the friend gets two extra weeks as well.

1. Log in and click your email address on the main dashboard.
2. Select **Extend trial, refer friends!**
3. Copy the invite link and send it, or type your friend's email in the referral section and click **Send**.

Two referrals in a month would, on the documented terms, stack the extra capacity further, though the number of referrals accepted per account isn't stated publicly. Treat one referral as the reliable path to roughly six weeks of full trial capacity.

There are no discount codes or promo codes for Windsor.ai in circulation that I could verify. The only price reduction the company advertises is the annual billing discount, shown as "Save up to 17%" on the pricing page, and that applies to paid plans rather than the trial.

## Which plan will your account land on?

Windsor.ai counts two things: unique source types, and accounts summed across every source. Whichever limit you cross first sets the tier, so an agency with 4 platforms and 80 client accounts pays for the account overage, and a brand with 8 platforms and 8 accounts pays for the source overage.

| Setup | Sources · accounts | Plan it triggers | Annual price |
| --- | --- | --- | --- |
| Small business, 3 platforms, 3 accounts | 3 · 3 | Basic | $19/month |
| Ecommerce brand, 5 platforms, 5 accounts | 5 · 5 | Standard | $99/month |
| Agency, 4 platforms, 80 client accounts | 4 · 80 | Plus | $249/month |
| Brand adding TikTok, LinkedIn and Pinterest Ads | 8 · 8 | Plus | $249/month |

Three counting rules cause most of the surprises:

- **Google Ads manager accounts don't count, their children do.** Twenty client accounts under one MCC equal twenty accounts.
- **Organic social adds sources.** Facebook Pages and Instagram organic each occupy a source slot on top of the Facebook Ads connector. Instagram ads themselves run through the Facebook Ads connector and don't add a source.
- **Each selected Google Sheets tab counts as an account.** Google Business Profile locations count in blocks of 10, so 10 locations equal one account.

The price cliffs are worth memorising before you map out next year's channels. Basic and Standard share the same 75-account ceiling, so the 76th account jumps you from $99 to $249 regardless of how few platforms you run. Standard also caps at 7 sources, which makes the fourth platform the most expensive single addition in the lineup: Basic to Standard is $80 more per month for four extra source slots and hourly syncs. Everything else scales more gently, from Plus at 10 sources and 200 accounts up to Professional at 14 sources and 500 accounts.

One more number that shapes real usage: the API allows 600 requests per minute and 10,000 per day. Above either limit it returns a `429` with headers showing your remaining quota and reset time. Teams building custom reporting on top of the API should size around the daily figure, not the per-minute one.

## Four billing rules to read before you enter a card

**All sales are final.** Windsor.ai doesn't issue refunds, including for prepaid monthly fees. On annual billing, cancelling stops the next renewal but leaves the rest of the year unrefunded. If you are unsure between two tiers, start monthly and switch later.

**Subscriptions renew by default.** A monthly plan rebills on the same date each month until you cancel, whether or not you log in. There is no pause or freeze option. If you stop paying without cancelling, you may have to settle the missed months or start a new subscription to keep the same account.

**Upgrades and downgrades are prorated.** The official worked example: on the $23 monthly plan, upgrading to the $118 plan halfway through the cycle gives you $11.50 credit for the unused half of the old plan, charges $59.00 for the remaining half of the new one, and bills $47.50 immediately. The next invoice on the 1st is the full $118. Downgrades take effect at once, with the difference held as account credit: the same half-cycle move from $118 down to $23 leaves $47.50 on the balance, which pays the next $23 invoice and leaves $24.50.

**Payment is card only, except on Enterprise.** Invoices are available on Enterprise alone, and PayPal isn't accepted. Buy with the same email address you registered on the signup portal, otherwise the subscription and the account won't be linked automatically.

Yearly billing saves $48 on Basic, $228 on Standard, $600 on Plus and $1,188 on Professional compared with paying monthly for twelve months, which is where the "up to 17%" figure comes from. [👉 Compare the plans before you pick a billing cycle](https://windsor.ai/pricing/?fpr=li-353182)

## Questions people ask before signing up

**Do I need a credit card for the Windsor.ai 30 day free trial?**
No. The trial, the Forever Free plan and the signup flow don't ask for card details. A card is only entered when you buy a paid plan.

**Will I be charged automatically when the trial ends?**
No. The account downgrades to Forever Free and stays at $0. Billing starts only after you actively purchase a plan.

**How many sources and accounts can I connect during the trial?**
10 data sources and 15 accounts, spread across 5 destination tasks, with every connector and destination available. Data history is capped at 30 days.

**Can I backfill historical data or refresh hourly during the trial?**
Not on the trial. Backfilling starts at Basic and hourly scheduling starts at Standard. Both are available on every paid tier from those two points upward.

**Can I cancel, and will I get a refund?**
You can cancel at any time and the subscription stops renewing. Refunds aren't offered, so time a cancellation to your renewal date rather than mid-cycle.

**Is the free plan really free forever?**
Yes. After the trial it provides 1 data source, 1 account, 5 destination tasks and 30 days of history at no cost, with no card on file.

## Picking the tier in one line each

Stay on Forever Free if one platform feeds your reporting and 30 days of history is enough. Take Basic at $19/month annual when you need up to 3 platforms, backfills, and a daily refresh into a warehouse. Standard at $99/month annual is the right call the moment you need hourly data or a fourth platform. Plus at $249/month annual handles 8 to 10 platforms or an account count between 76 and 200, which is the band most agencies land in. Professional at $499/month annual covers 14 sources, 500 accounts and 15-minute freshness. Enterprise exists for SSO, white-labeling, custom connectors and invoice-based procurement.

Before you order, confirm two things. Use the same email you registered with on the signup portal, and remember that an annual plan is billed once, up front, with no refund if you leave early. If the tier is still a guess, buy monthly for one cycle and switch once your real account count is visible in the dashboard. [👉 Open the free trial and connect your first source](https://windsor.ai/?fpr=li-353182)
