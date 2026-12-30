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
