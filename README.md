# End-to-End Data Engineering Pipeline with Snowflake and Cortex AI

## Project Overview

This project demonstrates an end-to-end data engineering pipeline using Snowflake's Ingestion, Transformation and Delivery (ITD) framework. The pipeline integrates historical food truck sales data from AWS S3 with weather data from Snowflake Marketplace to investigate sales fluctuations in Hamburg, Germany.

The project explores cloud data ingestion, SQL-based transformations, automated data refresh, semantic modeling and AI-powered business analytics.

## Business Objective

Tasty Bytes, a global food truck company, experienced a significant sales gap in Hamburg during February 2022.

The objective is to integrate sales and weather data to investigate the relationship between weather conditions, including temperature, precipitation and wind speed, and daily sales performance.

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
        H --> I["WINDSPEED_HAMBURG_DT"]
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

## Data Sources

### Tasty Bytes Sales Data

Historical food truck sales data stored in AWS S3, consisting of seven relational tables:

- COUNTRY
- FRANCHISE
- LOCATION
- MENU
- TRUCK
- ORDER_HEADER
- ORDER_DETAIL

### Weather Data

Weather data accessed through the Pelmorex data share available on Snowflake Marketplace, containing:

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
- Accessed provider-maintained weather data through Snowflake Marketplace.

### 2. Data Transformation

- Created a regular SQL view to consolidate relational sales tables.
- Implemented reusable SQL User-Defined Functions (UDFs).
- Created Dynamic Tables to store and automatically refresh transformed data.
- Applied SQL joins, filtering and aggregations.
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
| WEATHER_HAMBURG_DT | Aggregated daily weather with metric conversions |
| SALES_HAMBURG_DT | Daily Hamburg sales, including zero-sales days |

### 3. Data Delivery

Created a Semantic View named `HAMBURG_INSIGHTS_SV` to define business relationships, dimensions and facts across the transformed sales and weather data.

Configured a Cortex Agent named `HAMBURG_AGENT`, backed by Cortex Analyst, to enable natural-language interaction with structured business data.

The agent is designed to:

- Interpret business questions.
- Select appropriate analytical tools.
- Generate SQL queries through Cortex Analyst.
- Retrieve relevant sales and weather information.
- Present analytical results through tables, charts and natural-language responses.

## Database Architecture

**Database:** TASTY_BYTES

| Schema | Purpose |
|---|---|
| RAW_POS | Raw relational sales tables |
| HARMONIZED | Transformed Dynamic Tables |
| ANALYTICS | Regular view, UDFs, Semantic View and Cortex Agent |
| PUBLIC | External stage and file format configuration |

**External Shared Database:** FROSTBYTE_WEATHERSOURCE

## Architectural Decisions

| Design Choice | Rationale |
|---|---|
| Separation of storage and compute | Independent resource management and scalability |
| External stages | Reusable and centralized external data access |
| File formats | Consistent interpretation of source files |
| Regular tables | Preservation of original sales records |
| Regular views | Reusable SQL query logic |
| SQL UDFs | Consistent and reusable transformation logic |
| Dynamic Tables | Automated refresh and transformation dependency management |
| Semantic Views | Consistent business definitions and relationships |
| Cortex Agent | Natural-language access to analytical data |

## Pipeline Validation and Troubleshooting

Successfully passed all six Snowflake workshop autograder checks.


## Acknowledgements

This project was implemented as part of the Snowflake Northstar workshop, **Data Ingestion, Transformation and Delivery with Snowflake CoCo**, by Gilberto Hernandez, Kevin Nguyen and Snowflake CoCo.

[Original Snowflake Workshop](https://github.com/Snowflake-Labs/sfquickstarts/tree/master/site/sfguides/src/data-ingestion-transformation-delivery-coco)

[Companion Project Repository](https://github.com/Snowflake-Labs/sfguide-snowflake-northstar-data-engineering)

This repository documents my hands-on implementation, troubleshooting experience and technical learning from the guided workshop.

## Author

**Uma Patel**

