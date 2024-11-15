# Group A (User Behavior and Satisfaction)


### Modeling Techniques Considered
1. Laten Dirichlet Allocation (LDA) - A probabilistic model used to uncover topics within open-ended responses, enabling us to identify common themes.

2. K-Means Clustering - A method of grouping responses based on textual similarity, creating clusters that represent distinct user sentiment patterns and concerns.

### Model Selection criteria
The selection of LDA and K-means was guided by the following criteria:

1. Ability to Identify Themes and Clusters: LDA was chosen for its effectiveness in uncovering topics within unstructured text data, while K-means was selected for its efficiency in creating well-defined clusters of similar responses.

2. Interpretability: Both models produce clear, interpretable outputs, which help in identifying actionable insights for improving user satisfaction.

3. Evaluation Metrics: Coherence scores for LDA and silhouette scores for K-means were used to optimize model parameters, ensuring high-quality topic and cluster assignments.

### Detailed Description of the chosen Models

Latent Dirichlet Allocation (LDA) was applied to analyze open-ended survey feedback, helping to uncover common themes by organizing words and documents into topics. Before applying LDA, the text responses were preprocessed by converting all characters to lowercase, removing stopwords, and vectorizing the text using TF-IDF to standardize input. For optimal topic selection, coherence scores were calculated across a range of topic counts (2 to 10), with 6 topics ultimately chosen based on the highest coherence score, indicating well-defined topics. This model assigned each response to a primary topic, enabling further exploration of recurring themes in user feedback and identifying key areas of interest or concern. 

K-means Clustering was used to group similar responses, segmenting feedback into distinct sentiment patterns. The TF-IDF vectors generated during preprocessing served as input to K-means, preserving the importance of frequently used words. To determine the best number of clusters, silhouette scores were calculated for cluster counts ranging from 2 to 10, with 10 clusters selected as optimal based on the highest silhouette score. This setup allowed each response to be assigned to a specific cluster, revealing distinct sentiment patterns across groups and highlighting areas of user satisfaction and concern, thereby enabling targeted insights.

### Model Performance Metric and Interpretation 
![image](https://github.com/user-attachments/assets/9fe22050-25b9-4e24-baf9-fb85609a0692)


LDA Coherence Score: Coherence scores were used to evaluate the quality of the topics identified by the LDA model. A higher coherence score reflects more consistent and interpretable topics, indicating that the model has effectively grouped related terms into meaningful themes. In this analysis, the coherence score peaked at local maxima with 2, 4, 6, and 10 topics, suggesting various configurations for well-defined thematic structures within the survey responses. Given the limited dataset, we selected 4 topics, as this number provided a balance between detail and interpretability without over-segmenting the responses. This optimal topic count enabled a clear summarization of main user concerns, highlighting key themes and areas of interest in the feedback in a manageable way for actionable insights.

![image](https://github.com/user-attachments/assets/f1a9022e-82c4-42fe-814b-59236ab31183)


K-means Silhouette Score: For the K-means clustering model, silhouette scores were used to measure how well-separated the clusters were, with higher scores indicating more distinct and well-defined groups. The silhouette analysis revealed that 10 clusters achieved the highest score, indicating clearly differentiated response groups. However, given our dataset’s limited size and to avoid over-clustering, we opted to use 4 clusters. This number provided a balance between interpretability and sufficient detail, allowing for effective segmentation of user feedback. This clustering approach enabled a more targeted analysis of user sentiment patterns, highlighting specific areas of satisfaction and concern.

### Evaluation of model performance against business objectives

LDA Performance: The LDA model helped identify key themes in user feedback by organizing responses into coherent topics. By identifying six main topics, we were able to summarize user sentiment around critical issues, such as crowdedness, punctuality, and comfort. This organization allowed us to isolate areas where improvements would have the most impact on satisfaction.

K-means Clustering Performance: The clustering model further segmented responses, revealing distinct user groups with shared concerns or satisfaction points. This segmentation enabled the identification of target groups, such as those who experience issues with crowdedness or those concerned with bus frequency, thereby supporting a more targeted approach to enhancing user satisfaction.

### Limitations of the Current Approach

Small Sample Size: The limited number of initial responses restricts the robustness of the LDA and K-means models. With a small dataset of around 80 responses, many of which does not provide useful information, the models may not capture the full range of user sentiments and feedback patterns, which could lead to topics and clusters that are less representative of the overall user population.

Lack of Deep Semantic Analysis: LDA and K-means rely on word frequency and similarity, which limits their ability to capture complex sentiments or subtle nuances in feedback. These models may overlook deeper sentiment expressions or contextual cues that could provide additional insights into user satisfaction.

Simplified Sentiment Scoring: While the models group feedback by themes and similarity, they do not directly measure sentiment intensity or provide a detailed sentiment score for each response. As a result, we cannot fully capture the spectrum of user emotions or quantify satisfaction and dissatisfaction within each topic or cluster.

### Suggestions for Model Improvements

Expand Data Collection: Increasing the volume of survey responses over multiple time periods would enhance the representativeness of the models. Collecting feedback during different academic seasons (e.g., exam periods, orientation weeks) would capture diverse user experiences and reveal seasonal shifts in sentiment, leading to more accurate and generalizable topics and clusters.

Refine Synthetic Data Generation Techniques: To improve the quality of synthetic data, consider using generative language models (such as GPT) to simulate realistic responses that more closely mimic actual user language and sentiment. This would provide more varied and authentic training data, enriching the topics and clusters produced by LDA and K-means.

Optimize Model Parameters Regularly: As new data is collected, it would be beneficial to fine-tune model parameters, such as the number of topics in LDA and clusters in K-means. Regularly optimizing these settings based on new coherence and silhouette scores would ensure the models remain accurate and responsive to changing user feedback.


## Disclaimer
Due to the limited size of our survey response dataset, the evaluation metrics for different models may not provide fully accurate or reliable measures of model performance. While efforts were made to expand the dataset through synthetic data generation, the open feedback portion was not being generated since the addition of generation of open feedback increased the synthetic data generation time exponentially. 