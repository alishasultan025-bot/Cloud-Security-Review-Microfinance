# Least Privilege Recommendations

## 1. Introduction

The principle of least privilege means that every user should receive only the permissions required to perform their assigned responsibilities.

This reduces the risk of unauthorized access, accidental changes, and misuse of sensitive information.

This document provides IAM security recommendations based on the Cloud Security Review lab findings.

## 2. Developer Admin

**Current Policy:** AdministratorAccess

**Purpose:** Administrative management of the cloud environment.

### Identified Risk

AdministratorAccess provides extensive permissions across cloud services. If the account is compromised or misused, an attacker could potentially make unauthorized changes to multiple resources.

### Recommendations

1. Use a dedicated administrative account.
2. Avoid using administrator credentials for routine application activities.
3. Restrict administrative permissions to required services and operations.
4. Enable multi-factor authentication (MFA) in a real AWS environment.
5. Review administrator activity regularly.
6. Remove unused access keys and rotate credentials regularly.

**Recommended Access:** A custom administrative policy containing only the actions required for infrastructure management.

## 3. Application User

**Current Policy:** AmazonS3FullAccess

**Purpose:** Access to application storage.

### Identified Risk

AmazonS3FullAccess provides broad S3 permissions. An application may not need access to every S3 bucket or every S3 operation.

During the LocalStack test, the application user also successfully listed IAM users. This was unexpected for an S3-focused account and requires further validation of effective permissions.

### Recommendations

1. Replace broad S3 access with a custom IAM policy.
2. Restrict access to the specific application bucket.
3. Allow only required actions, such as:
   - s3:ListBucket
   - s3:GetObject
   - s3:PutObject (only if required)
4. Avoid granting IAM administration permissions.
5. Do not allow unnecessary bucket deletion or policy modification.
6. Review application access requirements regularly.

**Recommended Access:** Limited S3 access to the application bucket and required objects.

## 4. Security Auditor

**Current Policy:** ReadOnlyAccess

**Purpose:** Reviewing resources and security configurations without modifying them.

### Identified Risk

ReadOnlyAccess is a broad managed policy across AWS services.

During the LocalStack test, the security auditor successfully uploaded a file despite having ReadOnlyAccess attached.

This unexpected behaviour indicates that effective permission enforcement requires further validation.

### Recommendations

1. Use a custom read-only IAM policy.
2. Allow only necessary listing and reading operations.
3. Do not grant S3 upload permissions.
4. Do not grant object deletion or modification permissions.
5. Restrict access to resources required for security reviews.
6. Review auditor permissions periodically.

**Recommended Access:** Read-only access to approved resources.

## 5. General IAM Security Recommendations

The following controls should be implemented:

| Security Control | Recommendation |
|---|---|
| Least Privilege | Grant only necessary permissions |
| MFA | Enable MFA for privileged accounts |
| Access Key Management | Rotate and remove unused keys |
| Policy Review | Review attached policies regularly |
| Administrative Access | Restrict administrator permissions |
| Storage Security | Limit access to required S3 buckets |
| Monitoring | Enable CloudTrail and security logging in AWS |
| Credential Protection | Never expose secret access keys |

## 6. Recommended Permission Structure

| User | Recommended Permission Level |
|---|---|
| developer-admin | Restricted administrative access |
| application-user | Specific application bucket access |
| security-auditor | Read-only access to approved resources |

## 7. Implementation Considerations

Before applying new IAM policies:

1. Identify the exact actions each user requires.
2. Create custom IAM policies.
3. Test allowed operations.
4. Test denied operations.
5. Verify effective permissions using IAM policy simulation or an appropriately configured AWS test environment.
6. Document the results.
7. Apply approved policies to the production environment.

The LocalStack results should not be treated as proof of real AWS permission enforcement.

## 8. Conclusion

Applying least privilege reduces unnecessary access and improves cloud security.

The recommended approach is to restrict administrator permissions, limit application users to required storage operations, and provide auditors with read-only access.

Regular policy reviews, credential management, MFA, and activity monitoring should also be part of the organization's IAM security process.

## 9. Practical Testing Observations

The following observations were recorded during LocalStack testing:

- The application-user successfully uploaded and deleted an S3 test object.
- The security-auditor successfully listed the S3 bucket and downloaded an existing object.
- The security-auditor unexpectedly uploaded an object despite having ReadOnlyAccess attached.
- The uploaded test object was successfully deleted by the application-user.
- The developer-admin verified that only the original test object remained in the bucket.

These results highlight the importance of testing both allowed and denied operations.

The unexpected auditor write operation is documented as a LocalStack IAM policy-enforcement limitation and requires validation in a real AWS environment.

## 10. Final Recommendation

Before production deployment, the organization should validate all IAM permissions, implement custom least-privilege policies, and confirm that users cannot perform operations outside their assigned responsibilities.
