# Optimization of the ISB Network

We want to optimize the current routes served by the ISB services, by either modifying the routes or supplement the network with new bus services. Our optimization aims to determine a route which can increase service efficiency and increase user satisfaction levels.

## User Satisfaction Metrics

We have determined that the most important features that defines user satisfaction is the route coverage of the bus services, punctuality and the safety of the users. We cannot quantify how route coverage will improve satisfaction, as our survey only collected users' satisfaction on the route coverage. Hence, we will use punctuality and safety to determine a satisfaction score.

In our algorithm, we remodeled punctuality into the time spent waiting for the buses, as we would require real-time data on the time differential between each buses' expected arrival time and actual arrival time at each bus stops, or survey data which tells us how long users had to wait after the expected arrival time, which we did not collect. We also remodeled safety into the crowdedness of the bus stops, which can give an indication of how packed the bus will be after users board the bus. This crowdedness data can be determined from the predicted demand.

### Calculation of priority score

The priority score seeks to tell us which bus stops are the busiest, hence we should designate an "express route" that plies through these bus stops. 

The formula for the priority score for each bus stop is as follows:

Priority Score = $\sum_i\$ (No. of people arriving to bus stop at minute $i$ $\times$ Minutes to next bus) + Weighted score of number of people waiting at the bus stop at minute $i$

If there are more people waiting at the bus stop, the score will be given a larger magnitude. 