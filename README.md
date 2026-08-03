# High-Availability & Resilient S3 Website Deployment with CRR & Lifecycle Rules

## 📌 Architecture Overview

This project demonstrates an enterprise-grade S3 deployment featuring Cross-Region Replication (CRR), multi-versioning, and automated lifecycle policies to meet Disaster Recovery (DR) and Cost Optimization standards under the AWS Well-Architected Framework.

![Architecture Diagram](docs/images/architecture-diagram.png)

---

## 🚀 Features & Implementation

### 1. Multi-Region Replication (CRR)

- **Source Bucket:** Configured in primary region with bucket versioning enabled.
- **Destination Bucket:** Provisioned in secondary region to ensure low latency and continuous business operations during regional outages.

![CRR Configuration](docs/images/s3-crr-rule.png)

### 2. Automated Storage Tiering & Lifecycle Policies

- **Standard-IA Transition:** Automatically moves older object versions to **S3 Standard-Infrequent Access** after 30 days to save costs.
- **Permanent Expiration:** Automatically purges versions after 365 days to maintain compliance standards.

![Lifecycle Rule](docs/images/lifecycle-rule.png)

### 3. Local Development & Replication Verification

- Edited code locally via **VS Code** to push UI updates.
- Verified that updating website source files instantly generated unique Version IDs that successfully replicated across target regions.

![Replication Verification](docs/images/replication-verification.png)

### 4. Website Verification

![Website Verification](docs/images/website-verification.png)

## 🛠️ How to Replicate This Setup

1. **Create Source & Destination Buckets:** Enable **Bucket Versioning** on both.
2. **Setup IAM Role:** Grant S3 permission to read from the source bucket and write to the destination bucket.
3. **Configure Replication Rules:** Select the destination bucket across regions (or cross-accounts).
4. **Define Lifecycle Rules:** Set up 30-day Standard-IA transitions and 365-day expiration schedules under the _Management_ tab.
5. **Test Deployment:** Modify `index.html` locally and inspect Version IDs in both bucket consoles.
