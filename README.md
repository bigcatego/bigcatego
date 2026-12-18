# Hi, I'm Harmony Mncube 👋
**Data Engineer · AWS · Johannesburg, South Africa**

I build batch and real-time data pipelines and churn and segmentation models
for large telecom datasets. AWS Certified Solutions Architect – Associate.

## 🚀 Featured project: real-time location-based campaign pipeline on AWS
[**geo-campaign-pipeline**](https://github.com/bigcatego/geo-campaign-pipeline): an AWS-native, serverless-first
rebuild of the real-time campaign pattern I built at Telkom, using synthetic data only.

`Simulated telecom events → Kinesis → Glue Structured Streaming (PySpark) → S3 data lake + DynamoDB → Lambda + SNS offers`
A daily batch layer (EventBridge, Step Functions, Athena) is in progress.

- **Streaming ETL:** validates events, joins customer, tower and store-zone reference data with broadcast joins, and flags customers inside a store geofence
- **Bad-data handling:** malformed events are routed to a quarantine prefix with reason codes (~2% injected bad records, confirmed in a live run)
- **Idempotent by design:** DynamoDB conditional writes give one offer per customer per store per 24h; the Lambda is safe against stream redelivery
- **Cost and safety guardrails:** hourly notification cap, dead-letter queue, KMS encryption, least-privilege IAM, S3 lifecycle rules, one-command teardown
- **Engineering quality:** infrastructure as code (SAM/CloudFormation), 49 automated tests including Spark transform tests, CI with ruff, cfn-lint and pytest, and architecture decision records for the trade-offs

## 💼 What I did at Telkom (Jan 2024 – Nov 2026)
- Built a real-time, location-based campaign engine with Kafka and PySpark, targeting ~100K customers a day within ~15 minutes of them arriving near a store
- Developed batch PySpark and SQL pipelines and Cloudera data marts (HDFS, Impala, Spark) holding billions of hourly customer records
- Built churn prediction and segmentation models, and Power BI dashboards tracking campaign performance for marketing and management
- Integrated third-party data from S3 into real-time pipelines using Lambda, RDS and IAM-based access control

## 🛠 Tech stack
**Data:** Python · SQL · PySpark (Structured Streaming) · Kafka · Kinesis · Airflow · Cloudera · PostgreSQL · Power BI
**AWS:** S3 · Glue · Kinesis · Lambda · DynamoDB (Streams, TTL) · SNS · SQS · KMS · IAM · CloudWatch · CloudFormation/SAM · EC2 · VPC · RDS
**Learning on the project now:** EventBridge · Step Functions · Athena
**Engineering:** Git · GitHub Actions (CI/CD) · pytest · ruff · cfn-lint · architecture decision records · Google Cloud (Dataflow, Pub/Sub)

## 🎓 Certifications
AWS Certified Solutions Architect – Associate (2026) · AWS Certified Data Engineer – Associate (in progress)

## 📫 Let's connect
[LinkedIn](https://linkedin.com/in/justbeingmrfresh) · [GitHub](https://github.com/1272371) · [Email](mailto:mncubeharmony@gmail.com)
