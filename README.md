![google-ads-doctor](assets/banner.png)

# google-ads-doctor

**Find where Google Ads money leaks and fix it in the right order: conversion tracking, search terms, negatives, structure, then a weekly check that keeps it fixed.**

The account says 90 conversions and the business got 30 leads, a third of the spend goes to "jobs" and "how to" searches, and one negative added last spring quietly blocks your best keyword.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20%7C%20any%20SKILL.md%20agent-black)
![Python](https://img.shields.io/badge/scripts-Python%203.8%2B%20stdlib-green)

![Example output](assets/example.png)

```bash
git clone https://github.com/mavrin-xv/google-ads-doctor && cd google-ads-doctor
./install.sh  # or: ./install.sh --project
```

<!-- install-notes:start -->
Other ways in: as a Claude Code plugin, run `/plugin marketplace add mavrin-xv/google-ads-doctor` and then `/plugin install google-ads-doctor@google-ads-doctor`. For Codex or another agent that reads `SKILL.md`, copy the folders under `skills/` into its skills directory. On Windows, run `install.sh` from Git Bash or WSL and type `py -3` where these docs say `python3`.
<!-- install-notes:end -->

Then download your reports and say "audit my Google Ads".

## For agents: start here

Needs Python 3.8+ (standard library only) and report files from the owner's Google Ads account. UI downloads are enough. The API path is optional and needs the `GOOGLE_ADS_*` variables in `skills/ads-data-pull/references/api-setup.md`; without them `gaql_pull.py` says which ones are missing and stops. No paid services, and nothing writes to the account.

1. Install (above) and keep the clone: `templates/`, `docs/` and `examples/` are not copied into the skills folder. Paths inside a `SKILL.md` are relative to that skill's folder, so call scripts by full path, for example `python3 ~/.claude/skills/conversion-cleanup/scripts/conversions_audit.py`.
2. Prove it works offline: run the Quick start commands from the clone. `conversions_audit.py`, `structure_audit.py` and `weekly_check.py` exit 1 on the example on purpose, because it has planted problems.
3. Read `skills/ads-data-pull/SKILL.md` to get the reports, then `skills/conversion-cleanup/SKILL.md`. Keep the order in How it works: tracking first, then search terms, negatives, structure, weekly.
4. Ask the owner: how leads arrive (calls, forms, bookings, trials, purchases), their own lead count for the last 30 days, target CPA or the margin to derive it, brand and competitor words, and who makes changes in the account.
5. Fill the slots for their account, not the shipped plumber example: copy `templates/ads-doctor.example.json`, set `target_cpa` and the word lists, and pass it with `--config`; fill `templates/lead-paths.md` and start a `decisions.md` from `templates/decisions-log.md`. The defaults fit a local service business; tell the owner so, and use [docs/build-your-own-canon.md](docs/build-your-own-canon.md) (it has notes for shops and SaaS) to replace them.

---

## What it solves

| Pain | Fix in this repo |
|---|---|
| Ads reports far more conversions than the business has leads | `conversions_audit.py` finds duplicates (Ads tag plus GA4 import), careers forms set primary, leads counted Every, directions clicks counted as leads |
| Waste is spread over thousands of cheap search terms | `ngrams.py` groups terms by the words they share and ranks the patterns that never convert |
| A negative keyword blocks buyers and nobody notices | `negatives_check.py` tests every negative against converting terms and your own keywords before upload |
| "Should we raise the budget?" | Structure check S06 separates budget-limited from rank-limited campaigns |
| Broad match burning money on manual bidding | S02 flags broad keywords in campaigns without conversion-based bidding |
| Conversions drop to 0 and bids get changed first | The weekly check raises TRACKING before CPA, so the tag gets tested first |
| Nobody remembers why a change was made | Every weekly run appends a dated entry with Decision, Why and Check again on |

## What's inside

| Skill | What it does | Say |
|---|---|---|
| `ads-data-pull` | Gets the reports: UI download steps, or a read-only API pull with GAQL | "export my Google Ads data", "pull search terms from the API" |
| `conversion-cleanup` | Ten checks on conversion actions so bidding optimises for real leads | "conversions look too high", "which conversions should be primary" |
| `search-terms-audit` | N-gram waste mining with verdicts, intent classes and a candidates file | "where is my ad money going", "mine my search terms" |
| `negative-keywords` | Simulates negative matching, flags harmful negatives, writes an upload file | "check these negatives", "did a negative block my leads" |
| `structure-audit` | Ten structure checks with pass, fail, warn or unknown and evidence coverage | "audit my account", "should I raise the budget" |
| `weekly-ads-check` | Week over week flags in action order plus a decisions log | "weekly ads check", "what changed this week" |

Also: `examples/northwind-plumbing/` (an invented account with planted problems), `templates/` (decisions log, lead paths map), `docs/how-it-works.md`.

## Quick start

```bash
E=examples/northwind-plumbing
python3 skills/conversion-cleanup/scripts/conversions_audit.py $E/conversion-actions.csv --owner-leads 34
python3 skills/search-terms-audit/scripts/ngrams.py $E/search-terms.csv --target-cpa 60 --csv candidates.csv
python3 skills/negative-keywords/scripts/negatives_check.py candidates.csv --terms $E/search-terms.csv --keywords $E/keywords.csv
python3 skills/structure-audit/scripts/structure_audit.py --campaigns $E/campaigns-month.csv --keywords $E/keywords.csv --target-cpa 60
python3 skills/weekly-ads-check/scripts/weekly_check.py $E/campaigns-week-curr.csv $E/campaigns-week-prev.csv --target-cpa 60
```

On your own account, replace the example files with your downloads. The scripts read UI CSV and TSV files (including UTF-16, title rows and totals) and the API CSVs from `gaql_pull.py`.

## How it works

```text
reports (UI CSV or gaql_pull.py) ─► adsreport.py: maps column names, parses numbers
                                      │
 1 conversion-cleanup ─► is the conversion count true?  (every CPA below depends on it)
 2 search-terms-audit ─► which word patterns cost money and never convert
 3 negative-keywords  ─► which negatives are safe; HARMFUL ones never reach the upload file
 4 structure-audit    ─► where setup loses money: bidding, kill rule, budget vs rank
 5 weekly-ads-check   ─► flags every week ─► decisions.md
```

Order matters. Search term and structure verdicts use CPA, and CPA is only as true as the conversion count, so tracking comes first. Every script proposes; the account owner approves and makes each change. Nothing here writes to Google Ads.

## Make it yours

The thresholds, the junk query classes and the conversion name patterns ship as an example for a local service business. Copy `templates/ads-doctor.example.json`, put in your own target CPA, kill line and word lists, and pass it to the audit scripts with `--config`. [docs/build-your-own-canon.md](docs/build-your-own-canon.md) shows how to get those values from your margin, your account history and a search terms export, with notes for e-commerce and SaaS.



## Configure

| Setting | Where | Default |
|---|---|---|
| Target CPA | `--target-cpa` on `ngrams.py`, `structure_audit.py` and `weekly_check.py`, or `target_cpa` in the config | account CPA when not given (weaker, the report says so) |
| Brand and competitor words | `ngrams.py --brand --competitors` | none |
| Kill line | `ngrams.py --kill-multiple`, S03 in `structure_audit.py` | 3x target CPA |
| Thresholds, query classes, conversion patterns | `--config FILE`, start from `templates/ads-doctor.example.json` | built-in defaults |
| Report period | `--days` | 30 (audits), 7 (weekly) |
| API credentials | environment variables, see `skills/ads-data-pull/references/api-setup.md` | none; the API path is optional |
| API version | `GOOGLE_ADS_API_VERSION` | v26 |

## Honest limits

- Search terms that Google hides for privacy are not in the report, so the audit covers the visible part of spend only.
- Performance Max is mostly out of scope: no keywords, search term insights come as categories.
- Negative matching is simulated from Google's documented rules. It cannot see searches that have not happened yet.
- Thresholds (3x CPA kill line, 15% lost budget share, about 15 to 30 conversions a month before smart bidding) are practitioner rules, not Google limits.
- The Editor upload file's column names differ between Editor versions; map them on import.
- Tested: every script on the invented example data, UTF-16 and API-shaped CSVs, and `gaql_pull.py` against a local mock of the search endpoint. Not tested by us: a real Google Ads API call, a real Editor import, accounts in UI languages other than English.
- Tested with Claude Code. Other agents that read SKILL.md files should work; not tested.

## Credits

- https://github.com/boringmarketer/boring-marketing-skills (MIT, Copyright (c) 2026 Boring Marketing, LLC): adapted the judge-after-2x-CPA rule, the 3-day minimum, slow scaling steps, one-campaign-on-small-budgets and the biddable-goal trap in the API. Rewritten, no text copied.
- https://github.com/AgriciDaniel/claude-ads: the idea of checks with pass, fail and unknown states plus an evidence coverage score.
- https://github.com/themattberman/google-ads-copilot: n-gram based search term mining as the first waste lens.
- https://github.com/googleads/google-ads-mcp and https://github.com/cohnen/mcp-google-ads: read-only GAQL access patterns.
- Google Ads Help, "About negative keywords" and the conversion action and impression share articles, for matching rules and column meanings.

## Contributing

See `CONTRIBUTING.md`. Coding agents should read `AGENTS.md` first.

<!-- author:start -->
## Author

Built and maintained by [Artem Mavrin](https://github.com/mavrin-xv). This repo is one of a set of agent skill packs for marketing and operations work. Each one installs on its own; the full list is in [agent-skill-packs](https://github.com/mavrin-xv/agent-skill-packs). If a pack saved you an afternoon, a star helps other people find it.
<!-- author:end -->

## License

MIT, see `LICENSE`.
