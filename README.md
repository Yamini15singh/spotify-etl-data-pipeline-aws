# spotify-etl-data-pipeline-aws
This project implements an end-to-end ETL (Extract, Transform, Load) pipeline using the Spotify API and AWS services.
The pipeline extracts playlist data from Spotify, stores raw JSON data in Amazon S3, transforms the data into structured datasets using AWS Lambda, catalogs the data using AWS Glue Crawlers, and enables SQL-based analytics through Amazon Athena.

## Architecture
<img width="1907" height="1077" alt="image" src="https://github.com/user-attachments/assets/9a7c4b95-2ef2-4b98-b828-6812dbe1822c" />

## Workflow
<img width="291" height="481" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/6c2c0165-a6dc-4a1b-ad0c-cab17f116275" />

## AWS Services Used

| Service | Purpose |
|----------|----------|
| Spotify API | Source data provider |
| AWS Lambda | Data extraction and transformation |
| Amazon S3 | Raw and processed data storage |
| Amazon EventBridge | Pipeline scheduling |
| AWS Glue Crawlers | Schema discovery |
| AWS Glue Data Catalog | Metadata management |
| Amazon Athena | SQL analytics |


## Project Structure

```text
SPOTIFY-ETL-PIPELINE-AWS/
│
├── Lambda Functions/
│   ├── spotify_api_data_extract.py
│   └── spotify_transformation_load_function.py
│
├── notebooks/
│   └── Spotify_Data-Pipeline_Project.ipynb
│
├── screenshots/
│   ├── architecture.png
│   ├── lambda_functions.png
│   ├── athena_results/
│   │   └── athena_query.png
│   │
│   └── AWS Glue/
│       ├── crawlers.png
│       └── glue_tables.png
│
├── README.md
├── requirements.txt
└── .gitignore
```
## ETL Pipeline Stages

### Extract

* Connects to Spotify API using Spotipy.
* Retrieves playlist, album, and artist data.
* Stores raw JSON data in Amazon S3.

### Transform

* Triggered automatically when new raw data is uploaded.
* Reads JSON files from Amazon S3.
* Extracts and structures:

  * Artist data
  * Album data
  * Song data
* Saves transformed CSV files back to Amazon S3.

### Load

* AWS Glue Crawlers scan transformed datasets.
* Tables are automatically created in AWS Glue Data Catalog.
* Data becomes queryable through Amazon Athena.

---

## Technologies Used

* Python
* Spotify API
* Spotipy
* Pandas
* Boto3
* AWS Lambda
* Amazon S3
* Amazon EventBridge
* AWS Glue Crawlers
* AWS Glue Data Catalog
* Amazon Athena

---

## Screenshots

### Lambda Functions

<img width="1901" height="617" alt="lambda_functions" src="https://github.com/user-attachments/assets/1056a59e-2ea1-4ad3-89e8-91b6c7e30888" />


### Athena Query Results
<img width="1881" height="740" alt="album_data_query_results" src="https://github.com/user-attachments/assets/42621311-bd8a-466a-ad04-b665349cf790" />

<img width="1888" height="861" alt="artists_data_query_results" src="https://github.com/user-attachments/assets/bf894fbb-e87d-4621-ab33-d37efead9466" />

<img width="1877" height="723" alt="songs_data_query_results" src="https://github.com/user-attachments/assets/f46990f5-f1c3-43aa-bf2e-ec56aed2c5e2" />

---

## Sample Athena Query

```sql
SELECT *
FROM songs_data
LIMIT 10;
```

### Example Analytical Queries

* Most popular tracks
* Most popular artists
* Album release trends
* Track popularity analysis

## Learning Outcomes

Through this project, I gained hands-on experience with:

* Building serverless ETL pipelines
* Working with REST APIs
* AWS Lambda development
* Event-driven architecture using S3 triggers
* Data storage and processing using Amazon S3
* Metadata management using AWS Glue
* Querying data using Amazon Athena
* Data transformation using Pandas
