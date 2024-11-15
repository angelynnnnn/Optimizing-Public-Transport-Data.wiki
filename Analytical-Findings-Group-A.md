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

### (A) User Segmentation
After applying t-SNE to the data, we found that when segmenting the data based on the feature 'primary_purpose', which indicated the users' primary purpose of travel, the clusters looked most distinct. 

<img width="855" alt="Screenshot 2024-11-15 at 12 02 40 AM" src="https://github.com/user-attachments/assets/32bf748c-0f6e-4cf7-b898-37acfefe40fe">

Hence, users can be segmented into 5 groups, which are:
1) Travelling to attend class
2) Travelling to attend work
3) Travelling to food establishments
4) Travelling to attend extracurriculars
5) Travelling to access campus facilities like the library or gym

### (B) Needs and pain points
We used box plots to compare the rankings of different features to figure out what each user segment's needs and pain points are. We focused more on features that were ranked lower by groups as it indicated that they felt that the feature could be improved, implying that it is a need or pain point for that group.

<img width="693" alt="Screenshot 2024-11-15 at 12 11 57 AM" src="https://github.com/user-attachments/assets/ddc69725-4af9-4c4a-a479-b01e949d8605">
<img width="694" alt="Screenshot 2024-11-15 at 12 13 06 AM" src="https://github.com/user-attachments/assets/7d723700-9912-4cd2-9895-10796bb79351">
<img width="679" alt="Screenshot 2024-11-15 at 12 13 39 AM" src="https://github.com/user-attachments/assets/d49ad13e-bfb9-45ac-843b-cb0c432b89c2">
<img width="678" alt="Screenshot 2024-11-15 at 12 14 02 AM" src="https://github.com/user-attachments/assets/37923e03-3622-4a68-9eb4-4173515d7cdb">
<img width="678" alt="Screenshot 2024-11-15 at 1 15 32 AM" src="https://github.com/user-attachments/assets/59a48327-8de3-411c-9a8a-0a440256555b">

The groups that travel for extracurricular activities, to access campus facilities, and to visit food establishments tend to prioritize bus route coverage more than other groups. For these groups, the 25th percentile rank for prioritizing bus route coverage is 2, while for those traveling to work or class, the 25th percentile rank is 3. This suggests that a larger proportion of individuals in the former groups place a higher emphasis on bus route coverage, indicating it as a more significant factor in their decision to use the ISB service.

The groups that travel to access campus facilities and visit food establishments are more influenced by the lack of alternative transportation options compared to other groups. The group that travels to campus facilities has a 25th percentile ranking of around 1.75, while the group traveling to food establishments ranks it at 1. In contrast, the other groups have their 25th percentile rankings around 2. This indicates that these two groups perceive a greater lack of alternative options to reach their destinations, highlighting the ISB service as a more essential means of transportation for them.

Travelling to attend class: This group is more influenced by cost compared to others. The interquartile range for this segment is concentrated around rank 2, whereas the interquartile ranges for the other groups span between ranks 2 and 3. This indicates that users traveling to class place a higher emphasis on cost when deciding to use the ISB service. This is likely because they are students, who are more likely to prioritize cost-saving options, such as using the free internal shuttle bus, over more expensive alternatives like owning a car or paying for car-hailing services. Therefore, maintaining the ISB service as a cost-free option may be an important need for this group.

Travelling to attend extracurriculars: This group places a higher priority on route coverage and punctuality. For punctuality, their 75th percentile rank is around 3.5, whereas for other groups, it is closer to 4, indicating that individuals in this group value punctuality more than the others. This is likely because extracurricular activities take place at various locations on campus, often in venues with fixed booking times. As a result, having a bus service that can reach these locations on time is crucial for maximizing their time at these venues. Additionally, this group does not believe the bus service accommodates special events well, suggesting a gap in meeting their needs for event-based travel.

Travelling to access campus facilities: The group that travels to access campus facilities prioritizes route coverage, likely because these facilities, such as the gym and library, are located across different parts of the campus. This group also relies on the ISB service due to limited alternative transportation options. Campus facilities are often situated deep within the campus, and the ISB service provides convenient stops directly outside these buildings, making it the most accessible mode of transport for this group. Therefore, ensuring that the buses cover a wide range of stops is crucial for meeting the needs of this group. 

Travelling to food establishments: The group that travels to food establishments prioritizes route coverage, likely because people often prefer variety in their meals and want to access different food options on campus. They also rely on the ISB service due to a lack of alternative transportation options. Many food establishments on campus may be most easily accessed by the ISB service, as other public transportation routes do not reach these areas or there is limited parking space available. As a result, it is important for the buses to cover a broad range of stops to be able to meet the needs of this group.

Travelling to work: This group appears to have no distinct needs or pain points. As observed in the t-SNE plot, the cluster for those travelling to work is relatively small. This could indicate that there is insufficient data from this group to effectively capture their needs and pain points.

## Question 3

### Key Findings

Here are the key findings from our data:
* D2 is being used much more than other routes, while E is being used much less
* Throughout an average week, bus usage surges on Fridays
* The ISB service's peak hour is from 11 a.m to 12 p.m, though the usage of it remains high in general from 9 a.m to 6 p.m
* The most populated bus stops are KR MRT/Opp KR MRT, UTown, CLB and IT, with COM3 and LT27 trailing behind
* Within the hour, bus usage has a strong tendency to spike at around the 40 minute mark eg. between 10 a.m and 11 a.m, many more people use the ISB around 10:40 a.m

