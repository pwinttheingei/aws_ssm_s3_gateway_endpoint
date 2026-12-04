# AWS Session Manager & S3 Gateway Endpoint Infrastructure

This repository contains a HashiCorp Packer template to build a custom Linux AMI (`amis/`) and a Terraform configuration (root directory) to provision AWS networking, VPC endpoints, and EC2 instances accessible via AWS Systems Manager Session Manager.

## Repository Structure

```text
.
├── amis/
│   ├── aws_linux_image.pkr.hcl
│   ├── variables.pkr.hcl
│   ├── variables.pkrvars.hcl
│   └── README.md
├── fe-private-instances.tf
├── fe-vpc.tf
├── s3-gateway-endpoint.tf
├── session-manager.tf
├── providers.tf
├── versions.tf
├── variables.tf
├── outputs.tf
└── notes.md
```

## Prerequisites

- **AWS CLI** configured with valid credentials (`aws configure` or environment variables)
- **HashiCorp Packer** installed
- **HashiCorp Terraform** installed
- **AWS Systems Manager Session Manager plugin** installed locally if connecting via SSM

## Step 1: Build the AMI with Packer

Navigate to the `amis/` directory, initialize plugins, validate the configuration, and build the AMI:

```bash
cd amis
packer init .
packer validate -var-file="variables.pkrvars.hcl" .
packer build -var-file="variables.pkrvars.hcl" .
```

Note the resulting AMI ID (`ami-...`) from the build output.

## Step 2: Provision Infrastructure with Terraform

Return to the project root, update the AMI reference in `fe-private-instances.tf` (or your target variable/data source) with the newly built AMI ID, and run Terraform:

```bash
cd ..
terraform init
terraform validate
terraform plan
terraform apply
```

## Cleanup

Destroy Terraform-managed resources when testing is complete to avoid ongoing AWS charges:

```bash
terraform destroy
```

Remember to also deregister unused AMIs and delete associated EBS snapshots in the AWS EC2 Console if no longer needed.