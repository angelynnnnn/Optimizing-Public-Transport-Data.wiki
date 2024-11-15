# Repository Structure

The project repository has been organized to facilitate modularity, clear navigation, and smooth deployment, ensuring that each component of the project is logically separated and easy to maintain.

## Directory Structure and Key Files

```
├── env/
├── _pycache_/
├── .env.example               # Example environment variable file for configuration
├── .gitignore                 # Specifies files to ignore in version control
├── Dockerfile                 # Docker setup for project containerization
├── NLP_Analysis_Results.csv
├── Optional-Subtask 1 (Group A).ipynb  # (Subgroup A Optional question 1)
├── README.md                  # Project overview and setup instructions
├── bus_stop_coords.csv        # Coordinates of bus stops used in analysis
├── clean_data.csv             # Processed and cleaned survey data
├── clean_functions.py         # Functions used for cleaning raw data
├── cleaned_routes.csv         # Routes data after cleaning
├── config.py                  # Configuration settings for the project
├── custom_constraints.py      # Custom constraints used in model optimization
├── data_cleaning.ipynb        # Notebook detailing the data cleaning steps
├── data_generation.ipynb      # Synthetic data generation process
├── demand_forecasting.ipynb   # Forecasting future demand (Subgroup B Question 1)
├── form_responses.csv         # Raw survey responses from users
├── future_predicted_data.csv  # Future data predictions for usage patterns
├── grouped_data.csv           # Grouped data by certain categories
├── grp_A_User_Satisfaction_Model.ipynb  # Model for analyzing user satisfaction (Subgroup A Question 1)
├── main.py                    # Main script that runs the data pipeline
├── requirements.txt           # List of dependencies for the project
├── route_visualization.ipynb  # Visualizes optimized routes for the shuttle service
├── simulation.py              # Simulations for route optimisation and capacity allocation (Subgroup B Question 2 and 3)
├── synthetic_data.csv         # Generated synthetic data to supplement the small dataset
├── travel_patterns.ipynb      # Analysis of user travel patterns on campus (Subgroup A Question 3)
├── user_segmentation.ipynb    # Segmentation analysis for different user groups (Subgroup A Question 2)
└── utils.py                   # Utility functions for data processing

```
### Data Files 

clean_data.csv, cleaned_routes.csv: Cleaned datasets ready for analysis.

synthetic_data.csv: Synthetic dataset generated to augment the small initial dataset.

Other CSVs (e.g., bus_stop_coords.csv, form_responses.csv): Supporting data files relevant to the analysis and model training.

### Jupyter Notebooks

data_cleaning.ipynb, data_generation.ipynb: Interactive notebooks for data cleaning and generation, useful for exploratory data analysis.

Other notebooks (e.g., grp_A_User_Satisfaction_Model.ipynb, travel_patterns.ipynb) for specific analyses and modeling tasks.

### Deployment and Environment 

Dockerfile: Defines the Docker container setup, ensuring a consistent runtime environment.

requirements.txt: Lists all dependencies with specific versions to prevent compatibility issues.

.gitignore: Specifies files and folders to exclude from version control.


# Set-up Instructions

1. Open your command-line terminal (macOS/Linux - Terminal , Windows- Command Prompt/Powershell)
2. Repository Cloning and Navigation 

![image](https://github.com/user-attachments/assets/64f7edb3-47c9-4b87-beda-32639ac1522a)

3. Package Management
 
macOS/Linux :

![image](https://github.com/user-attachments/assets/9e83694f-3abf-453f-b0ba-43899e8edbe0)

Windows : 

![image](https://github.com/user-attachments/assets/e872180a-67f2-4efa-880c-0e088426d089)

4. Permission - If you are on macOS/Linux , you might need to set up executable permissions for certain scripts . Else you may skip this step 

![image](https://github.com/user-attachments/assets/a0c3b837-97b8-4bf9-979c-755ab247d056)

5. Install Dependencies 

![image](https://github.com/user-attachments/assets/26935eaa-f986-422f-8ae1-2d23599fea82)

6. Run the Application 

![image](https://github.com/user-attachments/assets/aa261127-1781-4849-894b-01f70de47bbc)


# Docker Deployment 
1. Build the Docker Image 

```
docker build -t transport-analysis .
```


* `transport-analysis` can be replaced by the image name you want it to be 

2. Run the Docker Container 

```
docker run --env-file .env -p 8501:8501 transport-analysis
```

* Ensure your .env file contains your Mapbox API key, instructions can be found [here](https://github.com/angelynnnnn/Optimizing-Public-Transport-Data/blob/main/README.md#running-streamlit).

3. Open the Streamlit application

Enter `localhost:8501/` into your browser and it should be working.

# Dependency Management

All dependencies are listed in the requirements.txt file. Installing them using pip install -r requirements.txt ensures that the correct versions are used, promoting reproducibility.

The Dockerfile also uses this requirements.txt file to install dependencies within the Docker container, ensuring that both local and containerized environments are consistent.

# Code Style Guide Adherence 

Our project follows best practices for readability, maintainability, and consistency, with adherence to PEP 8 standards:

PEP 8 Compliance: Naming conventions (PascalCase for classes, snake_case for functions/variables, UPPER_SNAKE_CASE for constants), 4-space indentation, line length limited to 79 characters, and structured use of whitespace.

Documentation: Each function and class has docstrings detailing purpose, inputs, and outputs (Google or NumPy style). Inline comments clarify complex logic, particularly in data processing and modeling.

Code Linting and Formatting: We use flake8 to enforce PEP 8 compliance and Black for consistent formatting, ensuring uniformity in indentation, line length, and whitespace.

Modular Design: Code is modular, with each file serving a specific function (e.g., data_cleaning.py, main.py). Complex logic is organized into reusable functions and classes, facilitating testing and maintenance.

Error Handling: We follow best practices with specific exceptions (ValueError, TypeError) and use the logging module to capture debug and error messages, avoiding print statements for tracking issues.

Type Hints: Type hints are used throughout to specify expected data types, enhancing readability and reducing type-related errors.

These guidelines ensure that the codebase is easily readable, debug-friendly, and maintainable, supporting collaboration and future development.







