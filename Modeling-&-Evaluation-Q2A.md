# Modelling

To perform the task of segmenting users and finding their unique needs and pain points, we wanted to find out if the data could be clustered into specific groups. To do this, we needed to do dimension reduction as there were too many features. Hence, we considered both dimension reduction techniques, clustering techniques and models to show the unique needs and pain points of each user segment. 

## Modeling Techniques Considered

Principal component analysis (PCA): A linear dimension reduction technique. The data is transformed onto a new coordinate system, where the directions (principal components) that capture the greatest variation in the data are clearly identifiable.

t-distributed stochastic neighbor embedding (t-SNE): A statistical technique for visualizing high-dimensional data by assigning each data point a position on a two-dimensional or three-dimensional map.

K-Means clustering: A technique derived from signal processing called vector quantization, which seeks to divide n observations into k clusters, where each observation is assigned to the cluster with the closest mean (centroid or cluster center), acting as the representative or prototype of that cluster.

Boxplot: a method for demonstrating visually the locality and groups of numerical data through their quartiles.
 
Bar graphs: A bar graph presents categorical data with rectangular bars with heights or lengths proportional to the values that they represent.    

## Model Selection criteria
We wanted to select models where the results could be interpreted and visualised easily. However, the data had a lot of features, making our data very high-dimensional, especially after doing one-hot encoding for nominal categories.

PCA and t-SNE both involve reducing high-dimensional data. PCA aims to find a new set of axes (principal components) such that the first few axes explain the maximum variance in the dataset. The variance that should be captured is recommended to be 70-80%. After performing PCA on the data, we found that we would need at least 7 principal components to capture the recommended amount of variance. Since the principal components' axes are a combination of different features, doing K-Means clustering on the data after doing PCA would become very hard to interpret.

t-SNE, on the other hand, allowed us to visualize clusters in our data even if we are not sure what the clusters are based on. We are able to visually inspect the plot for any clear separations or groupings of data points, which might indicate clusters. These could represent groups with similar features or behaviors that weren’t obvious in the original high-dimensional feature space. We were able to manually colour-code features to check which features the clusters were based on.

We considered using bar graphs to compare the mean rankings of each feature among the different groups. However, the mean values were very similar across the groups. Hence, we considered using box plots as it shows the interquartile range instead, and it was thus easier to identify differences across the user segments.

Hence, we chose to use t-SNE and boxplots.

# Detailed Description of the chosen Models
The goal of t-SNE is to reduce the number of dimensions of a dataset while preserving the local structure of the data. This means that t-SNE tries to preserve local relationships, meaning that points that are close in the high-dimensional space should remain close in the lower-dimensional space. However, it distorts global relationships: Unlike some other methods. The distances between points in the lower-dimensional space are more focused on local similarities, rather than exact pairwise distances or clusters.

Before running t-SNE, we encoded the categorical data and standardised all of the data, and set the perplexity value to 30. After applying t-SNE, we were able to visualise clusters in a 2-dimensional space. However, since the t-SNE axes do not have a specific meaning, we tried to find out what the clusters are distinguished on by colour-coding features, one at a time, and seeing if the colour of the clusters are distinct. The feature that made the clusters look the most distinct is the users' primary purpose of travel.

Boxplots are is a graphical representation of the distribution of numerical data through its spread, center, and any potential outliers. Boxplots are especially useful for comparing distributions across different categories or groups.



Box plots allowed us to see how the different user segments' ranked features 


## Model performance metrics and interpretation

# Evaluation

## Evaluation of model performance against business objectives
To find out each user segment's needs and pain points, we asked users to rank their priorities, features affecting satisfaction, and features that influence them to use the ISB service. Hence, the data features we analysed was numerical. We wanted to see how the rankings differed across different user segments to identify any needs or pain points.

## Limitations of the current approach

## Suggestions for model improvements


