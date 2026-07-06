TASK 1: Understand the Business Problem



Business problem statement:

A subscription-based digital product company has launched a new onboarding and activation campaign to improve user conversion and early engagement. The aim is to know whether the new onboarding and activation campaign is good to be launched to all users.



1. Decision to make - whether the new onboarding and activation campaign is good to be launched to all users. Decide whether to launch, reject, continue testing, or launch only for selected segments.
2. Decision impacts to - all the users of the digital product
3. Metric to  improve - user conversion rate, engagement\_score, refund\_requested, revenue\_30d, completed\_onboarding,     converted\_to\_paid, started\_trial, visited\_landing\_page.
4. Risks to monitor - A better conversion rate may still be risky if refunds, support tickets, or low-quality revenue increase.
5. Evidence required - A good increase in the user conversion or Engagement score.





TASK 2: Define North Star Metric

1. My north star metric is "Paid Conversion Rate". Because this is a key metric which tells how many users are converted or taken subscription and is most closely related to user conversion which is the main objective of this program.
2. Other metrics such as - Trial start rate, onboarding completion, revenue per user are the low-level metrics which gives an indirect idea about user conversion and can help in prediction but do not clearly give insight on user-conversion.
3. This metric - Conversion Rate - will give an idea on how well the digital product is adapted and loved by the customers.





TASK 4: Clean and Prepare Experiment Data

1. Missing Values checked by checking blanks in the data. For numerical missing values - the are replaced by 0 or the average number (highlighted the cells in peach color for reference). For categorical columns having missing value, the category which is the most occurring is considered in place of blank (for example: device\_type = mobile).

2\. Duplicate User IDs are identified using the Countif formula (it can be also checked using conditional formatting). 8 duplicate user IDs are found.

3\. we have two outliers in revenue - identified based on the difference between the consecutive values (it was greater than 200).

4\. Group Counts: Treatment group has 715 user IDs (including 5 duplicates), Control group has 693 User IDs (including 3 duplicates).











