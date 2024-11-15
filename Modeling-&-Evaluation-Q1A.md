In order to figure out the top few features affecting satisfaction levels, we first created a model to which we classify the users based on their satisfaction levels and then based on feature importance, we pick out the top few features which will also then be used to create the metrics for question 1B.

# Modeling

## Modeling techniques considered
To predict user satisfaction, we explored several different modeling methods. 
1. Decision Tree Classifier: It’s easy to understand and can clearly show which factors, like punctuality or bus coverage, have the most impact on satisfaction. 
2. Random Forests: Build multiple decision trees to improve accuracy by capturing more patterns in the data. 
3. Logistic Regression: A simpler model to use as a comparison
4. Support Vector Machines (SVM): Good at handling more complex patterns if we needed more flexibility. 

Each model had its strengths, so we carefully compared them.

## Model Selection Criteria
We chose our final model based on a few key needs. 
1. Easy to interpret: This is so we could clearly understand which factors were most important for satisfaction, making the results actionable for improvements. 
2. Performance: The model should perform well in terms of accuracy and precision, meaning they made reliable predictions. Since our data was imbalanced (with more satisfied users than dissatisfied), we preferred models that could handle this imbalance and still identify dissatisfied users. 
3. Computationally efficient: It should not take too long to run, making it easier to work with.

## Detailed Description of the Chosen Model
After considering all the options, we decided to use a Decision Tree Classifier as our main model. Decision trees are easy to interpret, which aligns well with our goal of identifying what factors most affect satisfaction. To address the imbalance in our data, we used a setting called class_weight='balanced', which helps the model pay more attention to the less common dissatisfied cases. To avoid making the model too complex, we limited its depth to 5 levels, which helps it generalize well to new data and avoids overfitting, where the model would be too tailored to our current data.

After ensuring that all the 3 labels or classes are balanced using targeted oversampling, we prepared and trained a Decision Tree Classifier to predict the overall satisfaction of public transport users based on various features. First, we encoded the target variable, "Overall Satisfaction," using LabelEncoder to convert its categorical values to numeric form. Next, we defined the features (X) and the target (Y), applying one-hot encoding to any categorical variables in X to make them suitable for model training. We then split the data into training and testing sets, allocating 20% for testing and 80% for training. A DecisionTreeClassifier with a maximum depth of 5 and balanced class weights (to handle any class imbalance) was created and trained on the training data. After training, we used the model to predict satisfaction on the test data and evaluated its performance with a classification report.

## Model Performance Metrics and Interpretation
We used several metrics to measure how well our model worked. Accuracy gave us an overall view of how many predictions were correct, but since the data was imbalanced, we also looked at precision and recall. Precision helped ensure that when the model predicted a user was dissatisfied, it was correct most of the time. Recall was also important, as it showed whether the model was successfully finding most of the dissatisfied users in the data.

Lastly, we analyzed feature importance values, which showed us which factors were most important for predicting satisfaction. The results revealed that prioritizing bus route coverage had the largest impact on user satisfaction, followed by punctuality and safety. This insight could guide efforts to improve the campus bus system by focusing on these top areas that users care about most.

Our model achieved an accuracy of 0.89, indicating that 89% of predictions were correct. However, because the data was imbalanced, we also looked at precision and recall to gain a clearer understanding of performance across classes. For satisfied users (Class 0), the model showed high precision at 0.93 and recall at 0.98, meaning it accurately identifies satisfied users with minimal misclassification. For neutral users (Class 1), precision and recall were both around 0.84, suggesting moderate effectiveness in identifying this group. Dissatisfied users (Class 2) had precision and recall scores near 0.90, showing the model effectively captures dissatisfaction, which is essential for identifying improvement areas.

Additionally, the macro and weighted averages, both around 0.89 for precision, recall, and F1-score, indicate a balanced performance across all classes, showing that the model manages class distribution reasonably well. Beyond these metrics, feature importance analysis revealed that factors like bus route coverage, punctuality, and safety were the most influential in predicting satisfaction. These insights suggest that prioritizing improvements in these areas could enhance user experience significantly, guiding targeted efforts to improve the campus bus system based on what users care about most.

# Evaluation

## Evaluation of Model Performance Against Business Objectives
The model’s primary objective was to provide insights into user satisfaction with the campus bus system, particularly by identifying key factors contributing to dissatisfaction. This aligns with the broader business objective of enhancing overall user satisfaction and improving specific areas of service. The decision tree model performed well, highlighting the most important factors like bus route coverage, punctuality, and safety, which can be directly targeted for improvement. The model’s ability to capture dissatisfied users, even with imbalanced data, makes it a valuable tool for guiding decisions about which aspects of the service to prioritize.

## Limitations of the Current Approach
While the model provides useful insights, there are a few limitations. First, the dataset was relatively small and imbalanced, with more satisfied and neutral users than dissatisfied ones. This could limit the model’s accuracy and cause it to overemphasize issues that might not be as widespread across the entire user base. Additionally, the synthetic data generation process, while helpful, may have introduced a slight bias, as it was based on existing patterns in the original data, which may not perfectly represent the full range of user experiences. Finally, the decision tree model, while easy to interpret, may not capture all complex relationships between features that a more advanced model might detect.

## Suggestions for Model Improvements
To improve the model, we could begin by collecting a more balanced dataset, ensuring we gather feedback from a more diverse set of users, especially from groups that tend to be less represented, like those frequently dissatisfied with the service. Another improvement could be to test more complex models, such as Random Forests or Gradient Boosted Trees, which might better capture subtle relationships in the data without losing interpretability. Additionally, regular retraining with updated data would help the model stay relevant as user preferences and service conditions evolve. Finally, further tuning of hyperparameters, such as maximum depth or class weights, could enhance the model’s accuracy while keeping it efficient.
