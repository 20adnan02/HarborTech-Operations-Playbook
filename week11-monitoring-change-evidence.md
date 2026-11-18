# Week 11: Monitoring and Change Evidence

## HarborTech Ticket Summary

TKT-2026-0011 involves a Riverside Goods web-tier slowdown that happened after an Auto Scaling configuration change. The goal was to reconstruct the incident using CloudWatch, CloudTrail, AWS Config, and application log evidence instead of assuming a cause from one event.

## Client Impact

Unexpected or unapproved configuration changes can reduce application capacity and affect website availability. Weak monitoring can also delay detection until customers report a problem. Audit and configuration evidence help the support team determine what changed, when it changed, and how the system behaved afterward.

## AWS Services Involved

- Amazon CloudWatch
- CloudWatch Metrics
- CloudWatch Logs
- CloudWatch Alarms
- AWS CloudTrail
- AWS Config
- Amazon Athena
- Monitoring
- Audit Evidence
- Configuration History

## Virtualization Connection

AWS infrastructure is software-defined, so servers, scaling settings, networks, and other resources can change quickly through APIs, consoles, automation, and service roles.

CloudWatch shows system behavior, CloudTrail records management activity, and AWS Config records configuration changes. Together, these services help reconstruct what happened even when there is no physical device change to inspect.

## Evidence Reviewed

The incident evidence showed:

- At 14:05, CloudTrail recorded an `UpdateAutoScalingGroup` action from an assumed-role session.
- The request reduced desired capacity and maximum size to 1.
- At 14:06, AWS Config showed DesiredCapacity changing from 3 to 1 and MaxSize changing from 4 to 1.
- At 14:07, TargetResponseTime increased from 0.3 seconds to 2.4 seconds.
- At 14:07:30, the application log showed an upstream response of 2.38 seconds and one healthy target.
- At 14:09, the latency alarm changed from OK to ALARM after the threshold stayed above 1 second for two datapoints.
- No approved change request was documented for this change window.

## Operational Analysis

The evidence shows that the Auto Scaling change happened before the website slowdown.

CloudTrail recorded the management action first, and AWS Config confirmed that the resource configuration changed shortly afterward. About one minute later, response time increased, the application log showed only one healthy target, and the latency alarm entered ALARM.

The strongest supported finding is that the capacity reduction was likely a major contributor to the slowdown.

However, the evidence does not prove that it was the only cause. Another application or infrastructure issue may also have contributed, so that should remain an unresolved question.

## Recommendation

I recommend verifying the approved Auto Scaling capacity and comparing it with the configuration seen during the incident.

The team should continue monitoring response time, healthy target count, logs, and alarm state. I would also recommend reviewing additional audit evidence related to the role session.

Any production rollback or capacity change should be approved by the appropriate engineer or manager before being made.

## Escalation Notes

The Auto Scaling configuration changed shortly before the performance problem, and no approved change request is documented for that window.

Because this involves a production configuration change and a possible change-management concern, I would escalate the issue to the appropriate cloud engineer, manager, or security team.

As a junior cloud operations intern, I would not accuse an employee, disable an account, or make a production configuration change without approval.

## Lessons Learned

Week 11 showed me that incident investigation should start with a timeline instead of a suspect.

Metrics show system behavior, logs show application events, CloudTrail shows management activity, and AWS Config shows resource configuration changes.

When these sources line up by time and resource, they can support a strong conclusion. However, timing alone does not prove that one event was the only cause.

## Professional Vocabulary

### Monitoring
The process of watching system health and performance over time.

### Metric
A numerical measurement of system behavior, such as response time.

### Log
A record of events or messages produced by an application or service.

### Alarm
A monitoring rule that changes state when a metric meets a defined condition.

### CloudWatch
An AWS service used for metrics, logs, alarms, and monitoring.

### CloudTrail
An AWS service that records management API activity and identity context.

### AWS Config
An AWS service that records resource configuration and configuration changes.

### Audit Trail
A record showing management actions, identities, timestamps, and related activity.

### Configuration History
A record of how a resource's configuration changed over time.

### Incident Timeline
A time-ordered list of events used to reconstruct an incident.

### Evidence Correlation
Comparing multiple evidence sources by time and resource to determine how events are related.
