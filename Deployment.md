# API Documentation






# Docker Container 
Set up for Docker Container can be found [here](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Technical-Implementation) in the next section


# Monitoring and Maintenance Considerations
To ensure the model and analysis stay up-to-date and reliable, the following practices are recommended:

Continuous Data Collection: To improve model accuracy, we consider collecting new survey data each semester, particularly capturing periods of peak usage (e.g., exams, events).

Model Retraining: Regularly retrain models with updated data to adapt to changes in user behavior or shuttle usage patterns. This can be done by periodically running the entire pipeline within the Docker container.

Error Logging and Debugging: Use logging within the code to capture errors, warnings, and important events. Integrating a logging service or saving logs to a volume can help in debugging and monitoring long-term performance.

Container Updates: Periodically rebuild the Docker container with updated dependencies (requirements.txt) to keep the environment secure and compatible with future Python packages.


# Scaling for Production

For deploying on a larger scale or as part of a cloud solution:

Consider using a cloud platform like AWS, GCP, or Azure to host the Docker container.

Set up auto-scaling and monitoring to handle higher loads, especially if real-time predictions are required.

Implement API endpoints for predictions to allow other applications or stakeholders to access model results.
