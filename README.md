# Terraform Infrastructure Project

## Project Structure

- **stack1/** - First infrastructure stack
- **stack2/** - Second infrastructure stack
- **modules/** - Reusable Terraform modules
  - **aurora_serverless/** - Aurora Serverless database module
  - **bedrock_kb/** - AWS Bedrock Knowledge Base module
- **scripts/** - Helper scripts for infrastructure management
- **spec-sheets/** - Project specifications and documentation

## Getting Started

1. Configure AWS credentials
2. Initialize Terraform: `terraform init`
3. Review the plan: `terraform plan`
4. Apply changes: `terraform apply`

## Modules

### Aurora Serverless
Provisions an Aurora Serverless database cluster.

### Bedrock Knowledge Base
Sets up AWS Bedrock Knowledge Base infrastructure.
