# Task 3: Storage Security Audit Commands

## 1. Verify LocalStack

```bash
docker ps
curl http://localhost:4566/_localstack/health
```

## 2. List S3 Buckets

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api list-buckets
```

## 3. Check Bucket Encryption

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-bucket-encryption --bucket microfinance-private-test

aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-bucket-encryption --bucket microfinance-public-test
```

## 4. Check Public Access Block

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-public-access-block --bucket microfinance-private-test

aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-public-access-block --bucket microfinance-public-test
```

## 5. Check Bucket ACL and CORS

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-bucket-acl --bucket microfinance-private-test

aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-bucket-acl --bucket microfinance-public-test

aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-bucket-cors --bucket microfinance-private-test

aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-bucket-cors --bucket microfinance-public-test
```

## 6. Simulate Public Access

A controlled public-read bucket policy was applied to the fictional test bucket:

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-bucket-policy-status --bucket microfinance-public-test
```

Anonymous access was tested using:

```bash
curl -i http://localhost:4566/microfinance-public-test/borrower-test.txt
```

## 7. Remediation Verification

The public bucket policy was removed and all four Public Access Block settings were enabled again.

The following commands were used to inspect the resulting configuration:

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-public-access-block --bucket microfinance-public-test

aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 s3api get-bucket-policy-status --bucket microfinance-public-test
```

Anonymous access was tested again:

```bash
curl -i http://localhost:4566/microfinance-public-test/borrower-test.txt
```

**Important observation:** LocalStack continued returning HTTP 200 after the policy removal and Public Access Block configuration. This unexpected emulator behavior is documented in the audit report and requires validation in a real AWS environment.

## 8. Evidence

Command outputs are stored in:

`task-3/evidence/`

The audit findings are documented in:

`task-3/storage-security-audit.md`

The client checklist is documented in:

`task-3/s3-security-checklist.md`

**Safety note:** All borrower records used in this lab are fictional test data. No real customer information was used.
