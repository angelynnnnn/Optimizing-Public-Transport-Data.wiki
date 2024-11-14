## Question 1

Since our dataset was small, it showed response bias, with more responses from satisfied and neutral users than from dissatisfied users. This imbalance affected the synthetic data generation, which leaned toward satisfied responses as well. As a result, certain issues may seem more important than they actually are across all users, possibly making any improvements based on this data less accurate.

To improve this, we could have collected a more balanced sample by reaching out to a wider range of users, especially those with different levels of satisfaction. For example, we could focus on getting more feedback from users on busy routes, at peak times, or from groups that are less represented, like faculty or off-peak riders. This would help create a dataset that better reflects the experiences of all users, leading to more reliable and useful insights.

### (a) Factors that affect satisfaction levels.

The Decision Tree Classifier results showed that "prioritize_bus_route_coverage" has the highest importance score, indicating it plays the largest role in determining overall satisfaction according to the model. Other significant factors include "punctuality," "coverage," "safety," and "crowdedness," with lower importance scores suggesting a relatively smaller but still relevant impact on predictions.

### (b) Propose metrics for tracking user satisfaction over time.

To effectively track user satisfaction over time, we focused on metrics related to the most influential features from our analysis which includes bus route coverage, punctuality, general coverage, safety, and crowdedness. Each metric is designed to capture specific aspects of user experience that directly impact satisfaction. 

For the feature with the highest importance, which is bus route coverage, examples of metrics to track user satisfaction includes:

* Percentage of Coverage for Key Campus Locations: Measure the extent to which high-traffic campus areas (e.g., lecture halls, dormitories, libraries, dining facilities) are covered by the bus routes. The aim would be to achieve nearly 100% accessibility to key areas to ensure convenience for students and faculty.

* Average Walking Distance to Nearest Bus Stop: Calculate the average walking distance between major campus facilities and the nearest bus stop. Reducing this distance increases accessibility and minimizes delays for students on tight schedules.

* Frequency and Accessibility of Direct Routes between Key Locations: Track the availability of direct routes between popular points (e.g., dormitories to lecture halls or libraries). Increasing direct routes or shuttles during high-demand times (e.g., morning and afternoon peak hours) improves satisfaction by reducing travel time and bus transfers.


For the punctuality of campus bus services:

* On-Time Arrival and Departure Percentage: Monitor the punctuality of campus buses by calculating the percentage of routes that start and end on time. Given that students and staff may have back-to-back commitments and exams all at the same location, bus punctuality is crucial for maintaining satisfaction.

* Average Delay Time for Routes: This metric assesses how late buses are if they do run behind schedule. Aiming for minimal delays, especially during peak class transition periods, helps ensure users are not late for classes, meetings or exams.

* User-Reported Punctuality Satisfaction: Periodically collect user feedback on perceived punctuality, especially during transition periods between classes. This direct feedback can uncover specific time slots or routes that may need more frequent buses or shorter wait times.


For safety and crowdedness:

* Safety Incident Rate per Passenger Trip: Monitor and document any incidents (e.g., accidents, technical issues, or security-related events) or any problem they may face with regards to their safety (e.g., unsafe driving, injuries in the bus, harrasment). A low incident rate fosters a sense of security, critical in a setting where students and faculty expect a safe campus environment.

* Peak and Off-Peak Ridership Comparison: Compare ridership levels at peak hours (e.g., early morning and post-class times) and off-peak hours. Identifying the busiest routes and times can help optimize bus deployment and frequency to prevent overcrowding during high-demand periods.







## Question 2

As our data collected was small and did not have equal number of responses from different demographics, the synthetic data generated from it may also not be representative of the population in NUS. With more accurate data, there may be other features where users could be better segmented and have more distinct and varied needs and pain points.

### User Segmentation
After applying t-SNE to the data, we found that when segmenting the data based on the feature 'primary_purpose', which indicated the users' primary purpose of travel, the clusters looked most distinct. Hence, users can be segmented into 5 groups, which are:
1) Travelling to attend class
2) Travelling to attend work
3) Travelling to food establishments
4) Travelling to attend extracurriculars
5) Travelling to access campus facilities like the library or gym

### Needs and pain points

As mentioned above, our data was not very varied. As such, we used box-plots
To analyse each user segment's needs and pain points, I used box plots

We found that those who are travelling to class are influenced by cost 

## Optional Question 1

Due to the limited dataset size, the findings derived from Latent Dirichlet Allocation (LDA) and K-means Clustering should be viewed as preliminary observations rather than definitive insights. With more data, we would expect these models to produce more reliable and robust themes.

### General Observations
The application of LDA and K-means clustering allowed us to segment user feedback into general sentiment patterns, but with limited data, these patterns are not conclusive. The feedback collected thus far points to potential areas of improvement, such as comfort and reliability, but a larger dataset would be needed to confirm these observations.
![Screenshot 2024-11-13 011451](https://github.com/user-attachments/assets/d1a3ce08-700c-4f2b-a641-4d70f9fd4972)

The histogram of sentiment scores shows the emotional tone across documents. Most sentiment scores are close to 0, indicating a largely neutral tone in the dataset. There is a slight skew towards positive sentiment, with several scores around 0.1 and a few up to 0.5. A few negative scores are present as well, but they are less frequent. This distribution suggests that while most responses are neutral, there is a mild tendency towards positive sentiment, with few responses expressing negative tones.

![Screenshot 2024-11-13 014535](https://github.com/user-attachments/assets/e2a2d60f-7fa2-45f4-a3c8-2d5e4bb0e541)
![Screenshot 2024-11-13 014559](https://github.com/user-attachments/assets/ae557a17-ccd2-4902-8064-5117eec24a24)

Topic Distribution Analysis (LDA)

Topic 1 emphasizes the need to address overcrowding during peak demand periods.

Topic 2 highlights the need for greater capacity and more frequent buses to meet general demand.

Topic 3 underscores the importance of adjusting schedules to accommodate high demand during exam periods.

Topic 4 points to general dissatisfaction with bus crowdedness and limited service frequency across various times of day.

These topics collectively illustrate a need for a flexible and responsive scheduling approach that aligns with both peak periods and seasonal demands, such as exams. Additionally, increasing overall capacity and frequency could address the persistent challenges with crowdedness and improve the overall shuttle experience for users.

![Screenshot 2024-11-13 014543](https://github.com/user-attachments/assets/0445054c-5aa2-414c-95fa-23ef55eae84f)
![Screenshot 2024-11-13 014606](https://github.com/user-attachments/assets/f5707f63-66be-4cce-a9dc-9c8b3442ba0f)




Cluster Analysis (K-means)
The analysis of these significant clusters reveals key insights into user needs:

Cluster 1 emphasizes the need for increased capacity during peak hours.

Cluster 2 highlights a desire for improved frequency to reduce daily overcrowding.

Cluster 3 underscores the seasonal demand increase during exam periods, calling for a flexible service 
schedule.

Cluster 0 reflects a general demand for reliable, accessible bus services throughout the day.

These findings point to a clear need for flexible scheduling that aligns with peak times and exam seasons, alongside a more frequent service schedule to tackle general overcrowding. Implementing these changes could lead to a more efficient and user-friendly shuttle service that better meets the needs of the university community.
