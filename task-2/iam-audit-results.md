# IAM Audit Results – Task 2

## 1. Project Overview

**Project:** Cloud Security Review for Microfinance Lending Platform  
**Client:** Ezitech  
**Intern:** Alisha Sultan Sikandar  
**Task:** Task 2 – IAM Least-Privilege Audit  
**Environment:** Kali Linux, Docker, LocalStack and AWS CLI

The purpose of this audit was to review IAM users, attached policies and S3 permissions in a simulated cloud environment.

## 2. IAM Users Identified

Three IAM users were created and reviewed.

| IAM User | Attached Policy | Intended Role |
|---|---|---|
| developer-admin | AdministratorAccess | Administrative management |
| application-user | AmazonS3FullAccess | Application S3 operations |
| security-auditor | ReadOnlyAccess | Read-only security auditing |

## 3. Policy Review

### Developer-admin

The developer-admin user had AdministratorAccess attached.

This policy provides broad administrative permissions.

**Recommendation:** Restrict administrative access to authorized personnel and protect administrative credentials.

### Application-user

The application-user had AmazonS3FullAccess attached.

This policy provides broad S3 permissions, including uploading, downloading and deleting objects.

**Risk:** The application may have more permissions than required.

**Recommendation:** Replace broad access with a custom policy limited to the required bucket and operations.

### Security-auditor

The security-auditor user had ReadOnlyAccess attached.

This policy is intended to allow resource review without modification.

**Recommendation:** Verify read-only permissions through practical testing and policy validation.

## 4. Practical Permission Testing

The following tests were performed using separate AWS CLI profiles against LocalStack.

| Test | User | Result |
|---|---|---|
| List S3 bucket | application-user | Successful |
| Upload test-file.txt | application-user | Successful |
| List S3 bucket | security-auditor | Successful |
| Download test-file.txt | security-auditor | Successful |
| Upload auditor-test.txt | security-auditor | Unexpectedly successful |
| Verify bucket objects | developer-admin | Successful |

### Application-user Test

The application-user successfully uploaded test-file.txt to the microfinance-test-bucket.

### Security-auditor Read Test

The security-auditor successfully listed the bucket and downloaded the test file.

### Security-auditor Write Test

An additional write-permission test was performed.

Unexpectedly, LocalStack allowed the security-auditor to upload auditor-test.txt despite the attached ReadOnlyAccess policy.

The successful upload was verified by listing the bucket through the developer-admin profile.

**Evidence:** `task-2/evidence/05-security-auditor-write-test.png.jpeg`

### Verification

The developer-admin profile successfully listed the bucket and confirmed the uploaded test objects.

## 5. Key Findings

### Finding 1: Excessive Administrative Privileges

**Severity: High**

The developer-admin account has AdministratorAccess, providing broad control over IAM users, policies and cloud resources.

**Business Impact:**

If an attacker compromises this account, they can create additional administrator users, attach privileged policies and generate new access keys. These additional accounts and credentials may remain active even after the original user's password is reset. This creates a persistent unauthorized access risk and could lead to exposure, modification or deletion of sensitive borrower records.

**Recommendation:**

Replace AdministratorAccess with a custom `DeveloperResourceManagementPolicy`. It should permit only approved application-resource management and necessary read-only IAM operations.

The developer would lose unrestricted IAM user creation, policy attachment, access-key management and administrative control over unrelated cloud resources.

### Finding 2: Excessive S3 Permissions

**Severity: Medium**

The application-user has AmazonS3FullAccess, allowing broad S3 operations across accessible buckets and objects.

**Business Impact:**

If these credentials are compromised, an attacker could access sensitive borrower files, modify stored loan documents or delete important application data. This could affect data confidentiality, integrity and lending operations.

**Recommendation:**

Replace AmazonS3FullAccess with a custom `MicrofinanceApplicationS3Policy`.

Restrict access to the approved application bucket and allow only necessary actions, such as listing the bucket, reading required objects and uploading application files.

The application would lose unrestricted access to other S3 buckets and unnecessary deletion or administrative permissions.

### Finding 3: Unexpected Auditor Write Access

**Severity: Requires validation**

The security-auditor successfully uploaded an object despite having ReadOnlyAccess attached.

**Business Impact:**

If similar write access exists in the actual cloud environment, an unauthorized user could modify or introduce objects in storage. This could affect the integrity of borrower records and audit evidence.

**Recommendation:**

Validate this behaviour against a real AWS test environment or an independent IAM policy evaluation tool. Confirm that the auditor can only perform approved read operations and cannot upload, modify or delete objects.









## 6. LocalStack Testing Limitation

LocalStack was used to simulate cloud IAM and S3 services locally.

During testing, the security-auditor unexpectedly performed an S3 upload despite having ReadOnlyAccess attached.

This is recorded as an observed LocalStack behaviour requiring further validation. It does not establish that AWS production IAM has the same issue.

## 7. Overall Assessment

The audit successfully created three IAM users, reviewed their attached policies and performed practical S3 permission tests.

The assessment identified broad administrative access, excessive application permissions and unexpected auditor write behaviour in the LocalStack environment.

The results demonstrate the importance of least privilege, permission validation and separation of duties.

## 8. Conclusion

The IAM audit provided practical experience in reviewing cloud identities and access permissions.

The recommended improvements include reducing excessive permissions, applying bucket-specific policies, protecting administrative accounts and independently validating unexpected access behaviour.
