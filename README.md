# Partner Identification, Evaluation and Performance Model

An Excel + Power BI prototype for finding, scoring and tracking channel partners for a B2B software company that sells to small and medium businesses across Karnataka.

> **All data in this repository is fictional.** Partner names, customers, amounts and dates were invented for the prototype. No real company data is included.

*MBA (Business Analytics) project, Jain CMS, Bengaluru.*

---

## 1. Business problem

A software company that sells through local partners needs answers to three questions:

1. **Identify:** which prospective partners are worth onboarding?
2. **Evaluate:** how do we compare candidates fairly and consistently?
3. **Manage:** once onboarded, which partners are active, converting customers and meeting targets?

## 2. What I built

| Component | Purpose |
|---|---|
| Excel workbook | Partner master, evaluation scores, daily activity log, customer conversion tracker, with lookups and data-quality checks |
| Microsoft Form (design) | Lets partners log visits, calls and demos |
| Power BI dashboard | Management view of partner performance, geography and the sales funnel |

### Excel workbook
- **Partner_Master:** one row per partner, with division, district, status and monthly target.
- **Partner_Evaluation:** interview scores on 7 criteria (0-10), weighted into a score out of 100.
- **Activity_Tracker:** every visit, call and demo, with follow-up status.
- **Conversion_Tracker:** each customer's journey (Prospect, Demo Done, On Trial, Subscribed, Rejected), amount and rejection reason.
- Dependent dropdowns (Division, then District), data validation, and check columns that flag missing or inconsistent entries.

### Evaluation model
Each candidate is scored 0-10 on seven criteria. The final score is:

`Final score = Σ (criterion score × weight) × 10`

| Criterion weights | 20% / 18% / 15% / 15% / 12% / 12% / 8% |
|---|---|

Scores map to bands: 90-100, 80-89.9, 70-79.9, 60-69.9, 50-59.9, and below 50 (not recommended).

### Power BI dashboard
- **Management Summary:** KPI cards, monthly trends, revenue and conversion.
- **Partner Performance:** per-partner table with conditional formatting, target achievement, scatter and gauge visuals.
- **Division & Districts:** geographic coverage and performance.
- **Sales Funnel:** Prospect to Demo to Trial to Subscribed, plus rejection reasons.
- **Checks:** reconciliation page that compares dashboard totals with the source data.

## 3. Key measures (DAX)

18 measures. Examples:

```DAX
Conversion Rate = DIVIDE([Subscriptions Signed], [Unique Prospects])

Revenue =
CALCULATE(
    SUM(tblConversion[Subscription Amount]),
    tblConversion[Pipeline Status] = "Subscribed"
)

Target Achievement =
IF(
    ISBLANK([Total Interactions]) && ISBLANK([Subscriptions Signed]),
    BLANK(),
    DIVIDE(COALESCE([Subscriptions Signed], 0), [Monthly Target Total])
)
```

The full list is in [`measures.md`](measures.md).

## 4. Data model

- Tables: partners, evaluations, activity, conversion, districts, calendar.
- One-directional many-to-one relationships from the fact tables to partners and the calendar.
- A disconnected helper table (`Funnel Stages`) drives the funnel with `SWITCH` and `SELECTEDVALUE`.

## 5. Sample results (fictional data)

| Metric | Value |
|---|---|
| Partners / Active | 12 / 11 |
| Customers in pipeline | 40 |
| Interactions logged | 190 (104 visits, 86 calls) |
| Subscriptions signed | 19 |
| Conversion rate | 47.5% |
| Follow-up completion | 91.8% |

Every figure was checked against hand calculations on the source sheets.

## 6. Screenshots

![Management Summary](screenshots/management_summary.png)
![Partner Performance](screenshots/partner_performance.png)
![Division and Districts](screenshots/division_districts.png)
![Sales Funnel](screenshots/sales_funnel.png)

## 7. How to open the files

1. Download the workbook and the `.pbix` file into the same folder.
2. Open the `.pbix` in Power BI Desktop.
3. If asked, go to **Transform data → Data source settings → Change Source** and point it to your copy of the workbook.
4. Click **Refresh**.

## 8. Limitations and next steps

- Excel suits a pilot, not hundreds of partners. At that scale the data should live in a database with a proper partner-ID system, and the dashboard should read from it.
- Monthly targets and "revenue" definitions are placeholders and need business input.
- No minimum score is set for onboarding.
- Red/amber/green thresholds are illustrative.
- The evaluation framework is the part most likely to carry over to a larger build.

## 9. Tools

Excel, Microsoft Forms, Power BI Desktop, DAX, Power Query.

## 10. Author

**Akshay** · MBA (Business Analytics), Jain CMS, Bengaluru
[LinkedIn](https://www.linkedin.com/in/your-profile)

*Built with guidance from an AI assistant used as a mentor for review and checking. Design decisions and the build were my own.*
