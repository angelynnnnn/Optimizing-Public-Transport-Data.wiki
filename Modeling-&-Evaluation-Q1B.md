## How can we accurately predict demand for public transport services?

Our goal is to forecast demand for the NUS Internal Shuttle Bus (ISB) service, identifying patterns in passenger demand across various times, routes, and locations within the campus. By understanding fluctuations and peak periods, this model aims to improve resource allocation and provide actionable insights for optimizing the ISB bus service at NUS.


### (a) Develop a demand forecasting model using historical data and survey responses. 

### (b) Identify key factors influencing demand fluctuations. 

### Modeling techniques considered
1. Long Short-Term Memory (LSTM): A type of recurrent neural network (RNN) specifically designed to handle sequences and time-dependent data. 
2. Autoregressive Integrated Moving Average (ARIMA): A widely used statistical model for time series forecasting, particularly suited to data with trends and seasonality.
3. Random Forest: An ensemble learning method that builds multiple decision trees and combines their outputs for more accurate predictions.

Ultimately, LSTM was chosen for its effectiveness in handling time-dependent patterns and ability to handle multiple features in a bus network context.

### Model selection criteria

Considering our dataset, we wanted to use a time-dependent model that caters to multivariate data. 

**Time Series Data Handling:** Demand forecasting for public transport requires learning patterns over time (daily, weekly, or seasonal variations). LSTM networks are designed to capture such long-term dependencies and trends better than standard regression or traditional neural networks.

**Memory of Past Information:** LSTMs have memory cells that allow them to retain information over long sequences, making them well-suited for sequential data where previous time points influence future points. This capability is particularly useful in public transport demand, where demand on a given day might depend on previous patterns, such as workweek trends or seasonal changes.

**Ability to handle Multivariate data:** By using multiple features, LSTMs can capture the interdependencies between various variables. For instance, in public transport, demand can depend on the time of day, day of the week, and even weather conditions. The LSTM can analyze how these features affect demand both individually and in combination with one another.


### Detailed description of the chosen model(s)


### Model performance metrics and interpretation





### Limitations of the Current Approach

### Suggestions for Model Improvements

### Disclaimer
Due to the limited size of our survey response dataset, the evaluation metrics for different models may not provide fully accurate or reliable measures of model performance. While efforts were made to expand the dataset through synthetic data generation, the small number of initial responses restricts the models’ ability to capture the full range of user behavior and sentiment patterns.




