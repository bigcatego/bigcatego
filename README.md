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
