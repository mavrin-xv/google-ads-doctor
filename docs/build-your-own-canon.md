# Build your own canon

The report parser, the checks and the order of work in this pack are the skeleton. The numbers and word lists inside the audit scripts are a shipped example. They fit a local service business that sells leads: a kill line at 3x target CPA, weekly flags tuned to an account with tens of conversions a week, five junk query classes written for a plumber, and name patterns that treat calls and forms as the sale. A shop or a SaaS account needs other values. Replace them with numbers taken from your own margin, your own account history and your own search terms.

Every slot lives in one JSON file. Copy `templates/ads-doctor.example.json` (it holds every shipped default), change what differs and pass it to any of the four audit scripts with `--config FILE`. A section or key you leave out keeps the built-in value. Order of precedence: command-line flag, then the config file, then the built-in default.

## What is baked in

| File | What it holds | Slot that overrides it |
|---|---|---|
| `ngrams.py`, `structure_audit.py`, `weekly_check.py` | target CPA (derived from the account when not given) | `target_cpa`, or `--target-cpa` |
| `skills/structure-audit/scripts/structure_audit.py` | S01 to S08 thresholds, smart bidding names, coverage bands (`STRUCTURE`) | `structure` |
| `skills/weekly-ads-check/scripts/weekly_check.py` | the levels behind TRACKING, SPEND_UP, CPA, VOLUME, BUDGET, LOW_DATA (`WEEKLY`) | `weekly` |
| `skills/search-terms-audit/scripts/ngrams.py` | junk query classes and stop words (`CLASSES`, `STOP`) | `search_terms.classes`, `search_terms.stop_words` |
| `skills/search-terms-audit/scripts/ngrams.py` | kill line, spend floor, waste share, word length | `search_terms.kill_multiple` and the keys next to it |
| `skills/conversion-cleanup/scripts/conversions_audit.py` | name patterns for non-sales, lead, purchase, local and GA4 actions | `conversions.non_sales`, `lead`, `purchase`, `local`, `ga4`, `healthy_status` |
| `skills/conversion-cleanup/scripts/conversions_audit.py` | primary action cap, owner count ratio, monthly conversion floor | `conversions.max_primary` and the keys next to it |
| `skills/search-terms-audit/references/decision-rules.md` | when a pattern has enough data, what each class usually means | edit the file |
| `skills/weekly-ads-check/references/weekly-routine.md` | the 15 minute routine | edit the file |
| `templates/lead-paths.md`, `templates/decisions-log.md` | lead path map and log layout for a lead business | edit your copy |

`negatives_check.py` holds only Google's list size limits. They are platform facts, so they have no slot.

## Recipe 1: target CPA and thresholds from your margin and history

Inputs: your average profit per sale before ad cost, your lead to sale rate over the last 50 or more leads, a campaign report for the last 90 days and 8 or more entries in your decisions log.

1. Break-even cost per lead is profit per sale times the lead to sale rate. A job that leaves 400 at a 30% close rate breaks even at 120 per lead.
2. Set `target_cpa` to the share of break-even you are willing to spend. Half is a common start. Write it in the config so the three scripts that judge spend against it (`ngrams.py`, `structure_audit.py`, `weekly_check.py`) use the same number.
3. Run `python3 skills/structure-audit/scripts/structure_audit.py --campaigns campaigns.csv --keywords keywords.csv --config my.json`. If S03 fails more than a third of your keywords, the target is below what the account can do today: fix tracking and search terms first and keep the target.
4. Set `structure.kill_multiple` and `search_terms.kill_multiple` from your click volume. With a conversion rate near 10%, 3x target is roughly 30 clicks with no lead. With a rate near 2%, the same 3x is weak proof: use 4 or 5.
5. Set the weekly levels from your own noise. Take 8 weeks of campaign reports and note the week to week change in spend and impressions for weeks you made no change. Put `weekly.spend_up` and `weekly.volume_drop` a little above the largest quiet-week swing.
6. An account under 10 conversions a week cannot use `weekly.tracking_min_prev_conv` of 2 across campaigns with one conversion each: run the check on 14 day periods with `--days 14` instead of lowering it.

