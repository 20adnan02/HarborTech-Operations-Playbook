# Week 14: Final Support Desk

## HarborTech Ticket Summary

TKT-2026-1411 involved Willowbrook Clinic Supply and its order document store. The CloudFormation stack deployed successfully, but the resulting environment did not fully meet the HarborTech storage security baseline.

## Client Impact

There was no current outage because the client had not started uploading order documents. The risk was that the S3 bucket's public access protection did not fully match the required private-storage baseline.

## AWS Services Involved

- AWS CloudFormation
- Amazon S3
- Amazon EC2
- Amazon VPC
- AWS CloudShell
- S3 Block Public Access
- S3 server-side encryption

## Virtualization Connection

The environment was created from a CloudFormation template as software-defined infrastructure. A stack reaching `CREATE_COMPLETE` does not automatically mean every deployed setting meets the operational or security standard.

## Evidence Reviewed

The stack `ht-latif-a-final` deployed in `us-east-1` and reached `CREATE_COMPLETE`.

The S3 bucket contained `catalog/catalog.txt`, and server-side encryption was enabled with `AES256`.

Before the correction, the S3 Public Access Block configuration showed:

- `BlockPublicAcls: false`
- `IgnorePublicAcls: true`
- `BlockPublicPolicy: true`
- `RestrictPublicBuckets: false`

## Operational Analysis

The defect was located in the S3 bucket's `PublicAccessBlockConfiguration`.

The bucket itself was functioning and encryption was already enabled. The issue was that the public access protection did not fully match the HarborTech private-storage baseline.

I corrected the live bucket so all four S3 Block Public Access settings were enabled. I then repeated the same command and confirmed all four settings returned `true`.

## Recommendation

The `ClientBucket` resource in the CloudFormation template should also be corrected so all four `PublicAccessBlockConfiguration` settings are enabled. Otherwise, another deployment could recreate the original configuration problem.

Future deployments should include post-deployment verification instead of treating `CREATE_COMPLETE` as proof that the environment meets the support baseline.

## Escalation Notes

In a real production environment, live security changes and stack deletion should follow the client's change-control process and receive approval from the responsible engineer, security owner, or change approver.

## Lessons Learned

Week 14 showed me that a successful deployment is not always a correct deployment. The strongest troubleshooting process was to reproduce the issue, capture the before state, identify the exact configuration problem, make one controlled correction, and repeat the same check afterward.

It also showed why fixing only the live resource is incomplete when Infrastructure as Code is used. The source template must also contain the correction so the problem does not return.

## Professional Vocabulary

**Infrastructure as Code:** Defining cloud infrastructure in reusable source files.

**CloudFormation Stack:** A collection of AWS resources managed from one CloudFormation template.

**Public Access Block:** S3 settings that help prevent buckets and objects from becoming public.

**Before-State Evidence:** Configuration evidence captured before making a change.

**Verification Evidence:** Evidence collected after a change to confirm the expected result.

**Configuration Drift:** A difference between a deployed resource and its intended source configuration.

**Source Correction:** Updating the reusable infrastructure definition so future deployments contain the fix.
