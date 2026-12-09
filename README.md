# KYC Onboarding Funnel Diagnostics

An end-to-end product analytics case study: measure where new users drop out of a fintech app's onboarding (signup → KYC → first transaction), identify the friction points behind the drop-offs, and size the opportunity from fixing them.

**Tech:** Python (Pandas, NumPy, Matplotlib) · SQL · Power BI

> [!NOTE]
> **Data disclosure:** real KYC data is confidential, so this project uses a **synthetic dataset** that I generated (500,000 signups, Jan-Jun 2026). Realistic behaviour and several friction points were built into the generator, and the analysis then works only from the resulting tables. The findings therefore demonstrate the *method*, not facts about any real company. Impact figures are modeled projections, not achieved results.

![Onboarding funnel](outputs/charts/01_funnel_overall.png)

## Business question

Only about one in four signups becomes an active user. Where do the rest leave, which users are most affected, and which fixes would recover the most activations?

## Funnel definition

```
Signup → KYC started → Documents submitted → KYC verified → First transaction
```

- **KYC (Know Your Customer):** the identity check required before a user can transact. Three routes: Aadhaar OTP (automated), PAN + selfie (manual review) or video KYC (manual, scheduled).
- **Activation:** first *successful* transaction with a positive amount, within 30 days of signup and after KYC verification.
- **Verified:** any KYC attempt ended in `verified` (a user can be rejected once and verified on retry).
- **Wait time:** hours from document submission to the verification decision.

## Headline results

498,576 valid users analysed (500,000 raw rows minus 1,424 internal test accounts).

| Stage | Users | Step conversion | Users lost |
|---|---:|---:|---:|
| Signed up | 498,576 | - | - |
| KYC started | 371,545 | 74.5% | 127,031 |
| Documents submitted | 263,004 | 70.8% | 108,541 |
| KYC verified | 235,067 | 89.4% | 27,937 |
| Activated | 130,569 | 55.5% | 104,498 |

**Overall activation: 26.2%.** Value of +1 percentage point at each step, in extra activated users: KYC start +1,752 · document submit +1,845 · verification +1,461 · verified-to-first-transaction +2,351.

## Friction points identified

These are associations found in the data, supported by cohort comparisons and (where noted) controls, not randomised experiments.

| # | Friction point | Evidence |
|---|---|---|
| 1 | **Slow verification** | Activation by wait time: <1h **63.2%** (n=124,373), 1-6h 57.7% (n=46,732), 6-24h 45.9% (n=36,913), 1-3 days 33.0% (n=19,094), >3 days **22.1%** (n=7,725). The gap holds within each document type, e.g. PAN + selfie verified in ≤6h 57.4% (n=35,990) vs >24h 32.6% (n=6,866) |
| 2 | **Android v4.2.0 release** | Among 34,629 Android users on v4.2.0 who started KYC, selfie/video submit rate was **34.0% vs 64.3%** on other Android versions; iOS/web unaffected. Cliff on 16 Mar, recovery after v4.2.1 on 13 Apr |
| 3 | **Low-end Android capture** | 143,666 signups. Submit rate 64.3% vs 72.1% on mid/high Android; first-attempt rejection 21.0% vs 14.1%, driven by blurry images |
| 4 | **Name-mismatch rejections** | 41.3% of all first-attempt rejections; only 25.6% eventually verify vs 38.5% for other reasons |
| 5 | **Channel quality** | Signup-to-activation: referral **32.7%** vs paid social **21.1%**. Gap sits at KYC start and post-verification activation, not verification pass rate |

![Submit rate by week](outputs/charts/03_submit_rate_weekly_android_bug.png)
![Verification time](outputs/charts/04_verification_time.png)

## Recommendations and modeled opportunity

| Action | Targets | Modeled impact (activations) |
|---|---|---:|
| Verification SLAs (6h PAN + selfie, 24h video), weekend reviewer cover, backlog alerts | #1 | up to ~5,900 |
| Better capture on low-end Android (blur check, lighter compression) | #3 | up to ~5,900 |
| Name-match pre-check with guided correction | #4 | up to ~1,200 |
| Staged rollout halts and step-conversion alerts by app version | #2 | avoids repeat of ~2,800 loss |
| Post-verification nudge / first-transaction reward (A/B test) | activation step | each +1pp ≈ 2,350 |

