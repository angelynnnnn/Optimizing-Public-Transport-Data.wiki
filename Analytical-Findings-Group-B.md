## Question 1: 

### (b) Key factors influencing demand fluctuations

To identify key factors that influence demand fluctuations for the NUS ISB bus service, we analyzed the correlation matrix between various consumer-based features and the count of passengers.

`bus_stop_board`: The strongest correlation observed was with the feature bus_stop_board (correlation of 0.25). This indicates that the specific bus stop where passengers board plays a significant role in demand variations. Certain stops likely experience higher demand due to their location, proximity to popular facilities, or high-density areas.

`time_start`: The feature time_start, which indicates the time passengers begin their journey, also showed a correlation with demand, at 0.14. This suggests that demand fluctuates based on the time of day, with certain times likely seeing increased usage due to peak hours, class schedules, or other time-based factors.

These correlations highlight that location and time are the primary factors influencing demand fluctuations. Although these correlation values are relatively low, they are still useful for identifying patterns in demand. 

![image](https://github.com/user-attachments/assets/18bc8e3a-09bf-4c54-bb2f-a03b41986666)

In addition to consumer-based features, we examined the correlation matrix for time-based factors to better understand their impact on demand:

`minute`: The strongest correlation was found with the minute at which the journey begins, with a correlation of 0.53. This suggests that specific intervals within each hour significantly affect demand, possibly due to scheduled start times for classes that lead to consistent surges at specific minutes.

`is_weekends`: The feature indicating whether the trip occurs on a weekday or weekend (is_weekends) showed a correlation of 0.43. This indicates a substantial difference in demand patterns between weekdays and weekends, likely due to varying campus activity levels, with weekends typically seeing reduced usage.

These time-based factors—particularly the minute mark within the hour and the weekday/weekend distinction—have a notable impact on demand, highlighting the importance of scheduling and routine timing in influencing ridership. By incorporating these time-based elements, the model can capture and predict fluctuations more accurately, aligning with campus rhythms and peak times.


![image](https://github.com/user-attachments/assets/504a2e23-6549-4048-a701-b4ca26e14477)


## Question 2:

By calculating the priority scores for different user-defined time periods, we are able to get the top 5 bus stops which the express route should serve. The bus stops are not fixed for different days and time periods, and the user will be able to modify the parameters to get the optimal route based on their data inputted. Based on our data, there is a trend that Museum, COM3, Kent Ridge Bus Terminal and Opposite KR MRT are among the busiest bus stops for different periods.

The map shown in the app also shows the optimized route that will go through the 5 bus stops. This route is determined by the Mapbox Optimization API, and it is the route that requires the shortest time to visit all 5 stops. 

## Question 3:

The key analytical finding from multiple simulations across various peak hours and days indicates that the optimal total number of buses required for efficient service is consistently around 17. For high-demand routes like A1, A2, D1, D2, and K, which primarily serve the Kent Ridge campus, the number of buses typically falls within the range of 2-3 per route, reflecting their shorter loop distances within the main campus area. In contrast, BTC generally requires a higher allocation of 3-4 buses, likely due to the greater travel distance between stops. The E route, which covers a shorter route segment, usually has a lower bus allocation of 1-2, likely due to the limited distance it covers. The EX route was generally allocated 1 bus due to the smaller number of stops in its route that allowed the bus to take more trips.

Given these insights, it is recommended to maintain a fleet of at least 20 buses in total. This accounts for the 17 buses identified as necessary for regular operations, with the additional buses allocated for refueling, routine maintenance, and standby purposes to ensure minimal service disruption. This will help to maintain smooth operations during peak demand hours while accommodating the logistical needs of the fleet.
