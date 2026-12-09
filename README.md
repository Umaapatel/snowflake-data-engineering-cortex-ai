# End-to-End Data Engineering Pipeline with Snowflake and Cortex AI

## Project Overview

This project demonstrates an end-to-end data engineering pipeline using Snowflake's Ingestion, Transformation and Delivery (ITD) framework. The pipeline integrates historical food truck sales data from AWS S3 with weather data from Snowflake Marketplace to investigate sales fluctuations in Hamburg, Germany.

The implementation combines cloud data ingestion, SQL-based transformations, automated data refresh, semantic modeling and AI-powered business analytics.

## Business Objective

Tasty Bytes, a global food truck company, experienced a significant sales gap in Hamburg during February 2022.

The objective is to integrate historical sales and weather data to investigate the relationship between weather conditions, including temperature, precipitation and wind speed, and daily sales performance.

## Technologies Used

| Technology | Application |
|---|---|
| Snowflake | Cloud data platform |
| AWS S3 | External data source |
| SQL | Data ingestion and transformation |
| Snowflake Marketplace | Weather data integration |
| Snowflake CoCo | AI-assisted development |
| Dynamic Tables | Automated transformation refresh |
| Semantic Views | Business-oriented data modeling |
| Cortex Analyst | Natural-language-to-SQL generation |
| Cortex Agent | AI orchestration |
| Snowflake CoWork | Conversational analytics |
| GitHub | Version control and documentation |

## Data Pipeline Architecture

```mermaid
graph TD
    subgraph Ingestion
        A["AWS S3 - Sales CSV Files"] --> B["External Stage and File Format"]
        B -->|COPY INTO| C["RAW_POS Tables"]
        D["Snowflake Marketplace"] --> E["Shared Weather Database"]
    end

    subgraph Transformation
        C --> F["ORDERS_V"]
        F --> G["SALES_HAMBURG_DT"]
        E --> H["DAILY_WEATHER_DT"]
        E --> I["WINDSPEED_HAMBURG_DT"]
        H --> J["WEATHER_HAMBURG_DT"]
        K["SQL UDFs"] --> J
    end

    subgraph Delivery
        G --> L["HAMBURG_INSIGHTS_SV"]
        J --> L
        L --> M["Cortex Analyst"]
        M --> N["HAMBURG_AGENT"]
        N --> O["Snowflake CoWork"]
        O --> P["Business Insights"]
    end

    classDef ingestion fill:#FFF3E0,stroke:#E69500,color:#333
    classDef transformation fill:#E3F2FD,stroke:#29B5E8,color:#333
    classDef delivery fill:#E8F5E9,stroke:#43A047,color:#333

    class A,B,C,D,E ingestion
    class F,G,H,I,J,K transformation
    class L,M,N,O,P delivery
```

The diagram represents the logical architecture of the pipeline, from external data sources to AI-powered analytical delivery.

## Data Sources

### Tasty Bytes Sales Data

Historical food truck sales data stored in AWS S3, consisting of seven relational tables:

| Table | Description |
|---|---|
| COUNTRY | Country information |
| FRANCHISE | Franchise information |
| LOCATION | Food truck operating locations |
| MENU | Menu items and pricing information |
| TRUCK | Food truck information |
| ORDER_HEADER | Order-level transaction information |
| ORDER_DETAIL | Individual order line items |

### Weather Data

Historical weather data accessed through the Pelmorex data share available on Snowflake Marketplace.

The dataset includes:

- Temperature
- Precipitation
- Wind speed
- Geographical information
- Historical weather dates

## Project Implementation

### 1. Data Ingestion

- Configured Snowflake databases, schemas and virtual warehouses.
- Created seven regular tables to preserve raw sales data.
- Defined a reusable CSV file format.
- Created an external stage connected to AWS S3.
- Loaded sales data using the COPY INTO command.
- Used a dedicated virtual warehouse for bulk data ingestion.
- Accessed provider-maintained weather data through Snowflake Marketplace without creating a separate raw copy.

### 2. Data Transformation

