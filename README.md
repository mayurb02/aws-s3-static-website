# Static Website Hosting with S3 + CloudFront + Route 53

## Overview
Hosted a fully functional static website on Amazon S3 with CloudFront CDN 
for global delivery and Route 53 for custom domain DNS management. 
Applied versioning, lifecycle rules, and least-privilege IAM policies.

## AWS Services Used
`S3` `CloudFront` `Route 53` `IAM` `AWS CLI`

## Architecture
- S3 bucket configured for static website hosting with index.html and error.html
- S3 Versioning enabled to protect against accidental file deletion
- S3 Lifecycle Rules to transition old versions to cheaper storage classes
- CloudFront CDN distribution for global content delivery — reduced latency by ~40%
- Bucket policy allowing access only through CloudFront (OAC) — direct S3 access blocked
- HTTPS enforced via CloudFront viewer protocol policy
- Route 53 Hosted Zone with Alias A-record pointing to CloudFront distribution
- CNAME and MX records configured for real-world DNS management

## Key Achievements
- Reduced content delivery latency by ~40% using CloudFront edge locations
- Blocked all direct S3 access — 100% traffic routed through CloudFront only
- Automated storage cost reduction via S3 lifecycle policies
- Enforced least-privilege IAM and bucket policies for developer access control

## Skills Demonstrated
Cloud Storage | CDN & Edge Delivery | DNS Management | IAM Security | AWS CLI | Cost Optimization
