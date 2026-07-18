# Secure-Cloud-Infrastructure
# Task 2: Cloud Security Audit & AWS Infrastructure Simulation with LocalStack

## 📌 Project Overview
This project demonstrates setting up a local cloud environment using Docker, LocalStack, and AWS CLI to simulate AWS services (specifically S3 and IAM) for security testing, environment auditing, and cloud resource management without incurring cloud infrastructure costs.

---

## 🛠️ Tools & Technologies Used
- Docker & Docker Desktop: Containerized runtime environment.
- LocalStack (v4.4.0): Local cloud stack emulator providing AWS core APIs.
- AWS CLI: Command Line Interface for managing local AWS services.
- PowerShell: Command execution and verification shell.

---

## 🚀 Implementation Steps

### 1. Local Cloud Environment Setup
- Initialized and deployed LocalStack container running core AWS service emulation:
  docker run --rm -it -p 4566:4566 -p 4510-4559:4510-4559 localstack/localstack:4.4.0

- Configured local AWS credentials (test/test access keys, region us-east-1, JSON output format).

### 2. S3 Bucket Provisioning & Security Testing
- Provisioned a simulated secure cloud storage bucket:
  aws --endpoint-url=http://localhost:4566 s3 mb s3://my-secure-audit-bucket

- Verified bucket creation and active status:
  aws --endpoint-url=http://localhost:4566 s3 ls

### 3. Secure File Ingestion & Storage Audit
- Uploaded system audit logs into the isolated S3 bucket to verify storage integrity:
  aws --endpoint-url=http://localhost:4566 s3 cp $env:SystemRoot\win.ini s3://my-secure-audit-bucket/audit-log.txt

- Executed bucket enumeration to confirm object persistence:
  aws --endpoint-url=http://localhost:4566 s3 ls s3://my-secure-audit-bucket/

### 4. IAM Security Policy Enumeration
- Checked user policies and access controls across local cloud infrastructure:
  aws --endpoint-url=http://localhost:4566 iam list-users

---

## 📸 Proof of Work
- Screenshots and terminal execution recordings are included in the repository assets directory.

---
*Completed as part of the Cyber Security Internship Program at Internee.pk.*
<img width="1919" height="732" alt="Screenshot 2026-07-16 140722" src="https://github.com/user-attachments/assets/aacb4a6d-3b35-4a1b-860a-7baa6d083a32" />

<img width="1919" height="1006" alt="Screenshot 2026-07-16 140356" src="https://github.com/user-attachments/assets/86ef3d1e-85f2-48b3-8efe-06c6e403498d" />
