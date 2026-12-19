# Decision log

One row per decision, written at the moment you decide.

| # | Date | Milestone | Decision | Options considered | Evidence | What would change my mind |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2026-12-19 | M0 | Prediction target: products a customer newly adds next month (0 → 1) | Next month's holdings; new adds; any add (yes/no) | A relationship manager already sees what the customer holds, so predicting holdings tells them nothing new. "Any add" does not say what to offer. | Adds turn out too rare to learn from, or the user only needs to know whom to contact |
| 2 | 2026-12-19 | M0 | Primary user: relationship manager, shown the top 3 products with reasons in Thai and English | Relationship manager; CRM campaign engine; customer in the app | A written reason is useful when a person reads it and judges it before acting. | The output is used for campaigns at scale, where scores matter and written reasons much less |
| 3 | 2026-12-19 | M0 | Model metric: MAP@7. Business measure: of 1,000 customers who added a product, how many had it in their top 3, compared with popular-product recommendations | MAP@7; precision@3; recall@3 | MAP@7 allows comparison with public Kaggle results. The top-3 count is easy to explain and matches what the manager sees. Chosen before any results. | MAP@7 and the top-3 count disagree on which model is better |
| 4 |  | M1 | Full data vs sample |  |  |  |
| 5 |  | M2 | Train and validation months |  |  |  |
| 6 |  | M3 | Model framing |  |  |  |
| 7 |  | M4 | Faithfulness rule |  |  |  |
| 8 | 2026-12-19 | M1 | Count a product add only when the customer has a row for the previous month that shows 0 | A: treat a missing previous month as 0; B: compare only when both months exist | With both months the change can be traced back and checked. In July 2015, 193,115 customers appeared for the first time, 88% of whom had joined the bank in 2014 or earlier. | A missing month is shown to reliably mean the customer held nothing |
