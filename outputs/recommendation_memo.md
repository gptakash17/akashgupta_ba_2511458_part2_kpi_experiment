## Business Problem

* The objective is to determine whether the new onboarding campaign should be rolled out to all users.

* The campaign aims to improve user conversion and engagement while maintaining a positive user experience. Success will be measured using paid conversion, onboarding completion, engagement, and revenue metrics.

* Potential risks include higher support ticket volumes and refund requests. A final recommendation will be based on experiment results, statistical significance testing, and guardrail metric evaluation.



# Recommendation Memo

## Executive Summary

The new onboarding campaign performed better than the existing experience. The Treatment group showed higher conversion, engagement, and faster conversion time.

## North Star Metric

**Paid Conversion Rate**

- Control: 3.19%
- Treatment: 7.04%

## KPI Tree Summary

Paid Conversion Rate was supported by:

- Landing Page Visit Rate
- Trial Start Rate
- Onboarding Completion Rate
- Engagement Score

Guardrail Metrics:

- Refund Rate
- Support Ticket Rate
- Days to Convert

## Experiment Results

| Metric | Control | Treatment |
|----------|----------|----------|
| Paid Conversion Rate | 3.19% | 7.04% |
| Engagement Score | 57.03 | 62.95 |
| Avg Days to Convert | 8.87 | 6.40 |

The Treatment group outperformed the Control group on all key business metrics.

## Hypothesis Test Result

A Two-Proportion Z-Test was performed on Paid Conversion Rate.

- p-value = 0.0011
- Significance Level = 0.05

Since the p-value is less than 0.05, the result is statistically significant.

## Guardrail Analysis

- Refund Rate increased slightly (0% → 0.42%).
- Support Ticket Rate increased (14.78% → 24.79%).
- Engagement Score improved.
- Users converted faster.

The increase in support tickets should be monitored.

## Segment Insights

The Treatment group generally performed better across user segments, showing stronger engagement and conversion.

## Final Recommendation

### Launch

The Treatment group delivered a significant improvement in Paid Conversion Rate and user engagement.

The benefits outweigh the identified risks.

## Risks and Limitations

- Support ticket rate increased.
- A small number of revenue outliers were identified.
- Results should continue to be monitored after launch.

## Next Steps

1. Roll out the new onboarding campaign.
2. Monitor support ticket volume.
3. Monitor refund requests.
4. Continue tracking conversion performance.