
Several challenges influenced the data collection and modeling phases of this project:

Limited Survey Duration: The survey spanned only one week, which restricts its ability to capture variations across the semester. Certain weeks, such as exam periods, may exhibit different user behaviors, making it difficult to generalize from a single week’s data.

Small Survey Size: As mentioned above, our survey spanned only one week, and we managed to collect only 76 responses. Our data might not have been varied enough, as even though we performed synthetic data generation afterwards to increase our data, we did not find distinct differences among different groups.

Limited Representation of Certain Groups: The survey was mainly disseminated and completed by undergraduates in NUS, and as such, our data largely represents the experience of undergraduate students. Other groups, such as visitors, staff members, or graduate students, may not have their experiences accurately represented in our survey.

Semester-Specific Applicability: The data collected primarily reflects usage during the academic semester, excluding summer and winter breaks when shuttle usage may vary significantly. This limits the model’s generalizability across the entire year, as demand patterns during breaks may not align with those observed during term time.

Weekly Fluctuations in Shuttle Use: While the data provides insights applicable to most weeks, we expect significant behavioral changes during peak times like exams or events. This limitation suggests that more extensive, semester-long data collection would better capture fluctuations in crowdedness and wait times.

Dependency on Module Locations and Availability: Shuttle usage is closely tied to the locations of modules, which are updated each semester. Some modules offered in the current semester may not be available in the next, leading to potential changes in shuttle usage patterns. This variability means data on shuttle routes should ideally be updated every semester to capture changes in course availability and associated travel demands.

Assumptions on Consistency in Boarding and Housing Locations: We assume that class and housing locations remain stable (e.g., a student living near KR MRT continues boarding there). This assumption simplifies modeling, but real-life implementation would require regular updates to capture changes in where users live or attend classes.

Forecasting Limitations: Currently, the data from one semester is used to train the model for forecasting the next semester’s demand. However, model inputs must be updated each semester to improve accuracy in subsequent forecasts. This approach is feasible within a research context, though practical implementation would require continuous data collection and model retraining.

SQL Usage: Given the static nature of our data files (stored as .csv), SQL was not deemed necessary for this project. Instead, data manipulation was efficiently handled within the project’s code files. Major processing steps are contained within .py files, which can be run through Docker, while .ipynb files are used for exploratory analysis and documentation purposes.