# Task 3: Storage Security Audit

## 1. Project Information

- Project: Cloud Security Review for Microfinance Lending Platform
- Client: Ezitech
- Case Study: CS-501
- Assessment Tool: LocalStack
- Storage Service: Amazon S3 API
- Auditor: Alisha Sultan Sikandar
- Date: 31 December 2026

## 2. Assessment Objective

The objective of this assessment was to review S3 storage security, identify public exposure risks, verify encryption settings, inspect bucket access controls, and evaluate CORS configurations.

Two test buckets were created in an isolated LocalStack environment:

1. microfinance-private-test
2. microfinance-public-test

Only fictional borrower information was used during testing.

## 3. Bucket Security Assessment

### Private Test Bucket

Bucket: microfinance-private-test

Findings:

- All four S3 Public Access Block settings were enabled.
- Server-side encryption was configured using AES256.
- Bucket ACL granted FULL_CONTROL only to the bucket owner.
- No bucket policy was configured.
- No CORS configuration was present.

Assessment: The bucket configuration showed appropriate public-access protections and encryption settings.

### Public Test Bucket

Bucket: microfinance-public-test

Initial findings:

- Public Access Block settings were disabled for the controlled exposure simulation.
- AES256 server-side encryption was enabled.
- A public-read bucket policy was configured.
- The policy allowed Principal "*" to perform s3:GetObject.
- Bucket ACL granted FULL_CONTROL only to the owner.
- No CORS configuration was present.

Assessment: The public bucket policy introduced an unauthorized data exposure risk.

## 4. Public Exposure Simulation

A fictional test file named borrower-test.txt was uploaded.

Sample content:

Fictional Borrower ID: TEST-001
Loan Amount: 50000
Data: SAMPLE ONLY

The file was successfully retrieved using an unauthenticated HTTP request.

HTTP response: 200 OK

This demonstrated that a publicly readable bucket policy can expose stored objects to unauthenticated users.

## 5. Encryption Assessment

Both buckets had server-side encryption configured using AES256.

The HeadObject responses also confirmed:

ServerSideEncryption: AES256

Encryption protects stored data, but it does not prevent unauthorized access when a bucket or object is publicly accessible.

## 6. CORS Assessment

Both buckets returned NoSuchCORSConfiguration.

No CORS configuration was present during the assessment.

Recommendation:

Configure CORS only when required by an approved application. Restrict allowed origins, methods, and headers to the minimum necessary.

## 7. Remediation Performed

The following corrective actions were performed on microfinance-public-test:

1. Removed the public bucket policy.
2. Enabled BlockPublicAcls.
3. Enabled IgnorePublicAcls.
4. Enabled BlockPublicPolicy.
5. Enabled RestrictPublicBuckets.
6. Verified that the bucket policy no longer existed.

The bucket's Public Access Block configuration was verified after remediation.

## 8. LocalStack Testing Observation

After remediation, anonymous requests continued returning HTTP 200 OK in the LocalStack environment, even though the public bucket policy had been removed and all four Public Access Block settings were enabled.

This behavior was recorded as an emulator testing limitation or unexpected behavior.

It must not be interpreted as proof that an equivalent AWS S3 bucket would behave identically.

A separate validation in a properly configured AWS test account would be required before making production security conclusions.

## 9. Risk Summary

| Finding | Risk Level | Recommendation |
|---|---|---|
| Public-read bucket policy | High | Remove public access unless explicitly approved |
| Public borrower data exposure | High | Keep borrower data in private buckets |
| Encryption configuration | Positive | Maintain AES256 encryption |
| Missing CORS configuration | Informational | Configure only when application requirements exist |
| Unexpected LocalStack anonymous access | Requires validation | Verify behavior in AWS test environment |

## 10. Final Conclusion

The assessment demonstrated the security risk of publicly readable S3 bucket policies.

Both test buckets had AES256 encryption enabled. The private bucket had all four public access protections enabled, while the public test bucket was temporarily configured to demonstrate exposure.

The public policy was subsequently removed and all four public access protections were enabled.

The LocalStack anonymous-access behavior after remediation requires further validation in a real AWS test environment.

For a microfinance platform handling sensitive borrower information, private storage, encryption, least-privilege access, and continuous monitoring should be mandatory security controls.

## 11. Evidence

Evidence files are available in the task-3/evidence/ directory.

They include:

- Bucket inventory
- Public Access Block configurations
- Encryption configurations
- Bucket ACL configurations
- CORS checks
- Public policy status
- Anonymous access test after remediation
