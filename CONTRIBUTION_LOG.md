# Contribution log

## Who presented each part of the notebook

| Notebook section | Review 1 | Final presentation |
|---|---|---|
| 1. Question and data | Bartosz Wołek | Antoni Grabowski |
| T1 Short column names | Bartosz Wołek | Antoni Grabowski |
| T2 One label per building category | Bartosz Wołek | Antoni Grabowski |
| T3 Exact duplicates | Antoni Grabowski | Antoni Grabowski |
| T4 Columns used | — | Antoni Grabowski |
| T5 Text to numbers and dates | Alexander Rosol | Antoni Grabowski |
| T6 Borough names and sale year | Alexander Rosol | Antoni Grabowski |
| T7 Scope: 1–3 family homes | Bartosz Wołek | Antoni Grabowski |
| T8 Unrecorded values | Alexander Rosol | Antoni Grabowski |
| T9 Year built | Antoni Grabowski | Antoni Grabowski |
| T10 Price floor | Antoni Grabowski | Antoni Grabowski |
| T11 Gross area | Antoni Grabowski | Antoni Grabowski |
| T12 Floor area against lot area | — | Antoni Grabowski |
| T13 Multi-lot sales | Bartosz Wołek | Michał Rawski |
| T14 Rare prices across blocks | — | Michał Rawski |
| T15 Package sales | Antoni Grabowski | Michał Rawski |
| 3. Analysis variables | Michał Rawski | Antoni Grabowski |
| 3. Development and test years | Alexander Rosol | Antoni Grabowski |
| 3. Borough table | Michał Rawski | Antoni Grabowski |
| 3. Luxury threshold | — | Antoni Grabowski |
| 3. Price distribution | Michał Rawski | Antoni Grabowski |
| 3. Floor area against price (hexbin plot) | — | Michał Rawski |
| 3. Borough trend plot | Michał Rawski | Michał Rawski |
| 3. Build-era plot | — | Alexander Rosol |
| 4. Sensitivity and an alternative explanation | — | Alexander Rosol |
| 5. Models: task, baseline, candidates, cross-validation table | — | Bartosz Wołek |
| 5. Validation error plot and which inputs matter | — | Alexander Rosol |
| 5. Where the validation errors occur: tables | — | Bartosz Wołek |
| 5. Where the validation errors occur: plot | — | Alexander Rosol |
| 6. Final evaluation on 2025: freeze, fit and tables | — | Bartosz Wołek |
| 6. Final evaluation on 2025: error plot | — | Alexander Rosol |
| 7. Answering the question | — | Alexander Rosol |

## Final presentation in order

A turn runs from "starts at" to "ends at", inclusive; a plot turn includes the finding under the plot.

| # | Turn | Presenter | Starts at | Ends at | Cells |
|---|---|---|---|---|---|
| 1 | Data and cleaning rules | Antoni Grabowski | Title; 1. Question and data | T12 Floor area against lot area | 0–44 |
| 2 | Multi-lot, rare-price and package sales | Michał Rawski | T13 Multi-lot sales | T15 Package sales | 45–62 |
| 3 | Sales and price distribution | Antoni Grabowski | 3. Tables and plots | Price distribution finding ("Median USD 712,500, luxury above USD 1.87M") | 63–74 |
| 4 | Size and growth plots | Michał Rawski | Hexbin plot | Borough trend finding ("medians rose 70.3% (Bronx)") | 75–78 |
| 5 | Building age and sensitivity | Alexander Rosol | Build-era plot | Alternative explanation finding ("No.") | 79–86 |
| 6 | Models and cross-validation | Bartosz Wołek | 5. Models | Cross-validation comparison table | 87–103 |
| 7 | Model ranking and inputs | Alexander Rosol | Validation error plot | Finding under "Which inputs matter in the log-linear model" | 104–109 |
| 8 | Error analysis setup | Bartosz Wołek | Where the validation errors occur | Borough and luxury error table | 110–113 |
| 9 | Errors by borough and luxury | Alexander Rosol | Percentage error plot | Finding ("Median error is 12–18% outside Manhattan") | 114–115 |
| 10 | Final evaluation setup | Bartosz Wołek | 6. Final evaluation on 2025 | Trend learned against the 2024 to 2025 change | 116–123 |
| 11 | 2025 errors and the answer | Alexander Rosol | 2025 error plot | 7. Answering the question | 124–127 |
