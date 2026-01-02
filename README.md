# queue-time-exploration

## Overview
This exploration uses a public dataset simulating queue waiting times at a single medical facility throughout a single day. The purpose is to explore how queue length is affected by the hour of the day, how wait times are influenced by queue lengths, and how count of patients arriving at the facility affect queue length. 
Data source: https://www.kaggle.com/datasets/sanjeebtiwary/queue-waiting-time-prediction

## Metrics
Average Queue Length × Hour of Day
Average Queue Length × Arrival Count (validation check)

## Key Findings
Queue lengths are influenced by the hour of day. Queue times are not flat across the day.
Queue lengths have noticeable peaks throughout the day - like at 5am with 50 and 9pm with 44. On the other side, there are notable low points 4am with 3 and 11pm with 2. Therefore, queue lengths are bursty, lacking smooth transitions. 


## Limitations
- Queue length appears to be deterministically linked to arrival counts, limiting its usefulness
- Uses averaged buckets
- Does not capture distribution-level effects
- No staffing metrics to imply those relationships

## Further Steps
-  Analyze wait time relative to queue length to assess lag or nonlinearity
