# Question 1: 

### (b) Key factors influencing demand fluctuations

By plotting the correlation matrix of consumer based features and the counts, we can see that there is the highest correlation for `bus_stop_board` which is the bus stop which people board from followed by `time_start` in which people started their journey.

![image](https://github.com/user-attachments/assets/18bc8e3a-09bf-4c54-bb2f-a03b41986666)


![image](https://github.com/user-attachments/assets/504a2e23-6549-4048-a701-b4ca26e14477)


# Question 2:

By calculating the priority scores for different user-defined time periods, we are able to get the top 5 bus stops which the express route should serve. The bus stops are not fixed for different days and time periods, and the user will be able to modify the parameters to get the optimal route based on their data inputted. Based on our data, there is a trend that Museum, COM3, Kent Ridge Bus Terminal and Opposite KR MRT are among the busiest bus stops for different periods.

The map shown in the app also shows the optimized route that will go through the 5 bus stops. This route is determined by the Mapbox Optimization API, and it is the route that requires the shortest time to visit all 5 stops. 

# Question 3:

The key analytical finding from multiple simulations across various peak hours and days indicates that the optimal total number of buses required for efficient service is consistently around 17. For high-demand routes like A1, A2, D1, D2, and K, which primarily serve the Kent Ridge campus, the number of buses typically falls within the range of 2-3 per route, reflecting their shorter loop distances within the main campus area. In contrast, routes servicing the Bukit Timah Campus (BTC) generally require a higher allocation of 3-4 buses, likely due to the greater travel distance between locations. The E route, which covers a shorter route segment, usually has a lower bus allocation, likely due to the limited distance it covers.

Given these insights, it is recommended to maintain a fleet of at least 20 buses in total. This accounts for the 17 buses identified as necessary for regular operations, with the additional buses allocated for refueling, routine maintenance, and standby purposes to ensure minimal service disruption. This will help to maintain smooth operations during peak demand hours while accommodating the logistical needs of the fleet.
