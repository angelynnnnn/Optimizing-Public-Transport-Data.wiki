In order to figure out the top few features affecting satisfaction levels, we first created a model to which we classify the users based on their satisfaction levels and then based on feature importance, we pick out the top few features which will also then be used to create the metrics for question 1B.

## Modeling techniques considered
To predict user satisfaction, we explored several different modeling methods. First, we considered a Decision Tree Classifier because it’s easy to understand and can clearly show which factors, like punctuality or bus coverage, have the most impact on satisfaction. We also thought about using Random Forests, which build multiple decision trees to improve accuracy by capturing more patterns in the data. Additionally, we looked at Logistic Regression as a simpler model to use as a comparison, and Support Vector Machines (SVM), which are good at handling more complex patterns if we needed more flexibility. Each model had its strengths, so we carefully compared them.

## Model Selection Criteria
We chose our final model based on a few key needs. First, we wanted the model to be easy to interpret so we could clearly understand which factors were most important for satisfaction, making the results actionable for improvements. We also focused on models that performed well in terms of accuracy and precision, meaning they made reliable predictions. Since our data was imbalanced (with more satisfied users than dissatisfied), we preferred models that could handle this imbalance and still identify dissatisfied users. Lastly, we wanted a model that was computationally efficient—in other words, it should not take too long to run, making it easier to work with.

## Detailed Description of the Chosen Model(s)
After considering all the options, we decided to use a Decision Tree Classifier as our main model. Decision trees are easy to interpret, which aligns well with our goal of identifying what factors most affect satisfaction. To address the imbalance in our data, we used a setting called class_weight='balanced', which helps the model pay more attention to the less common dissatisfied cases. To avoid making the model too complex, we limited its depth to 5 levels, which helps it generalize well to new data and avoids overfitting, where the model would be too tailored to our current data.

## Model Performance Metrics and Interpretation
We used several metrics to measure how well our model worked. Accuracy gave us an overall view of how many predictions were correct, but since the data was imbalanced, we also looked at precision and recall. Precision helped ensure that when the model predicted a user was dissatisfied, it was correct most of the time. Recall was also important, as it showed whether the model was successfully finding most of the dissatisfied users in the data.

Lastly, we analyzed feature importance values, which showed us which factors were most important for predicting satisfaction. The results revealed that prioritizing bus route coverage had the largest impact on user satisfaction, followed by punctuality and safety. This insight could guide efforts to improve the campus bus system by focusing on these top areas that users care about most.







○ Model selection criteria
○ Detailed description of the chosen model(s)
○ Model performance metrics and interpretation

6. Evaluation
○ Evaluation of model performance against business objectives
○ Limitations of the current approach
○ Suggestions for model improvements















## What are the key factors influencing user satisfaction with the public transport system? 

User satisfaction with the public transport system can be influenced by several factors, each affecting how users perceive and experience their journeys. In the survey that the group has created and sent out, users were asked to rate their satisfaction with various factors, in particular the frequency of buses, punctuality, cleanliness, safety, route coverage, and crowdedness. 

### (a) Analyze survey responses to identify main drivers of satisfaction and dissatisfaction.

The first part of this question requires analyzing the key drivers of satisfaction and dissatisfaction.

In order to do so, I firstly created a satisfied, dissatisfied or neutral overall satisfaction label for all rows based on how they rate the abovementioned factors. Since the satisfaction rating ranges from 1-5, 1-2 would be seen as dissatisfied, 3 being neutral and 4-5 being satisfied. If majority of the person's satisfaction rating lies from 1-2, their overall satisfaction level would be labeled as 'Dissatisfied'. If majority of the person's satisfaction rating lies from 4-5, their overall satisfaction level would be labeled as 'Satisfied' and if their satisfaction rating is mostly 3, their overall satisfaction level would then be level as 'Neutral'.

Next, I went to check the distribution of all the 3 labels, and it turns out that there was an imbalance of data with the 'Dissatisfied' labels being the least of the 2. This was one of the biggest challenges with the raw and synthetic dataset. Despite adding more random synthetic data, the distribution of labels still remained unbalanced. Hence, I had to carry out oversampling, specifically targeted oversampling to create more rows representing dissatisfaction. This approach involves artificially increasing the count of dissatisfied samples by generating additional rows with lower satisfaction scores (favoring ratings of 1 and 2). This helps balance the dataset as it initially had fewer dissatisfied entries compared to satisfied ones, thereby reducing class imbalance.

After ensuring that all the 3 labels or classes are balanced. I prepared and trained a Decision Tree Classifier to predict the overall satisfaction of public transport users based on various features. First, I encoded the target variable, "Overall Satisfaction," using LabelEncoder to convert its categorical values to numeric form. Next, I defined the features (X) and the target (Y), applying one-hot encoding to any categorical variables in X to make them suitable for model training. I then split the data into training and testing sets, allocating 20% for testing and 80% for training. A DecisionTreeClassifier with a maximum depth of 5 and balanced class weights (to handle any class imbalance) was created and trained on the training data. After training, I used the model to predict satisfaction on the test data and evaluated its performance with a classification report (which provides precision, recall, and F1-score for each class) and accuracy score to gauge the overall prediction accuracy, which was 0.88.

I then extracted and displayed the feature importance values for the trained Decision Tree Classifier to understand which features have the most influence on predicting overall satisfaction and dissatisfaction. The feature_importances_ attribute of the classifier provides an importance score for each feature, indicating how much each one contributes to the model's decisions. I then created a DataFrame, pairing each feature name with its importance score, and sorted the DataFrame in descending order of importance for easier interpretation.

The results showed that "prioritize_bus_route_coverage" has the highest importance score, indicating it plays the largest role in determining overall satisfaction according to the model. Other significant factors include "punctuality," "coverage," "safety," and "crowdedness," with lower importance scores suggesting a relatively smaller but still relevant impact on predictions. This analysis helps identify the key drivers of satisfaction within your data.

### (b) Propose metrics for tracking user satisfaction over time.

To effectively track user satisfaction over time, I focused on metrics related to the most influential features from my analysis which includes bus route coverage, punctuality, general coverage, safety, and crowdedness. Each metric is designed to capture specific aspects of user experience that directly impact satisfaction. 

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
