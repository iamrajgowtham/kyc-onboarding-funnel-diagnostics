# Customer Onboarding Funnel: Root Cause Analysis & Recommendations

**Scope:** 498,576 valid signups, 1 Jan - 30 Jun 2026 (500,000 raw; 1,424 internal test accounts removed). Activation window: first successful transaction within 30 days of signup.
**Data note:** the dataset is simulated (see README). Findings show *how* I would diagnose a real funnel; the specific numbers belong to the simulation.

---

## 1. Headline

Only **26.2%** of signups become active users (130,569 of 498,576). The funnel leaks at every stage, but not equally:

| Stage | Users | Step conversion | Users lost |
|---|---:|---:|---:|
| Signed up | 498,576 | - | - |
| KYC started | 371,545 | 74.5% | 127,031 |
| Documents submitted | 263,004 | 70.8% | 108,541 |
| KYC verified | 235,067 | 89.4% | 27,937 |
| Activated (first txn <= 30 days) | 130,569 | 55.5% | 104,498 |

Two things stand out:

1. **Nearly half of all signups (47%) never submit a document.** 25.5% never start KYC, a further 21.8% start and abandon before submitting.
2. **Verification itself is not the main problem (89.4% pass), but how long it takes is.** 104,498 users (21%) complete KYC and never transact, and waiting is the strongest predictor of who they are.

Sensitivity check, value of **+1 percentage point** at each step (in extra activated users): KYC start +1,752; document submit +1,845; verification +1,461; **verified-to-first-transaction +2,351**. The last step is the highest-leverage place to improve per point gained.

---

## 2. Root causes

### RC1. Slow manual verification is killing activation
- Median decision time: Aadhaar OTP **0.3 h**, PAN + selfie **5.1 h**, video KYC **32.6 h** (90th percentile 112 h).
- Activation by wait time (submit to verified): **<1 h 63%**, 1-6 h 58%, 6-24 h 46%, 1-3 days 33%, **>3 days 22%**.
- The pattern holds *within* each document type (so it is not just "video KYC users are different"): video KYC users verified inside 24 h activate at 45.7% vs 28.6% for those who waited longer; PAN + selfie users inside 6 h activate at 57.3% vs 45.1% beyond.
- Weekend submissions wait longer: median manual-review decision **10.9 h vs 6.2 h** on weekdays. In the week of **4-10 May** the median hit **18.2 h** vs ~5.9 h on a normal weekday (a review backlog).
- Only 11.4% of verified users waited more than 24 h, but they activate at less than half the rate of the fastest group.

### RC2. Android release v4.2.0 broke the selfie/video step
- 34,629 Android users on v4.2.0 started KYC. For selfie/video KYC their submit rate was **34.0% vs 64.3%** on other Android versions. Aadhaar OTP dipped only slightly (71.2% vs 76.8%), consistent with a camera/permission fault. iOS and web were unaffected.
- The weekly chart shows a cliff on 16 March and a full recovery after the fix (4.2.1) on 13 April: **about four weeks** of impact.
- Estimated cost: ~5,800 lost document submissions and **~2,800 lost activations** (roughly 2% of all activations). Small in total, but entirely avoidable, and it took four weeks to notice and fix.

### RC3. Low-end Android phones struggle with photo-based KYC
- Low-end Android is 28.8% of signups (143,666 users).
- Document submit rate: **64.3% vs 72.1%** for mid/high-end Android.
- First-attempt rejection rate: **21.0% vs 14.1%**. For selfie/video KYC, blurry images are **47%** of their rejections vs 29% for other devices.
- Estimated recoverable: ~4,100 activations from closing the submit-rate gap plus ~1,800 from closing the rejection gap.

### RC4. Name-mismatch rejections are rarely recovered
- First-attempt rejection rate is 15.9%. Reasons: **name mismatch 41.3%**, OTP failure 29.9%, blurry image 14.8%, face mismatch 8.4%, expired document 5.6%.
- Name-mismatch users retry far less (**37.4% vs ~56%**) and are recovered far less (**25.6% vs 38.5%**). Matching the other reasons' recovery rate is worth ~1,200 activations.

### RC5. Traffic quality differs by channel, and the gap is in intent, not in KYC
- Signup-to-activation: **referral 32.7%**, organic 28.4%, Google Ads 25.9%, affiliate 25.3%, influencer 23.1%, **paid social 21.1%**.
- Submit rate (~70.5-71.1%) and verification pass rate (~89%) are the same across channels. Channels differ at **KYC start** (paid social 68.2% vs referral 81.4%) and at **first transaction after verification** (48.9% vs 63.3%).
- Paid social supplies 25.0% of signups but only 20.1% of activations; referral supplies 14.9% of signups and 18.6% of activations.

### RC6. Older users and smaller cities see more friction
- Tier-3 cities convert at 22.6% (Tier-1: 28.5%); users aged 45+ at 21.8% (18-24: 27.5%). The 45+ group both starts KYC less often (69.0%) and fails verification more often (pass rate 85.4% vs ~90%).

---

## 3. Recommendations (ranked by estimated impact and effort)

| # | Action | Targets | Est. impact (activated users) | Effort |
|---|---|---|---:|---|
| 1 | Set verification SLAs (6 h PAN + selfie, 24 h video), add weekend reviewer cover and backlog alerting; offer limited wallet access (e.g. low-value transfers) while review is pending, subject to compliance sign-off | RC1 | **~+5,900** (3,300 PAN + selfie, 2,600 video) | Medium |
| 2 | Improve capture on low-end Android: lighter image compression, live blur/lighting check before upload, Aadhaar OTP as the default path where possible | RC3 | **~+5,900** | Medium |
| 3 | Release safeguards: staged rollout with automatic halt, and alerts on step conversion by app version (a 30-point drop should page someone within a day, not a month) | RC2 | avoids repeat of ~2,800 loss | Low |
| 4 | Name-match pre-check before submission, with guided correction ("name on PAN differs from your profile") | RC4 | **~+1,200** | Low-Medium |
| 5 | Post-verification activation journey: nudge and first-transaction reward within 24 h; A/B test the reward on paid social and influencer traffic | Verified-to-txn step (+2,351 per point) | test; each +1pp = ~2,350 | Low |
| 6 | Prompt KYC in-session, with reminders at 1 h and 24 h. 81% of users who ever start KYC do so within an hour of signup, so late starters are rare | KYC start step (+1,752 per point) | test; each +1pp = ~1,750 | Low |
| 7 | Rebalance acquisition spend toward referral and organic; require paid social to hit an activation (not signup) CAC target | RC5 | needs spend data | Medium |

**Combined opportunity (1 + 2 + 4):** about **+13,000 activations (+10%)**, lifting overall conversion from 26.2% to roughly 28.8%. Levers overlap (a low-end Android user can be affected by both RC1 and RC3), so treat this as an upper bound.

---

## 4. Caveats and next steps

- **Correlation is not proof of cause.** In real data, users who wait longer may also be lower-intent. The within-document-type comparison helps, but the proper test is an experiment (e.g. prioritise a random sample of the review queue and compare activation).
- **Speed must not weaken compliance or fraud controls.** Track false-approval and fraud rates as guardrail metrics for any change to KYC.
- **Sizing is scenario-based:** it assumes the gap to the benchmark group can be closed. Realistic targets would be a fraction of the figures above.
- **Missing inputs to request from a real business:** acquisition cost by channel, reviewer capacity by weekday, device-level camera error logs, fraud outcomes.
