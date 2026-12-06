# Crime-against-Women-in-India-Analysis-using-Python-Libraries

# Crimes Against Women in India – 2022 | Python Data Analysis

## Project Overview
This project explores crimes against women across different States and Union Territories in India for the year 2022 using Python. The analysis focuses on understanding crime patterns, comparing different crime categories, and visualizing state-wise data.

## Objectives
- Analyze crime data across 35 States and Union Territories.
- Understand different categories of crimes against women.
- Identify states with higher reported crime counts.
- Compare major crime categories such as rape, dowry deaths, and domestic violence.
- Visualize crime patterns using charts and graphs.

## Technologies Used
- Python
- Pandas – Data loading and manipulation
- NumPy – Numerical calculations
- Matplotlib – Data visualization
- Seaborn – Statistical visualizations
- Plotly – Interactive charts
- Jupyter Notebook

## Dataset Information
- **Year:** 2022
- **Records:** 35 States/UTs
- **Columns:** 22
- **Data format:** Excel

The dataset contains state-wise information about various crime categories, including:
- Trafficking
- Rape
- Dowry Deaths
- Acid Attack
- Domestic Violence
- Kidnapping/Abduction
- Cruelty by Husband/Relatives
- Cyber Crimes Committed Against Women
- Total Crime Against Women (IPC & SLL)

## Project Workflow

### 1. Data Loading
- Imported the required Python libraries.
- Loaded the Excel dataset using Pandas.

### 2. Data Exploration
- Viewed the first and last records.
- Checked dataset dimensions and column information.
- Examined data types and missing values.

### 3. Data Cleaning
- Removed duplicate records.
- Handled missing values using `fillna()`.

### 4. Statistical Analysis
Performed basic statistical calculations such as:
- Mean
- Median
- Mode
- Variance
- Standard Deviation

### 5. Data Visualization
Created visualizations to understand crime patterns:
- State-wise total crimes against women.
- Top 10 states with reported rape cases.
- Top 10 states with reported dowry deaths.
- Relationship between domestic violence and cruelty by husband/relatives.
- Distribution of selected crime categories.
- Correlation heatmap between crime categories.
- Comparison of major crime categories across states.
- Interactive state-wise crime visualization using Plotly.

## Key Questions Explored
- How do total reported crimes vary across States and UTs?
- Which states have the highest reported rape cases?
- Which states have the highest reported dowry deaths?
- What is the relationship between domestic violence and cruelty by husband/relatives?
- How do selected crime categories compare across India?

## Project Structure

```text
Crimes-Against-Women-Analysis/
│
├── Crime_Against_Women_Analysis.ipynb
├── CRIMES AGAINST WOMEN IN INDIA (2022).xlsx
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn plotly openpyxl jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the notebook and run the cells.

**Note:** Keep the Excel dataset in the project folder and update the file path in `pd.read_excel()` according to your system.

## Skills Demonstrated
- Python Data Analysis
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Basic Statistical Analysis
- Data Visualization
- Data Interpretation
- Working with Pandas and NumPy

## Conclusion
This project helped explore and visualize reported crimes against women across Indian States and Union Territories in 2022. It demonstrates how Python libraries can be used to clean, analyze, and present data in a meaningful way.

**Author:** Pooja Shree N
**Level:** Beginner
- Generated insights that can support awareness, research, and policy discussions.
- Demonstrated the application of Python libraries for real-world data analysis and visualization.

## Conclusion
This project showcases the use of Python for analyzing social issues through data analytics. By transforming raw crime data into meaningful visualizations and insights, the analysis helps improve understanding of crimes against women in India and supports data-driven decision-making.
