# What is the significance of understanding common travel patterns exhibited by users of the NUS ISB Service?

When we consider the optimisation of transport services such as the NUS ISB Service, it is only natural that we look at the efficiency of such services in performing their main function, that is, to bring users from their current location to their desired destination. Prior to any attempts at optimisation, we must first analyse the present situation to identify possible/ideal areas of focus and/or improvement. In order to do so, it is essential for us to have an understanding of users' travel patterns (based on the ISB Service) as this is crucial to deriving the demands of consumers with respect to the service's ability to carry out its main purpose. 

In the case of the NUS ISB Service, some key areas that are worth analysing include:
* The distribution of bus usage across all provided services
* The existence of peak periods across specific time periods
* Highly utilised (or under-utilised) locations, bus stops to be more specific
* Popular/Unpopular routes, as a derivative of the earlier point

These factors will allow us to determine if the current resource allocation i.e quantity and frequency of buses is sufficient to cater to the needs of all concurrent users. Furthermore, it enables us to look at the sufficiency of existing routes and consider the optimisation of bus routes, in terms of the need for specific bus stops, as well as adjustments to buses' pathing and scheduling to reduce costs of operation. In addition, taking into account the existence of user clusters can also be beneficial in identifying user-specific trends and allow us to cater to the needs of each subgroup of ISB Service users more adequately.

# Explanation of Visualisation Choices

## General Travel Patterns

First, we need to look at general travel patterns to decide which areas will yield more valuable insights upon analysis. One of the most relevant statistics for illustrating general travel patterns exhibited by users of the ISB Service is the count, or number of trips. The data can easily be stored in data frames and read directly from there for further analysis. For the purpose of better readability and showing and emphasising contrast between variables, visualisations such as bar charts and line graphs were used.

![image](https://github.com/user-attachments/assets/0caafbc1-6d3f-4992-b905-7db71c98a3c5)

![image](https://github.com/user-attachments/assets/63196ea6-dbde-4a38-876f-9f63d895acc5)

In particular, we note stark differences in usage across bus services and day of the week. From here, we can attempt to identify peak hours and lull periods for bus usage, splitting further by bus service number and day of the week to check for differences across these variables, as shown below:

![image](https://github.com/user-attachments/assets/813db032-8151-46b6-b352-080494043bb2)

![image](https://github.com/user-attachments/assets/d8df5806-5b4d-4fe6-b5bd-104ea876429d)

It can be helpful to know the differences in travel durations depending on the bus service used. Linking back to users' responses regarding their satisfaction of factors such as frequency and punctuality, we can attempt to ...

![image](https://github.com/user-attachments/assets/2d90cb72-9836-446a-b342-28172f108f6e)

## Bus Stop Population

## Factoring in User Clusters

From the earlier [section](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Modeling-&-Evaluation-Q2A), we have discovered that users can be clustered most distinctly based on their purpose of travel/bus usage. It is thereby helpful for us to reapply the prior visualisations, now additionally grouping by the primary purpose of bus usage, to observe potential difference across different clusters of users in terms of their average travel patterns.

![image](https://github.com/user-attachments/assets/a0ad9b49-c87a-4bc7-9d75-b3b751e81be6)

Unsurprisingly, bus usage is dominated by users commuting to classes because the vast majority of users is expected to be the student body, not to mention that NUS, as an institution of education, should have classes as its primary activity on campus grounds.

Next, not only do we want to observe possible variance across user clusters in terms of unique peak hours, we want to pinpoint the peak periods more accurately by splitting up the current time intervals of 1 hour into smaller, more numerous time intervals of 10 minutes.

![image](https://github.com/user-attachments/assets/7f9787ad-7b66-4e1d-9d08-0eaea06ea6a5)

Overall, these visualisations serve as a tangible, more easily digestible representation of trends and travel patterns within our data. The key findings and further analysis can be found in the later [Analytical Findings](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Analytical-Findings-Group-A) page.

# Suggestions for Improvements in Analysis

There are 2 main areas of improvement. Firstly, (time: smaller interval size, more intervals)

Secondly, (choice of plain heatmap -> better would be to use packages such as folium)

# Additional Comments

It can be observed across the various sections of analysis that the data is not entirely consistent with ISB Service operations. For one, looking at the number of trips across the day, there is an obvious absence of data for the 2100H - 2300H, even though the buses operate from 0700H - 2300H. Moreover, 