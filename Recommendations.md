# Challenges faced and Overcoming them

[Challenges Faced](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Challenges) has been mentioned in the before section

Limited Survey Duration:

To address the short survey period, we used synthetic data generation with the Gaussian Copula synthesizer to expand our dataset, simulating patterns observed in real survey responses. While this approach doesn’t replace semester-long data collection, it enabled us to approximate larger trends and provided a more comprehensive base for modeling and analysis.
Semester-Specific Applicability:

Although our data primarily covers term-time usage, we accounted for variability by identifying key factors influencing demand (e.g., peak travel times, high-traffic routes). These findings informed model assumptions that can be adjusted in future iterations when more comprehensive data—including summer and winter break patterns—becomes available.
Weekly Fluctuations in Shuttle Use:

To simulate possible variations across different weeks, we incorporated assumptions regarding high-demand periods (like exam weeks) and tested model responses under various scenarios. This proactive testing approach allows us to approximate how the model might respond to real-world fluctuations even with limited data coverage.
Dependency on Module Locations and Availability:

Recognizing the impact of module location changes, we structured our modeling framework to allow for easy updates each semester. By updating shuttle route data each semester to reflect module availability and location shifts, our model remains adaptable to changing campus dynamics, ensuring relevance in subsequent forecasts.
Assumptions on Consistency in Boarding and Housing Locations:

While this assumption simplifies the model, we noted that future versions could incorporate periodic updates on housing and boarding locations. This added step would better reflect actual user behavior and ensure that the model remains current with real-world data as users change housing or campus facilities.
Forecasting Limitations:

Our forecasting approach uses data from one semester to predict the next. This methodology is feasible within a research setting, but we recognize that real-world deployment would benefit from continuous data collection and semesterly model retraining. Regular updates and semesterly retraining would enable the model to adapt dynamically to shifts in demand.


# Insights gained during project


# Reflections on the team's approach and process

Our team deviated slightly from the Data Science Lifecycle. We did not go in depth into the business understanding aspect when we started on our project, which proved costly for the later steps. We focused on answering the business questions provided, which was technical in nature, instead of addressing the current issues stakeholders face and how our models can benefit them. As a result, our project's success was not measurable. This could have been mitigated by clearly defining the objectives and success criteria of the case study at the beginning of the project, so that we can focus on fulfilling these criteria in each step of the process. 

If we had done so, we would have created a survey that could collect all the data we needed for our analysis and modelling. Instead, our survey data was not comprehensive and we had to work around the limitations of our data, which results in inaccuracies in synthetic data being generated and our prediction models. This tells us the importance of integration of different components in the Data Science Process Lifecycle, and that there will be a trickle-down effect as the project progresses. 