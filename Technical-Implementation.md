# Repository Structure

The project repository has been organized to facilitate modularity, clear navigation, and smooth deployment, ensuring that each component of the project is logically separated and easy to maintain.

## Directory Structure and Key Files

Main Pipeline and Configuration:

main.py: The central script that orchestrates the data pipeline, calling on various modules for data processing, model training, and analysis.

config.py: A configuration file where key parameters (e.g., data source paths, model settings) are stored. This file centralizes adjustable settings, allowing users to customize the pipeline without modifying individual scripts.

utils.py: Contains reusable utility functions, such as data loading and preprocessing, to reduce redundancy and enhance readability across scripts.

custom_constraints.py: Houses custom constraints for tasks such as model optimization, ensuring flexibility and ease of use.

## Data Files 


