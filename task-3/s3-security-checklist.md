# S3 Storage Security Checklist
## Microfinance Lending Platform

### 1. Bucket Access Control

- [ ] Keep all borrower-data buckets private.
- [ ] Enable BlockPublicAcls.
- [ ] Enable IgnorePublicAcls.
- [ ] Enable BlockPublicPolicy.
- [ ] Enable RestrictPublicBuckets.
- [ ] Review bucket policies regularly.
- [ ] Avoid wildcard public access using Principal "*".
- [ ] Grant access only to authorized IAM identities.

### 2. Encryption

- [ ] Enable default server-side encryption.
- [ ] Use AES256 or an approved AWS KMS encryption key.
- [ ] Verify encryption on uploaded objects.
- [ ] Review encryption settings regularly.
- [ ] Never store sensitive borrower information in unencrypted storage.

### 3. CORS Security

- [ ] Configure CORS only when required.
- [ ] Allow only trusted application origins.
- [ ] Restrict allowed HTTP methods.
- [ ] Avoid unnecessary wildcard origins.
- [ ] Review CORS rules periodically.

### 4. Data Protection

- [ ] Never upload real borrower data into testing environments.
- [ ] Use fictional or anonymized test records.
- [ ] Restrict access to loan documents and customer records.
- [ ] Apply least-privilege access.
- [ ] Remove unnecessary test files and permissions.

### 5. Monitoring and Auditing

- [ ] Enable AWS CloudTrail data events for S3 where appropriate.
- [ ] Monitor bucket policy changes.
- [ ] Alert on public-access configuration changes.
- [ ] Review access logs regularly.
- [ ] Perform periodic storage security assessments.

### 6. Incident Response

- [ ] Immediately investigate unexpected public access.
- [ ] Remove unauthorized public policies.
- [ ] Restore all four Public Access Block settings.
- [ ] Identify potentially exposed objects.
- [ ] Notify the security or management team.
- [ ] Document the incident and remediation actions.

### 7. Final Security Approval

- [ ] All storage buckets reviewed.
- [ ] Public access settings verified.
- [ ] Encryption verified.
- [ ] CORS configurations reviewed.
- [ ] IAM permissions reviewed.
- [ ] Evidence retained for audit purposes.

**Security Principle:** Borrower information must remain private, encrypted, and accessible only to authorized users.
