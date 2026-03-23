# Geocart Sales Insights

## Overview
Geocart Sales Insights is a data analytics project that processes e-commerce sales data from Olist datasets to generate actionable insights. It uses a medallion architecture (raw, silver, gold) for data transformation and provides interactive dashboards for sales analysis.

## Features
- **Data Ingestion**: Uploads raw data to Azure Data Lake Storage (ADLS)
- **ETL Pipelines**: Transforms data through bronze (raw), silver (cleaned), and gold (aggregated) layers using Apache Spark
- **Sales Analytics**: Includes dashboards for category performance, customer segments, delivery performance, monthly sales, payment mix, product performance, revenue by state, and top customers
- **Interactive Dashboards**: Built with Streamlit for easy visualization
- **Data Validation**: Tests for data quality at each layer

## Installation
1. Clone the repository:
   ```
   git clone <repository-url>
   cd Geocart-Sales-Insights
   ```

2. Set up a Python virtual environment:
   ```
   python -m venv myenv
   myenv\Scripts\activate  # On Windows
   ```

3. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

4. Configure environment variables in `config/env_loader.py` (e.g., ADLS credentials)

## Usage
- **Run ETL Pipelines**: Execute `python pipelines/main_pipeline.py` to process data from raw to gold layers
- **Start Dashboard**: Run `streamlit run streamlit-app/app.py` to launch the interactive sales insights dashboard
- **Data Ingestion**: Use scripts in `ingestion/` to upload data to ADLS

## Project Structure
- `data/`: Contains raw, silver, and gold data layers
- `pipelines/`: Main ETL pipeline scripts
- `transformations/`: Data transformation logic (raw to bronze, bronze to silver, silver to gold)
- `streamlit-app/`: Streamlit application for dashboards
- `validations/`: Data quality tests
- `utils/`: Utility functions like Spark session and logging
- `notebooks/`: Jupyter notebooks for exploration
- `tests/`: Unit tests

## Technologies Used
- **Python**: Core programming language
- **Apache Spark**: For big data processing
- **Streamlit**: For building interactive web apps
- **Pandas**: Data manipulation
- **Azure Data Lake Storage**: Data storage


## Contributing
Feel free to submit issues or pull requests for improvements.

## License
This project is licensed under the MIT License.
