# API Documentation

### Base URL
All endpoints described in this section are relative to the following base URL:
```
https://api.mapbox.com
```
### Authentication
Include your `access_token` as a query parameter (access_token={MAPBOX_API}) for all requests.
### Optimization API Endpoint
* Endpoint: `/optimized-trips/v1/mapbox/driving/{coordinates}`
* Method: GET
* Description: Optimizes bus routes by arranging stops in an efficient order.
* Parameters:
  * `coordinates` (string, required): Semi-colon-separated list of coordinates (longitude, latitude) representing bus stops. Minimum of 2 stops and maximum of 12 stops required.
  * `roundtrip` (boolean, optional): Whether the route should return to the starting point (`true` or `false`).
  * `source` (string, optional): Specifies the source point of the trip. Options are `first` (default) or `any`
  * `destination` (string, optional): Specifies the destination point of the trip. Options are `last` (default) or any.
  * `approaches` (string, optional): Defines the side of the road for each waypoint (e.g., `curb` or `unrestricted`).
  * `steps` (boolean, optional): Specifies if step-by-step directions are included in the response (`true` or `false`).
  * `access_token` (string, required): Your Mapbox access token.
* Response Format:
The response is in JSON format with the following main fields:
  * `trips` (list): Contains optimized trip details.
    * `geometry` (string): Encoded polyline of the optimized route.
    * `legs` (list): List of route legs.
    * `duration` (float): Total duration in seconds.
    * `distance` (float): Total distance in meters.
  * `waypoints` (list): Original waypoints and their optimized order.
    * `location` (list): Longitude and latitude of the waypoint.
    * `waypoint_index` (int): Index of the waypoint in the optimized route.

**Request Example**
```
url = f"https://api.mapbox.com/optimized-trips/v1/mapbox/driving/103.77441438310554,1.3035546593332374;103.77611186756018,1.2989132429412726?roundtrip=false&source=first&destination=last&approaches=curb;curb&steps=true&access_token={MAPBOX_API}"
response = requests.get(url)
```
### Directions API Endpoint
* Endpoint: `/directions/v5/mapbox/driving/{origin};{destination}`
* Method: GET
* Description: Retrieve detailed directions between two bus stops.
* Parameters:
  * `origin` (string, required): Coordinates (longitude,latitude) of the starting point.
  * `destination` (string, required): Coordinates (longitude,latitude) of the endpoint.
  * `alternatives` (boolean, optional): Whether to include alternative routes (`true` or `false`).
  * `geometries` (string, optional): Format of the returned geometry. Use geojson for easy plotting on maps.
  * `overview` (string, optional): Level of detail for the returned route geometry. Options include full (high detail).
  * `steps` (boolean, optional): If true, includes step-by-step directions.
  * `access_token` (string, required): Your Mapbox access token.
* Response Format:
The response is in JSON format with the following main fields:
  * `routes` (list): Contains detailed route information.
    * `geometry` (object): GeoJSON object with route coordinates.
    * `duration` (float): Total duration in seconds.
    * `distance` (float): Total distance in meters.
    * `legs` (list): Detailed instructions for each leg.
  * `waypoints` (list): Start and end points with details.

**Request Example**
```
url = f'https://api.mapbox.com/directions/v5/mapbox/driving/103.77441438310554,1.3035546593332374;103.77611186756018,1.2989132429412726?alternatives=false&geometries=geojson&language=en&overview=full&steps=true&access_token={MAPBOX_API}'
response = requests.get(url)
```


# Docker Container 
Set up for Docker Container can be found [here](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/wiki/Technical-Implementation) in the next section


# Monitoring and Maintenance Considerations
To ensure the model and analysis stay up-to-date and reliable, the following practices are recommended:

Continuous Data Collection: To improve model accuracy, we consider collecting new survey data each semester, particularly capturing periods of peak usage (e.g., exams, events).

Model Retraining: Regularly retrain models with updated data to adapt to changes in user behavior or shuttle usage patterns. This can be done by periodically running the entire pipeline within the Docker container.

Error Logging and Debugging: Use logging within the code to capture errors, warnings, and important events. Integrating a logging service or saving logs to a volume can help in debugging and monitoring long-term performance.

Container Updates: Periodically rebuild the Docker container with updated dependencies (requirements.txt) to keep the environment secure and compatible with future Python packages.


# Scaling for Production

To deploy this solution in a larger, production environment, several key strategies can enhance scalability, reliability, and efficiency. First, using cloud infrastructure, such as AWS, Google Cloud, or Azure, allows for elastic scaling to meet increased demand. With cloud deployment, the system can dynamically adjust resources, ensuring smooth operation even under heavy loads. Offloading data processing and model training to cloud-based instances also enables handling of larger datasets and complex computations beyond local machine capabilities.

Deploying the Docker container on a Kubernetes cluster offers additional flexibility. Kubernetes provides automated scaling, load balancing, and rolling updates, allowing the application to manage multiple requests efficiently while minimizing downtime. For storing accumulating data, a robust solution like a relational or NoSQL database (e.g., PostgreSQL, MongoDB, or BigQuery) is recommended. Cloud storage options, such as Amazon S3 or Google Cloud Storage, are ideal for archiving large datasets, as they integrate seamlessly with data processing workflows.

For continuous model improvements, establishing both batch and real-time processing pipelines is essential. Batch processing enables periodic updates to models with fresh data, while real-time data ingestion and processing allow automatic model refinement as new survey responses or feedback data are collected. These pipelines maintain model accuracy and ensure that the system adapts to evolving user behaviors.

To handle frequent API usage, implementing rate limiting and caching of popular routes or directions prevents strain on the Mapbox API. Additionally, a load balancer can distribute incoming requests across multiple instances, enhancing responsiveness and reducing server load.

Ongoing monitoring and alerting are crucial for maintaining system performance. Tools such as Prometheus or Grafana can track response times, memory usage, and CPU load. Setting up alerts for issues like API failures, server downtime, or data anomalies enables quick interventions when necessary.

Lastly, data security and privacy are fundamental, particularly when managing user data. Ensuring compliance with data privacy regulations (e.g., PDPA, GDPR) through encryption and regular review of access controls will safeguard sensitive information. By adopting these practices, the system can scale effectively, handle increased data volumes and user traffic, and operate reliably in a production environment.

