# Data Preparation
Our data preparation process involved a series of steps to clean, transform, and engineer features for robust analysis. The following subsections detail each component of the data preparation pipeline.

Data Cleaning Processes
Initial Inspection: The initial dataset of 80 responses was inspected for structure, data types, and missing values. This inspection allowed us to identify potential inconsistencies and areas requiring further cleaning.

Handling Missing Values: Missing values in essential fields were addressed by filling gaps with appropriate placeholders or removing incomplete records to maintain data integrity.

Standardization: Column names were standardized across the dataset, ensuring consistency. For example, fields like ISB_Service_trip_1 were renamed to ISB_Service across segmented data subsets, facilitating easier merging and analysis.

Segmentation and Merging: The dataset was split into three subsets (data_1, data_2, data_3), each representing different trip categories. After processing, these subsets were merged into a unified structure to create a cohesive dataset for analysis.

# Feature Engineering Techniques
Synthetic Data Generation: Due to the limited dataset size, Gaussian Copula Synthesizer was used to generate approximately 60,000 synthetic records. This data expansion aimed to capture the diversity of shuttle usage across the university’s large population and provide sufficient data for model training.

New Feature Creation: Additional variables were created to enhance predictive power. Examples include:

Frequency of Travel: Binning and categorizing responses by daily, weekly, or occasional use patterns.

Crowdedness Levels: Derived from user ratings to quantify bus capacity and overcrowding issues.

Satisfaction Scores: Aggregated user ratings for frequency, cleanliness, safety, and route coverage to create an overall satisfaction metric.

Normalization and Scaling: Numeric features, particularly satisfaction ratings and travel times, were normalized and scaled to ensure consistent ranges. This process prevents any single feature from disproportionately impacting the model's performance.

# SQL Queries Used for Data Transformation
SQL Queries Used for Data Transformation
SQL was not utilized in this project due to several factors:

Static Data Structure: Our dataset was collected and processed in .csv format, providing a stable structure that did not require SQL for dynamic querying or relational database management.

Small Dataset Size: Initially, the dataset comprised only 80 records, which was manageable within Python. Even with synthetic data expansion, the dataset size remained small enough to be efficiently processed without SQL.

Streamlined Processing in Python: Python libraries, such as Pandas, offered a flexible and efficient environment for all data manipulation and transformation needs. Using Python allowed us to directly handle data cleaning, feature engineering, and merging without requiring SQL queries.

These considerations allowed us to keep data processing straightforward and focused within Python, streamlining the workflow and avoiding the additional complexity of SQL-based transformations.
Aggregate User Satisfaction Scores: Summing and averaging satisfaction ratings across categories.

# Final Dataset Structure
The final dataset is structured as follows, integrating both cleaned and synthetic data for comprehensive analysis:

Core Demographics: Role (e.g., student, faculty), frequency of shuttle use, and primary travel purpose.

Travel Patterns: Common boarding and alighting points, days of use, time blocks, and travel durations.

Satisfaction Metrics: Ratings on frequency, punctuality, cleanliness, safety, and route coverage.

Pain Points: Specific user frustrations with bus overcrowding, long waiting times, and service frequency.

Influencing Factors: Factors that influence uses to use the ISB service.

Additional Features: Variables capturing user preferences, such as desired service improvements, issues with information quality, and seasonal changes in service.

Each of these steps contributed to a dataset that is both representative of the university community’s shuttle usage and robust enough to support machine learning analysis.