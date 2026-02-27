# AWS Resources Tracker - Browser Order Automation

**Deployed by**: ramya.yalamarthi
**AWS Account**: 061051234909
**Region**: us-west-2
**Date Deployed**: 2026-02-26
**Estimated Weekly Cost**: ~$78 (1 ECS task)

**Application URL**: https://dkgw7c67do32c.cloudfront.net
**API URL**: http://order-automation-alb-1933041309.us-west-2.elb.amazonaws.com
**Login**: admin / admin123

> **IMPORTANT**: Use this document to verify ALL resources are deleted after the project is done.
> Run `terraform destroy` from the `terraform/` directory to clean up everything.
> After destroy, manually verify each section below in the AWS Console.

---

## Cleanup Command
```bash
cd terraform
terraform destroy -auto-approve
```

---

## Resource Inventory (76 resources)

### Networking (VPC) — Check: VPC Console
- [ ] `aws_vpc.main` — VPC `vpc-02b8b39fa238123b4` (10.0.0.0/16)
- [ ] `aws_subnet.public[0]` — Public Subnet `subnet-07f1464ed28e8fd2e` (us-west-2a)
- [ ] `aws_subnet.public[1]` — Public Subnet `subnet-02b339e220a77e83a` (us-west-2b)
- [ ] `aws_subnet.private[0]` — Private Subnet `subnet-0102d05f175b8f49f` (us-west-2a)
- [ ] `aws_subnet.private[1]` — Private Subnet `subnet-0c2774b68ca391d6a` (us-west-2b)
- [ ] `aws_internet_gateway.main` — Internet Gateway
- [ ] `aws_nat_gateway.main[0]` — NAT Gateway (us-west-2a) **[$$$]**
- [ ] `aws_nat_gateway.main[1]` — NAT Gateway (us-west-2b) **[$$$]**
- [ ] `aws_eip.nat[0]` — Elastic IP for NAT Gateway 1
- [ ] `aws_eip.nat[1]` — Elastic IP for NAT Gateway 2
- [ ] `aws_route_table.public` — Public Route Table
- [ ] `aws_route_table.private[0]` — Private Route Table (AZ 1)
- [ ] `aws_route_table.private[1]` — Private Route Table (AZ 2)
- [ ] `aws_route_table_association.public[0]` — Public RT Association 1
- [ ] `aws_route_table_association.public[1]` — Public RT Association 2
- [ ] `aws_route_table_association.private[0]` — Private RT Association 1
- [ ] `aws_route_table_association.private[1]` — Private RT Association 2

### Security Groups — Check: EC2 > Security Groups
- [ ] `aws_security_group.alb` — ALB Security Group
- [ ] `aws_security_group.ecs` — ECS Security Group `sg-0adbba29b3b08a58b`
- [ ] `aws_security_group.rds` — RDS Security Group

### ECS (Containers) — Check: ECS Console **[$$$]**
- [ ] `aws_ecs_cluster.main` — ECS Cluster: `order-automation-cluster`
- [ ] `aws_ecs_cluster_capacity_providers.main` — Fargate Capacity Provider
- [ ] `aws_ecs_service.app` — ECS Service: `order-automation-service` (1 task)
- [ ] `aws_ecs_task_definition.app` — Task Definition (4 vCPU, 8GB RAM)

### ECS Auto Scaling — Check: Application Auto Scaling
- [ ] `aws_appautoscaling_target.ecs[0]` — Scaling Target (min: 1, max: 5)
- [ ] `aws_appautoscaling_policy.ecs_cpu[0]` — CPU Scaling Policy
- [ ] `aws_appautoscaling_policy.ecs_memory[0]` — Memory Scaling Policy

### ECR (Container Registry) — Check: ECR Console
- [ ] `aws_ecr_repository.order_automation` — Repo: `061051234909.dkr.ecr.us-west-2.amazonaws.com/order-automation-app`
- [ ] `aws_ecr_lifecycle_policy.order_automation` — Lifecycle Policy

### ALB (Load Balancer) — Check: EC2 > Load Balancers **[$$$]**
- [ ] `aws_lb.main` — ALB: `order-automation-alb-1933041309.us-west-2.elb.amazonaws.com`
- [ ] `aws_lb_listener.app` — ALB Listener
- [ ] `aws_lb_listener_rule.cloudfront_only` — Listener Rule
- [ ] `aws_lb_target_group.app` — Target Group

### RDS (Database) — Check: RDS Console **[$$$]**
- [ ] `aws_db_instance.main` — PostgreSQL `order-automation-db.c3084c4kc9c0.us-west-2.rds.amazonaws.com:5432` (db.t4g.micro, 20GB)
- [ ] `aws_db_subnet_group.main` — DB Subnet Group

### CloudFront (CDN) — Check: CloudFront Console
- [ ] `aws_cloudfront_distribution.main` — Distribution `E1UTJBD4VAN97Y` → `dkgw7c67do32c.cloudfront.net`
- [ ] `aws_cloudfront_function.shop_redirect` — CloudFront Function
- [ ] `aws_cloudfront_origin_access_control.static_assets` — OAC

