# Modeling

To perform the task of segmenting users and finding their unique needs and pain points, we wanted to find out if the data could be clustered into specific groups. To do this, we needed to do dimension reduction as there were too many features. Hence, we considered both dimension reduction techniques, clustering techniques and models to show the unique needs and pain points of each user segment. 

## Modeling Techniques Considered

1. Principal component analysis (PCA): A linear dimension reduction technique. The data is transformed onto a new coordinate system, where the directions (principal components) that capture the greatest variation in the data are clearly identifiable.

2. t-distributed stochastic neighbor embedding (t-SNE): A statistical technique for visualizing high-dimensional data by assigning each data point a position on a two-dimensional or three-dimensional map.

3. K-Means clustering: A technique derived from signal processing called vector quantization, which seeks to divide n observations into k clusters, where each observation is assigned to the cluster with the closest mean (centroid or cluster center), acting as the representative or prototype of that cluster.

4. Boxplot: a method for demonstrating visually the locality and groups of numerical data through their quartiles.
 
5. Bar graphs: A bar graph presents categorical data with rectangular bars with heights or lengths proportional to the values that they represent.    

## Model Selection criteria
We wanted to select models where the results could be interpreted and visualised easily. Since our data had a lot of features, making our data very high-dimensional, especially after doing one-hot encoding for nominal categories, we wanted to easily visualise clusters in a 2-dimensional or 3-dimensional space.

PCA and t-SNE are both techniques used to reduce the dimensionality of high-dimensional data. PCA finds a new set of axes, called principal components, that maximize the variance in the data. Typically, it’s recommended to capture 70-80% of the variance to ensure a good representation of the dataset. In our case, achieving this level of variance required at least 7 principal components. However, because the principal components are combinations of original features, applying K-Means clustering after PCA makes interpretation challenging.

On the other hand, t-SNE provided a clearer way to visualize potential clusters within the data, even when dealing with complex high-dimensional structures. By visualizing the data in two or three dimensions, t-SNE allowed us to spot distinct groupings or patterns that were not apparent in the original space. This visual approach gave us valuable insights into possible clusters of similar behaviors or characteristics without the interpretive difficulties associated with PCA and K-Means clustering. Therefore, t-SNE was a more intuitive choice for exploring our data’s underlying structure.

We considered using bar graphs to compare the mean rankings of each feature among the different groups. However, the mean values were very similar across the groups. Hence, we considered using box plots as it shows the interquartile range instead, and it was thus easier to identify differences across the user segments.

Hence, we chose to use t-SNE and boxplots.

## Detailed Description of the chosen Models
The goal of t-SNE is to reduce the number of dimensions of a dataset while preserving the local structure of the data. This means that t-SNE tries to preserve local relationships, meaning that points that are close in the high-dimensional space should remain close in the lower-dimensional space. However, it distorts global relationships: Unlike some other methods. The distances between points in the lower-dimensional space are more focused on local similarities, rather than exact pairwise distances or clusters.

Before running t-SNE, we encoded the categorical data and standardised all of the data, and set the perplexity value to 30. After applying t-SNE, we were able to visualise clusters in a 2-dimensional space. However, since the t-SNE axes do not have a specific meaning, we tried to find out what the clusters are distinguished on by colour-coding features, one at a time, and seeing if the colour of the clusters are distinct. The feature that made the clusters look the most distinct is the users' primary purpose of travel.

Box plots provide a visual representation of the interquartile range, highlighting the spread and distribution of the data. This made it easier to identify subtle differences between user segments, as box plots show not only the central tendency but also the variability within each group.

## Model performance metrics and interpretation
Since t-SNE and boxplots are tools used primarily for visualization and data analysis rather than traditional model performance evaluation, there was not any performance metrics to measure their performance on. However, there were some aspects that we considered when interpreting the output of t-sne and the boxplots.

For t-sne, we used visual assessment to verify that the clusters are actually distinct. Clear separation between groups indicates that the data has structure in a lower-dimensional space, and clusters with more tightly packed points suggest stronger relationships between those data points. Additionally, we tried various perplexity values. Perplexity is a hyperparameter that controls the balance between local and global structure. A good perplexity value leads to better separability in the plot, but is not a performance score. Through trial-and-error, we chose to set the value to 30.

For boxplots, the key components are the median (the central line), the interquartile range (the box), the whiskers, and outliers. A wider interquartile indicates greater variability in a segment, and if the median is not centered within the box, it shows skewness. Symmetric boxes with whiskers of similar length on both sides suggest normally distributed data, whereas asymmetric plots suggest skewed data.

# Evaluation

## Evaluation of model performance against business objectives
Our objective was to identify different user segments utilizing the ISB service and to understand their unique needs and pain points. By employing t-SNE, we were able to visualize clusters within our dataset. When we applied color-coding based on the feature ‘primary_purpose’ - which represents the users’ main reason for travel — we observed that the clusters seemed to align with different travel purposes, suggesting that t-SNE effectively highlighted underlying patterns in user behavior.

To further explore each user segment’s needs and pain points, we analyzed user rankings for their priorities, satisfaction factors, and the features that influence them to choose the ISB service. Our goal was to determine how these rankings varied across different user segments. Using boxplots, we observed that the range of rankings differed among user groups, revealing that each segment has distinct needs and challenges. This allowed us to identify specific areas of focus to improve the service for each user segment.

## Limitations of the current approach
t-SNE is sensitive to parameter changes, and different runs can lead to slightly different visualizations each time. For our group, changing the perplexity hyperparameter did not lead to much differences in the output of t-SNE. However, this may not always be the case. Additionally, it may be tedious to apply the method of colour-coding different features to see which feature made the clusters look most distinct when there are a lot of features.

For boxplots, if the data is bimodal or multimodal (i.e., has multiple peaks), a boxplot might not capture this effectively. It only shows the central tendency and the interquartile range, so different clusters or modes within the data can be hidden. Boxplots also do not provide information about the density or shape of the data within each range. For example, a boxplot will not show whether most data points are clustered near the median or spread out evenly across the quartiles.

## Suggestions for model improvements
To improve the output of t-SNE, we can experiment with different parameters to find the optimal values, not just for perplexity but for the learning rate, number of iterations, and distance metrics as well. We can also repeat with multiple random seeds as t-SNE is a stochastic algorithm, so running it with different random seeds can produce different results. To ensure stability, run t-SNE multiple times with different seeds and check for consistent patterns. We can also consider alternative dimensionality reduction techniques, like UMAP (Uniform Manifold Approximation and Projection), which preserves global structure better than t-SNE while maintaining local structure.

To improve the boxplots, we can complement them with violin plots, which shows the density and distribution of the data. Violin plots incorporate all the information from a boxplot while adding kernel density estimates, giving a clearer picture of data distribution, especially if it’s multimodal. We could also include notches on the boxplot to indicate confidence intervals around the median, and add markers or annotations for statistical tests like p-values to make the interpretation more meaningful.

# Disclaimer
Given that our original dataset was relatively small and may not have provided equal representation across different user demographics, identifying clear and unique needs or pain points within each user segment was challenging when using only the mean or median as indicators. These central tendencies did not capture the nuanced differences that could reflect what users from different segments considered as lacking or problematic. As a result, we used boxplots to examine the interquartile range, providing a more comprehensive view of the variability within each group. This allowed for a deeper analysis of the differences between user segments and helped highlight the specific needs and pain points that were not as evident from summary statistics alone.

