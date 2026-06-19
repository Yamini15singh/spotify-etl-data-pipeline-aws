# spotify-etl-data-pipeline-aws
This project implements an end-to-end ETL (Extract, Transform, Load) pipeline using the Spotify API and AWS services.
The pipeline extracts playlist data from Spotify, stores raw JSON data in Amazon S3, transforms the data into structured datasets using AWS Lambda, catalogs the data using AWS Glue Crawlers, and enables SQL-based analytics through Amazon Athena.

Architecture
<img width="1907" height="1077" alt="image" src="https://github.com/user-attachments/assets/cc0c7b95-8532-4a10-b8b9-fde03c57adf2" />

Workflow

<img width="291" height="481" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/a731966e-039e-4b5a-93bf-f6d32b959329" />


AWS Services Used
Service	Purpose
Spotify API	Source data provider
AWS Lambda	Extraction and transformation logic
Amazon S3	Raw and processed data storage
Amazon EventBridge	Pipeline scheduling
AWS Glue Crawlers	Automatic schema discovery
AWS Glue Data Catalog	Metadata management
Amazon Athena	SQL querying and analytics<img width="369" height="129" alt="image" src="https://github.com/user-attachments/assets/93f452ac-5a5f-460e-95ae-02d457c934e1" />


Project Structure
spotify-etl-data-pipeline-aws/
│
├── lambda/
│   ├── extract.py
│   └── transform.py
│
├── notebooks/
│   └── spotify_pipeline.ipynb
│
├── screenshots/
│   ├── architecture.png
│   ├── lambda_functions.png
│   ├── glue_tables.png
│   └── athena_results.png
│
├── requirements.txt
├── README.md
└── .gitignore
ETL Pipeline Stages
Extract
  Connects to Spotify API using Spotipy.
  Retrieves playlist, album, and artist.
  Stores raw JSON data in Amazon S3.
Transform
  Triggered automatically when new raw data is uploaded.
  Reads JSON files from S3 .
  Extracts and structures:
      Artist data
      Album data
      Song data
  Saves transformed CSV files back to Amazon S3.
Load
AWS Glue Crawlers scan transformed datasets.
Tables are automatically created in AWS Glue Data Catalog.
Data becomes queryable through Amazon Athena.
Technologies Used
  Python
  Spotify API
  Spotipy
  Pandas
  Boto3
  AWS Lambda
  Amazon S3
  Amazon EventBridge
  AWS Glue Crawlers
  AWS Glue Data Catalog
  Amazon Athena
  Screenshots
  Lambda Functions

Athena Query Results
Sample Athena Query
  SELECT *
  FROM songs_data
  LIMIT 10;

Example analytical queries can be used to explore:
  Most popular tracks
  Most popular artists
  Album release trends
  Track popularity analysis
  Learning Outcomes

Through this project, I gained hands-on experience with:
  Building serverless ETL pipelines
  Working with REST APIs
  AWS Lambda development
  Event-driven architecture using S3 triggers
  Data storage and processing using Amazon S3
  Metadata management using AWS Glue
  Querying data using Amazon Athena
  Data transformation using Pandas
