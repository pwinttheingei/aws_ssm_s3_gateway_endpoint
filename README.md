# Private EC2 Management via AWS SSM Session Manager & S3 Gateway Endpoint

## Project Summary

This repository demonstrates zero-bastion, zero-NAT administration of isolated Amazon EC2 instances in `eu-west-1` (`t3.micro`). Instead of exposing SSH ports, assigning public IP addresses, or paying for NAT Gateways, all management traffic and package downloads stay entirely inside the AWS private network:

- **Packer (`amis/`):** Builds an Ubuntu 24.04 custom image with `amazon-ssm-agent` pre-removed (`no-ssm-agent`) to simulate an unmanaged workload.
- **Terraform (Root):** Deploys an isolated VPC (`10.0.0.0/16`), three private subnets, IAM instance profiles, PrivateLink Interface Endpoints for Systems Manager, and an S3 Gateway Endpoint so EC2 `user_data` can bootstrap the SSM Agent directly from regional Amazon S3.

---

## Network & Bootstrap Flow

```text
+-----------------------+       TLS / WebSocket (443)       +-----------------------------------+
|  Local Operator CLI   | --------------------------------> |   AWS Systems Manager Service     |
| (aws ssm start-session)|                                   +-----------------------------------+
+-----------------------+                                                     |
                                                                              | PrivateLink (ENIs)
                                                                              v
+-------------------------------------------------------------------------------------------------+
| VPC: 10.0.0.0/16 (No Internet Gateway / No NAT Gateway)                                         |
|                                                                                                 |
|  +-----------------------------+    TCP 443     +--------------------------------------------+  |
|  | Private Subnets             | -------------> | Interface VPC Endpoints                    |  |
|  | 10.0.253.0/24 - .255.0/24   |                | - com.amazonaws.eu-west-1.ssm              |  |
|  |                             |                | - com.amazonaws.eu-west-1.ssmmessages      |  |
|  | [Instance 01: Custom AMI]   |                | - com.amazonaws.eu-west-1.ec2messages      |  |
|  | [Instance 02: Ubuntu 24.04] |                +--------------------------------------------+  |
|  | [Instance 03: Amazon Linux] |                                                                |
|  +-----------------------------+                                                                |
|                 |                                                                               |
|                 | Prefix-List Route (TCP 443)                                                   |
|                 v                                                                               |
|  +-----------------------------+    AWS Backbone    +----------------------------------------+  |
|  | S3 Gateway Endpoint         | -----------------> | Regional S3 Bucket (eu-west-1)         |  |
|  | com.amazonaws.eu-west-1.s3  |                    | (amazon-ssm-agent.deb package)         |  |
|  +-----------------------------+                    +----------------------------------------+  |
+-------------------------------------------------------------------------------------------------+
```

---

## Implementation Walkthrough

### 1. Custom AMI Creation (Packer)
- Used the `amazon-ebs` builder in `eu-west-1` (`t3.micro`) starting from Canonical's Ubuntu 24.04 base image.
- Stripped the default `amazon-ssm-agent` snap package during provisioning and registered a private custom AMI (`ami-07cd8c7778a281072`) to validate offline agent installation during EC2 boot.

### 2. Terraform Environment & AMI Lookup
- Standardised local CLI tooling with `asdf set terraform 1.16.5` and configured `eu-west-1` and `t3.micro` defaults in `variables.tf`.
- Configured `data "aws_ami" "fe_private_instance1_ami"` in `fe-private-instances.tf` with `owners = ["self"]` and wired `user_data` to download `amazon-ssm-agent.deb` from the `eu-west-1` S3 endpoint.

### 3. Isolated VPC, IAM & VPC Endpoints
- Provisioned a `10.0.0.0/16` VPC with three private subnets (`10.0.253.0/24`, `10.0.254.0/24`, `10.0.255.0/24`) and dedicated route tables with zero public routes.
- Created an EC2 IAM role/instance profile attached to `AmazonSSMManagedInstanceCore`.
- Deployed `ssm`, `ssmmessages`, and `ec2messages` Interface Endpoints (`private_dns_enabled = true`) alongside an S3 Gateway Endpoint associated with the private route tables.

