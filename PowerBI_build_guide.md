# Power BI Dashboard: Build Guide (about 4-6 hours)

I cannot produce a `.pbix` file for you, so this guide gives you everything needed to build it in Power BI Desktop in one sitting: data model, DAX, and the exact visuals for each page. Building it yourself also means you can explain every number in an interview.

## 0. Check numbers (your dashboard must match these)

| Card | Expected |
|---|---:|
| Signups | 498,576 |
| KYC Started | 371,545 |
| KYC Submitted | 263,004 |
| KYC Verified | 235,067 |
| Activated Users | 130,569 |
| Overall Conversion % | 26.2% |

If a number is off, the usual cause is a wrong data type or a leftover filter.

## 1. Load data

1. **Home > Get data > Parquet** > `data/processed/funnel_users.parquet` (or Text/CSV with `funnel_users.csv`). Name the table `funnel_users`.
2. In Power Query, set types: `signup_date`, `signup_week` = **Date**; `signup_ts`, `kyc_start_ts`, `submit_ts_attempt1`, `verified_ts`, `first_txn_ts` = **Date/Time**; the `reached_*`, `rejected_first_attempt`, `signup_weekend` columns = **Whole number**; `hours_*` and `days_*` = **Decimal number**.
3. Remove columns you will not use (`first_txn_amount`, `total_txns`) if the file feels heavy. It is 498,576 rows, which Power BI handles easily.

## 2. Data model

- `funnel_users`: one row per user (fact table).
- `Stages`: **Enter data** table with two columns, `Order` (1-5) and `Stage` ("Signed up", "KYC started", "Documents submitted", "KYC verified", "Activated"). Keep it **disconnected** (no relationship). Select `Stage` > Column tools > **Sort by column > Order**.
- Optional `dim_date` for time intelligence: `dim_date = CALENDAR(DATE(2026,1,1), DATE(2026,7,31))`, related to `funnel_users[signup_date]` (many-to-one).

## 3. DAX measures (create a `_Measures` table to hold them)

```DAX
Signups            = COUNTROWS ( funnel_users )
KYC Started        = SUM ( funnel_users[reached_kyc_start] )
KYC Submitted      = SUM ( funnel_users[reached_submit] )
KYC Verified       = SUM ( funnel_users[reached_verified] )
Activated Users    = SUM ( funnel_users[reached_first_txn] )

Start Rate %       = DIVIDE ( [KYC Started],   [Signups] )
Submit Rate %      = DIVIDE ( [KYC Submitted], [KYC Started] )
Verify Rate %      = DIVIDE ( [KYC Verified],  [KYC Submitted] )
Activation Rate %  = DIVIDE ( [Activated Users], [KYC Verified] )
Overall Conversion % = DIVIDE ( [Activated Users], [Signups] )

Median KYC Wait (hrs) = MEDIAN ( funnel_users[hours_submit_to_verified] )
First-Attempt Rejection % =
    DIVIDE ( SUM ( funnel_users[rejected_first_attempt] ), [KYC Submitted] )
Verified Within 6h % =
    DIVIDE (
        CALCULATE ( [KYC Verified], funnel_users[hours_submit_to_verified] <= 6 ),
        [KYC Verified]
    )

-- Funnel visual (uses the disconnected Stages table)
Stage Users =
SWITCH ( SELECTEDVALUE ( Stages[Order] ),
    1, [Signups], 2, [KYC Started], 3, [KYC Submitted], 4, [KYC Verified], 5, [Activated Users] )

Prev Stage Users =
SWITCH ( SELECTEDVALUE ( Stages[Order] ),
    2, [Signups], 3, [KYC Started], 4, [KYC Submitted], 5, [KYC Verified] )

Step Conversion % =
IF ( SELECTEDVALUE ( Stages[Order] ) = 1, 1, DIVIDE ( [Stage Users], [Prev Stage Users] ) )

Users Lost =
IF ( SELECTEDVALUE ( Stages[Order] ) = 1, BLANK (), [Prev Stage Users] - [Stage Users] )
```

Format the `%` measures as percentage with 1 decimal.

## 4. Pages

Use one colour for "good" (blue), one for "problem" (red), grey for context. Write each visual title as the *insight*, for example "Paid social converts 11 points below referral", not "Conversion by channel".

### Page 1: Funnel Overview
- **Cards:** Signups, Activated Users, Overall Conversion %, Median KYC Wait (hrs).
- **Funnel chart:** Category = `Stages[Stage]`, Values = `[Stage Users]`.
- **Table** (from `Stages`): Stage, Stage Users, Step Conversion %, Users Lost. Add data bars to Users Lost.
- **Line chart:** Axis = `signup_week`, Values = `[Overall Conversion %]`.
- **Slicers:** `signup_month`, `acquisition_channel`, `device_segment`.

### Page 2: Where and Who Drops Off
- **Matrix:** Rows = `acquisition_channel`; Values = Start Rate %, Submit Rate %, Verify Rate %, Activation Rate %, Overall Conversion %. Apply conditional formatting (colour scale per column). Duplicate this matrix for `device_segment`, `city_tier`, `age_group` using a **field parameter** or small multiples/bookmarks.
- **Bar chart:** `doc_type` vs Submit Rate % (video KYC is the weak spot).
- **Decomposition tree:** Analyse = `[Activated Users]`; Explain by = `acquisition_channel`, `device_segment`, `city_tier`, `age_group`, `doc_type`.

### Page 3: Verification Speed and Rejections
- **Clustered bar:** Axis = `doc_type`, Values = `[Median KYC Wait (hrs)]`.
- **Column chart:** Axis = `verification_wait_bucket`, Values = `[Activation Rate %]` (should step down from about 63% to about 22%).
- **Stacked column:** Axis = `device_segment`, Legend = `attempt1_rejection_reason`, Values = `[KYC Submitted]` filtered to rejected users (`rejected_first_attempt = 1`), set to 100% stacked.
- **Column chart:** Axis = `submit_weekend` (0/1), Values = `[Median KYC Wait (hrs)]`, filtered to `manual_review_doc = 1`.

### Page 4: Trends and Incidents
- **Line chart:** Axis = `signup_week`, Legend = `device_os`, Values = `[Submit Rate %]`, visual-level filter `doc_type` is not `aadhaar_otp`. Android drops sharply between 16 Mar and 12 Apr. Add a text box annotation: "Android v4.2.0 live: camera step broken".
- **Table:** `app_version` vs Started, Submitted, Submit Rate % (filter `device_os = android`).
- **Line chart:** weekly `[Median KYC Wait (hrs)]` with filter `manual_review_doc = 1`. Spike in the week of 4 May.

### Page 5: Recommendations (text page)
Three text boxes: *What is wrong* (top 3 root causes), *What to do* (top 3 recommendations with sized impact), *How we will know* (metrics and guardrails). Copy from `docs/RCA_and_Recommendations.md`.

## 5. Finishing touches
- Sync the slicers across pages (View > Sync slicers).
- Set a consistent theme and font; align and size visuals on a grid.
- Add tooltips showing the step conversion on the funnel chart.
- Hide `Stages` helper columns and unused fields; test with every slicer combination for blanks.
- **Export a PDF and 3-4 screenshots** to add to your GitHub repo. A `.pbix` file cannot be previewed on GitHub.