### S3 (Storage) — Check: S3 Console
- [ ] `aws_s3_bucket.static_assets` — `order-automation-static-assets-2504e96f`
- [ ] `aws_s3_bucket.app_data` — `order-automation-app-data-2504e96f`
- [ ] `aws_s3_bucket.alb_logs[0]` — `order-automation-alb-logs-2504e96f`
- [ ] `aws_s3_bucket_policy.static_assets` — Static Assets Policy
- [ ] `aws_s3_bucket_policy.alb_logs[0]` — ALB Logs Policy
- [ ] `aws_s3_bucket_public_access_block.static_assets` — Block Public Access
- [ ] `aws_s3_bucket_public_access_block.app_data` — Block Public Access
- [ ] `aws_s3_bucket_public_access_block.alb_logs[0]` — Block Public Access
- [ ] `aws_s3_bucket_server_side_encryption_configuration.static_assets` — Encryption
- [ ] `aws_s3_bucket_server_side_encryption_configuration.app_data` — Encryption
- [ ] `aws_s3_bucket_server_side_encryption_configuration.alb_logs[0]` — Encryption
- [ ] `aws_s3_bucket_versioning.static_assets` — Versioning
- [ ] `aws_s3_bucket_versioning.app_data` — Versioning
- [ ] `aws_s3_bucket_cors_configuration.app_data` — CORS Config
- [ ] `aws_s3_bucket_lifecycle_configuration.app_data` — Lifecycle Rules
- [ ] `aws_s3_bucket_lifecycle_configuration.alb_logs[0]` — Lifecycle Rules

### WAF (Firewall) — Check: WAF Console (us-east-1 for CloudFront)
- [ ] `aws_wafv2_web_acl.cloudfront` — WAF Web ACL `b434e222-9d2d-4e2a-9f1f-c81c43aab9ab`

### IAM (Roles & Policies) — Check: IAM Console
- [ ] `aws_iam_role.ecs_task` — ECS Task Role
- [ ] `aws_iam_role.ecs_task_execution` — ECS Task Execution Role
- [ ] `aws_iam_role.ecs_auto_scaling[0]` — Auto Scaling Role
- [ ] `aws_iam_role.rds_monitoring[0]` — RDS Monitoring Role
- [ ] `aws_iam_role.bedrock_agentcore_execution` — Bedrock AgentCore Role: `BedrockAgentCoreRole`
- [ ] `aws_iam_role_policy.ecs_task` — ECS Task Policy
- [ ] `aws_iam_role_policy.bedrock_agentcore_execution` — AgentCore Policy
- [ ] `aws_iam_role_policy_attachment.ecs_task_execution` — Execution Policy Attachment
- [ ] `aws_iam_role_policy_attachment.rds_monitoring[0]` — RDS Monitoring Attachment

### KMS (Encryption) — Check: KMS Console
- [ ] `aws_kms_key.cloudwatch_logs` — KMS Key `110a32e8-9494-4b30-9be2-9fded92c8c60`
- [ ] `aws_kms_alias.cloudwatch_logs` — Alias: `alias/order-automation-cloudwatch-logs`

### CloudWatch — Check: CloudWatch Console
- [ ] `aws_cloudwatch_log_group.ecs` — Log Group: `/ecs/order-automation`

### Build/Deploy Resources (one-time, no ongoing cost)
- [ ] `null_resource.build_frontend` — Frontend Build
- [ ] `null_resource.docker_build_push` — Docker Build & Push to ECR
- [ ] `null_resource.upload_frontend` — Upload Frontend to S3
- [ ] `null_resource.cloudfront_invalidation` — CloudFront Cache Invalidation
- [ ] `null_resource.ecs_service_update` — ECS Service Force Deploy
- [ ] `random_id.bucket_suffix` — Suffix: `2504e96f`
- [ ] `random_password.db_password` — DB Password
- [ ] `random_password.jwt_secret` — JWT Secret
- [ ] `random_password.cloudfront_secret` — CloudFront Secret Header

---

## Top Cost Resources (check these FIRST during cleanup)

| Resource | Service | Why it costs |
|----------|---------|-------------|
| NAT Gateways (×2) | VPC | ~$0.045/hr each + data transfer |
| ECS Fargate Task (×1) | ECS | 4 vCPU + 8GB RAM |
| ALB | EC2 | ~$0.0225/hr + LCU charges |
| RDS Instance | RDS | db.t4g.micro running 24/7 |
| Elastic IPs (×2) | EC2 | Charged when attached to NAT GW |
| KMS Key | KMS | $1/mo per key |

---

## Post-Destroy Verification Checklist

After running `terraform destroy`, check these AWS Console pages:

1. [ ] **VPC Console** (us-west-2) — No VPC `vpc-02b8b39fa238123b4`
2. [ ] **ECS Console** (us-west-2) — No cluster `order-automation-cluster`
3. [ ] **ECR Console** (us-west-2) — No repo `order-automation-app`
4. [ ] **RDS Console** (us-west-2) — No instance `order-automation-db` (check snapshots too!)
5. [ ] **EC2 > Load Balancers** (us-west-2) — No ALB `order-automation-alb`
6. [ ] **EC2 > Elastic IPs** (us-west-2) — No orphaned EIPs
7. [ ] **S3 Console** (global) — No `order-automation-*-2504e96f` buckets
8. [ ] **CloudFront Console** (global) — No distribution `E1UTJBD4VAN97Y`
9. [ ] **WAF Console** (us-east-1) — No web ACL `b434e222-*`
10. [ ] **IAM Console** (global) — No `order-automation-*` roles or `BedrockAgentCoreRole`
11. [ ] **KMS Console** (us-west-2) — Key `110a32e8-*` scheduled for deletion
12. [ ] **CloudWatch Logs** (us-west-2) — No log group `/ecs/order-automation`

> **Note**: S3 buckets with data may need to be emptied manually before `terraform destroy` can delete them.
> RDS may create a final snapshot — check and delete if not needed.