### Detailed Explanation

In this section, we will be analysing the visualisations produced from our data in order to draw some basic yet essential conclusions that will aid in our optimisation approach.

Firstly, observe the differences in how much each bus service is being used:

![image](https://github.com/user-attachments/assets/b590bb20-62d7-4b6a-ae54-e64784af930d)

From here, we determined that there were only 2 entries in which the service "E" was being used, which when compared to the size of our data set with 60,000 data points, is numerically insignificant. Hence, these 2 entries were omitted in further visualisations and analyses for the following 2 reasons:
* 2 entries are too insufficient to draw conclusions on regarding common travel patterns, frequently-taken routes, population at bus stops etc.
* Removal of this category enables easier and clearer visualisation
We can also observe that the D2 service is used much more than the other services. Such an occurrence is normal, as D2 services both the UTown and KR MRT bus stops, the 2 major entry points into NUS and to the rest of the campus, whereas other bus services only cater to either 1 of the 2 major entry points.

In addition, there is an apparent anomaly from this chart; that is, the number of trips recorded for A1 is significantly higher than that for A2, which is inconsistent with the fact that A1 and A2 are essentially services that cater the exact same route, just opposite of each other. As mentioned briefly at the end of the [Question 3](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Modeling-&-Evaluation-Q3A) page, this could be a result of our imbalanced data. Just based on this chart alone, we cannot make any conclusions as to why this is the case.

Next, we look at the difference in bus usage across each day of the week:

![image](https://github.com/user-attachments/assets/dfb13745-6a81-48df-b3cd-4e2b8271fe59)

Surprisingly, the ISB services are used much more on Fridays than any other day. One possible reason could be that Friday is the end of the school/work week, and students and faculty members are more available to travel around campus (hence utilising the ISB) for personal reasons.

Now, we look at the timeline of trips across the average day/week:

![image](https://github.com/user-attachments/assets/15c3fbd5-c537-47c0-9b59-b835f604eef4)

![image](https://github.com/user-attachments/assets/985c120f-4386-4f4c-8279-e0d36ebfc073)

Note that when reading these graphs, each data point refers to the time period starting from that data point ending at the next. For example, the data point at 0700H encapsulates all trips from 0700H - 0800H. On average, the peak hour appears to be the time period 1100H - 1200H. If we split the graph by each individual day, there still is not much significant difference. On Fridays, bus usage dips from 1200H - 1400H, before rising again and forming a secondary peak period from 1600H - 1900H, though in the grand scheme of things, this can be classified as generally high usage. Additionally, it can be observed that each bus service follows the same general trend, even though they use different stops/routes.

Next, we look at the distribution of trip duration across bus services:

![image](https://github.com/user-attachments/assets/01f94b3c-3db2-4351-ad3f-5effcdafff49)

Again, we notice that the distribution of trip duration is generally the same across all bus services. More interestingly, for the BTC service, even though they serve both the main NUS campus at Kent Ridge and the law faculty at Bukit Timah, the trip duration is not as long as one would expect. This suggests that users might be using it to commute intra-campus more than for inter-campus travel.

It is important to identify highly populated bus stops, so that we can consider the idea of altering routes, increasing frequency at certain locations etc. Here are the visualisations that attempt to showcase the popularity of each bus stop, with respect to each bus service:

![image](https://github.com/user-attachments/assets/27ac68fc-df28-4c71-ba54-043ba4c27322)

![image](https://github.com/user-attachments/assets/5e55669f-9ca8-4d69-b214-1b1b492699b0)

![image](https://github.com/user-attachments/assets/caad0bd4-0116-46bf-8ae9-fc6442756a23)

![image](https://github.com/user-attachments/assets/5146043d-4aaf-446a-975e-7861ae088dea)

![image](https://github.com/user-attachments/assets/ac9d030a-bc32-4956-9596-f1838df65265)

![image](https://github.com/user-attachments/assets/e499544b-f732-4ecc-9176-fce7d651dd94)

From these bar charts, we can identify the following frequently-used bus stops:
* Entry points into NUS: UTown and KR MRT/Opp KR MRT
* Faculty-serving locations: IT/CLB, LT27 and COM3
* Penultimate stops (i.e stops before terminal): Ventus and CLB
* Stops near facilities: CLB

Of the greatest significance, the CLB bus stop serves multiple purposes at once, and should be highly considered when making any sort of change to pre-existing bus routes and schedules or creating new ones.

Lastly, we incorporate the derived user clusters to see if they make a difference in travel patterns. Simultaneously, we try to look for more detailed time-related travel patterns by splitting the intervals into even shorter time frames. Since NUS is an educational institution with the primary activity on campus being classes and lectures, it is only natural that the primary purpose of travel is heavily dominated by those commuting to classes. However, factoring the imbalance from our data, this skew is too severe, making it difficult to derive any meaningful conclusion with regards to user segmentation. However, more useful is the observation that within each 1 hour interval, bus usage spikes around the 40 minute mark, which could serve as an indicator to structure the timing of bus deployment.

![image](https://github.com/user-attachments/assets/a0ad9b49-c87a-4bc7-9d75-b3b751e81be6)

![image](https://github.com/user-attachments/assets/9988fc37-d099-4cc0-bb10-3988336a8d9d)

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
