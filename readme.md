# AWS CodePipeline Build Status Integration with GitHub

This project implements an AWS reference architecture to publish AWS CodePipeline build status directly to a third-party Git repository (GitHub).

## Architecture

![Architecture Diagram](architecture.png)


- AWS CodePipeline / CodeBuild
- Amazon EventBridge
- AWS Lambda (Python)
- GitHub Commit Status API
- Infrastructure as Code (CloudFormation)

## Features
- Real-time CI/CD build status in GitHub commits and PRs
- Event-driven architecture using EventBridge
- Secure IAM with least-privilege access
- Terraform-based IaC conversion from CloudFormation

## Reference
Based on AWS DevOps Blog:
https://aws.amazon.com/blogs/devops/aws-codepipeline-build-status-in-a-third-party-git-repository/
