# Challenges Faced and How they were Overcome

### 1. Low Survey Participation and Limited Data

One of the most significant challenges we encountered was the lack of incentive for people to complete our survey. This resulted in a lower-than-expected response rate, leading to a dataset skewed towards a specific demographic. Consequently, the limited sample size made it difficult to accurately capture the full spectrum of user behavior. If we had more time or the ability to offer incentives, participation could have increased, providing a more balanced and representative dataset. To address this limitation, we generated synthetic data to expand our dataset, though this was not without its own challenges.

### 2. Technical Difficulties with Synthetic Data Generation

Generating synthetic data to expand our dataset to approximately 60,000 records proved to be resource-intensive. This process required substantial computing power, and not all team members’ computers were able to handle it efficiently. Some experienced crashes and bugs, leading to delays as data generation processes had to be restarted. To work around this bottleneck, we created a smaller sample dataset to test our code and modeling workflows. This allowed us to proceed with development and testing, so when the complete dataset was finally ready, we could integrate it seamlessly. While this approach helped minimize idle time, the delay in obtaining the full dataset affected our ability to fine-tune models, as the synthetic data carried forward some of the biases and limitations of the original small sample.

### 3. Impact of Limited Data on Modeling

The small and skewed original dataset impacted the quality of our synthetic data, which in turn influenced our models. Models such as LSTM and classification-based algorithms (like decision trees) are particularly sensitive to data diversity and volume. For example, a biased or unrepresentative dataset can result in poor generalization, limiting the model’s ability to predict accurately in real-world scenarios. This posed a challenge in achieving reliable insights from our analysis. To mitigate this, we optimized feature selection and tried tuning our models based on the characteristics of the dataset, though the limitations of data quality persisted throughout the modeling phase.

### 4. Coordination Among Team Members with Different Schedules

Balancing this project with other academic responsibilities, such as exams and coursework from different modules, made coordination challenging. It was difficult to align everyone’s schedule to work collaboratively on the same tasks at the same time. To manage this, we assigned each team member specific questions and domains to focus on, allowing them to work independently. After establishing a clean and synthetic dataset, each member took ownership of a particular aspect of the modeling and analysis, working at their own pace but with clear deliverables. This distributed approach enabled us to progress effectively, while maintaining accountability and minimizing delays due to scheduling conflicts.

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

