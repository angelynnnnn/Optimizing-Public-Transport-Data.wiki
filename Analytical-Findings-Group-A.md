## Question 1

Since our dataset was small, it showed response bias, with more responses from satisfied and neutral users than from dissatisfied users. This imbalance affected the synthetic data generation, which leaned toward satisfied responses as well. As a result, certain issues may seem more important than they actually are across all users, possibly making any improvements based on this data less accurate.

To improve this, we could have collected a more balanced sample by reaching out to a wider range of users, especially those with different levels of satisfaction. For example, we could focus on getting more feedback from users on busy routes, at peak times, or from groups that are less represented, like faculty or off-peak riders. This would help create a dataset that better reflects the experiences of all users, leading to more reliable and useful insights.

### (a) Factors that affect satisfaction levels.

The Decision Tree Classifier results showed that "prioritize_bus_route_coverage" has the highest importance score, indicating it plays the largest role in determining overall satisfaction according to the model. Other significant factors include "punctuality," "coverage," "safety," and "crowdedness," with lower importance scores suggesting a relatively smaller but still relevant impact on predictions.

### (b) Propose metrics for tracking user satisfaction over time.

To effectively track user satisfaction over time, we focused on metrics related to the most influential features from our analysis which includes bus route coverage, punctuality, general coverage, safety, and crowdedness. Each metric is designed to capture specific aspects of user experience that directly impact satisfaction. 

For the feature with the highest importance, which is bus route coverage, examples of metrics to track user satisfaction includes:

* Percentage of Coverage for Key Campus Locations: measures the extent to which high-traffic campus areas are served by bus routes, ensuring that essential locations are easily accessible for students and faculty. To calculate this, we first identify key areas such as lecture halls, dormitories, libraries, dining facilities, and administrative buildings—places with high foot traffic or importance to campus life. We then map existing bus routes to these locations, ensuring that bus stops are within a reasonable walking distance (typically 5-10 minutes) of these areas. For each location, we determine whether it is served by a bus stop, and if so, it is considered covered. The coverage percentage is calculated by dividing the number of covered locations by the total number of key locations and multiplying by 100. The goal is to achieve nearly 100% coverage, ensuring that students and faculty can access key areas conveniently. Regular monitoring and adjustment of this coverage, based on feedback and changes in campus infrastructure, help to maintain high levels of satisfaction and ensure that the bus system meets the needs of its users.


For the punctuality of campus bus services:

* On-Time Arrival and Departure Percentage: Track the percentage of bus routes that arrive and depart at their scheduled times, with a defined threshold for "on-time" (e.g., within 5 minutes of the scheduled time). This can be broken down by specific time slots (e.g., morning, afternoon, and evening), days of the week, and even specific routes. Monitoring this helps identify which routes are consistently late and during which times, enabling targeted improvements. For instance, aiming for at least 95% of buses to be on time during peak hours (e.g., 8:00 AM to 10:00 AM) ensures that students and staff can rely on the service to make it to their commitments without delays.


For safety and crowdedness:

* Public Bus vs. ISB Ridership Comparison: We can compare the ridership levels between public buses and the internal school buses (ISB), focusing on the safety aspect during peak travel times. This metric can track incidents or safety concerns (e.g., overcrowding, accidents, or security issues) reported by riders on each type of bus service. By comparing these two, you can assess whether certain bus types experience more safety-related issues due to higher ridership or congestion. For example, if ISB routes experience fewer safety incidents despite similar or higher ridership compared to public buses, this could suggest better safety measures (e.g., better driver training, safety protocols, or crowd control) on those routes. Monitoring this comparison over time can provide insights into which bus services might need additional safety interventions, such as increased staff, improved bus design, or additional security measures, to ensure rider safety across the board, which will thus help improve their satisfaction levels over time.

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
