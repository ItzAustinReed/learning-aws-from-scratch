# AWS Learning Journal & Student Study Notes ☁️

Hey there! 👋 Welcome to my personal AWS learning hub. 

I’m currently a student diving deep into cloud architecture, hands-on lab experiments, and AWS certification prep. I created this repository to log my progress, summarize core AWS concepts, and document all the real-world trade-offs I discover while building projects on the AWS Free Tier.

---

## 💡 A Student's Perspective on Learning Cloud

Learning AWS as a student can feel overwhelming at first because there are so many services that sound similar. My goal here is to cut through the marketing jargon and focus on **practical understanding**—how services actually talk to each other and why we choose one over another.

### My Core Principles for Studying AWS:
* **Build First, Read Later**: Reading docs is great, but spinning up a VPC or deploying a serverless function in the console/CLI makes concepts stick 10x faster.
* **Cost Security is Priority #1**: Always set up AWS Budgets and Billing Alarms before launching anything! Forgetting a running NAT Gateway or EC2 instance is a painful rite of passage I'm actively trying to avoid. 😅
* **Think in Architecture**: Don't just memorize what a service does—understand *where* it fits into a multi-tier, resilient web architecture.

---

## 🎯 Key Topics & Service Notes

### 1. Compute & Serverless
* **EC2 vs. Lambda**: Choosing between traditional virtual machines (IaaS) for long-running processes vs. event-driven serverless functions (FaaS) for automated tasks.
* **Auto Scaling & Load Balancing**: Setting up Application Load Balancers (ALB) across multiple Availability Zones (AZs) for high availability.

### 2. Networking & VPC Essentials
* **VPC Subnet Design**: Public subnets (internet-facing) vs. Private subnets (isolated workloads).
* **NAT Gateways & Route Tables**: Understanding how private instances safely outbound to the internet for updates.

### 3. Storage & Databases
* **S3 Bucket Lifecycle Rules**: Transitioning data from S3 Standard to Infrequent Access (IA) and Glacier to optimize costs.
* **DynamoDB vs. RDS**: NoSQL single-digit millisecond key-value storage vs. managed relational SQL databases (PostgreSQL/MySQL).

---

## 📂 Repository Structure & Study Directory

### 📘 Certification Guides & Resources
* [`AWS-SAA-C03-Resources.md`](./AWS-SAA-C03-Resources.md) - Solutions Architect Associate exam domains, lab scenarios, and study guide.
* [`AWS_CLF_C02_Study_Guide_Notes.md`](./AWS_CLF_C02_Study_Guide_Notes.md) - Cloud Practitioner foundational concepts and service breakdowns.

### 📝 AWS Architecture Notes
* [`notes/AWS-Architecture-Notes.md`](./notes/AWS-Architecture-Notes.md) - Well-Architected Framework, VPC routing, and database design trade-offs.

### 🛠️ Automation & Python Scripts
* [`scripts/aws_resource_audit.py`](./scripts/aws_resource_audit.py) - Python Boto3 script for auditing S3 buckets and EC2 instance states.

---

## ⏱️ My Ongoing Learning Roadmap

- [x] Configure AWS Account, MFA, and Billing Alarms
- [x] Build a multi-AZ VPC from scratch with Public/Private subnets
- [ ] Deploy a containerized app using ECS / Fargate
- [ ] Complete scenario-based practice tests for SAA-C03

## Official AWS Docs & Free Interactive Study Tools (2026)

### Official References
- [AWS Certified Solutions Architect - Associate (SAA-C03) Official Guide](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [AWS IAM Policy Evaluation Logic Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Amazon S3 Storage Classes Official Overview](https://aws.amazon.com/s3/storage-classes/)

### Free Browser Labs & Comparison Matrices (No Login Required)
- **AWS IAM/S3 JSON Policy Line-Click Debugger**: [Practice diagnosing `aws:SecureTransport` Explicit Deny & S3 ARN errors](https://www.exam4pass.com/examsQuestionList/SAA-C03#pbq-lab)
- **SAA-C03 Interactive Readiness Check + 4-Domain Radar**: [10-Question Free Simulator](https://www.exam4pass.com/examsQuestionList/SAA-C03)
- **Architecture Decision Matrices**:
  - [ALB vs NLB vs GWLB](https://www.exam4pass.com/guides/alb-vs-nlb-vs-gwlb) · [S3 Storage Classes](https://www.exam4pass.com/guides/s3-storage-classes-comparison) · [SQS vs SNS vs EventBridge](https://www.exam4pass.com/guides/sqs-vs-sns-vs-eventbridge) · [VPC Peering vs Transit Gateway vs PrivateLink](https://www.exam4pass.com/guides/vpc-peering-vs-transit-gateway) · [Aurora vs RDS vs DynamoDB](https://www.exam4pass.com/guides/aurora-vs-rds-vs-dynamodb)
```
*Thanks for stopping by! Feel free to star ⭐️ this repo if you're also on your AWS learning journey.*
