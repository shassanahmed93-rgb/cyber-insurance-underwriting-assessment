# Cyber Insurance Underwriting Assessment

**Target roles:** Junior Cyber Risk Analyst, Cyber GRC Analyst, IT Risk Analyst, Cyber Insurance Analyst, Cybersecurity Underwriting Analyst.

## Requirement this project demonstrates

Translate public cybersecurity disclosures into an evidence-based underwriting view: assess governance, identify plausible cyber loss scenarios, challenge management with focused questions, recommend proportionate risk improvements, and summarize the evidence in a repeatable scoring model.

## What I built

A comparative public-data assessment of **MGM Resorts International (NYSE: MGM)** and **Caesars Entertainment, Inc. (NASDAQ: CZR)**, two hospitality and gaming companies with disclosed 2023 cyber incidents.

- Two underwriting memos, each structured for a cyber insurance underwriter.
- A six-category weighted scoring rubric applied consistently to both companies.
- A source register linking assessments to SEC filings and company disclosures.
- Structured CSV datasets for company scores and source evidence.
- A data dictionary explaining the datasets, fields and validation rules.
- A self-contained HTML dashboard for comparing scores by category.
- Explicit separation of disclosed facts, analyst interpretation, and information that remains unknown.

## Project dashboard

Open [dashboard/index.html](dashboard/index.html) in a browser, or enable GitHub Pages and visit the dashboard path on the published site. The dashboard is a static HTML file with no build step or external JavaScript dependencies. Its category filter works in a browser without a backend.

## Project files

| File | Purpose |
|---|---|
| reports/mgm-underwriting-memo.md | MGM risk view, loss scenarios, CISO questions and recommendations |
| reports/caesars-underwriting-memo.md | Caesars risk view, loss scenarios, CISO questions and recommendations |
| methodology/underwriting-scoring-rubric.md | Scoring scale, category weights, rationale and results |
| sources/public-disclosures.md | Primary-source register and evidence notes |
| data/company_scores.csv | Structured ratings and weighted points |
| data/evidence_register.csv | Structured source and evidence register |
| data/data_dictionary.md | Column definitions and data validation rules |
| dashboard/index.html | Interactive, self-contained comparison dashboard |

## How to reproduce and validate

This is a public-information research and analysis project. No software installation, scanning or private data is required.

1. Open the SEC Form 10-K links in [the source register](sources/public-disclosures.md).
2. Read Part I, Item 1C (Cybersecurity), plus the cited incident disclosures and related financial-statement notes.
3. Review each company memo and trace material claims to the source register.
4. Apply the six-category rubric. Each category receives a 1–5 evidence-based rating; weighted points equal rating ÷ 5 × category weight.
5. Check that each company has six categories, weights total 100, and weighted points sum to the displayed score.
6. Compare the CSV values with the rubric, memos and dashboard. Update all representations together if an assessment changes.
7. Revisit the score when new primary evidence becomes available.

All company information is public. No systems were scanned and no private or confidential data was used.

## Results at a glance

- **MGM Resorts International:** 61/100
- **Caesars Entertainment:** 65/100

These are provisional indicators of **publicly evidenced underwriting posture**, not a ranking of actual security maturity. Caesars' four-point lead is driven mainly by more detailed public response-program disclosures and the absence of customer-facing operational disruption in its disclosed 2023 incident. It does not establish that Caesars is safer or more insurable.

## Important limitations

This is a portfolio exercise, not an insurance quote, actuarial model, security audit, legal opinion, or determination of insurability. SEC disclosures are high-level and do not establish whether a specific control is operating effectively. A lack of disclosure is recorded as an evidence gap, not proof that a control is absent.

Loss scenarios are qualitative; no unsupported dollar estimates, probabilities, policy terms, or coverage conclusions are presented. Scores are analyst judgments based on public sources and should be treated as provisional.

## What I would do differently in production

A real underwriting workflow would require, under confidentiality protections:

- A completed cyber application and detailed security-control questionnaire.
- MFA coverage and privileged-access evidence, including resistant MFA for administrators and remote access.
- Independent penetration-test and vulnerability-management summaries, with remediation ageing.
- Backup immutability, restoration-test results, recovery time and recovery point objectives.
- Endpoint detection coverage, SOC service levels, incident metrics and tabletop after-action reports.
- Vendor inventory, critical supplier tiering, contractual security clauses and concentration analysis.
- Data maps, retention schedules, encryption/key-management evidence and privacy obligations.
- Current insurance schedules, prior claims, retentions, sublimits, exclusions and business-interruption waiting periods.
- Financial and operational data to model plausible severity ranges and accumulation across locations and digital services.

I would also interview security, legal, privacy, operations and finance leaders, validate control evidence independently, and document assumptions before making any pricing or capacity recommendation.

## What I learned

A polished cybersecurity section is not the same as proof that controls work. Both companies describe governance, incident response and third-party risk processes, yet both experienced significant 2023 incidents involving customer information. The underwriting question is therefore not simply “Do you have a program?” It is “What failed, what changed afterward, and what evidence demonstrates that the change now works?”

The comparison also reinforced that cyber loss is not one event or one cost. A compromise can create separate but connected privacy, legal, restoration, operational interruption, reputational and regulatory exposures. In a hospitality business, availability can be as important as confidentiality: shutting down systems to contain an incident may itself interrupt revenue-generating operations.

Finally, disclosure gaps must be handled carefully. If a filing does not describe phishing-resistant MFA or immutable backups, I cannot conclude that those controls are missing. I can identify them as high-priority underwriting questions. That distinction between fact, inference and unknown is central to credible risk analysis.

## Sources and as-of date

The assessment uses FY2025 Form 10-K filings for both issuers and public 2023 incident disclosures. See [the source register](sources/public-disclosures.md). Reviewed for this portfolio exercise on December 7, 2026.

## Disclaimer

Prepared for educational and portfolio purposes using public information only. Not affiliated with MGM Resorts International, Caesars Entertainment, any insurer, or the SEC. Not an insurance recommendation or legal opinion.
