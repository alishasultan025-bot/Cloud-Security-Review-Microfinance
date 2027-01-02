# Cloud Security Review for Microfinance Lending Platform

## 1. Project Overview

This project focuses on reviewing cloud security configurations in a simulated microfinance lending platform.

The assessment uses a local cloud environment to identify security misconfigurations, evaluate risks, and recommend remediation steps.

## 2. Project Objectives

- Set up a local cloud security testing environment.
- Assess Amazon S3 bucket security.
- Review IAM users, roles, and policies.
- Identify excessive permissions and security weaknesses.
- Prepare risk-ranked findings and remediation recommendations.

## 3. Lab Environment

The project uses the following tools:

- Kali Linux
- Docker
- Docker Compose
- LocalStack
- AWS CLI

### Enabled LocalStack Services

- S3
- IAM

## 4. Local Lab Setup

### Step 1: Start LocalStack

From the project directory, run:

```bash
docker-compose up -d
```

### Step 2: Check Container Status

```bash
docker ps
```

### Step 3: Check LocalStack Health

```bash
curl http://127.0.0.1:4566/_localstack/health
```

### Step 4: Verify AWS CLI Connection

```bash
AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1 aws --endpoint-url=http://localhost:4566 s3 ls
```

### Step 5: List Test Buckets

```bash
AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1 aws --endpoint-url=http://localhost:4566 s3 ls
```

A test bucket named `microfinance-test-bucket` has been created in the local environment.

## 5. Project Scope and Data Protection

- All security testing is restricted to the local LocalStack environment.
- Only synthetic (fictional) test data will be used.
- No real customer or financial information will be accessed.
- No production systems or real public IP addresses will be tested.
- No unauthorized security testing will be performed.

Refer to [scope.md](scope.md) for the complete project scope.

## 6. Repository Structure
```text
Cloud-Security-Review-Microfinance/
│
├── docker-compose.yml
├── scope.md
├── README.md
├── .gitignore
│
└── task-2/
    ├── iam-audit-results.md
    ├── iam-users-and-policies.md
    ├── least-privilege-recommendations.md
    │
    └── evidence/
        ├── 01-iam-users.png.jpeg
        ├── 01-iam-users-after-reset.png.jpeg
        ├── 03-application-user-policy.png.jpeg
        ├── 04-security-auditor-s3-write-test.jpeg
        ├── 05-security-auditor-write-test.png.jpeg
        ├── 07-application-user-delete-test.png.jpeg
        └── commands.md
```

## 7. Security and Credential Handling

- The `.env` file stores the LocalStack authentication token.
- The `.env` file is excluded from Git using `.gitignore`.
- Never upload authentication tokens, passwords, or sensitive credentials to GitHub.
- Dummy AWS credentials are used for local testing.

## 8. Expected Deliverables

- Local cloud lab setup.
- S3 security configuration assessment.
- IAM permissions review.
- Security findings and risk ratings.
- Remediation recommendations.
- Final cloud security review report.

## 9. Project Status

**Initial Setup:** Completed

- LocalStack configured and running.
- AWS CLI connected to LocalStack.
- S3 and IAM services enabled.
- Synthetic test bucket created.
- Project scope documented.
- GitHub repository created and initial files pushed.

Further security assessment activities will be documented as the project progresses.
## 10. Task 2 – IAM Least-Privilege Audit

### Objective

Review IAM users and attached policies in the local LocalStack environment. Test permissions and identify unexpected access behavior.

### IAM Users Audited

Three IAM users were created and reviewed:

- `developer-admin` – AdministratorAccess
- `application-user` – AmazonS3FullAccess
- `security-auditor` – ReadOnlyAccess

### Practical Testing

The following activities were performed:

- Created and reviewed IAM users.
- Checked attached IAM policies.
- Tested administrative access.
- Tested S3 bucket listing and file uploads.
- Reviewed application and auditor permissions.
- Recorded unexpected permission behavior.

### Task 2 Documentation

- [IAM Audit Results](task-2/iam-audit-results.md)
- [IAM Users and Policies](task-2/iam-users-and-policies.md)
- [Least-Privilege Recommendations](task-2/least-privilege-recommendations.md)
- [Evidence Commands](task-2/evidence/commands.md)

### Important Testing Limitation

Some permission tests in LocalStack produced unexpected results. For example, the security-auditor account with an attached ReadOnlyAccess policy was able to upload a test file.

These results are recorded as LocalStack lab observations. They do not independently confirm a vulnerability in real AWS. Further validation in an AWS environment is recommended.

### Task 2 Status

**IAM audit and documentation: Completed**
## 11. Task 3 – S3 Storage Security Audit

### Objective

Assess S3 storage security configurations in the local LocalStack environment, focusing on public access, encryption, bucket ACLs, and CORS.

### Buckets Assessed

Two test buckets were created and reviewed:

- `microfinance-private-test`
- `microfinance-public-test`

### Practical Testing

The following activities were performed:

- Reviewed bucket access control and ACL configurations.
- Checked Public Access Block settings.
- Verified server-side encryption using AES256.
- Checked CORS configuration.
- Simulated public object access using a controlled bucket policy.
- Tested anonymous access to a fictional borrower test file.
- Removed the public bucket policy and restored Public Access Block settings.
- Recorded the unexpected LocalStack behavior after remediation.

### Task 3 Documentation

- [Storage Security Audit](task-3/storage-security-audit.md)
- [S3 Security Checklist](task-3/s3-security-checklist.md)
- [Testing Commands](task-3/commands.md)
- [Evidence Folder](task-3/evidence/)

### Important Testing Limitation

After removing the public bucket policy and enabling all four Public Access Block settings, LocalStack continued returning HTTP 200 for an anonymous object request.

This unexpected emulator behavior is documented in the audit report. Remediation should be independently validated in a real AWS environment before treating the bucket as secure.

All test borrower information used in this assessment is fictional. No real customer data was used.

### Task 3 Status

**S3 storage security assessment and documentation: Completed**

**Validation note:** LocalStack remediation behavior requires further verification in real AWS.
## Task 4: Logging and Monitoring Gaps Review

### Objective
Reviewed LocalStack logging visibility and identified CloudTrail and monitoring limitations.

### Tests Performed
- Created an S3 test bucket.
- Uploaded a test file.
- Deleted the test file.
- Reviewed LocalStack runtime logs.
- Tested CloudTrail API availability.

### Key Findings
- S3 operations appeared in LocalStack runtime logs.
- CloudTrail was unavailable under the active LocalStack Freemium license.
- Centralized audit logging and automatic alerts were not configured.

### Deliverables
- [Logging and Monitoring Audit Report](task-4/logging-monitoring-gaps.md)
- [LocalStack Logging Evidence](task-4/evidence/localstack-logging-test.txt)
