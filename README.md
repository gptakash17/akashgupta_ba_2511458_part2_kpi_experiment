## Business Problem Statement

* The company has introduced a new onboarding and activation campaign and needs to determine whether it should be launched to all users.

* This decision impacts new users, product teams, marketing teams, and business leadership. The primary goal is to improve user conversion, particularly the paid conversion rate, while also increasing onboarding completion and user engagement.

* Before making a rollout decision, potential risks such as increased support tickets and refund requests must be monitored to ensure the new experience does not negatively affect user satisfaction.

* A recommendation should only be made after comparing the treatment and control groups, evaluating key success metrics, reviewing guardrail metrics, and confirming that the observed differences are statistically significant.

## North Star Metric


* The North Star Metric for this experiment is the Paid Conversion Rate.

* This metric measures the percentage of users who become paying subscribers after completing the onboarding experience. Since the company operates on a subscription-based business model, paid conversions directly represent revenue generation and business growth.

* Metrics such as landing page visits, trial starts, onboarding completion, engagement score, and revenue per user are supporting metrics. These metrics help explain user behavior throughout the funnel but do not directly represent the final business outcome.

* Paid Conversion Rate is strongly connected to business growth because a higher conversion rate increases the number of revenue-generating customers and improves the efficiency of user acquisition efforts.

* However, optimizing this metric without considering guardrail metrics could lead to negative outcomes such as increased support tickets, higher refund requests, reduced customer satisfaction, and weaker long-term retention. Therefore, Paid Conversion Rate should always be evaluated alongside key guardrail metrics.

## KPI Tree Summary

North Star Metric:
- Paid Conversion Rate

Primary Drivers:
- Landing Page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate
- Engagement Score

Guardrails:
- Refund Rate
- Support Ticket Rate
- Days to Convert


## Experiment Analysis Approach

The experiment dataset was reviewed and cleaned before performing the KPI and experiment analysis.

### Missing Values

Missing values were identified in the following columns:

| Column | Missing Values | Action Taken |
|----------|----------|----------|
| device_type | 18 | Filled with "Unknown" |
| traffic_source | 24 | Filled with "Unknown" |

The missing values were replaced with "Unknown" to preserve records while clearly identifying unavailable information.

### Group Counts

The experiment groups were reviewed to ensure a balanced distribution of users between the Control and Treatment groups.

### Duplicate User IDs

A duplicate user ID check identified 8 user IDs appearing twice, resulting in 16 rows associated with duplicate records.

The duplicate records were investigated before analysis to determine whether they were exact duplicates or contained conflicting information.

### Binary Value Validation

All binary columns were reviewed to ensure they contained only valid values (0 or 1):

- visited_landing_page
- started_trial
- completed_onboarding
- converted_to_paid
- refund_requested

No invalid binary values were identified.

### Revenue Outliers

Revenue values were reviewed using an outlier detection method to identify unusually high or low observations that could influence experiment results.

### Segment Distribution

The distribution of users across region, device type, traffic source, and plan type was compared between the Control and Treatment groups to confirm that the experiment groups were reasonably balanced.


## Hypothesis Test Summary

### Test Inputs

| Metric | Control | Treatment |
|----------|----------|----------|
| Users | 690 | 710 |
| Converted Users | 22 | 50 |
| Paid Conversion Rate | 3.19% | 7.04% |

### Test Output

- Test Type: Two-Proportion Z-Test
- Z-Score: 3.27
- P-Value: 0.0011
- Significance Level: 0.05

## Guardrail Metrics Considered

- Refund Rate
- Support Ticket Rate
- Days to Convert
- Engagement Score

Support tickets increased and should be monitored.

### Decision

Since the p-value (0.0011) is less than 0.05, the Null Hypothesis is rejected.

## Final Recommendation

**Launch the new onboarding campaign.**

The Treatment group significantly improved Paid Conversion Rate, engagement, and conversion speed. Although support tickets increased, the overall business impact was positive.

## Assumptions and Limitations

- Missing values in device type and traffic source were filled with "Unknown".
- Revenue outliers were retained because they may represent real customers.
- Results are based on the available experiment data.

## Screenshots Included

- summary_metrics.png
- hypothesis_test_output.png
- kpi_tree_preview.png

This version covers all 10 README requirements while keeping it short, simple, and easy to understand.

