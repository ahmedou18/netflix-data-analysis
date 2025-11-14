# Netflix 1990s Movies Analysis

## Project Overview
This project explores Netflix data with a focus on movies released in the 1990s, performing exploratory data analysis to understand trends and characteristics of this nostalgic movie decade.

## Dataset
The analysis uses the `netflix_data.csv` dataset containing the following columns:
- `show_id`: The ID of the show
- `type`: Type of show (Movie/TV Show)
- `title`: Title of the show
- `director`: Director of the show
- `cast`: Cast of the show
- `country`: Country of origin
- `date_added`: Date added to Netflix
- `release_year`: Year of Netflix release
- `duration`: Duration of the show in minutes
- `description`: Description of the show
- `genre`: Show genre

## Analysis Performed
1. **1990s Movies Filtering**: Isolated movies released between 1990-1999
2. **Duration Analysis**: Calculated the most common movie duration from the 1990s (94 minutes)
3. **Short Action Movies**: Identified short action movies from the 1990s (less than 90 minutes)
4. **Content Addition Trends**: Analyzed and visualized the yearly evolution of Netflix content additions

## Key Findings
- The most common duration for 1990s movies on Netflix is 94 minutes
- There are 7 short action movies (under 90 minutes) from the 1990s
- The analysis includes visualization of Netflix's content growth over time

## Requirements
- Python 3
- pandas
- matplotlib

## Usage
Run the Jupyter notebook `notebook.ipynb` to reproduce the analysis. The notebook includes:
- Data loading and preprocessing
- Filtering for 1990s content
- Statistical analysis
- Data visualization