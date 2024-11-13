## How can we accurately predict demand for public transport services?

Our goal is to forecast demand for the NUS Internal Shuttle Bus (ISB) service, identifying patterns in passenger demand across various times, routes, and locations within the campus. By understanding fluctuations and peak periods, this model aims to improve resource allocation and provide actionable insights for optimizing the ISB bus service at NUS.


### (a) Develop a demand forecasting model using historical data and survey responses. 

### (b) Identify key factors influencing demand fluctuations. 
![image](https://github.com/user-attachments/assets/18bc8e3a-09bf-4c54-bb2f-a03b41986666)


![image](https://github.com/user-attachments/assets/504a2e23-6549-4048-a701-b4ca26e14477)

### Modeling techniques considered
1. Long Short-Term Memory (LSTM): A type of recurrent neural network (RNN) specifically designed to handle sequences and time-dependent data. 
2. Autoregressive Integrated Moving Average (ARIMA): A widely used statistical model for time series forecasting, particularly suited to data with trends and seasonality.
3. Random Forest: An ensemble learning method that builds multiple decision trees and combines their outputs for more accurate predictions.

Ultimately, **LSTM** was chosen for its effectiveness in handling time-dependent patterns and ability to handle multiple features in a bus network context.

### Model selection criteria

In selecting the model, the following criteria were prioritized:

**Time Series Data Handling:** Forecasting demand requires the model to recognize patterns over time, such as daily and weekly fluctuations. 

**Memory of Past Information:** Since demand on a given day may relate to previous days or weeks, the model needs to retain relevant information over sequences, particularly for recognizing recurring trends. For example, demand for public transport often follows certain repeating patterns, such as higher demand on weekdays and lower demand on weekends, or specific peak hours during the day. Additionally, certain recurring events, like exams or holidays, may cause predictable shifts in demand.

**Ability to Handle Multivariate Data:** Since demand for the ISB service is influenced by multiple factors (e.g., time of day, day of the week, weather), the model needed to handle multivariate inputs and understand how these features interact.


### Detailed description of the chosen model(s)

Considering our dataset, we wanted to use a time-dependent model that caters to multivariate data. The final model is an LSTM-based neural network structured as follows:
**LSTM Layers:** Two layers with 50 units each to capture both short-term and long-term dependencies in the sequence data.

**Dropout Layer:** A 0.1 dropout rate to prevent overfitting and improve generalization on unseen data.

**Output Layer:** A dense output layer with a single node for predicting the demand for each time step.

**Custom Loss Function:** A custom loss function that penalizes negative predictions ensures realistic, non-negative predictions of demand. The model’s parameters, including batch size, number of epochs, and optimizer (Adam), were fine-tuned through cross-validation.


### Model performance metrics and interpretation

1. Plot Actual vs. Predicted Demand
    - Can see that the model plots the dataset and follows the pattern of Actual Demand to a certain extent.
2. Mean Absolute Error (MAE) + Mean Absolute Percentage Error (MAPE)
    - Issues faced:
        - Due to limited data that we have obtained, most demand were either 0 or 1. This causes minor prediction deviations to have a relatively large impact on MAE and MAPE. 
        - For instance, predicting a 2 instead of a 1 results in an absolute error of 1, which is significant when most values are low.
        - This might also be caused by the small sample size of 13355 used to train the model. 13355 total sample size -> average of 1907 unique bus demands in a day -> average of 238 unique bus demands in a day for each bus among all bus stops.


![image](https://github.com/user-attachments/assets/ec1abfd5-49b8-4ae6-a0ee-c3ed8495fb16)
MAE: 2.284301606922126
![image](https://github.com/user-attachments/assets/06422941-397e-4abf-a463-141d0c7a6c14)



### Limitations of the Current Approach

### Suggestions for Model Improvements

### Disclaimer
Due to the limited size of our survey response dataset, the evaluation metrics for different models may not provide fully accurate or reliable measures of model performance. While efforts were made to expand the dataset through synthetic data generation, the small number of initial responses restricts the models’ ability to capture the full range of user behavior and sentiment patterns.

