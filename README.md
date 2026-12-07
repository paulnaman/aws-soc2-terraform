# AWS SOC 2-Aligned Baseline with Terraform and Prowler

A small AWS environment defined as code with Terraform, scanned against Prowler's SOC 2 framework, improved based on the findings, and scanned again.

> **Wording note:** this project is **SOC 2-aligned**, not "SOC 2 compliant." SOC 2 is an audit report issued by a CPA firm. This project shows that I can build and check the technical controls behind it.

## Results

| | BEFORE | AFTER |
|---|---|---|
| Passed | 13 | 32 |
| Failed | 26 | 13 |
| Pass rate | 33% | 71% |

- Pass rate = passed / (passed + failed). Two checks needing manual review are left out in both scans.
- Scanned with Prowler 5.54.0, framework `soc2_aws`, region `ap-south-1`, on 7 December 2026.
- **14 of the original 26 failed checks are fixed.** Adding a CloudWatch log group created 1 new finding (log group KMS encryption), so the net drop is 26 to 13. Five checks that only apply once those resources exist also passed.

### Screenshots

![BEFORE scan summary](screenshots/before-scan.png)
![AFTER scan summary](screenshots/after-scan.png)
![CloudTrail general details](screenshots/cloudtrail-general.png)
![CloudTrail connected to CloudWatch Logs](screenshots/cloudtrail-cloudwatch.png)

## Architecture

```mermaid
flowchart LR
    PR[Prowler SOC 2 scan] -. checks .-> ACC
    subgraph ACC["AWS account in ap-south-1"]
        CT[CloudTrail] --> S3[(S3 log bucket)]
        CT --> CW[CloudWatch log group]
        CW --> MF[13 metric filters] --> AL[13 alarms]
        VPC[VPC + private subnet]
        PW[IAM password policy]
        EBS[EBS encryption by default]
    end
```

## What Terraform builds

| Resource | SOC 2-related control |
|---|---|
| VPC with a private subnet (no public IPs on launch) | Network isolation |
| S3 log bucket: AES-256 encryption, versioning, all public access blocked, bucket policy for CloudTrail | Encryption at rest, no public buckets |
| CloudTrail: multi-region, log file validation, delivers to S3 and CloudWatch Logs | Audit logging |
| CloudWatch log group (365-day retention) and an IAM role for CloudTrail | Log retention and least-privilege delivery |
| 13 metric filters and 13 alarms (root usage, unauthorized API calls, IAM, VPC, route table, security group, S3 policy, CloudTrail and Organizations changes, and more) | Monitoring of security-relevant changes |
| IAM account password policy: 14+ characters, complexity, 90-day rotation, no reuse of the last 24 | Strong authentication |
| EBS encryption by default | Encryption at rest |

MFA on the root user and on the IAM admin user was set up by hand in the console and is not managed by Terraform.

## The 14 fixes

1. Connected CloudTrail to CloudWatch Logs with a log group, an IAM role, and a role policy.
2. Added 13 metric filter and alarm pairs on that log group, each matching the pattern Prowler expects.

## Not fixed, and why

These 13 checks still fail. I left them on purpose, because fixing them adds cost or risk that does not fit a learning account.

| Check | Why it is not fixed |
|---|---|
| `guardduty_is_enabled` | Paid service |
| `securityhub_enabled` | Paid service |
| `config_recorder_all_regions_enabled` | Paid service |
| `bedrock_model_invocation_logging_enabled` | I don't use Bedrock |
| `s3_bucket_object_lock` | Locked objects can stop `terraform destroy` from deleting the bucket |
| `iam_aws_attached_policy_no_administrative_privileges` (critical) | `soc2-admin` has AdministratorAccess and is the identity Terraform runs as. A production setup would use a least-privilege role. |
| `iam_policy_attached_only_to_group_or_roles` | The admin policy is attached directly to the user instead of a group |
| `s3_bucket_kms_encryption` | Uses the default AWS key. A customer-managed KMS key adds a monthly cost. |
| `cloudwatch_log_group_kms_encryption_enabled` | Same reason, new since I added the log group |
| `cloudtrail_s3_dataevents_read_enabled` and `..._write_enabled` | S3 data events are optional extras |
| `cloudtrail_logs_s3_bucket_access_logging_enabled` and `s3_bucket_server_access_logging_enabled` | Need a second logging bucket |

## What I would do next

- Add an SNS topic so the alarms send notifications.
- Use one customer-managed KMS key for the S3 bucket and the log group.
- Run Terraform as a least-privilege role instead of AdministratorAccess.
- Add Checkov and a GitHub Actions workflow to scan the Terraform on every push.
- Keep Terraform state in a remote, encrypted backend.

## What I learned

- Building the alarms was not enough. My first rescan still failed all 13 alarm checks, because I had added the log group and role but never connected the trail to them. Reading `terraform plan` ("No changes") next to the CLI output (`null`) showed the gap.
- Prowler matches specific filter patterns. Two alarm checks stayed red until I read Prowler's own check code and matched its expected event source and event list.
- Comparing the check lists before and after showed my real result (14 fixed, 1 new) instead of trusting the totals.

## Reproduce it

Requirements: an AWS account, the AWS CLI configured for an IAM user, Terraform 1.x, and Prowler.

```bash
terraform init
terraform plan
terraform apply

pip install prowler
prowler aws --compliance soc2_aws -f ap-south-1 -o ./reports
```

The S3 bucket name includes your account ID, which Terraform looks up itself, so no account number is stored in this repo.

## Cost and cleanup

The 13 alarms and metrics go slightly past the CloudWatch free allowance, so expect about a dollar a month if left running. Remove everything when you are done:

```bash
terraform destroy
```

Then delete the IAM user's access key.

## Repository hygiene

`.gitignore` keeps out the `.terraform/` folder, state files, `.tfvars` files, and key files. Raw Prowler reports are not committed, because they list the account ID and resource ARNs.