Test: keep the last 4 weeks out of step 5. Run `python3 skills/weekly-ads-check/scripts/weekly_check.py curr.csv prev.csv --config my.json` on each. Every week where your decisions log records a real problem should carry a flag, and no more than one quiet week should.

## Recipe 2: your own query classes from a search terms export

Inputs: a search terms report for 90 days with 500 or more terms (see `skills/ads-data-pull/references/ui-exports.md`), and your brand words.

1. Run `python3 skills/search-terms-audit/scripts/ngrams.py search-terms.csv --brand <word> --config my.json --json > out.json` and read `top_waste` and the n-grams with verdict NEGATIVE.
2. Sort the wasteful words into groups by what the searcher wanted and name each group. Typical for a lead business: job seekers, do it yourself, product buyers, price hunters, researchers.
3. Write each group as one pattern under `search_terms.classes`, for example `"students": "\\b(course|courses|homework|pdf)\\b"`. The object replaces the shipped classes as a whole, so keep the shipped ones you still want. Order in the file is order in the report.
4. Delete any class whose words convert for you. The shipped `product` class is waste for a service and the main revenue for a shop.
5. Add words that carry no intent in your market to `search_terms.stop_words`. Remove a shipped stop word if it matters to you: "near" and "me" are stop words by default.
6. Set `search_terms.min_cost_share` lower when single terms rarely reach a quarter of target CPA in spend.

Test: hold out the most recent 30 days. Label 40 of its 0-conversion terms by hand as waste or keep, run the script on those 30 days, and compare. The classes should catch at least 30 of your waste labels and none of your keep labels. Then pass the candidates through `skills/negative-keywords/scripts/negatives_check.py` as usual.

## Recipe 3: conversion patterns for your account

Inputs: the conversion actions export (`skills/conversion-cleanup/references/export-columns.md`) and your filled `templates/lead-paths.md`.

1. List every action name in the export. Mark each one as a sale or lead, a step before it, or noise.
2. Put words that appear only in noise names into `conversions.non_sales`, and words that mark the real outcome into `conversions.lead` or `conversions.purchase`.
3. Set `conversions.max_primary` to the number of rows in your lead paths map.
4. Run `python3 skills/conversion-cleanup/scripts/conversions_audit.py conversion-actions.csv --owner-leads <count> --config my.json`.

Test: every action you marked as noise and that is primary should appear as a finding, and no action you marked as the real outcome should.

## Notes for e-commerce and SaaS

- E-commerce: replace target CPA thinking with a cost per order you can afford: average order margin times the share you spend on ads. Remove `product` and most of `cheap_free` from the classes, and add classes for used goods, manuals and competitor marketplaces. Put add to cart and begin checkout names in `conversions.non_sales`, keep `purchase` as the outcome, and set `conversions.max_primary` to 1. `--owner-leads` takes your order count from the shop backend.
- SaaS: the outcome is a trial or a demo, and sales arrive weeks later. Set `target_cpa` from trial to paid rate times first year margin. Add classes for login, support and free alternative queries; existing customers searching for the login page are the usual leak. Remove `sign.?up|signup` from `conversions.non_sales`, since a trial sign-up is the lead here. Raise `conversions.min_monthly_conversions` only if you bid on a deeper event such as a qualified demo.

## When to recalibrate

- Target CPA: when price, margin or close rate changes, and at least once a quarter.
- Kill line and weekly levels: after a change of bid strategy, and when two flags in a row turn out to be noise.
- Query classes: every quarter, and each time you launch a service, product or region.
- Conversion patterns: whenever someone adds or renames a conversion action.

The general method (collect, extract, write the slot, test on held-out samples, recalibrate) is described in the shared guide: https://github.com/mavrin-xv/agent-skill-packs/blob/main/docs/build-your-own-canon.md
