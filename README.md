# CV Cloud Engineer - AWS Static Website

My personal website (CV) deployed on AWS Cloud using Terraform. Everything is defined as code: S3 + CloudFront + OAC + HTTPS. No manual clicks in the console.

## Architecture
User → CloudFront (HTTPS) → S3 (private bucket)
↑
OAC (CloudFront-only access)

## Technologies

- AWS: S3, CloudFront, OAC, ACM
- Infrastructure as Code: Terraform
- Security: Private bucket, HTTPS only, Origin Access Control

## Commands

```bash
# Terraform workflow
terraform init
terraform plan
terraform apply -auto-approve
terraform destroy

# AWS CLI commands
aws s3 sync . s3://damiano-cv-website-prod --exclude "terraform/*"
aws cloudfront create-invalidation --distribution-id E3VCCN5S6EQSHO --paths "/*"
Deploy
cd terraform
terraform init
terraform apply -auto-approve
Cleanup
terraform destroy -auto-approve
