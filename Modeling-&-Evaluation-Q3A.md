# What is the significance of understanding common travel patterns exhibited by users of the NUS ISB Service?

When we consider the optimisation of transport services such as the NUS ISB Service, it is only natural that we look at the efficiency of such services in performing their main function, that is, to bring users from their current location to their desired destination. Prior to any attempts at optimisation, we must first analyse the present situation to identify possible/ideal areas of focus and/or improvement. In order to do so, it is essential for us to have an understanding of users' travel patterns (based on the ISB Service) as this is crucial to deriving the demands of consumers with respect to the service's ability to carry out its main purpose. 

In the case of the NUS ISB Service, some key areas that are worth analysing include:
* The distribution of bus usage across all provided services
* The existence of peak periods across specific time periods
* Highly utilised (or under-utilised) locations, bus stops to be more specific
* Popular/Unpopular routes, as a derivative of the earlier point

These factors will allow us to determine if the current resource allocation i.e quantity and frequency of buses is sufficient to cater to the needs of all concurrent users. Furthermore, it enables us to look at the sufficiency of existing routes and consider the optimisation of bus routes, in terms of the need for specific bus stops, as well as adjustments to buses' pathing and scheduling to reduce costs of operation. In addition, taking into account the existence of user clusters can also be beneficial in identifying user-specific trends and allow us to cater to the needs of each subgroup of ISB Service users more adequately.

# Explanation of Visualisation Choices

For the purpose of analysis, rather than using models, different visualisation technique should instead be considered. Using the appropriate visualisation techniques enables us to understand our data more easily, clearly, and derive more meaningful conclusions from the data, as well as allow other readers to interpret and understand our project with clarity.

## General Travel Patterns

First, we need to look at general travel patterns to decide which areas will yield more valuable insights upon analysis. One of the most relevant statistics for illustrating general travel patterns exhibited by users of the ISB Service is the count, or number of trips. The data can easily be stored in data frames and read directly from there for further analysis. For the purpose of better readability and showing and emphasising contrast between variables, visualisations such as bar charts and line graphs were used, as can be seen below.

With regards to transport-related issues, time is also an important factor to consider. Here, we wanted to identify peak and lull periods for the bus services, and so again, the count of trips is an important statistic. Since time is a continuous variable, it is better to visualise the relationship between number of trips and time with continuous histograms or line plots. Eventually, line graphs were chosen for better readability, since the initial time interval used is relatively large.

It can be helpful to know the differences in travel durations depending on the bus service used. Linking back to users' responses regarding their satisfaction of factors such as frequency and punctuality, we can attempt to evaluate if certain bus routes are too long, or if unnecessary locations are being covered, and more. Once more, the count of trips is a useful statistic for us to visualise, and since our survey data recorded trip durations as categorical variables, bar charts were used. In addition, the trip duration categories are ordered in ascending manner, enabling a mild emulation of a distribution curve, beyond serving as a more logical presentation format.

## Bus Stop Population

Initially, raw heatmaps indicating boarding and alighting locations, or equivalently start and end points, were considered to highlight frequently-taken routes. However, due to the overlap of portions of bus routes across bus services, as well as the large number of bus stops in NUS that would cause the heatmaps to be incredibly large, dense and hence hardly readable, this manner of heatmap visualisation was ruled out. Instead, a heatmap of bus stop location against time was used to indicate the population density at each bus stop within specific time intervals, in combination with bar charts for each bus service indicating the popularity of bus stops for starting/ending trips.

## Factoring in User Clusters

From the earlier [section](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Modeling-&-Evaluation-Q2A), we have discovered that users can be clustered most distinctly based on their purpose of travel/bus usage. It is therefore helpful for us to reapply the prior visualisations, now additionally grouping by the primary purpose of bus usage, to observe potential difference across different clusters of users in terms of their average travel patterns.

