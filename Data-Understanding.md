# Data Sources and Collection Methods
The data for this project was gathered from a mix of direct survey responses and synthetic data generation, supplemented with external transit datasets. These sources provided comprehensive coverage of user travel behavior, satisfaction, and preferences, enabling us to build a model for forecasting and optimizing the NUS campus shuttle bus service.
Data was gathered through a mix of survey responses and synthetic data generation to provide a balanced dataset for analysis.

Survey Data: Collected over one week from NUS campus shuttle service users, including students, staff, faculty, and visitors. The survey was distributed through social media channels and word-of-mouth on campus to reach a broad audience. Despite these efforts, it was challenging to reach faculty and staff, resulting in a primarily student respondent pool.

Synthetic Data Generation: To supplement survey responses, synthetic data was generated using Synthetic Data Vault and the Gaussian Copula Synthesizer. This approach allowed us to simulate realistic data patterns aligned with actual survey results, ensuring a comprehensive dataset without relying on external transit datasets.The use of SDV and the Gaussian Copula Synthesizer ensured that the synthetic data accurately reflected the characteristics of NUS shuttle usage patterns, enabling better model training and analysis.

# Data Dictionary
This is an example of our Survey Questions
[DSA3101 Survey Questions.pdf](https://github.com/user-attachments/files/17712830/DSA3101.Survey.Questions.pdf)

The dataset contains variables capturing essential information about user demographics, travel patterns, satisfaction, and feedback.

### User Demographics

Role: User role at NUS (e.g., student, faculty, visitor).

Shuttle Usage Frequency: How often the shuttle is used.

Primary Purpose: Main purpose for shuttle use, like commuting to classes.

### Travel Patterns

Days of Use: Typical days of shuttle use.

Time Blocks: Times of day for shuttle use.

Routes: Routes frequently used.

Boarding and Alighting Points: Common stops.

Travel Duration: Average self-reported commute time.

### Satisfaction Metrics

Frequency: Rating for bus frequency satisfaction.

Punctuality: Satisfaction with bus punctuality.

Cleanliness: Cleanliness satisfaction.

Safety: Safety satisfaction.

Route Coverage: Satisfaction with route coverage.

Crowdedness: Crowdedness perception (1-5).

### Pain Points and Preferences

Top Frustrations: Ranked challenges like overcrowding.

Boarding Difficulty: Frequency of being unable to board.

Desired Improvements: Ranked preferences for service improvements.

Special Event Accommodation: Service adequacy during events.

Seasonal Variations: Noted changes in service quality.

### Open-Ended Feedback

Suggested Changes: User suggestions on service improvements, analyzed for sentiment.

# Initial Data Exploration Findings 

Exploratory data analysis provided several insights into shuttle usage patterns, user satisfaction, and common challenges, which are summarized as follows:

Demographic: Most of our respondents were university undergraduate students

Route and Time Patterns: Demand peaks during morning and lunchtime commutes, with Tuesdays being the busiest day for shuttle trips, as indicated by 50% of respondents. No usage was reported on weekends, highlighting low weekend demand. The most common boarding point was KR MRT (40%), followed by the stop opposite KR MRT (21%), while 25% of respondents alighted at CLB. Typical commute durations were reported to be around 10-15 minutes by 43% of users.

Satisfaction Levels: Users rated various aspects of the shuttle service, revealing moderate satisfaction. The highest satisfaction was reported for bus cleanliness, with most respondents indicating they were either satisfied or very satisfied. However, satisfaction with bus frequency and safety was more mixed, with noticeable levels of dissatisfaction reported in these areas.

Crowdedness: Overcrowding is a significant issue, as reflected in the survey responses, with 41.3% of users rating the buses as "extremely packed," making movement difficult. Additionally, 55.3% of respondents reported occasionally being unable to board due to overcrowding.

Top Frustrations: Users highlighted several frustrations with the shuttle service. The most common complaints were the capacity of the buses (89.5%), long waiting times (55.3%), and the frequency of bus services (63.2%). These issues indicate key areas for improvement, particularly in managing crowding and reducing wait times.

Special Events and Seasonal Changes: When asked about the shuttle's accommodation of special events (such as Open House or exam season), satisfaction was moderate, with most responses leaning towards a neutral or moderately positive rating. Additionally, 35.5% of users noticed seasonal variations in shuttle quality and capacity, suggesting potential differences in service during peak academic periods.

Information Quality: The survey revealed mixed experiences with the accuracy of information provided on shuttle services (e.g., timing and route changes). About 50% of respondents reported facing issues with the quality of information, which may impact user trust and satisfaction with the service.

These findings highlight areas where the shuttle service could be improved, such as managing crowdedness during peak times, enhancing the frequency and reliability of services, and providing accurate, timely information to users.

# Data Quality Assessment

Assessing data quality was a crucial step to ensure that the analysis and insights derived from the survey were reliable and reflective of the actual shuttle service experience.

Completeness: The survey data was generally complete for key variables, capturing demographics, travel patterns, and satisfaction metrics. However, there were some missing responses in optional open-ended feedback fields. Synthetic data was generated to supplement gaps, especially for demographic groups (e.g., faculty and staff) with lower participation rates.

Consistency: Consistency checks were performed on variables such as travel times, route usage, and satisfaction ratings to identify and correct any inconsistencies. Minor discrepancies in time formats and route labeling were standardized during data cleaning, ensuring uniformity across the dataset.

Accuracy and Validity: Given the challenges in reaching certain demographics (e.g., faculty and staff), the survey results are somewhat skewed towards students, who represented the majority of respondents. Although this reflects the main user base of the shuttle service, it limits the representativeness for other groups. Additionally, as some synthetic data was used, assumptions were documented to align with real survey patterns, maintaining validity.

Relevance: The data collected was highly relevant to the project objectives, covering essential areas like route usage, peak times, satisfaction, and pain points. However, due to the one-week survey period, seasonal variations in user behavior may not be fully captured, making the data more applicable to typical academic weeks rather than events or breaks.

Outliers: A few outliers were identified in reported travel times and satisfaction ratings. These were examined individually to ensure they represented legitimate responses rather than input errors. Outliers deemed valid were retained, as they may reflect actual variations in experience.

This data quality assessment ensured that the dataset was robust enough to support meaningful analysis while acknowledging limitations in demographic representation and survey duration.