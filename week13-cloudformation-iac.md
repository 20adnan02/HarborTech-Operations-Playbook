# Week 13: CloudFormation and Infrastructure as Code

## HarborTech Ticket Summary

TKT-2026-0013 focused on a failed CloudFormation deployment for Bright Path Services. The goal was to determine what failed, identify whether the problem came from the template or the supplied values, and explain how Infrastructure as Code can make deployments more consistent across multiple AWS accounts.

The Bright Path example showed that a valid CloudFormation template can still fail when a resource uses an invalid or unavailable value.

## Client Impact

A failed infrastructure deployment can delay service availability and create inconsistent environments between client accounts.

When infrastructure is created manually, administrators can forget steps or configure resources differently. CloudFormation helps reduce this risk by storing the desired infrastructure in a reusable template.

However, incorrect parameters, regional differences, permissions, quotas, and unsupported resource values can still cause a deployment to fail.

## AWS Services Involved

- AWS CloudFormation
- Amazon EC2
- Amazon VPC
- Internet Gateway
- Public Subnet
- Route Table
- Security Groups
- Amazon S3
- AWS Systems Manager Parameter Store
- CloudFormation Stack Events
- Infrastructure as Code

## Virtualization Connection

CloudFormation supports virtualization by describing cloud infrastructure as code instead of requiring administrators to manually create each virtual resource.

A template can define virtual networks, subnets, security groups, EC2 instances, storage, and their relationships. CloudFormation then creates the resources in the correct dependency order.

This makes virtual infrastructure easier to reproduce, review, troubleshoot, and remove.

## Evidence Reviewed

The Bright Path failure evidence showed that the `WebServer` resource failed because the supplied AMI identifier was not available in the Region used for the deployment.

The security group was created successfully before the EC2 instance failed. CloudFormation then rolled back the deployment and removed the resources that had already been created.

For the AWS Academy lab, I deployed a CloudFormation stack named `lab` in `us-east-1`. The stack successfully reached `CREATE_COMPLETE`.

I also reviewed the Resources view and confirmed that CloudFormation assigned physical AWS resource IDs to the logical resources defined in the template.

The event history showed that `LabVPC` was the first resource to reach `CREATE_COMPLETE`. Other resources were then created according to their references and dependencies.

## Operational Analysis

The Bright Path evidence showed that the final `ROLLBACK_COMPLETE` status was not the original cause of the problem. The meaningful failure occurred earlier when the `WebServer` resource returned an invalid AMI error.

The template itself was accepted by CloudFormation, and another resource successfully created. This showed that the main problem was the supplied AMI value rather than the overall template structure.

In my practice troubleshooting activity, I intentionally changed the public subnet CIDR from `10.0.0.0/24` to `192.168.1.0/24` while the VPC remained `10.0.0.0/20`.

This caused the subnet creation to fail because its address range was outside the VPC network. I then corrected the source template by changing the subnet CIDR back to `10.0.0.0/24` and redeployed the template.

The corrected deployment reached `CREATE_COMPLETE`.

This demonstrated why troubleshooting should focus on the source definition rather than manually correcting the live resource.

## Recommendation

CloudFormation templates should be reviewed and validated before being deployed across multiple client accounts.

HarborTech should use approved parameter values, consistent tags, documented network settings, and controlled changes to the source template.

Changes should first be tested in a controlled environment and the CloudFormation stack events should be reviewed before the same template is deployed widely.

When a deployment fails, the first meaningful `CREATE_FAILED` event should be reviewed instead of relying only on the final stack status.

## Escalation Notes

A failed CloudFormation deployment does not automatically indicate unauthorized activity.

Configuration problems such as unavailable AMIs, incorrect parameter values, account permissions, service quotas, or regional differences may require review by a cloud engineer.

Production changes and rollbacks should be approved through the appropriate change-management process before they are performed.

## Lessons Learned

Week 13 taught me that Infrastructure as Code makes cloud environments more repeatable, but a template does not guarantee that every deployment will succeed.

I learned to use CloudFormation stack events to locate the first meaningful failure and identify the resource and value responsible.

I also learned that CloudFormation can create independent resources at the same time while waiting for prerequisite resources before creating dependent resources.

Correcting the template is more reliable than manually fixing a live resource because the corrected definition can be reused during future deployments.

For environments deployed across many accounts, Infrastructure as Code helps reduce manual mistakes and configuration differences, but operational review, testing, permissions, quotas, and regional compatibility still need to be managed.

## Professional Vocabulary

### Infrastructure as Code

A method of defining and managing infrastructure through files or templates instead of manually creating resources.

### CloudFormation

An AWS service that creates and manages AWS resources from templates.

### Template

A YAML or JSON file that describes the resources and settings CloudFormation should deploy.

### Stack

A collection of AWS resources that CloudFormation manages as one unit.

### Parameter

An input value that can be supplied to a CloudFormation template during deployment.

### Resource

An AWS service or object that CloudFormation creates and manages.

### Logical ID

The name used inside a CloudFormation template to identify a resource.

### Physical ID

The actual identifier AWS assigns to the resource after it is created.

### Reference

A connection in a CloudFormation template that uses the value or identifier of another parameter or resource.

### Dependency

A relationship that requires one resource to exist before another resource can be created.

### Stack Event

A record showing an action, status change, or failure that occurred during a CloudFormation operation.

### Rollback

The process CloudFormation uses to remove resources created during an unsuccessful deployment and return the environment to its previous state.

### Repeatability

The ability to use the same infrastructure definition to produce consistent environments multiple times.
