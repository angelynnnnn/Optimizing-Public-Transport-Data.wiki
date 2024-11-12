# Group A (User Behavior and Satisfaction)


## Optional Question 1 

### Evaluation of model performance against business objectives

LDA Performance: The LDA model helped identify key themes in user feedback by organizing responses into coherent topics. By identifying six main topics, we were able to summarize user sentiment around critical issues, such as crowdedness, punctuality, and comfort. This organization allowed us to isolate areas where improvements would have the most impact on satisfaction.

K-means Clustering Performance: The clustering model further segmented responses, revealing distinct user groups with shared concerns or satisfaction points. This segmentation enabled the identification of target groups, such as those who experience issues with crowdedness or those concerned with bus frequency, thereby supporting a more targeted approach to enhancing user satisfaction.

### Limitations of the Current Approach

Limited Sample Size: The small number of initial survey responses limits the robustness of the models. This constraint can affect the reliability of the identified topics and clusters, as a larger dataset would likely capture a broader range of user feedback patterns.

Synthetic Data: While synthetic data was generated to expand the dataset, it may lack the nuance of actual user responses. This limitation can affect the depth and specificity of the themes and clusters, as the synthetic data is based on general patterns and may not fully represent individual sentiments.

Temporal Constraints: The survey data covers only one week, which may not reflect the full spectrum of user satisfaction across different periods, such as exams or holiday seasons. This short timeframe limits the model’s ability to generalize findings to other times of the year.

Limited NLP Techniques: While LDA and K-means provided useful insights, more advanced NLP techniques (such as transformer-based models) could capture complex sentence structures and deeper meanings within responses.

### Suggestions for Model Improvements

Increase Data Collection: Gathering data over a longer period and from a larger audience would enhance model accuracy and better represent diverse user sentiments. Regular surveys could capture seasonal variations, such as increased demand during exams or Open House events.

Integrate Sentiment Analysis: Adding sentiment analysis would quantify user satisfaction and dissatisfaction within each topic or cluster, providing a clearer measure of user attitudes.

Explore Advanced NLP Models: Experimenting with transformer-based models, such as BERT, could improve topic modeling by capturing nuanced meaning and context in user feedback, enabling more accurate theme identification.

Update Model Parameters Regularly: As more data becomes available, regularly tuning the model parameters (e.g., number of topics in LDA, number of clusters in K-means) would allow for continuous improvement in model accuracy and relevance.

Refine Synthetic Data Generation: Improving the process for generating synthetic data, perhaps by using generative language models, would help ensure synthetic data better reflects the diversity and depth of actual user feedback.


