🧪 Fake Dataset Ingestion Pipeline
This project automates the generation and ingestion of synthetic user profile data into Amazon S3 using Apache Airflow. It leverages the Faker library to create realistic fake data, AWS Wrangler to interact with AWS S3 and Glue, and Airflow to orchestrate scheduled data ingestion.

📁 Project Structure
bash
Copy
Edit
fake-dataset-ingestion/
│
├── dags/
│   ├── faker_profile.py              # Core logic to generate and ingest data
│   └── ifaker_user_profile_dag.py    # Airflow DAG definition
│
├── utils/
│   ├── aws.py                        # AWS session helper using boto3
│   ├── faker_operations.py          # Functions for generating fake data
│   └── date_utils.py                # Utility for getting the current date
│
├── requirements.txt                 # Python dependencies
└── README.md                        # Project documentation
🚀 Key Features
Synthetic Data Generation: Uses Faker to generate random but realistic user profiles.

Automated Data Ingestion: Stores generated profiles as partitioned Parquet files in Amazon S3.

Airflow Orchestration: Runs every hour using a DAG scheduled with cron expression 0 * * * *.

AWS Glue Catalog Integration: Optionally registers the Parquet files in AWS Glue for analytics.

📦 Dependencies
Make sure you have Python 3.8+ installed. Then install required packages:

bash
Copy
Edit
pip install -r requirements.txt
Required libraries include:

faker

awswrangler

apache-airflow

boto3

pandas

You’ll also need:

A valid AWS account with an IAM user configured for S3 and Glue access.

Airflow installed and properly configured on your local machine or server.

⚙️ Configuration
Before running the pipeline, set up AWS credentials (e.g., using ~/.aws/credentials or environment variables).

Ensure the target S3 bucket (s3://faker-raw-dataset/) exists and is accessible.

Update any hardcoded paths or values in:

faker_profile.py

ifaker_user_profile_dag.py

🧬 Core Components
1. faker_profile.py
Defines the data extraction logic using Faker and writes to S3 in Parquet format:

python
Copy
Edit
wr.s3.to_parquet(
    df=profile_data_generator(200),
    path="s3://faker-raw-dataset/user_profile/",
    boto3_session=aws_sesion(),
    mode="append",
    dataset=True,
    database="customers_database",
    table="fakers"
)
2. ifaker_user_profile_dag.py
Schedules the ingestion with Airflow, using PythonOperator:

python
Copy
Edit
dag = DAG(
    dag_id="fakers_user_ingestion",
    schedule_interval="0 * * * *",
    ...
)
3. faker_operations.py
Implements profile_data_generator(n) which uses Faker to generate n fake profiles.

4. aws.py
Creates a boto3 session for AWS interactions.

5. date_utils.py
Provides utility to get the current system date.

⏱️ DAG Scheduling
This DAG is scheduled to run every hour, but the frequency can be adjusted in the schedule_interval parameter in ifaker_user_profile_dag.py.

python
Copy
Edit
schedule_interval="0 * * * *"
Each DAG run:

Generates 200 fake user profiles

Writes the dataset to S3 in append mode

Partitions and catalogs the data (if configured)

📊 Output
Format: Parquet

Location: s3://faker-raw-dataset/user_profile/

Partitioned: Yes (based on Glue if set up)

Sample columns: name, address, email, dob, company, etc.

🔍 Example Usage
Trigger DAG manually (from Airflow UI or CLI)

Check S3 bucket for uploaded Parquet files

Query data via Athena if cataloged

✅ Best Practices
Set up retry logic (already included in default_args)

Monitor DAG failures using Airflow’s UI or email alerts

Integrate Glue Crawlers for better schema discovery

Add logging and error handling for production usage

🧰 Future Improvements
Add logging and monitoring tools (e.g., AWS CloudWatch)

Integrate AWS Glue Crawler trigger post ingestion

Parameterize S3 paths and record counts via Airflow Variables

Containerize with Docker for portability



