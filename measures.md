# DAX Measures

All 18 measures used in the Power BI dashboard. They live in one measures table. Data is fictional.

**Source tables:** `tblActivity` (visits and calls), `tblConversion` (customer pipeline), `tblPartners` (partner master), and a helper table `Funnel Stages`.

---

## 1. Activity

| Measure | What it answers |
|---|---|
| **Total Interactions** | How many visits and calls were logged? |
| **Visits** | How many were visits? |
| **Calls** | How many were calls? |
| **Demos Given** | How many interactions included a demo? |
| **Unique Prospects** | How many different customers were contacted? |
| **Interested Customers** | How many different customers said "Interested"? |
| **Rejected Customers** | How many different customers said "Not Interested"? |

```DAX
Total Interactions = COUNTROWS(tblActivity)

Visits =
CALCULATE(COUNTROWS(tblActivity), tblActivity[Interaction Type] = "Visit")

Calls =
CALCULATE(COUNTROWS(tblActivity), tblActivity[Interaction Type] = "Call")

Demos Given =
CALCULATE(COUNTROWS(tblActivity), tblActivity[Demo Conducted] = "Yes")

Unique Prospects = DISTINCTCOUNT(tblActivity[Customer ID])

Interested Customers =
CALCULATE(
    DISTINCTCOUNT(tblActivity[Customer ID]),
    tblActivity[Customer Response] = "Interested"
)

Rejected Customers =
CALCULATE(
    DISTINCTCOUNT(tblActivity[Customer ID]),
    tblActivity[Customer Response] = "Not Interested"
)
```

---

## 2. Conversion and revenue

| Measure | What it answers |
|---|---|
| **Subscriptions Signed** | How many customers subscribed? |
| **Revenue** | How much subscription value came from subscribed customers? |
| **Conversion Rate** | What share of prospects subscribed? |
| **Customers in Pipeline** | How many customers are in the pipeline at any stage? |
| **Customers Rejected** | How many pipeline customers were marked Rejected? |

```DAX
Subscriptions Signed =
CALCULATE(COUNTROWS(tblConversion), tblConversion[Pipeline Status] = "Subscribed")

Revenue =
CALCULATE(
    SUM(tblConversion[Subscription Amount]),
    tblConversion[Pipeline Status] = "Subscribed"
)

Conversion Rate = DIVIDE([Subscriptions Signed], [Unique Prospects])

Customers in Pipeline = COUNTROWS(tblConversion)

Customers Rejected =
CALCULATE(COUNTROWS(tblConversion), tblConversion[Pipeline Status] = "Rejected")
```

---

## 3. Follow-up discipline

**Follow-up Completion** is the share of due follow-ups that were completed. Only follow-ups marked Completed or Pending count, so other statuses are left out of the ratio.

```DAX
Follow-up Completion =
VAR Done =
    CALCULATE(COUNTROWS(tblActivity), tblActivity[Follow-up Status] = "Completed")
VAR Due =
    CALCULATE(
        COUNTROWS(tblActivity),
        tblActivity[Follow-up Status] IN { "Completed", "Pending" }
    )
RETURN
    DIVIDE(Done, Due)
```

---

## 4. Targets and coverage

| Measure | What it answers |
|---|---|
| **Monthly Target Total** | What is the combined monthly subscription target of the partners in view? |
| **Target Achievement** | Subscriptions signed as a share of that target |
| **Active Partners** | How many partners have the status Active? |
| **Districts Covered** | How many districts have at least one Active partner? |

```DAX
Monthly Target Total = SUM(tblPartners[Monthly Target])

Target Achievement =
IF(
    ISBLANK([Total Interactions]) && ISBLANK([Subscriptions Signed]),
    BLANK(),
    DIVIDE(COALESCE([Subscriptions Signed], 0), [Monthly Target Total])
)

Active Partners =
CALCULATE(
    DISTINCTCOUNT(tblPartners[Partner ID]),
    tblPartners[Partner Status] = "Active"
)

Districts Covered =
CALCULATE(
    DISTINCTCOUNT(tblPartners[District]),
    tblPartners[Partner Status] = "Active"
)
```

`Target Achievement` returns blank, not 0%, when there is no activity and no subscriptions in the current filter. This keeps empty months from showing as 0%.

---

## 5. Sales funnel

The funnel uses a disconnected helper table, `Funnel Stages` (one row per stage, with an order column). `SELECTEDVALUE` reads which stage the chart is drawing, and `SWITCH` returns the right count for it.

```DAX
Funnel Customers =
SWITCH(
    SELECTEDVALUE('Funnel Stages'[Stage]),
    "Prospects",  COUNTROWS(tblConversion),
    "Demo Given", CALCULATE(COUNTROWS(tblConversion), tblConversion[Demo Date] <> BLANK()),
    "Trial",      CALCULATE(
                      COUNTROWS(tblConversion),
                      tblConversion[Trial Status] IN { "On Trial", "Trial Ended" }
                  ),
    "Subscribed", CALCULATE(COUNTROWS(tblConversion), tblConversion[Pipeline Status] = "Subscribed")
)
```

---

## Definitions worth knowing

- **Rejected Customers vs Customers Rejected.** These are different measures. *Rejected Customers* counts customers whose response in the activity log was "Not Interested". *Customers Rejected* counts customers whose pipeline status is "Rejected". Both are shown on the dashboard in different places.
- **Unique Prospects** counts distinct customers who have at least one logged interaction.
- **Revenue** counts only customers with the pipeline status "Subscribed".
- **Monthly Target** is a placeholder value in the sample data. In a real deployment, targets would come from the business.
- **Target Achievement at the overall level** divides all subscriptions by one month's combined target, so read it month by month for a fair comparison.
