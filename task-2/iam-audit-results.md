# IAM Audit Results – Task 2

## 1. Project Overview

**Project:** Cloud Security Review for Microfinance Lending Platform  
**Client:** Ezitech  
**Intern:** Alisha Sultan Sikandar  
**Task:** Task 2 – IAM Least-Privilege Audit  
**Environment:** Kali Linux, Docker, LocalStack and AWS CLI

The purpose of this audit was to review IAM users, attached policies and S3 permissions in a simulated cloud environment. The assessment focused on identifying excessive permissions and recommending least-privilege access.

## 2. IAM Users Identified

Three IAM users were created and reviewed in the LocalStack environment.

| IAM User | Attached Policy | Intended Role |
|---|---|---|
| developer-admin | AdministratorAccess | Administrative management |
| application-user | AmazonS3FullAccess | Application S3 operations |
| security-auditor | ReadOnlyAccess | Read-only security auditing |

## 3. Policy Review

### Developer-admin

The developer-admin user had the AdministratorAccess policy attached.

This policy provides broad administrative permissions. Such access should only be assigned to authorized administrators who genuinely require it.

**Recommendation:** Protect administrative credentials and avoid using this account for routine application activities.

### Application-user

The application-user had AmazonS3FullAccess attached.

This policy provides broad S3 permissions, including the ability to upload, download and delete objects.

**Risk:** Full S3 access may be excessive if the application only needs access to a specific bucket.

**Recommendation:** Replace broad access with a custom policy that allows only the required actions on the microfinance application's designated S3 bucket.

### Security-auditor

The security-auditor user had ReadOnlyAccess attached.

This policy is intended to support monitoring and reviewing resources without modifying them.

**Recommendation:** Keep auditor permissions read-only and validate effective permissions before deployment.

## 4. Practical Permission Testing

The following tests were performed using separate AWS CLI profiles against the LocalStack endpoint.

| Test | User | Result |
|---|---|---|
| List S3 bucket | application-user | Successful |
| Upload test-file.txt | application-user | Successful |
| List S3 bucket | security-auditor | Successful |
| Download test-file.txt | security-auditor | Successful |
| Upload auditor-write-test.txt | security-auditor | Unexpectedly successful |
| Delete auditor-write-test.txt | application-user | Successful |
| Verify remaining bucket objects | developer-admin | Successful |

### Test Details

**Application-user upload test**

A test file named `test-file.txt` was created locally and uploaded to `microfinance-test-bucket`.

The upload completed successfully.

**Security-auditor read test**

The security-auditor profile successfully listed the bucket and downloaded `test-file.txt`.

**Security-auditor write test**

An additional test was performed to check whether the security-auditor could upload an object.

Unexpectedly, LocalStack allowed the upload of `auditor-write-test.txt`, even though the user had the ReadOnlyAccess managed policy attached.

**Cleanup and verification**

The application-user profile successfully deleted `auditor-write-test.txt`.

The developer-admin profile then listed the bucket and confirmed that only `test-file.txt` remained.

## 5. Key Findings

### Finding 1: Broad administrative access

**Severity:** Medium

The developer-admin account has AdministratorAccess, which provides extensive permissions.

**Recommendation:** Restrict administrative access to authorized personnel and use separate accounts for daily operations.

### Finding 2: Excessive S3 permissions

**Severity:** Medium

The application-user has AmazonS3FullAccess, which may provide more permissions than the application requires.

**Recommendation:** Create a custom least-privilege policy limited to the required bucket and operations.

### Finding 3: Unexpected auditor write access in LocalStack

**Severity:** Requires validation

The security-auditor unexpectedly performed an S3 upload despite having ReadOnlyAccess attached.

**Recommendation:** Validate IAM policy enforcement using AWS IAM simulation or a controlled AWS test environment. Do not treat this LocalStack observation as a confirmed AWS vulnerability.

## 6. LocalStack Testing Limitation

LocalStack was used to create a local cloud simulation for IAM and S3 testing.

During the audit, the security-auditor profile successfully performed an upload despite its attached ReadOnlyAccess policy.

This behaviour is recorded as an observed LocalStack IAM policy-enforcement limitation. Actual AWS permission enforcement may differ and must be independently validated before production deployment.

## 7. Overall Assessment

The audit successfully identified three IAM users and reviewed their attached managed policies.

Practical S3 tests confirmed that the application-user could upload and delete objects, while the security-auditor could list and download objects. However, the unexpected auditor upload demonstrated that the local simulation did not enforce the intended read-only restriction during this test.

The project recommends reducing excessive permissions, applying bucket-specific access policies, protecting administrator credentials and validating effective permissions before deployment.

## 8. Conclusion

The IAM audit provided a practical review of identity and access management in a simulated microfinance cloud environment.

The findings highlight the importance of least-privilege access, separation of duties and regular permission reviews. These controls can help protect sensitive borrower information and reduce the risk of unauthorized access or modification.
