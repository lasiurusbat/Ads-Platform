# Ads Platform

A minimal python application for use while learning all about

* AWS
* Terraform
* Infrastructure as Code (IaC)
* Platform Engineering
* Site Reliability Engineering (SRE)
* Docker
* Docker Compose
* Amazon ECS
* AWS Fargate
* Application Load Balancers (ALB)
* Amazon RDS
* PostgreSQL
* SQLite
* FastAPI
* Python
* GitHub
* GitHub Actions
* CI/CD Pipelines
* Continuous Deployment
* Cloudflare
* Content Delivery Networks (CDN)
* TLS / SSL
* DNS
* HTTPS
* AWS IAM
* Security Groups
* Virtual Private Clouds (VPC)
* Subnets
* Route Tables
* Internet Gateways
* Amazon ECR
* CloudWatch
* Grafana
* Observability
* Monitoring & Alerting
* Production Hardening
* Secure HTTP Headers
* Container Networking
* Environment Variables
* Linux & WSL
* VS Code Remote Development
* Git Branching & Pull Requests
* Cloud Architecture
* Deployment Automation
* Rolling Deployments
* Infrastructure Security
* Production Debugging

For Course Content Visit : [https://sbcode.net/iac/](https://sbcode.net/iac/)

## Deploys (GitHub Actions with OIDC)

`.github/workflows/deploy.yml` deploys every push to `main` to ECS. It holds no AWS keys: it
assumes the role `ads-platform-github-deploy` (`terraform/aws/github-oidc.tf`) through GitHub
OIDC. The role trusts only pushes to `main` of this repository, by its immutable owner and
repository IDs, and may only push to the `ads-platform` ECR repository and update this service.

1. `terraform apply` in `terraform/aws` (set `create_github_oidc_provider=false` if the account
   already has a GitHub OIDC provider).
2. Set the repository variable `AWS_DEPLOY_ROLE_ARN` to the `github_deploy_role_arn` output.

Without that variable the deploy job is skipped, so pushes do not fail while the stack is down.
