# Statistical Analysis of Campus Recruitments using PySpark

## Overview
This project demonstrates how **PySpark** and **OLAP techniques** can be used to analyze campus recruitment data efficiently. It builds a **data warehouse** using a **star schema**, performs multidimensional analysis, and generates insightful reports for colleges and companies.

## Objectives
- Develop a scalable data warehouse for campus recruitment data.
- Implement OLAP operations for multidimensional analysis.
- Generate reports such as:
  - Year-wise college rankings
  - Percentage selection rates
  - Company-wise hiring statistics
- Export processed data for integration with BI tools.
- Visualize trends using charts and heatmaps.

## Technology Stack
- Python
- PySpark
- Jupyter Notebook
- Matplotlib / Seaborn (for visualization)

## Project Structure
1. **Data Preparation**
   - Load and clean college and company datasets.
2. **Schema Design**
   - Create dimension tables: College, Company, Survey, Time.
   - Create fact tables: fact_college, fact_survey.
3. **OLAP Operations**
   - Year-wise college ranking
   - Percentage selection per college/company/year
   - Quarter-wise placement analysis
4. **Data Export**
   - Save processed DataFrames as CSV for reporting.
5. **Visualization**
   - Slope charts, bar charts, heatmaps for insights.

## Key Reports
- Year-wise College Ranking
- Year-wise College-wise Percentage Selection
- Quarter-wise Placement
- Total Students Selected per Company
- College Ranking Year-wise

## How to Run
1. Install dependencies:
   ```bash
   pip install pyspark findspark matplotlib seaborn
   ```
2. Initialize Spark:
   ```python
   import findspark
   findspark.init("path_to_spark")
   ```
3. Execute the Jupyter Notebook steps for:
   - Data cleaning
   - Schema creation
   - OLAP queries
   - Visualization
4. Export results to CSV for BI tools.

## Future Enhancements
- Predictive modeling for recruitment trends.
- Integration with machine learning for advanced analytics.
- Real-time dashboards.

## License
Add your preferred license here (e.g., MIT or Apache 2.0).
