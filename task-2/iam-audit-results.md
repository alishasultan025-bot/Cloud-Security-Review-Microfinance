# Task 2: IAM Roles and Least Privilege Audit

## 1. Objective

The objective of this task is to review IAM users, attached policies, and access levels in a simulated cloud environment using LocalStack and AWS CLI.

The audit focuses on identifying excessive permissions, testing user access, and evaluating whether each user has permissions appropriate to their responsibilities.

## 2. Lab Environment

- Operating System: Kali Linux
- Cloud Simulation: LocalStack
- Tool: AWS CLI
- LocalStack Endpoint: http://localhost:4566
- AWS Region: us-east-1

## 3. IAM Users and Attached Policies

Three IAM users were created for testing different permission levels.

| IAM User | Attached Policy | Intended Access |
|---|---|---|
| developer-admin | AdministratorAccess | Administrative access |
| application-user | AmazonS3FullAccess | S3 access |
| security-auditor | ReadOnlyAccess | Read-only access |

The attached policies were verified using the AWS CLI command:

```bash
aws iam list-attached-user-policies
```

The actual tests used the LocalStack endpoint and the appropriate AWS CLI profiles.

## 4. Practical Test Results

### Test 1: Developer Admin

**User:** developer-admin

**Attached Policy:** AdministratorAccess

**Test Performed:** Created a temporary IAM user named `dev-permission-test`.

**Command:**

```bash
aws --profile developer-admin --endpoint-url=http://localhost:4566 --region us-east-1 iam create-user --user-name dev-permission-test
```

**Expected Result:** The administrator should be able to create IAM users.

**Actual Result:** SUCCESS

The developer-admin profile successfully created the temporary IAM user.

The temporary user was subsequently deleted. Its removal was verified using the `iam list-users` command.

**Conclusion:** The administrator profile successfully performed the IAM user creation operation in the LocalStack environment.

### Test 2: Application User

**User:** application-user

**Attached Policy:** AmazonS3FullAccess

**Intended Access:** S3 operations.

The following tests were performed:

| Test | Expected Result | Actual Result |
|---|---|---|
| List S3 buckets | Allow | SUCCESS |
| Create S3 bucket | Allow | SUCCESS |
| Upload file | Allow | SUCCESS |
| List bucket objects | Allow | SUCCESS |
| List IAM users | Deny | ALLOWED (unexpected) |

**Test Bucket:**

`app-user-test-bucket-20261230`

**Test File:**

`app-test.txt`

**Observations:**

1. The application user successfully listed S3 buckets.
2. The application user successfully created an S3 bucket.
3. The application user successfully uploaded a test file.
4. The uploaded file was successfully verified inside the bucket.
5. The application user also successfully executed the IAM `list-users` operation, despite having only the AmazonS3FullAccess managed policy attached.

**Security Observation:**

The successful IAM listing operation was unexpected because the application user was intended to have S3 access only.

This indicates that LocalStack did not enforce the expected permission boundary during this test, or that its managed-policy simulation did not behave as expected.

### Test 3: Security Auditor

**User:** security-auditor

**Attached Policy:** ReadOnlyAccess

**Intended Access:** Read-only access.

The following tests were performed:

| Test | Expected Result | Actual Result |
|---|---|---|
| List S3 buckets | Allow | SUCCESS |
| List bucket objects | Allow | SUCCESS |
| Upload file | Deny | ALLOWED (unexpected) |

**Test Bucket:**

`app-user-test-bucket-20261230`

**Test File:**

`auditor-test.txt`

**Observations:**

1. The auditor successfully listed available S3 buckets.
2. The auditor successfully listed objects inside the test bucket.
3. The auditor successfully uploaded `auditor-test.txt`, despite having the ReadOnlyAccess policy attached.
4. The uploaded file was verified by listing the bucket contents.

**Security Observation:**

A read-only auditor should not be able to upload, modify, or delete files.

The successful upload was unexpected and indicates that LocalStack did not enforce the expected read-only restriction during this test.

## 5. Security Findings

### Finding 1: Application User Could List IAM Users

- Severity: Medium (lab observation)
- Affected User: application-user
- Attached Policy: AmazonS3FullAccess
- Expected Behaviour: Access limited to S3 operations.
- Actual Behaviour: IAM user listing succeeded.

**Recommendation:**

Replace broad S3 access with a custom least-privilege policy that grants only the required actions on the specific application bucket.

Avoid granting IAM permissions to application users unless explicitly required.

### Finding 2: Security Auditor Could Upload Files

- Severity: Medium (lab observation)
- Affected User: security-auditor
- Attached Policy: ReadOnlyAccess
- Expected Behaviour: Read-only access.
- Actual Behaviour: S3 file upload succeeded.

**Recommendation:**

Use a custom read-only policy that grants only the required S3 listing and object-reading actions.

Do not grant object upload, modification, or deletion permissions to the auditor.

### Finding 3: Broad Managed Policies

- Severity: Medium (configuration review)
- Affected Users: application-user and developer-admin
- Observation: AmazonS3FullAccess grants broader S3 permissions than an application may require. AdministratorAccess grants extensive administrative permissions.

**Recommendation:**

Use narrowly scoped custom policies and restrict administrative permissions to authorized administrators.

## 6. LocalStack Testing Limitations

The practical tests showed unexpected successful operations outside the intended permission levels.

These results may indicate limitations in LocalStack IAM policy enforcement or managed-policy simulation.

Important points:

- Successful commands do not independently prove that the attached policies authorize those actions.
- Attached policy configuration and effective runtime permissions must be evaluated separately.
- These results do not establish that the same behaviour would occur in real AWS.
- Further validation using AWS IAM policy simulation or a properly configured AWS test environment is recommended.

Therefore, the unexpected results are documented as LocalStack lab observations rather than confirmed AWS vulnerabilities.

## 7. Least-Privilege Recommendations

| IAM User | Current Policy | Recommended Access |
|---|---|---|
| developer-admin | AdministratorAccess | Restrict administrative actions to required tasks |
| application-user | AmazonS3FullAccess | Allow only required actions on the application bucket |
| security-auditor | ReadOnlyAccess | Allow only required read and listing operations |

Additional recommendations:

1. Avoid unnecessary administrative permissions.
2. Use custom IAM policies instead of broad managed policies where practical.
3. Restrict S3 permissions to specific buckets and objects.
4. Review IAM users and attached policies regularly.
5. Remove unused access keys.
6. Rotate exposed or old credentials.
7. Validate effective permissions before deploying policies in production.

## 8. Conclusion

Three IAM users were created and assigned different managed policies in the LocalStack environment.

Practical tests verified administrative operations, application S3 access, and auditor read/write behaviour.

The audit identified unexpected IAM access behaviour, including IAM user listing by the application user and file uploading by the security auditor.

These observations highlight the importance of least-privilege access, narrowly scoped IAM policies, and effective permission validation.

Further testing in a properly configured AWS environment is necessary to confirm actual IAM enforcement behaviour.