Lastly, not only do we want to observe possible variance across user clusters in terms of unique peak hours, we want to pinpoint the peak periods more accurately by splitting up the current time intervals of 1 hour into smaller, more numerous time intervals of 10 minutes. Hence, we reapply the data onto the line graph over time, except this time we use smaller time intervals.

Overall, these visualisations serve as a tangible, more easily digestible representation of trends and travel patterns within our data. The key findings and further analysis can be found in the later [Analytical Findings](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Analytical-Findings-Group-A) page.

## Sample Visualisations for General Travel Patterns

![image](https://github.com/user-attachments/assets/0caafbc1-6d3f-4992-b905-7db71c98a3c5)

![image](https://github.com/user-attachments/assets/813db032-8151-46b6-b352-080494043bb2)

![image](https://github.com/user-attachments/assets/2d90cb72-9836-446a-b342-28172f108f6e)

## Sample Visualisations for Bus Stop Population

![image](https://github.com/user-attachments/assets/f9188f9e-8384-4d0f-b2ea-dad371a04b3d)

![image](https://github.com/user-attachments/assets/24795ded-d2d3-471e-be6d-23fb340ff8ff)

##

![image](https://github.com/user-attachments/assets/a0ad9b49-c87a-4bc7-9d75-b3b751e81be6)

![image](https://github.com/user-attachments/assets/2cc1aa40-f6a9-402d-98f6-062935ad5c54)

![image](https://github.com/user-attachments/assets/8847fd0b-5bec-48a3-a1b7-30d08c5f165e)

![image](https://github.com/user-attachments/assets/f1d84f53-b48a-4263-971c-ec63f2bb00f2)

![image](https://github.com/user-attachments/assets/5ea584ee-1615-499b-9763-37f62e5921b8)

![image](https://github.com/user-attachments/assets/79bb8c2e-a582-4e67-a3c2-b59777aa10ee)

![image](https://github.com/user-attachments/assets/7f9787ad-7b66-4e1d-9d08-0eaea06ea6a5)

# Evaluation of Visualisation Methods

The goal was to build visualisations that improved our efficiency of reading and drawing conclusions for our data with respect to common travel patterns exhibited by ISB service users. As a whole, the visualisations used were simple and sufficient to derive basic yet meaningful results from. However, it must be acknowledged that the simplicity and lack of variety in visualisation methods means that we were unable to draw more complex relationships between all available variables from our data set, whether or not they are relevant to the business understanding or not.

Specifically, there are 2 main areas of improvement. Firstly, while having the graphs over time display over relatively large time intervals can be useful in identifying general hours or periods of high activity, it might be more helpful to also accompany that with graphs over time that are continuous i.e not using time intervals or having infinitesimally small intervals, in order to capture specific bus timings and schedules more accurately. 

Secondly, rather that simply using plain heatmaps to show geospatial relationships, packages such as folium could have been considered. The usage of maps identical to the bus routes for the ISB Service will certainly help us contextualise and visualise the problem more clearly. For instance, relationships and conclusions with regards to facilities visible on the map can be drawn more easily. Furthermore, bus routes and bus crowdedness can be mapped out more easily, and problematic locations/zones with respect to specific bus services can be pinpointed as well.

## Additional Comments

It can be observed across the various sections of analysis that the data is not entirely consistent with ISB Service operations. For one, looking at the number of trips across the day, there is an obvious absence of data for the 2100H - 2300H, even though the buses operate from 0700H - 2300H. Moreover, the presence of many void entries should be noted. For instance, just from the bar graph displaying the count of trips at bus stops with respect to the A1 bus service, it can be clearly seen that 0 trips start from the location "Opp UHC", and also 0 trips end at the locations "PGP Terminal", "University Hall" and "YIH". Obviously, it does not make sense that there are locations where literally nobody boards/alights from. Therefore, we must acknowledge the limitations of our data, which very likely lacks entries for certain bus services/stops. The absence of essential data points further influences the generation of synthetic data, which emulates the spread of variables for the pre-existing data points. This is also addressed in the [Lessons Learned](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Lessons-Learned) page later.