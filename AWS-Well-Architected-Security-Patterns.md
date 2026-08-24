# AWS Well-Architected Security & Automation Patterns 🛡️⚡️

Hands-on security patterns, infrastructure hardening scripts, and cross-account IAM governance blueprints.

---

## 1. Automated S3 Bucket Security Hardening

Enforce server-side encryption, block public access, and require TLS 1.2+ via AWS CLI:

```bash
# Block all public access for target S3 bucket
aws s3api put-public-access-block \
    --bucket my-production-data-bucket-2026 \
    --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"

# Enforce default AES-256 server-side encryption
aws s3api put-bucket-encryption \
    --bucket my-production-data-bucket-2026 \
    --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}'
