## What are the key factors influencing user satisfaction with the public transport system? 

User satisfaction with the public transport system can be influenced by several factors, each affecting how users perceive and experience their journeys. In the survey that the group has created and sent out, users were asked to rate their satisfaction with various factors, in particular the frequency of buses, punctuality, cleanliness, safety, route coverage, and crowdedness. 

### (a) Analyze survey responses to identify main drivers of satisfaction and dissatisfaction.

The first part of this question requires analyzing the key drivers of satisfaction and dissatisfaction.

In order to do so, I firstly created a satisfied, dissatisfied or neutral overall satisfaction label for all rows based on how they rate the abovementioned factors. Since the satisfaction rating ranges from 1-5, 1-2 would be seen as dissatisfied, 3 being neutral and 4-5 being satisfied. If majority of the person's satisfaction rating lies from 1-2, their overall satisfaction level would be labeled as 'Dissatisfied'. If majority of the person's satisfaction rating lies from 4-5, their overall satisfaction level would be labeled as 'Satisfied' and if their satisfaction rating is mostly 3, their overall satisfaction level would then be level as 'Neutral'.

Next, I went to check the distribution of all the 3 labels, and it turns out that there was an imbalance of data with the 'Dissatisfied' labels being the least of the 2. This was one of the biggest challenges with the raw and synthetic dataset. Despite adding more random synthetic data, the distribution of labels still remained unbalanced. Hence, I had to carry out oversampling, specifically targeted oversampling to create more rows representing dissatisfaction. This approach involves artificially increasing the count of dissatisfied samples by generating additional rows with lower satisfaction scores (favoring ratings of 1 and 2). This helps balance the dataset as it initially had fewer dissatisfied entries compared to satisfied ones, thereby reducing class imbalance.

After ensuring that all the 3 labels or classes are balanced. I prepared and trained a Decision Tree Classifier to predict the overall satisfaction of public transport users based on various features. First, I encoded the target variable, "Overall Satisfaction," using LabelEncoder to convert its categorical values to numeric form. Next, I defined the features (X) and the target (Y), applying one-hot encoding to any categorical variables in X to make them suitable for model training. I then split the data into training and testing sets, allocating 20% for testing and 80% for training. A DecisionTreeClassifier with a maximum depth of 5 and balanced class weights (to handle any class imbalance) was created and trained on the training data. After training, I used the model to predict satisfaction on the test data and evaluated its performance with a classification report (which provides precision, recall, and F1-score for each class) and accuracy score to gauge the overall prediction accuracy, which was 0.88.

I then extracted and displayed the feature importance values for the trained Decision Tree Classifier to understand which features have the most influence on predicting overall satisfaction and dissatisfaction. The feature_importances_ attribute of the classifier provides an importance score for each feature, indicating how much each one contributes to the model's decisions. I then created a DataFrame, pairing each feature name with its importance score, and sorted the DataFrame in descending order of importance for easier interpretation.

The results showed that "prioritize_bus_route_coverage" has the highest importance score, indicating it plays the largest role in determining overall satisfaction according to the model. Other significant factors include "punctuality," "coverage," "safety," and "crowdedness," with lower importance scores suggesting a relatively smaller but still relevant impact on predictions. This analysis helps identify the key drivers of satisfaction within your data.













