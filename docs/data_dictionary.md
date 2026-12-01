UrbanPulse — Data Dictionary

Dataset Information

- Dataset Name: NYC Yellow Taxi Trip Records
- Source: NYC Taxi and Limousine Commission
- Dataset Period: January 2024
- File Format: Parquet
- Data Type: Real-world Transportation Data

Dataset Description

This dataset contains records of yellow taxi trips in New York City.

Each row represents an individual taxi trip and contains information about trip timing, distance, pickup and drop-off locations, passenger count, and fare details.

Feature Categories

Temporal Features

- tpep_pickup_datetime
- tpep_dropoff_datetime

Numerical Features

- passenger_count
- trip_distance
- fare_amount
- tip_amount
- total_amount
- tolls_amount

Categorical Features

- VendorID
- RatecodeID
- store_and_fwd_flag
- PULocationID
- DOLocationID
- payment_type

Initial Analytical Goals

1. Analyze temporal transportation patterns.
2. Investigate trip distance distributions.
3. Study geographical transportation behavior.
4. Explore fare-related variables.
5. Prepare data for predictive modeling.

Data Limitations

The dataset is based on records submitted by authorized technology providers.

The source organization does not guarantee that every record is completely accurate.