**Combined for the first three: up to ~13K extra activations (+10% relative), taking activation from 26.2% to about 28.8% (+2.6 percentage points).** These are scenario estimates that assume the gap to a benchmark group can be closed; the levers overlap, so treat the total as an upper bound. Any speed-up to KYC must be tracked against fraud and false-approval guardrail metrics.

Full write-up: [`docs/RCA_and_Recommendations.md`](docs/RCA_and_Recommendations.md)

## Dashboard

A Power BI dashboard (funnel overview, drop-off by segment, verification speed and rejections, trends and incidents) is built from `data/processed/funnel_users.parquet`. Data model, DAX measures and page layouts are documented in [`docs/PowerBI_build_guide.md`](docs/PowerBI_build_guide.md).

<!-- Add screenshots after building the dashboard, then remove this comment:
![Dashboard overview](docs/images/dashboard_overview.png)
-->

## Methodology

1. **Generate data** (`scripts/01_generate_data.py`): three raw tables (users, KYC attempts, transactions) with realistic mess: duplicate rows, inconsistent labels ("Paid Social" vs "paid_social"), missing values, internal test accounts, orphan rows, clock-skewed timestamps and failed transactions. Seeded, so results are reproducible.
2. **Clean and map the funnel** (`scripts/02_clean_and_funnel.py`): clean each table, log every fix to `outputs/tables/data_quality_log.csv`, then build one row per user with a 0/1 flag per stage, time metrics and a final-stage label. Integrity checks assert the funnel is monotonic.
3. **Reproduce in SQL** (`sql/funnel_stages.sql`): the same funnel, channel breakdown and wait-time analysis in SQL (SQLite syntax, MySQL notes included). Stage counts match the Pandas output exactly.
4. **Analyse** (`scripts/03_analysis.py`): step conversion by channel, device, city, age and document type; wait time vs activation; rejection reasons; scenario sizing; charts and tables.
5. **Report**: root cause write-up and Power BI dashboard.

## Repository structure

```
scripts/   01_generate_data.py   02_clean_and_funnel.py   03_analysis.py
sql/       funnel_stages.sql
data/      raw/ (generated, git-ignored)   processed/funnel_users.parquet
outputs/   charts/   tables/
docs/      RCA_and_Recommendations.md   PowerBI_build_guide.md
```

## Run it

```bash
pip install -r requirements.txt
python scripts/01_generate_data.py      # ~108 MB of raw CSVs in data/raw (seeded)
python scripts/02_clean_and_funnel.py   # data/processed/funnel_users.parquet + data quality log
python scripts/03_analysis.py           # tables, charts, key_findings.json
```

## Key columns in `funnel_users`

| Column | Meaning |
|---|---|
| `user_id`, `signup_ts`, `signup_week`, `signup_month` | identity and cohort fields |
| `acquisition_channel`, `device_os`, `device_tier`, `device_segment`, `app_version`, `city_tier`, `age_group` | segmentation attributes |
| `doc_type` | KYC route (`aadhaar_otp`, `pan_selfie`, `video_kyc`) |
| `reached_kyc_start`, `reached_submit`, `reached_verified`, `reached_first_txn` | 0/1 stage flags |
| `hours_submit_to_verified`, `verification_wait_bucket` | wait time and its bucket |
| `rejected_first_attempt`, `attempt1_rejection_reason`, `n_kyc_attempts` | rejection and retry behaviour |
| `final_stage` | where each user ended (one label per user) |

## Limitations

- **Synthetic data:** friction points were built into the generator, so this shows analytical method rather than discovery of real-world facts.
- **Observational analysis:** wait time vs activation is a correlation (controlled by document type); a real team would validate with experiments, such as prioritising a random sample of the review queue.
- **Modeled sizing:** impact estimates assume benchmark-level performance is achievable and are upper bounds.
- **Missing real-world inputs:** acquisition cost by channel, reviewer capacity, device-level camera error logs and fraud outcomes.
