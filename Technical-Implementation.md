# Repository Structure

The project repository has been organized to facilitate modularity, clear navigation, and smooth deployment, ensuring that each component of the project is logically separated and easy to maintain.

## Directory Structure and Key Files

main.py: Central script to run the entire data pipeline, coordinating data loading, preprocessing, model training, and analysis.

### Configuration Files

config.py: Contains all key configuration parameters, allowing users to adjust paths, model settings, and other parameters without modifying individual scripts.

### Utilities 

utils.py: Houses utility functions for tasks like data loading, cleaning, and transformation, minimizing redundancy.

custom_constraints.py: Contains custom constraint functions, particularly useful for model optimization.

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

![image](https://github.com/user-attachments/assets/b2429e5a-7bab-4af9-b949-7fd9a040c373)


*<transport-analysis> can be replaced by the file name you want it to be 

2. Run the Docker Container 

![image](https://github.com/user-attachments/assets/9c9cd976-3f32-46a5-905f-83d2587704fa)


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







