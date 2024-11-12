# Group A (User Behavior and Satisfaction)


## Optional Question 1 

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

LDA Coherence Score: Coherence scores were used to evaluate the quality of the topics identified by the LDA model. A higher coherence score reflects more consistent and interpretable topics, which indicates that the model has effectively grouped related terms into meaningful themes. In this analysis, the coherence score peaked at 6 topics, which provided a well-defined thematic structure within the survey responses. This optimal topic count enabled a clear summarization of main user concerns, making it easier to identify key themes and areas of interest in the feedback.

K-means Silhouette Score: For the K-means clustering model, silhouette scores were used to measure how well-separated the clusters were, with higher scores indicating more distinct and well-defined clusters. The silhouette analysis revealed that 10 clusters achieved the highest score, capturing clearly differentiated response groups. This clustering provided an effective segmentation of user feedback, allowing for a targeted analysis of user sentiment patterns and highlighting specific areas of satisfaction and concern.





# Group B (System Optimization and Forecasting)






## Disclaimer
Due to the limited size of our survey response dataset, the evaluation metrics for different models may not provide fully accurate or reliable measures of model performance. While efforts were made to expand the dataset through synthetic data generation, the small number of initial responses restricts the models’ ability to capture the full range of user behavior and sentiment patterns.
