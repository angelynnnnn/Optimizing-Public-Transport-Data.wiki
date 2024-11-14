# Challenges Faced and How they were Overcome

[Challenges Faced](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Challenges) has been mentioned in the before section

### 1. Low Survey Participation and Limited Data

To address the short survey period, we used synthetic data generation with the Gaussian Copula synthesizer to expand our dataset, simulating patterns observed in real survey responses. While this approach doesn’t replace semester-long data collection, it enabled us to approximate larger trends and provided a more comprehensive base for modeling and analysis.
Semester-Specific Applicability:

Although our data primarily covers term-time usage, we accounted for variability by identifying key factors influencing demand (e.g., peak travel times, high-traffic routes). These findings informed model assumptions that can be adjusted in future iterations when more comprehensive data—including summer and winter break patterns—becomes available.

### 2. Technical Difficulties with Synthetic Data Generation

Generating synthetic data to expand our dataset to approximately 60,000 records proved to be resource-intensive. This process required substantial computing power, and not all team members’ computers were able to handle it efficiently. Some experienced crashes and bugs, leading to delays as data generation processes had to be restarted. To work around this bottleneck, we created a smaller sample dataset to test our code and modeling workflows. This allowed us to proceed with development and testing, so when the complete dataset was finally ready, we could integrate it seamlessly. While this approach helped minimize idle time, the delay in obtaining the full dataset affected our ability to fine-tune models, as the synthetic data carried forward some of the biases and limitations of the original small sample.

### 3. Impact of Limited Data on Modeling

The small and skewed original dataset impacted the quality of our synthetic data, which in turn influenced our models. Models such as LSTM and classification-based algorithms (like decision trees) are particularly sensitive to data diversity and volume. For example, a biased or unrepresentative dataset can result in poor generalization, limiting the model’s ability to predict accurately in real-world scenarios. This posed a challenge in achieving reliable insights from our analysis. To mitigate this, we optimized feature selection and tried tuning our models based on the characteristics of the dataset, though the limitations of data quality persisted throughout the modeling phase.

In addition, the apparent skew of our original data suggested the presence of severe over-sampling, which was not thoroughly addressed in the data cleaning and preparation processes. This further exacerbated the skew found in our original data. Instead, techniques such as noise injection could have first been used to introduce small amounts of diverse, under-represented data points, before proceeding with mass data generation.

### 4. Coordination Among Team Members with Different Schedules

Balancing this project with other academic responsibilities, such as exams and coursework from different modules, made coordination challenging. It was difficult to align everyone’s schedule to work collaboratively on the same tasks at the same time. To manage this, we assigned each team member specific questions and domains to focus on, allowing them to work independently. After establishing a clean and synthetic dataset, each member took ownership of a particular aspect of the modeling and analysis, working at their own pace but with clear deliverables. This distributed approach enabled us to progress effectively, while maintaining accountability and minimizing delays due to scheduling conflicts.

### 5. Weekly Fluctuation in Shuttle Use

To simulate possible variations across different weeks, we incorporated assumptions regarding high-demand periods (like exam weeks) and tested model responses under various scenarios. This proactive testing approach allows us to approximate how the model might respond to real-world fluctuations even with limited data coverage.
Dependency on Module Locations and Availability:

Recognizing the impact of module location changes, we structured our modeling framework to allow for easy updates each semester. By updating shuttle route data each semester to reflect module availability and location shifts, our model remains adaptable to changing campus dynamics, ensuring relevance in subsequent forecasts.
Assumptions on Consistency in Boarding and Housing Locations:

While this assumption simplifies the model, we noted that future versions could incorporate periodic updates on housing and boarding locations. This added step would better reflect actual user behavior and ensure that the model remains current with real-world data as users change housing or campus facilities.
Forecasting Limitations:

Our forecasting approach uses data from one semester to predict the next. This methodology is feasible within a research setting, but we recognize that real-world deployment would benefit from continuous data collection and semesterly model retraining. Regular updates and semesterly retraining would enable the model to adapt dynamically to shifts in demand.

# Insights Gained during the Project 

### Understanding of Data Collection and Limitations

Survey Simplicity and Limited Dataset: One key insight was realizing the impact of our survey design on data quality. With limited questions, our survey lacked the depth and specificity needed for robust analysis. Many models required additional features that could have been collected with more comprehensive questions. This experience highlighted the importance of designing detailed and well-thought-out survey questions to fully capture respondents’ experiences and behaviors.

Challenges in Data Quality: A significant issue we encountered was that some respondents misunderstood ranking questions, leading to inconsistent responses. For example, a ranking from 1 to 6 was often completed with all options marked as "1," affecting the accuracy of our data. Such errors are common in school surveys, as respondents may overlook instructions or misunderstand the format, which can reduce the dataset's reliability.

### Value of Synthetic Data Generation:

Benefits and Drawbacks of Synthetic Data: The project provided valuable insights into the process of synthetic data generation. By creating a larger dataset from a limited sample, we aimed to improve model robustness. However, the process was time-consuming and demanding on computational resources, with some team members facing system crashes due to the high volume of generated data (up to 60,000 rows). Moreover, the synthetic data inevitably inherited the biases and limitations of the original dataset, such as skewed demographics and incorrect rankings. This highlighted the importance of starting with a high-quality base dataset to ensure that synthetic data generation truly adds value.

### Modeling and Impact of Data Quality:

Influence of Data Constraints on Model Selection: Limited and imperfect data had a direct impact on our choice and performance of models. For example, models like LSTM and decision trees, which require a more diverse range of features, were challenging to implement due to the lack of detailed survey responses. We learned that data quality and comprehensiveness are essential for accurately training and evaluating machine learning models. With constrained data, simpler models or alternative approaches such as clustering and sentiment analysis may yield more meaningful insights.


### Reflecting on Analytical Findings and Business Objectives

The analytical findings provided new insights into campus transportation needs. Though limited by data quality, we identified key issues such as crowdedness and long wait times during peak hours, which aligned with our initial assumptions about pain points. This experience reinforced the role of well-designed data collection in effectively addressing business objectives and understanding user behavior. A deeper analysis of [pain points](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Analytical-Findings-Group-A) and [optimisation](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Analytical-Findings-Group-B) can be found by clicking on the respective links.


# Reflections on the team's approach and process

Our team deviated slightly from the Data Science Lifecycle. We did not go in depth into the business understanding aspect when we started on our project, which proved costly for the later steps. We focused on answering the business questions provided, which was technical in nature, instead of addressing the current issues stakeholders face and how our models can benefit them. As a result, our project's success was not measurable. This could have been mitigated by clearly defining the objectives and success criteria of the case study at the beginning of the project, so that we can focus on fulfilling these criteria in each step of the process. 

If we had done so, we would have created a survey that could collect all the data we needed for our analysis and modelling. Instead, our survey data was not comprehensive and we had to work around the limitations of our data, which results in inaccuracies in synthetic data being generated and our prediction models. This tells us the importance of integration of different components in the Data Science Process Lifecycle, and that there will be a trickle-down effect as the project progresses. 

