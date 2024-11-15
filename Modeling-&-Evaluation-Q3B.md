# Optimizing capacity allocation
Our goal is to optimize bus capacity allocation for the NUS Internal Shuttle Bus (ISB) service, ensuring that demand is met with the fewest buses possible. By balancing passenger satisfaction with operational costs, this model aims to improve the efficiency of the ISB bus service at NUS while minimizing the number of buses needed.

## Modeling Techniques Considered
1. Rule-Based Heuristic: A decision-making process based on predefined rules that determine the optimal allocation of buses based on peak demand and bus stop priorities.

2. Linear Programming (LP): A mathematical method used to determine the optimal allocation of buses, minimizing the number of buses used while meeting the demand at each stop.

Ultimately, a **Rule-Based Heuristic model** was chosen for its simplicity and effectiveness in managing demand across various bus stops while adhering to the constraints of limited resources.

## Model Selection Criteria
1. Demand Handling: The model should account for fluctuating demand at different times and bus stops, ensuring that buses are allocated based on demand patterns.

2. Simplicity and Interpretability: Since the model will be used to inform operational decisions, it was important to choose a model that is easy to implement and understand, without requiring complex data inputs or extensive computational resources.

3. Compatibility: The model should be compatible with preceding code and infrastructure.

## Detailed Description of the Chosen Model
The chosen model is a Rule-Based Heuristic, structured as follows:

Bus Journey Calculation: First, we calculate how many trips a bus can take per the specified time interval on a given route. The time taken for one trip is based on the total travel time between the first and last stops. If a bus can make multiple trips in the specified time interval, this reduces the total number of buses required.

Demand-Driven Allocation: Buses are allocated to routes based on the stop with the highest demand. This assumption is made under the premise that if we cater to the highest-demand stop, demand at other stops along the route will be met as well, due to the cyclical nature of passengers getting on and off the bus.

Express Bus Demand Calculation: The demand for the express bus is calculated using a ratio of the total demand at the bus stops the express bus serves. Since we do not have direct demand data for the express bus, a ratio is applied to estimate the demand, with the assumption that the express bus will alleviate congestion at high-demand hotspots. The ratio suggests an estimated number of passengers who would choose the express bus based on possible factors, such as convenience, reduced travel time, or reduced congestion on regular routes. 

Iterative Optimization: The model uses an iterative approach to optimize bus allocation, adjusting the demand ratios and recalculating the number of buses assigned to each route and the express bus until the number of buses required is minimized. The ratio acts as a flexible guide to optimize the distribution of passengers across the regular and express routes.

### Assumptions made in the model:
Demand Allocation is Proportional: The model assumes that demand for the express bus is proportional to the total demand at the bus stops the express bus serves. This means that if one area experiences a surge in demand, a higher proportion of passengers will opt for the express bus, relieving congestion on the regular buses.

High-Demand Stops Will Benefit from Express Bus Service: The express bus is assumed to serve high-demand hotspots. It is expected that the express bus will attract passengers from these areas, particularly during peak demand times, reducing the burden on regular buses.

Iterative Adjustment Leads to Optimal Allocation: The model assumes that adjusting the ratio of express bus demand iteratively will converge toward an optimal solution where the total number of buses used is minimized. This iterative process involves refining the ratio of demand for the express bus and recalculating the number of buses required until the minimum fleet size is reached while still fulfilling passenger demand. This ratio can act as a starting point for operators to adjust the express bus allocation based on observed passenger response and feedback over time.

Passenger Behavior is Predictable and Stable: It is assumed that passengers will always behave favorably in response to the express bus service, with a sizable number of passengers willing to shift to the express bus.


## Model Performance Metrics and Interpretation
Model Performance Metrics:
1. Total Buses Used: The number of buses required across all routes is minimized, with the goal of reducing the total fleet size while still meeting demand.
2. Passenger Satisfaction: We track demand fulfillment and ensure that the demand at high-priority stops is fully met, aiming for a smooth and efficient passenger experience.

Key aspects of the model output:

1. Number of Buses per Route: Number of buses required for each specific route based on factors like time of day, route characteristics, and expected demand.
2. Total Number of Buses: Total number of buses needed across all routes during the specified time period, which is the sum of the buses allocated to each route. This allows for better planning of fleet utilization, helping to reduce idle buses and avoid fleet shortages.

# Evaluation
## Evaluation of Model against Business Objectives
Although the model successfully directs buses to high-demand stops, thereby improving efficiency, it does not account for nuanced variations in demand across all stops. This could limit its flexibility to adapt when demand shifts unexpectedly. While the iterative approach aims to optimize allocations, it might fall short if actual demand patterns diverge from the model’s assumptions. By focusing on minimal fleet usage, the model aligns with cost-minimising goals, though its reliance on heuristic and iterative methods may reduce forecasting accuracy. If demand estimates differ significantly from real-world patterns, this could lead to increased costs through last-minute resource adjustments, added maintenance, or operational inefficiencies. In summary, while the model provides a theoretical framework for reducing fleet size and improving efficiency, its simplified assumptions and limited adaptability may impact performance under variable or high-demand conditions, potentially affecting both passenger satisfaction and operational costs. This model should hence be considered as a tool to inform decision-making, rather than one that makes decisions.

## Limitations of the Current Approach
Assumption of Demand Fulfillment: The model assumes that by meeting the demand at the highest-demand stop, demand at other stops will automatically be fulfilled. While this is a reasonable assumption in most cases, it may not always hold true, especially in more complex routes with varied passenger flows. One possible method of addressing this would be to using origin-destination (OD) flow models to track how passengers move along the route, better predicting the demand at each stop without over-relying on the highest-demand stop.

Lack of Real-Time Demand Data for Express Bus: Since demand for the express bus is estimated using a ratio, it may not always accurately reflect the actual demand. This limitation can be addressed by calculating demand as the number of people whose trips are within the stops in the express bus route, which we did not do due to the extensive computational resources and a large amount of processing time required. 

Shorter Time Interval: The model currently operates on shorter time intervals of 15 minutes, aiming to account for the dynamic nature of demand fluctuations. While this approach can capture rapid changes, it may not provide the most meaningful insights for bus operators. Shorter intervals can make it challenging to address broader demand patterns or sustained peaks, which are often more relevant for practical scheduling and resource allocation. This can be addressed by considering demand over a longer period of time, focusing on the top 5 peak demand windows per day or multiple days, helping operators plan for the highest-impact periods without being overwhelmed by minor fluctuations.

Lack of Real-Time Road Conditions and Speed Data: The model does not account for real-time road conditions or bus speeds, impacting accuracy. This means it can only serve as a general guide rather than an accurate real-time demand predictor. Factoring in real-time data could improve its responsiveness and relevance for operators.

## Suggestions for Model Improvements

Incorporate Real-Time Data: Use real-time passenger counts and GPS data to refine demand estimates for both regular and express buses, improving the accuracy of capacity allocation.

Hybrid Optimization Techniques: Combine genetic algorithms or simulated annealing with the existing optimization method to solve complex, large-scale bus allocation problems, allowing the model to consider more objectives (e.g. minimizing delays).
