# Task 2: IAM Audit Command Evidence

## 1. Environment Verification

### Check Running Docker Containers

```bash
docker ps
```

### Check LocalStack Health

```bash
curl http://localhost:4566/_localstack/health
```

## 2. IAM User Management

### List IAM Users

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-users
```

### Create Temporary Test User

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam create-user --user-name dev-permission-test
```

### Delete Temporary Test User

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam delete-user --user-name dev-permission-test
```

## 3. Verify Attached IAM Policies

### Developer Admin

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-attached-user-policies --user-name developer-admin
```

### Application User

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-attached-user-policies --user-name application-user
```

### Security Auditor

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-attached-user-policies --user-name security-auditor
```

## 4. Application User Tests

### List S3 Buckets

```bash
aws --profile application-user --endpoint-url=http://localhost:4566 --region us-east-1 s3api list-buckets
```

### Create S3 Bucket

```bash
aws --profile application-user --endpoint-url=http://localhost:4566 --region us-east-1 s3 mb s3://app-user-test-bucket-20261230
```

### Create Local Test File

```bash
echo "Application user S3 permission test" > app-test.txt
```

### Upload Test File

```bash
aws --profile application-user --endpoint-url=http://localhost:4566 --region us-east-1 s3 cp app-test.txt s3://app-user-test-bucket-20261230/
```

### Verify Uploaded File

```bash
aws --profile application-user --endpoint-url=http://localhost:4566 --region us-east-1 s3 ls s3://app-user-test-bucket-20261230/
```

### Test IAM User Listing

```bash
aws --profile application-user --endpoint-url=http://localhost:4566 --region us-east-1 iam list-users
```

## 5. Security Auditor Tests

### List S3 Buckets

```bash
aws --profile security-auditor --endpoint-url=http://localhost:4566 --region us-east-1 s3api list-buckets
```

### List Bucket Objects

```bash
aws --profile security-auditor --endpoint-url=http://localhost:4566 --region us-east-1 s3 ls s3://app-user-test-bucket-20261230/
```

### Create Auditor Test File

```bash
echo "Auditor write permission test" > auditor-test.txt
```

### Attempt File Upload

```bash
aws --profile security-auditor --endpoint-url=http://localhost:4566 --region us-east-1 s3 cp auditor-test.txt s3://app-user-test-bucket-20261230/
```

### Verify Uploaded File

```bash
aws --profile security-auditor --endpoint-url=http://localhost:4566 --region us-east-1 s3 ls s3://app-user-test-bucket-20261230/
```

## 6. Final Verification

### Verify IAM Users

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-users
```

### Verify Auditor Policy

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam list-attached-user-policies --user-name security-auditor
```

## 7. Evidence Notes

The commands above document the practical IAM audit activities performed in the LocalStack environment.

The actual command outputs should be retained as terminal screenshots or other evidence.

Secret access keys and credentials must never be included in screenshots, documentation, or GitHub commits.
