# SELVA — Secure Serverless Website on AWS

## Project Overview

This project demonstrates the migration of a static
website from an Amazon EC2-based architecture to a
secure, scalable, serverless architecture using
Amazon S3 and Amazon CloudFront.

SELVA is a premium performance running apparel brand
in development, inspired by nature and endurance.

## Project Objectives

- Eliminate the need to manage web servers.
- Deliver website content globally with low latency.
- Secure website delivery using HTTPS.
- Prevent unauthorized direct access to S3.
- Implement object versioning for data recovery.
- Reduce infrastructure maintenance.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon S3 | Static website object storage |
| Amazon CloudFront | Global content delivery |
| Origin Access Control | Secure access to S3 |
| S3 Versioning | Object recovery and protection |
| S3 Bucket Policy | Resource-based access control |
| AWS Budgets | Cost monitoring |

## Architecture Diagram

```mermaid
flowchart TD
    A[Website Visitors]
    B[Amazon CloudFront]
    C[Origin Access Control]
    D[Private Amazon S3 Bucket]
    E[index.html]
    F[Object Versioning]

    A -->|HTTPS| B
    B -->|Signed origin requests| C
    C --> D
    D --> E
    D --- F
```

CloudFront delivers website content to users over HTTPS.
Origin Access Control authorizes signed requests to the
private S3 bucket.

Direct public access to the S3 bucket is blocked.

## Implementation Steps

1. Created a general-purpose Amazon S3 bucket.
2. Enabled S3 Block Public Access.
3. Enabled S3 object versioning.
4. Uploaded the SELVA website source code.
5. Tested direct S3 access and confirmed Access Denied.
6. Uploaded an updated version of index.html.
7. Verified that both object versions were retained.
8. Created an Amazon CloudFront distribution.
9. Configured secure CloudFront access to S3.
10. Verified the S3 bucket policy.
11. Successfully accessed the website through HTTPS.

## Security Implementation

- S3 Block Public Access enabled.
- CloudFront Origin Access Control.
- Resource-based S3 bucket policy.
- Read-only CloudFront permissions.
- Distribution-specific access restrictions.
- HTTPS website delivery.
- Principle of least privilege.

## Object Versioning Experiment

The original website displayed "COMING SOON".

The website was modified to display "LAUNCHING SOON"
and uploaded using the same object key.

Amazon S3 retained both versions, demonstrating how
versioning protects against accidental overwrites
and supports object recovery.

## Architecture Comparison

| Feature | EC2 Architecture | S3 + CloudFront |
|---|---|---|
| Server management | Required | Not required |
| Storage | Amazon EBS | Amazon S3 |
| HTTPS | Not configured | Implemented |
| Global CDN | Not configured | CloudFront |
| Scaling | Requires configuration | Managed by AWS |
| Maintenance | Higher | Lower |
| Object versioning | Not configured | Enabled |

## Project Screenshots

### 1. Successful HTTPS Deployment

![Website](screenshots/01-selva-cloudfront-website.png)

### 2. S3 Bucket Objects

![Objects](screenshots/02-s3-bucket-objects.png)

### 3. S3 Object Versioning

![Versioning](screenshots/03-s3-object-versioning.png)

### 4. Block Public Access

![Security](screenshots/04-s3-block-public-access.png)

### 5. S3 Bucket Policy

![Policy](screenshots/05-s3-bucket-policy.png)

### 6. CloudFront Distribution

![Distribution](screenshots/06-cloudfront-distribution.png)

### 7. CloudFront Origin Configuration

![Origin](screenshots/07-cloudfront-origin.png)

## Troubleshooting

Direct access to the S3 object returned an Access Denied
response because public access was intentionally blocked.

The CloudFront distribution was configured to access
the private S3 origin through authorized requests.

Successful HTTPS delivery confirmed that the website
could be accessed through CloudFront while direct
public S3 access remained restricted.

## Cost Optimization

- Eliminated the need for a continuously running
  EC2 instance.
- Used managed AWS infrastructure.
- Configured AWS Budgets for cost monitoring.
- Designed the architecture for usage-based pricing.

Actual costs depend on AWS pricing, requests,
storage, data transfer, and enabled features.

## Resource Cleanup

After validating HTTPS delivery, I disabled and deleted the CloudFront distribution and removed the S3 bucket and its stored object versions to avoid ongoing development costs. The website source code and deployment evidence remain in this repository for future SELVA development.

## Skills Demonstrated

- AWS Cloud Architecture
- Amazon S3
- Amazon CloudFront
- Serverless Architecture
- Content Delivery Networks
- Cloud Security
- Origin Access Control
- Resource-Based Policies
- Object Versioning
- HTTPS Deployment
- Cost Optimization
- Technical Documentation

## Future Improvements

- Amazon Route 53 custom domain integration.
- AWS Certificate Manager for a custom domain.
- Automated CI/CD deployment.
- Infrastructure as Code using Terraform.
- CloudWatch monitoring.
- Serverless e-commerce backend.

## Author

Abel Jaimes

Computer Science | Cloud Computing | AWS Solutions Architecture

Preparing for the AWS Certified Solutions Architect – Associate exam

AWS Portfolio Project 02
