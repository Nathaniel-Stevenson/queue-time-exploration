# queue-time-exploration

## Overview
This exploration uses a public dataset simulating queue waiting times at a single medical facility throughout a single day. The goal is to describe how arrival volume and wait times vary by hour of arrival and to identify any visible relationships between them.
Data source: https://www.kaggle.com/datasets/sanjeebtiwary/queue-waiting-time-prediction

## Metrics
- Arrival Count by Hour
- Average Wait Time by Hour Arrived
- Queue Length (exploratory)

## Key Findings
Arrival count by hour shows how many patients enter the system at different times of the day. Patient arrivals vary substantially by hour, with peaks above 40 patients and lows of less than 5. This variability occurs throughout the day, with no extended periods of high or low arrivals. An example of this is early in the morning: at 3am there are 45 arrivals, it drops to 3 at 4am, and rebounds back to 40 at 5am.

Average wait time by hour arrived shows how long patients wait based on the time they arrived. Wait times are mostly consistent throughout the day, hovering around 10 minutes at most hours. There is little to no visible association between arrival count by hour and average wait time. While there is a single low of 4 minute average wait time at 11am that coincides with a low with arrival count, this trend does not continue with other low arrivals. For example 4am and 7am to have similarly low arrival counts to 11am, but average wait time is consistent with the rest of the day. This suggests arrival volume alone does not explain differences in average wait times. 

During exploration, a simulation issue was found in this dataset. Queue length is equal to arrival count by hour, indicating that it is determined by arrival count instead of being an independent measure. In a real world setting, queue length would be expected to change over time as patients are processed, meaning it would not reset every hour. Real world queue length would be expected to increase during periods of high arrivals and decline during periods of lower arrivals, not mirror arrivals one-to-one. 

## Limitations
- Because queue length is directly derived from arrival counts, it cannot provide any further information on wait times
- Uses averaged buckets, does not capture distribution-level effects
- No staffing metrics available

## Further Steps
- Analyze wait time distribution
- Compare results over multiple facilities and days
