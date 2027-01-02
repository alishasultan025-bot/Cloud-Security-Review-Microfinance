# Task 4: Logging and Monitoring Gaps Review

## 1. Objective

The objective of this task was to review logging and monitoring visibility in the LocalStack-based microfinance lending platform environment.

The assessment focused on S3 storage operations and CloudTrail availability.

## 2. Environment

- Platform: LocalStack
- Operating System: Kali Linux
- Services: S3, IAM, CloudTrail
- AWS CLI: AWS CLI v2
- Endpoint: http://localhost:4566
- Date of Testing: 02 January 2027

## 3. Logging Tests Performed

The following S3 operations were performed:

| Test | Operation | Result |
|---|---|---|
| 1 | Create S3 bucket | Successful |
| 2 | Upload test file | Successful |
| 3 | Delete test file | Successful |

## 4. Observed Logging Results

LocalStack runtime logs recorded the following events:

- AWS s3.CreateBucket => 200
- AWS s3.PutObject => 200
- AWS s3.DeleteObject => 204

This confirms that the tested S3 API operations appeared in LocalStack runtime logs.

Evidence file:

`evidence/localstack-logging-test.txt`

## 5. CloudTrail Limitation

CloudTrail API functionality was tested using the AWS CLI.

The request returned HTTP 501 because CloudTrail is not included in the active LocalStack Freemium license.

Therefore, a functional CloudTrail trail and CloudTrail event history could not be configured or verified in this environment.

## 6. Identified Logging and Monitoring Gaps

### Finding 1: CloudTrail Unavailable

Severity: Medium (Lab Limitation)

CloudTrail functionality could not be tested because of the LocalStack license restriction.

Risk:
A complete CloudTrail audit trail could not be demonstrated for management and data events.

Recommendation:
Use a licensed LocalStack environment or an AWS account to configure and validate CloudTrail.

### Finding 2: No Centralized Audit Log Configuration

Severity: Medium

LocalStack runtime logs showed the tested S3 operations. However, these logs are not equivalent to a persistent, centralized CloudTrail audit trail.

Risk:
Without centralized storage and retention, historical investigation and audit review may be limited.

Recommendation:
Configure CloudTrail to deliver logs to a dedicated, protected S3 bucket. Apply encryption, restricted access and an appropriate retention policy.

### Finding 3: Monitoring and Alerting Not Configured

Severity: Medium

CloudWatch and CloudWatch Logs were not enabled in this LocalStack setup.

Risk:
Suspicious activity may not generate automatic alerts.

Recommendation:
Configure CloudWatch monitoring, metric filters and alarms, with notifications through SNS or an appropriate SIEM solution.

## 7. Recommended Remediation Plan

1. Enable CloudTrail in a supported AWS or LocalStack environment.
2. Record management events and S3 data events for sensitive borrower-data buckets.
3. Store audit logs in a separate protected S3 bucket.
4. Enable encryption and suitable log retention.
5. Restrict access to audit logs using least-privilege IAM policies.
6. Configure monitoring alerts for suspicious activity.
7. Review logs regularly and document security events.

## 8. Conclusion

The assessment confirmed that LocalStack runtime logs recorded the tested S3 bucket creation, file upload and file deletion operations.

However, CloudTrail functionality was unavailable because of the active LocalStack license limitation. Centralized audit logging and automatic monitoring alerts were also not configured.

For a real microfinance lending platform, CloudTrail, protected log storage, retention and alerting should be implemented before handling sensitive borrower information.

## 9. Evidence

- `evidence/localstack-logging-test.txt`
