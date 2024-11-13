## How can we accurately predict demand for public transport services?

User satisfaction with the public transport system can be influenced by several factors, each affecting how users perceive and experience their journeys. In the survey that the group has created and sent out, users were asked to rate their satisfaction with various factors, in particular the frequency of buses, punctuality, cleanliness, safety, route coverage, and crowdedness. 

### (a) Develop a demand forecasting model using historical data and survey responses. 

### (b) Identify key factors influencing demand fluctuations. 

### Modeling techniques considered


### Model selection criteria

Considering our dataset, we wanted to use a time-dependent model that caters to multivariate data. 

Time Series Data Handling: Demand forecasting for public transport requires learning patterns over time (daily, weekly, or seasonal variations). LSTM networks are designed to capture such long-term dependencies and trends better than standard regression or traditional neural networks.

Memory of Past Information: LSTMs have memory cells that allow them to retain information over long sequences, making them well-suited for sequential data where previous time points influence future points. This capability is particularly useful in public transport demand, where demand on a given day might depend on previous patterns, such as workweek trends or seasonal changes.

Ability to handle Multivariate data: By using multiple features, LSTMs can capture the interdependencies between various variables. For instance, in public transport, demand can depend on the time of day, day of the week, and even weather conditions. The LSTM can analyze how these features affect demand both individually and in combination with one another.

### Detailed description of the chosen model(s)


### Model performance metrics and interpretation





### Limitations of the Current Approach

### Suggestions for Model Improvements

### Disclaimer
Due to the limited size of our survey response dataset, the evaluation metrics for different models may not provide fully accurate or reliable measures of model performance. While efforts were made to expand the dataset through synthetic data generation, the small number of initial responses restricts the models’ ability to capture the full range of user behavior and sentiment patterns.




