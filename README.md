# Hi, I'm Harmony Mncube 👋
**Data Engineer · AWS · Johannesburg, South Africa**

[![AWS Certified Solutions Architect](https://img.shields.io/badge/AWS-Certified_Solutions_Architect_Associate-FF9900?logo=amazon-aws&logoColor=white)](https://linkedin.com/in/justbeingmrfresh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/justbeingmrfresh)
[![GitHub](https://img.shields.io/badge/GitHub-bigcatego-181717?logo=github&logoColor=white)](https://github.com/bigcatego)

I design and build production-grade real-time streaming architectures, batch data pipelines, and machine learning models for telecom-scale datasets.

---

## 🚀 Featured Project: Real-Time Location-Based Campaign Pipeline

**[🌐 Live Demo / Web Dashboard](https://d28j18awjnjaet.cloudfront.net/)** · **[💻 GitHub Repository](https://github.com/bigcatego/geo-campaign-pipeline)**

An AWS-native, serverless-first rebuild of the production real-time campaign engine I built at Telkom (engineered with synthetic data).

```text
[Simulated Events]
       │
       ▼
[Amazon Kinesis] ──► [AWS Glue Streaming (PySpark Broadcast Joins)]
                           │                               │
            (Valid Events) │                               │ (Quarantine ~2%)
                           ▼                               ▼
       [DynamoDB (State/TTL)] + [S3 Data Lake]        [S3 Quarantine Prefix]
              │
              ▼
    [Lambda (Idempotent)] ──► [SNS Push Notifications]
```

### Key Engineering Highlights
- **Sub-15m Campaign Targeting:** Stream-processes real-time geolocations, executing broadcast joins against tower and store-zone reference datasets to detect customers inside store geofences.
- **Dead-Letter & Bad Data Quarantine:** Detects malformed events and routes them to an isolated S3 quarantine prefix tagged with specific reason codes (~2% injected bad records verified via live runs).
- **Zero Duplicate Offers (Strict Idempotency):** DynamoDB conditional writes enforce a strict 1 offer per customer per store per 24h policy; the dispatching Lambda is completely immune to stream redeliveries.
- **Safety & Cost Guardrails:** Built with hourly notification rate caps, dead-letter queues (DLQ), automated KMS key encryption, least-privilege IAM policies, S3 intelligent lifecycle rules, and single-command teardown.
- **Testing & IaC:** Provisioned entirely via SAM / CloudFormation. Backed by 49 automated test suites (including PySpark transform tests), CI with ruff, cfn-lint, and pytest, and documented Architecture Decision Records (ADRs).

---

## 💼 Experience

### Telkom | Data Engineer (Jan 2024 – Nov 2026)
- **Real-Time Campaign Engine:** Architected and deployed an end-to-end location-based campaign engine with Kafka and PySpark, engaging ~100,000 customers/day within ~15 minutes of entering store geofences.
- **Massive Batch Pipelines:** Built and managed high-throughput batch PySpark and SQL pipelines feeding Cloudera data marts (HDFS, Impala, Spark) storing billions of hourly records.
- **ML & Analytics:** Engineered customer churn prediction and behavioural segmentation models; created Power BI executive dashboards tracking pipeline latency and marketing campaign conversion.
- **Secure Ingestion:** Integrated external third-party data from Amazon S3 into live operational pipelines via AWS Lambda, Amazon RDS, and fine-grained IAM controls.

---

## 🛠 Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Streaming & Big Data** | PySpark (Structured Streaming), Apache Kafka, Amazon Kinesis, Cloudera (HDFS, Impala), Apache Airflow |
| **AWS Cloud** | S3, Glue, Kinesis, DynamoDB (Streams & TTL), Lambda, SNS, SQS, KMS, IAM, CloudWatch, CloudFormation / SAM, RDS, VPC |
| **Databases & Analytics** | PostgreSQL, DynamoDB, Amazon Athena, Power BI, SQL |
| **Languages & Tooling** | Python, SQL, Bash, Git, GitHub Actions (CI/CD), pytest, ruff, cfn-lint |
| **Exploring / In-Flight** | AWS EventBridge, AWS Step Functions, GCP (Dataflow, Pub/Sub) |

---

## 🎓 Certifications
- AWS Certified Solutions Architect – Associate (2026)
- AWS Certified Data Engineer – Associate (In Progress)

---

## 📫 Let's Connect
- **Live Demo:** [d28j18awjnjaet.cloudfront.net](https://d28j18awjnjaet.cloudfront.net/)
- **LinkedIn:** [linkedin.com/in/justbeingmrfresh](https://linkedin.com/in/justbeingmrfresh)
- **GitHub:** [github.com/bigcatego](https://github.com/bigcatego)
- **Email:** [mncubeharmony@gmail.com](mailto:mncubeharmony@gmail.com)