- Created a regular SQL view to consolidate relational sales tables.
- Implemented reusable SQL User-Defined Functions (UDFs).
- Created Dynamic Tables to store and automatically refresh transformed data.
- Applied SQL joins, filtering, aggregations and date-based transformations.
- Generated a date spine to identify days with zero sales.
- Preserved original source data separately from transformed data.

#### User-Defined Functions

| Function | Purpose |
|---|---|
| FAHRENHEIT_TO_CELSIUS | Converts temperature from Fahrenheit to Celsius |
| INCH_TO_MILLIMETER | Converts precipitation from inches to millimeters |

#### Dynamic Tables

| Dynamic Table | Purpose |
|---|---|
| DAILY_WEATHER_DT | Daily weather information |
| WINDSPEED_HAMBURG_DT | Daily maximum wind speed in Hamburg |
| WEATHER_HAMBURG_DT | Aggregated Hamburg weather data with metric conversions |
| SALES_HAMBURG_DT | Daily Hamburg sales, including zero-sales days |

Dynamic Tables manage transformation refreshes based on their configured target lag and source dependencies.

### 3. Data Delivery

#### Semantic View

Created a Semantic View named `HAMBURG_INSIGHTS_SV` to establish business-friendly analytical definitions and relationships between transformed sales and weather data.

The Semantic View includes:

- Daily sales
- Number of orders
- Temperature
- Precipitation
- Maximum wind speed
- Order and weather dates
- Date-based relationships between sales and weather data

#### Cortex Analyst and Cortex Agent

Configured a Cortex Agent named `HAMBURG_AGENT`, backed by Cortex Analyst, to enable natural-language interaction with structured business data.

The agent is designed to:

- Interpret business questions.
- Select appropriate analytical tools.
- Generate SQL queries through Cortex Analyst.
- Retrieve relevant sales and weather information.
- Generate visualizations from query results.
- Present analytical results through natural-language responses.

## Database Architecture

**Primary Database:** `TASTY_BYTES`

| Schema | Purpose |
|---|---|
| RAW_POS | Raw relational sales tables |
| HARMONIZED | Transformed Dynamic Tables |
| ANALYTICS | Regular view, UDFs, Semantic View and Cortex Agent |
| PUBLIC | External stage and file format configuration |

**Shared Weather Database:** `FROSTBYTE_WEATHERSOURCE`

### Virtual Warehouses

| Warehouse | Purpose |
|---|---|
| COMPUTE_WH | SQL execution, transformations and analytical workloads |
| LOAD_WH | Temporary warehouse for bulk data ingestion |

## Architectural Decisions

| Design Choice | Rationale |
|---|---|
| Separation of storage and compute | Independent resource management and scalability |
| External stages | Centralized and reusable external data access |
| File formats | Consistent interpretation of source files |
| Regular tables | Preservation of original sales records |
| Regular views | Reusable SQL query logic without separate data storage |
| SQL UDFs | Consistent and reusable transformation logic |
| Dynamic Tables | Automated transformation refresh and dependency management |
| Snowflake Marketplace | Direct access to provider-maintained external data |
| Semantic Views | Consistent business definitions and relationships |
| Cortex Agent | Natural-language access to analytical data |

## Pipeline Validation and Troubleshooting

Successfully passed all six Snowflake workshop autograder checks.

## Execution Notes

The implementation uses Snowflake SQL and requires an appropriately configured Snowflake environment with access to the required Marketplace dataset and Cortex AI capabilities.

Review database creation, warehouse configuration and account-level settings before executing the notebook. Database replacement and teardown commands may affect existing resources.

## Acknowledgements

This project was implemented as part of the Snowflake Northstar workshop, **Data Ingestion, Transformation, and Delivery with Snowflake CoCo**, by Gilberto Hernandez, Kevin Nguyen and Snowflake CoCo.

- [Original Snowflake Workshop](https://github.com/Snowflake-Labs/sfquickstarts/tree/master/site/sfguides/src/data-ingestion-transformation-delivery-coco)
- [Companion Project Repository](https://github.com/Snowflake-Labs/sfguide-snowflake-northstar-data-engineering)

This repository documents my hands-on implementation, SQL-based delivery configuration and troubleshooting of the end-to-end data engineering pipeline.

## Author

**Uma Patel**