### 4. Session Manager Verification
- Initiated an interactive shell to the private custom-AMI instance (`i-052c6dc7f3e099037`, private IP `10.0.253.152`) using `aws ssm start-session`.
- Confirmed private-only networking (`ip addr`), active agent registration (`systemctl status amazon-ssm-agent`), and successful S3 package bootstrap in `/var/log/user-data.log`.

---

## Key Engineering Takeaways

- **Gateway vs. Interface Endpoints:** Gateway Endpoints inject AWS-managed prefix lists directly into VPC route tables with no ENIs or hourly endpoint fees, whereas Interface Endpoints provision elastic network interfaces inside subnets and require security group rules on TCP 443.
- **Complete SSM Endpoint Triad:** Omitting any one of `ssm`, `ssmmessages`, or `ec2messages` prevents either instance registration or interactive terminal streaming.
- **Offline Package Bootstrapping:** Even with public internet and `apt` repositories unreachable, private instances can fetch official AWS binaries from regional S3 buckets over the S3 Gateway Endpoint.
- **Regional Consistency:** AMI ownership filters (`owners = ["self"]`), AMI IDs, and S3 download URLs (`s3.eu-west-1.amazonaws.com`) must align to the same region to prevent lookup or bootstrap failures.

---

## Operational Notes

- **VPC DNS Requirements:** Both `enable_dns_support` and `enable_dns_hostnames` must remain `true` so PrivateLink private DNS overrides resolve standard SSM service hostnames to private ENI IPs.
- **Region Portability:** Changing `aws_region` requires updating the regional S3 URL inside `fe-private-instances.tf` `user_data` and rebuilding the Packer AMI in the new region.
- **Log Inspection Permissions:** Session Manager connects as `ssm-user` by default; elevate privileges (`sudo cat /var/log/user-data.log`) to inspect cloud-init/user-data output.
- **Full Cost Cleanup:** Running `terraform destroy` removes the VPC, EC2 instances, and Interface Endpoints, but custom Packer AMIs and backing EBS snapshots remain in EC2 until manually deregistered and deleted.

---

## Infrastructure Inventory

| Component | Terraform Identifiers | Purpose |
| :--- | :--- | :--- |
| Networking | `aws_vpc.frontend_vpc`, `aws_subnet.frontend_private_subnet01..03`, `aws_route_table.frontend_private_rtb01..03` | Isolated `10.0.0.0/16` VPC with 3 private subnets and route tables |
| Identity & Access | `aws_iam_role.session_manager_role`, `aws_iam_role_policy_attachment.session_manager_policy`, `aws_iam_instance_profile.session_manager_profile` | Grants EC2 instances permissions via `AmazonSSMManagedInstanceCore` |
| Security Groups | `aws_security_group.session_manager_sg`, `aws_security_group.vpc_endpoint_sg` | Permits HTTPS (`443`) egress from instances and ingress to VPC endpoints |
| SSM Endpoints | `aws_vpc_endpoint.ssm`, `aws_vpc_endpoint.ssm_messages`, `aws_vpc_endpoint.ec2_messages` | PrivateLink Interface Endpoints for SSM control plane and session channels |
| S3 Endpoint | `aws_vpc_endpoint.s3_gateway` | Gateway Endpoint routing S3 traffic privately from route tables |
| Compute | `aws_instance.frontend_private_instance01..03` | Private EC2 fleet (custom no-SSM Ubuntu AMI, Ubuntu 24.04, Amazon Linux 2) |

---

## Quick Start

### 1. Requirements
- Terraform `>= 1.12.0` (tested with `1.16.5` via `asdf`)
- Packer `>= 1.9.0` (only required if rebuilding the custom AMI)
- AWS CLI configured with credentials for `eu-west-1`
- AWS Session Manager Plugin installed on your workstation

### 2. Provision Infrastructure
```bash
terraform init
terraform validate
terraform plan
terraform apply
```

### 3. Connect & Validate
```bash
terraform output instance_ids
aws ssm start-session --target <INSTANCE_ID>
```

Verify inside the remote shell:
```bash
ip addr
systemctl status amazon-ssm-agent --no-pager
sudo cat /var/log/user-data.log
```

### 4. Tear Down
```bash
terraform destroy
```