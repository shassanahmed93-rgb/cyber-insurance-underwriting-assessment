# Data Dictionary

This folder contains structured datasets supporting the public-information underwriting comparison.

## company_scores.csv

One row per company and scoring category.

| Column | Meaning |
|---|---|
| company | Issuer assessed |
| category | Underwriting category; wording is a shortened label for the rubric category |
| weight_percent | Category weight; all six categories sum to 100 |
| rating_out_of_5 | Analyst's provisional evidence-based rating from 1 to 5 |
| weighted_points | rating_out_of_5 / 5 × weight_percent |
| assessment_basis | Brief description of the public evidence used |

### Score totals
- MGM Resorts International: 61/100
- Caesars Entertainment: 65/100

Scores measure the strength of publicly evidenced underwriting posture, not actual security maturity, control effectiveness, insurability or premium adequacy. Missing public detail is an evidence gap, not proof that a control is absent.

## evidence_register.csv

One row per source item used in the assessment.

| Column | Meaning |
|---|---|
| company | Issuer the source relates to |
| document | Filing or company disclosure type |
| reporting_period_or_date | Fiscal year or publication/event date |
| topic | Main subject relevant to the assessment |
| public_source_url | Direct public source URL |
| assessment_use | How the source informs the underwriting analysis |
| limitation | Important constraint on what can be concluded from the source |

## Validation rules
1. Each company must have exactly six category rows.
2. Category weights must total 100 for each company.
3. Weighted points must equal rating divided by five, multiplied by weight.
4. Each rating must be between 1 and 5.
5. Company totals must match the scoring rubric and memos.
6. Public disclosures are evidence of what the company reported, not independent proof that a control operated effectively.

The datasets are manually maintained portfolio artifacts. When changing a score, update the rubric, relevant CSV rows, dashboard data, and explanation in the corresponding memo together.
