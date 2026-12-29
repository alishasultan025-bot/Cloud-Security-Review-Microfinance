# Project Scope Document

## Project Title
Cloud Security Review for Microfinance Lending Platform

## 1. Project Objective
The objective of this project is to assess cloud security configurations in a simulated microfinance lending platform using a local cloud environment.

The assessment will identify security misconfigurations, evaluate potential risks, and recommend appropriate remediation steps.

## 2. Testing Environment
- LocalStack running locally through Docker.
- AWS CLI connected to the LocalStack endpoint.
- S3 and IAM services enabled.
- All testing will remain within the local lab environment.

## 3. Scope of Testing
The assessment will cover:
- S3 bucket security configurations.
- Storage access permissions.
- IAM users, roles, and policies.
- Identification of excessive permissions.
- Security misconfigurations and recommended fixes.

## 4. Data Protection
- Only synthetic (fictional) test data will be used.
- No real customer information will be collected or stored.
- No actual financial or microfinance records will be used.
- No sensitive production credentials will be used.

## 5. Out of Scope
The following activities are strictly excluded:
- Testing real production systems.
- Accessing actual microfinance platforms.
- Scanning real public IP addresses or external networks.
- Accessing real customer or financial records.
- Performing unauthorized security testing.

## 6. Authorization and Limitations
This project is an authorized educational security assessment limited to the locally configured lab environment.

All activities will be performed only against the LocalStack environment controlled by the project owner.

## 7. Expected Deliverables
- Local cloud lab setup.
- Security configuration assessment.
- Identified security risks.
- Risk-ranked findings.
- Remediation recommendations.
- Final cloud security review report.

## 8. Scope Confirmation
All project testing must remain within the local lab environment and use synthetic data only.
