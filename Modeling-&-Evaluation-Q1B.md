## How can we accurately predict demand for public transport services?

Our goal is to forecast demand for the NUS Internal Shuttle Bus (ISB) service, identifying patterns in passenger demand across various times, routes, and locations within the campus. By understanding fluctuations and peak periods, this model aims to improve resource allocation and provide actionable insights for optimizing the ISB bus service at NUS.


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

**Adaptability to Nonlinear Patterns:** Demand for bus services is influenced by complex, nonlinear relationships between features, such as the interaction between time of day, location, and specific bus routes.

### Detailed description of the chosen model(s)

#### Multivariate Inputs:
The model uses a variety of features to capture temporal, location-based, and service-specific influences on demand. The input features include:

`is_weekend`: A binary indicator (1 for weekends, 0 for weekdays) to account for differences in weekday vs. weekend demand patterns.

`hour`: The hour of the day when the journey began, capturing broad temporal variations, such as peak hours.

`minute`: The exact minute mark within the hour, accounting for finer-grained time-dependent patterns in demand.

`is_peak`: A binary variable (1 for peak hours, 0 otherwise), representing periods of high demand, such as class start and end times.

`day_of_the_week`: Encodes the specific day of the week (Monday through Sunday), to capture recurring weekly demand trends.

`bus_stop_board`: The specific bus stop where passengers boarded, reflecting location-based variations in ridership.

`ISB_Service`: The bus service used (e.g., A1, D2), capturing route-specific demand dynamics.

These features collectively form a multivariate time series, where the target variable (demand) is predicted based on its dependency on these features.

#### Model Architecture and Hyperparameters:

Considering our dataset, we wanted to use a time-dependent model that caters to multivariate data. The final model is an LSTM-based neural network structured as follows:

**LSTM Layers:** Two layers with 50 units each to capture both short-term and long-term dependencies in the sequence data.

**Dropout Layer:** A 0.1 dropout rate to prevent overfitting and improve generalization on unseen data.

**Output Layer:** A dense output layer with a single node for predicting the demand for each time step.

**Custom Loss Function:** A custom loss function that penalizes negative predictions ensures realistic, non-negative predictions of demand. It uses Mean Squared Error as the backbone loss function.

The model’s parameters, including batch size, number of epochs, and optimizer (Adam), were fine-tuned through cross-validation. 


### Model performance metrics and interpretation

1. Plot Actual vs. Predicted Demand
    - We can see that the model plots the dataset and follows the pattern of Actual Demand to a certain extent.
2. Mean Absolute Error (MAE) + Mean Absolute Percentage Error (MAPE)
    - We attempted to reduce the MAE by adjusting the parameters of the model such as the layers, epoch and units in the LSTM model. 


**Predicted and Actual Demand for Each Bus Stop: D1**

MAE: 2.284301606922126
![image](https://github.com/user-attachments/assets/ec1abfd5-49b8-4ae6-a0ee-c3ed8495fb16)


**Predicted and Actual Demand for Each Bus Stop: A2**

MAE: 3.170909090909091
![image](https://github.com/user-attachments/assets/06422941-397e-4abf-a463-141d0c7a6c14)


### Limitations of the Current Approach

**Requirement for Predefined Input Variables:** LSTM models require a complete set of input variables for each prediction, meaning that all relevant factors must be provided before the model can generate demand forecasts. This necessitated a shift from consumer-based variables (e.g., survey responses about travel purpose or preferences) to more consistent, time-based variables (e.g., hour, minute, day of the week) to ensure compatibility. This change potentially limits the model’s ability to incorporate detailed consumer behavior factors, focusing instead on temporal patterns.

Additionally, the current approach to forecasting demand for the NUS ISB bus service faces several limitations due to the characteristics of the dataset:

**Low Demand Values:** Most demand values in the dataset are either 0 or 1, which means that even minor deviations in predictions can have a relatively large impact on error metrics such as Mean Absolute Error (MAE) and Mean Absolute Percentage Error (MAPE). For example, predicting a value of 2 instead of 1 results in an absolute error of 1, which is significant relative to the small demand values.

**Sensitivity to Prediction Deviations:** Because of the predominance of low values, standard error metrics may not accurately reflect the model’s predictive quality, as small deviations lead to relatively high percentage errors. This sensitivity can make the model’s performance appear poorer than it may actually be in practical terms.

**Limited Sample Size:** The model was trained on a sample of 13,355 observations, which corresponds to an average of 1,907 unique bus demands across all stops per day, and approximately 238 unique demands per day for each bus across all stops. This limited data sample restricts the model’s ability to capture diverse demand patterns and reduces its generalizability to new data, especially for low-demand scenarios.

These limitations suggest that while the model can provide baseline forecasts, its accuracy and reliability are constrained by data sparsity, which particularly affects predictions at the lower end of the demand scale.


### Suggestions for Model Improvements

**Expand Dataset with Additional Data Sources:** Collect more data points to increase the robustness of the model. For instance, use external sources to enrich the dataset with variables like weather, traffic conditions, or calendar events, which could help the model better capture demand fluctuations.

**Feature Engineering for Seasonal and Contextual Patterns:** Add features that capture specific recurring trends, such as semester breaks, examination periods, or campus events, to help the model better understand cyclical demand patterns.

**Regularly Retrain the Model:** To maintain accuracy, set up a process for periodic retraining with recent data, especially if demand patterns change over time due to new factors, policies, or semester schedules. This keeps the model updated and able to adapt to shifts in demand.

### Disclaimer
Due to the limited size of our survey response dataset, the evaluation metrics for different models may not provide fully accurate or reliable measures of model performance. While efforts were made to expand the dataset through synthetic data generation, the small number of initial responses restricts the models’ ability to capture the full range of user behavior and sentiment patterns.

