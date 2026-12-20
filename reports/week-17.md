# Semester Week 17 Progress Report

## Completed Work

### Preparation Completed Before 21 December

Updated the system prompt to request concise explanations and
clarify that valid numeric observations include zero.

Included data/city_day.csv and documented its Kaggle source
and CC0 license in data/README.md.

Added test_city_day_aqi_statistics to check loading the dataset
and calculating AQI statistics.

Prepared the README, setup instructions, and final report.

### Final Evaluation on 21 December 2026

Evaluated data/even_sales.csv containing 0, 10, 20, and 100.

Added test_even_count_mean_differs_from_median to verify:
- Valid values: 4.
- Missing values: 0.
- Sum: 130.
- Mean: 32.5.
- Median: 15.

Ran the complete application test suite:
39 passed in 3.41 seconds.

Saved the results to outputs/evaluation/final-tests.xml.

Manually checked the live agent on the same dataset.
It correctly returned mean 32.5 and median 15, and explained
that an even-count median averages the two central sorted values.

The explanation did not explicitly describe how 100 raises
the mean. The learning question about missing values was
not relevant because the dataset had no missing values.

Updated the final documentation with the evaluation results.
The formal demonstration and technical defense remain pending.

## Important Commits

- Commit: da9bcb3f5cf22c6bb1aef87615b02aa2f6888853
- Description: Saved concise explanation instructions,
  documentation, and the previous test results.
- Link: https://github.com/aknurerjankyzy14-spec/css4007-csv-analytics/commit/da9bcb3f5cf22c6bb1aef87615b02aa2f6888853

The additional datasets, regression tests, and final evaluation
will be included in the next commit. Its hash will be provided
with the final submission.

## Current Functionality

The application supports CSV upload, dataset inspection,
descriptive statistics, line charts, bar charts, and histograms.

The LLM selects registered tools, receives their execution results,
and generates explanations.

The application also supports conceptual questions without tools,
educational dialogue, argument validation, structured tool errors,
execution logs, chart downloads, and two interface themes.

## Problems Encountered

No automated test failures occurred in the final run.

Earlier AQI evaluation found an incorrect explanation of
whether the observation count was odd or even.

The final even-count example was calculated correctly, but
the explanation was incomplete and its learning question
was not relevant to the absence of missing values.

## Solutions

Clarified the system prompt and added regression tests
for zero values, real-world AQI data, and an even-count dataset
where the mean differs from the median.

Documented the remaining explanation limitations.
The latest manual check does not demonstrate that these
limitations are automatically prevented.

Saved machine-readable final test results for review.

## What I Learned

Correct tool calculations do not guarantee a complete,
accurate, or relevant natural-language explanation.

Automated tests and manual evaluation serve different purposes.
Agent workflow tests use mocked model responses, while
manual checks evaluate live model behavior.

Evaluation reports should distinguish observed results
from guarantees about future answers.

## Next Week

No further development week is planned.

Commit and submit the final project files.
Provide the final repository URL and commit hash.

Demonstrate the application and explain its architecture,
tool selection, tests, and limitations during the defense.