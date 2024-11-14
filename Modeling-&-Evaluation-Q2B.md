# Optimization of the ISB Network

We want to optimize the current routes served by the ISB services, by either modifying the routes or supplement the network with new bus services. Our optimization aims to determine an express bus route, which when integrated into the current bus network, can increase service efficiency and increase user satisfaction levels.

## Algorithm
We want to find out what are the choke points in the ISB network at peak periods. Choke points are defined as the bus stops where the number of people waiting and the man-minutes spent waiting is relatively higher compared to the other bus stops. The algorithm will calculate a user satisfaction score for all the bus stops, and return an output that gives us the top 5 choke points. 5 is chosen as the number of bus stops due to:

* **Reduced Stop Frequency**: Fewer stops allow buses to travel faster and reduce overall travel time. The bus service can focus on high-demand areas which maximizes service efficiency.
* **Optimal Waiting Time**: The route can operate at a higher frequency due to less stoppages, and the buses are likely to experience delays from stopping frequently, allowing for better predictability.

###  User Satisfaction Metrics

We have determined that the most important features that defines user satisfaction is the route coverage of the bus services, punctuality and the safety of the users. We cannot quantify how route coverage will improve satisfaction, as our survey only collected users' satisfaction on the route coverage. Hence, we will use punctuality and safety of users to determine a satisfaction score.

In our algorithm, we remodeled punctuality into the time spent waiting for the buses, as we would require real-time data on the time differential between each buses' expected arrival time and actual arrival time at each bus stops, or survey data which tells us how long users had to wait after the expected arrival time, which we did not collect. We also remodeled safety into the crowdedness of the bus stops, which can give an indication of how packed the bus will be after users board the bus. This crowdedness data can be determined from the predicted demand.

### Calculation of Priority Score

The priority score seeks to tell us which bus stops are the busiest, hence the express route will serve these bus stops. 

The formula for the priority score for each bus stop is as follows:

Priority Score = $\sum_i\$ (No. of people arriving to bus stop at minute $i$ $\times$ Minutes to next bus) + Weighted score of number of people waiting at the bus stop at minute $i$

If there are more people waiting at the bus stop, a larger weight will be given.

## Evaluation

### Limitations of current approach

**Limited factors considered**: The priority score is currently calculated only based on waiting time and crowdedness of the bus stops, and other factors such as connectivity are not being considered. While efficiency can be improved by addressing waiting time and crowdedness, these other factors can help to determine whether a new bus route should serve the bus stop.

**Dependence on predicted demand data**
The calculations of scores are highly dependent on the demand provided by the prediction model. If the model is inaccurate, it could lead to inaccuracies in the priority scores. For example, if the demand for bus K at Kent Vale is wrongly predicted to be higher than actual, the number of man-minutes spent waiting will be skewed, which the algorithm will wrongly determine that Kent Vale has a high priority score, when in fact the actual demand for it is low. 

### Suggestions for Model Improvement

**Leverage advanced optimization techniques**: We can consider optimization methods such as genetic algorithms to optimize stop selection and route configuration. These methods can efficiently explore large solution spaces and find near-optimal routes with complex criteria.

**Integration with other public transportation modes**: We can assign higher weights to bus stops that are in close proximity to public bus stops or MRT stations, as it improves the overall connectivity of the network.

**Conduct sensitivity analysis**: We can test how changes in the priority scoring criteria affect the express route structure, so that we can identify which factors are the most influential and can fine-tune the weights.