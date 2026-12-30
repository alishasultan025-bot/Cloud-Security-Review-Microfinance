# IAM Users and Policies Inventory

## 1. Overview

This document provides an inventory of the three IAM users created during the Cloud Security Review project.

Each user was assigned a different AWS managed policy to represent a separate access level.

The IAM configuration was created and tested in a LocalStack environment using AWS CLI.

## 2. IAM User Details

### User 1: developer-admin

- Username: `developer-admin`
- Policy: `AdministratorAccess`
- Access Level: Administrative
- Purpose: Managing IAM users and administrative cloud operations.
- Access Key Status: Active
- Profile Name: `developer-admin`

**Test Performed:**

Successfully created a temporary IAM user named `dev-permission-test`.

The temporary user was subsequently deleted and its removal verified.

### User 2: application-user

- Username: `application-user`
- Policy: `AmazonS3FullAccess`
- Access Level: S3 Full Access
- Purpose: Performing application storage operations.
- Access Key Status: Active
- Profile Name: `application-user`

**Tests Performed:**

- Listed S3 buckets.
- Created an S3 bucket.
- Uploaded a test file.
- Listed bucket objects.
- Attempted IAM user listing.

**Observation:**

IAM user listing succeeded unexpectedly despite the S3-focused policy.

### User 3: security-auditor

- Username: `security-auditor`
- Policy: `ReadOnlyAccess`
- Access Level: Read Only
- Purpose: Reviewing cloud resources.
- Access Key Status: Active
- Profile Name: `security-auditor`

**Tests Performed:**

- Listed S3 buckets.
- Listed bucket objects.
- Attempted to upload a test file.

**Observation:**

The file upload succeeded unexpectedly despite the ReadOnlyAccess policy.

## 3. Policy Summary

| Policy | Purpose | Access Level |
|---|---|---|
| AdministratorAccess | Administrative management | Broad administrative access |
| AmazonS3FullAccess | S3 storage operations | Broad S3 access |
| ReadOnlyAccess | Reading cloud resources | Read-only managed policy |

## 4. Verification Commands

The following AWS CLI commands were used to verify IAM configuration.

### List IAM Users

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-users
```

### Check Developer Admin Policy

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-attached-user-policies --user-name developer-admin
```

### Check Application User Policy

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-attached-user-policies --user-name application-user
```

### Check Security Auditor Policy

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-attached-user-policies --user-name security-auditor
```

## 5. Security Notes

- Access keys are used to authenticate the individual AWS CLI profiles.
- Secret access keys must remain confidential.
- Administrative credentials should be protected carefully.
- Unused access keys should be deactivated or deleted.
- IAM policies should be reviewed regularly.
- Actual permission enforcement should be validated independently of policy attachment.

## 6. Conclusion

Three IAM users were successfully created and assigned different managed policies.

Their configurations and practical access tests were documented to support the IAM least-privilege audit.

The results provide a foundation for improving access control and reducing unnecessary permissions.
