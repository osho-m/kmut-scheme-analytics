# Synthetic-data notes

The records in this project are generated data for education and research. They simulate demographic, socioeconomic, eligibility, application, benefit, digital-access, and grievance fields; they are not an extract of a government system and contain no real personal information.

Use the project to practice analysis, modelling, clustering, anomaly detection, and retrieval over a documented synthetic schema. Do not use its generated scores, thresholds, model outputs, or reported aggregate results to make real eligibility, benefit, audit, or policy decisions.

The generator uses seeded random values and approximate demographic distributions. It is therefore useful for repeatable demonstrations, but it is not a substitute for current official scheme rules, administrative data, or a validation study.

When sharing derivatives, retain the distinction between simulated results and observed outcomes, and cite the repository as a synthetic educational dataset.

## Two ways to count the gap

The [analysis notebook](../02_kmut_analysis.ipynb) groups households by district. Choose a measure based on the question you want to answer.

| Question | Field in `kmut_coverage_gap.csv` | Calculation |
| --- | --- | --- |
| How many eligible households never applied? | `not_applied_eligible` | Count rows with `final_eligible` true and `applied_for_scheme` false. |
| How far apart are the eligible and approved totals? | `gap_count` | Subtract all approvals in the district from the eligible count. |

For example, suppose all 100 households in a district qualify. If 80 apply and 70 receive approval, 20 never applied and the gap between eligible and approved totals is 30. The remaining 10 applied without receiving approval.

To calculate the overall coverage percentage, divide total approvals by total eligible households. Averaging the district percentages would give a small district as much weight as a large one.
