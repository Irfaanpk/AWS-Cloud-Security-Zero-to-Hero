# Threat Detection and Continuous Monitoring

## Overview

Threat detection and continuous monitoring are essential components of AWS cloud security. They enable organizations to identify suspicious activities, detect vulnerabilities, investigate security incidents, monitor infrastructure configurations, and maintain visibility across AWS environments.

AWS provides multiple security services that work together to establish centralized security monitoring and automated threat detection.

---

## AWS Services Covered

| Service | Purpose |
|---|---|
| Amazon GuardDuty | Intelligent threat detection |
| AWS Security Hub | Centralized security findings and posture management |
| Amazon Inspector | Automated vulnerability management |
| Amazon Detective | Security investigation and root cause analysis |
| AWS CloudTrail | AWS API activity logging and auditing |
| Amazon CloudWatch | Resource monitoring, logging and alerting |
| CloudWatch Logs Insights | Log querying and analysis |
| Amazon EventBridge | Event-driven security automation |
| AWS Config | Resource configuration monitoring and compliance |

---

## 1. Threat Detection and Monitoring Architecture

```mermaid
flowchart TD
    A[AWS Resources and Activities] --> B[AWS CloudTrail]
    A --> C[VPC Flow Logs]
    A --> D[DNS Activity]
    A --> E[Workload Vulnerabilities]
    A --> F[Resource Configurations]

    B --> G[Amazon GuardDuty]
    C --> G
    D --> G

    E --> H[Amazon Inspector]
    F --> I[AWS Config]

    G --> J[AWS Security Hub]
    H --> J
    I --> J

    G --> K[Amazon Detective]
    J --> L[Amazon EventBridge]
    L --> M[Amazon SNS]
    L --> N[AWS Lambda]

    B --> O[CloudWatch Logs]
    O --> P[CloudWatch Logs Insights]
```

The architecture combines multiple AWS security services to provide:

- Continuous security monitoring
- Intelligent threat detection
- Vulnerability identification
- Centralized security findings
- Security incident investigation
- Automated notifications
- Automated security remediation
- Configuration compliance monitoring

---

## 2. Amazon GuardDuty

### Overview

Amazon GuardDuty is a managed threat detection service that continuously analyzes supported AWS data sources to identify suspicious activities, compromised credentials, malicious network communication, and potentially unauthorized behavior.

GuardDuty uses threat intelligence, machine learning, and anomaly detection techniques.

### GuardDuty Data Sources

| Data Source | Purpose |
|---|---|
| CloudTrail Management Events | Detect suspicious AWS API activities |
| VPC Flow Logs | Identify suspicious network communication |
| DNS Logs | Detect communication with malicious domains |
| S3 Data Events | Identify suspicious S3 object-level activities |
| EKS Audit Logs | Detect suspicious Kubernetes activities |
| RDS Login Activity | Detect suspicious database authentication activities |
| Runtime Monitoring | Detect suspicious workload runtime behavior |

GuardDuty independently consumes its foundational data sources. Customers do not need to manually create VPC Flow Logs or CloudTrail trails for foundational GuardDuty detection.

Additional data sources depend on enabled protection plans.

### GuardDuty Protection Plans

| Protection Plan | Purpose |
|---|---|
| S3 Protection | Detect suspicious S3 activities |
| EKS Protection | Analyze Kubernetes audit logs |
| Runtime Monitoring | Monitor supported EC2, ECS and EKS workloads |
| Malware Protection for EC2 | Scan supported EBS volumes for malware |
| Malware Protection for S3 | Scan supported newly uploaded S3 objects |
| RDS Protection | Monitor supported database login activities |
| Lambda Protection | Detect suspicious Lambda network activity |

### GuardDuty Finding Severity

| Severity | Score | Description |
|---|---|---|
| Low | 1.0–3.9 | Suspicious activity with limited potential impact |
| Medium | 4.0–6.9 | Potentially suspicious or unauthorized activity |
| High | 7.0–8.9 | Potential compromise requiring immediate investigation |
| Critical | 9.0–10.0 | Severe security threats requiring urgent attention |

### GuardDuty Finding Components

A GuardDuty finding contains information such as:

- Finding ID
- Finding type
- Severity
- AWS account ID
- AWS Region
- Affected resource
- First and last observed activity
- Network information
- Threat intelligence details
- Recommended remediation guidance

---

### Lab 01 — Enable Amazon GuardDuty and Generate Sample Findings

#### Step 1: Open Amazon GuardDuty

1. Sign in to the AWS Management Console.
2. Select your preferred AWS Region.
3. Search for **GuardDuty**.
4. Open the GuardDuty console.

#### Step 2: Enable GuardDuty

1. Select **Get started**.
2. Review the available protection plans.
3. Select **Enable GuardDuty**.
4. Review which optional protection plans have been enabled.

> Review the pricing of each protection plan before proceeding.

#### Step 3: Generate Sample Findings

1. Navigate to **Settings**.
2. Locate the sample findings section.
3. Select **Generate sample findings**.
4. Navigate to **Findings**.

#### Step 4: Analyze Findings

Select an available sample finding and review:

- Finding type
- Severity
- Resource information
- Threat description
- Network information
- Recommended remediation

#### Step 5: Filter Findings

Use the available filters to identify findings based on:

- Severity
- Finding type
- Resource type
- AWS account ID

#### Step 6: Verify Using AWS CLI

List GuardDuty detectors:

```bash
aws guardduty list-detectors
```

Retrieve findings:

```bash
aws guardduty list-findings \
    --detector-id YOUR_DETECTOR_ID
```

Retrieve finding details:

```bash
aws guardduty get-findings \
    --detector-id YOUR_DETECTOR_ID \
    --finding-ids YOUR_FINDING_ID
```

#### Expected Result

Amazon GuardDuty is enabled and sample security findings are available for analysis.

Sample findings simulate security events without requiring an actual security incident.

---

## 3. AWS Security Hub

### Overview

AWS Security Hub provides centralized visibility into AWS security findings and security posture.

It integrates findings from supported AWS security services and third-party security solutions, allowing security teams to monitor and prioritize security issues from a centralized location.

### Security Hub Integrations

| Service | Integration Purpose |
|---|---|
| Amazon GuardDuty | Threat detection findings |
| Amazon Inspector | Vulnerability findings |
| Amazon Macie | Sensitive data findings |
| IAM Access Analyzer | External access findings |
| AWS Config | Resource configuration information and security control evaluation |
| Third-Party Security Solutions | Supported external security findings |

### Security Standards

| Standard | Purpose |
|---|---|
| AWS Foundational Security Best Practices | Evaluate AWS security best practices |
| CIS AWS Foundations Benchmark | Evaluate recommended AWS security configurations |
| PCI DSS | Evaluate applicable payment card security controls |
| NIST SP 800-53 | Evaluate supported security and privacy controls |

### AWS Security Finding Format (ASFF)

ASFF provides a standardized structure for representing security findings from supported integrations.

Important finding attributes include:

- Finding ID
- Product name
- AWS account ID
- Resource details
- Severity
- Compliance status
- Workflow status
- Remediation information

### Finding Workflow Status

| Status | Description |
|---|---|
| NEW | Finding requires review |
| NOTIFIED | Responsible personnel have been notified |
| RESOLVED | Finding has been addressed |
| SUPPRESSED | Finding is intentionally excluded from normal investigation workflows |

### Security Control Compliance Status

| Status | Description |
|---|---|
| PASSED | Resource satisfies the evaluated security control |
| FAILED | Resource does not satisfy the evaluated security control |
| WARNING | Additional review or configuration may be required |
| NOT_AVAILABLE | Compliance status could not be determined |

---

### Lab 02 — Configure AWS Security Hub

#### Step 1: Open AWS Security Hub

1. Open the AWS Management Console.
2. Search for **Security Hub**.
3. Select the same AWS Region used for GuardDuty.

#### Step 2: Configure AWS Config Prerequisites

Security Hub CSPM controls may require AWS Config recording for relevant resource types.

1. Open AWS Config.
2. Configure the required recording settings.
3. Review AWS Config pricing before enabling recording.

#### Step 3: Enable Security Hub

1. Open the Security Hub console.
2. Select the available onboarding option.
3. Review the available security capabilities and pricing.
4. Enable the required security posture management functionality.

#### Step 4: Enable a Security Standard

Navigate to the security standards section.

Enable:

```text
AWS Foundational Security Best Practices
```

Avoid enabling unnecessary standards during the initial lab.

#### Step 5: Verify Service Integrations

Navigate to the integrations section and verify the available integrations.

Review Amazon GuardDuty integration.

#### Step 6: Analyze Security Findings

Navigate to **Findings** and review:

- Severity
- Product name
- Resource type
- Compliance status
- Workflow status
- Remediation recommendations

#### Step 7: Update Finding Workflow

Select a sample or appropriate test finding and update its workflow status.

```text
NEW → NOTIFIED
```

#### Step 8: Verify Using AWS CLI

```bash
aws securityhub describe-hub
```

List enabled standards:

```bash
aws securityhub get-enabled-standards
```

Retrieve findings:

```bash
aws securityhub get-findings \
    --max-results 10
```

#### Expected Result

Security Hub provides centralized visibility into available security findings and evaluated security controls.

Security scores and control evaluations may take time to become available.

---

## 4. Amazon Inspector

### Overview

Amazon Inspector is an automated vulnerability management service that continuously discovers supported workloads and identifies software vulnerabilities and unintended network exposure.

### Supported Workloads

| Workload | Scanning Capability |
|---|---|
| Amazon EC2 | Software package vulnerabilities and network reachability |
| Amazon ECR | Container image vulnerabilities |
| AWS Lambda | Supported package dependencies and application code vulnerabilities |

### Inspector Finding Types

| Finding Type | Description |
|---|---|
| Package Vulnerability | Vulnerability in an installed software package |
| Network Reachability | Potential unintended network exposure |
| Code Vulnerability | Vulnerability in supported application code |

### Vulnerability Management Concepts

| Concept | Description |
|---|---|
| CVE | Common Vulnerabilities and Exposures identifier |
| CVSS | Common Vulnerability Scoring System |
| EPSS | Exploit Prediction Scoring System |
| Vulnerability Assessment | Process of identifying security weaknesses |
| Remediation | Process of correcting identified vulnerabilities |

### Inspector Scanning Modes

For supported EC2 workloads, Inspector can use:

- Agent-based scanning through AWS Systems Manager
- Agentless scanning through supported EBS snapshot-based mechanisms
- Hybrid scanning, where supported

---

### Lab 03 — Scan an EC2 Instance Using Amazon Inspector

#### Step 1: Create an IAM Role

Open AWS IAM and create an EC2 role.

Attach the following AWS managed policy:

```text
AmazonSSMManagedInstanceCore
```

Role name:

```text
Inspector-EC2-Role
```

#### Step 2: Launch an EC2 Instance

| Setting | Value |
|---|---|
| Name | Inspector-Lab-EC2 |
| AMI | Amazon Linux 2023 |
| Instance Type | Smallest suitable low-cost instance |
| IAM Role | Inspector-EC2-Role |
| Storage | General Purpose SSD |
| Security Group | No unnecessary inbound access |

Ensure that the instance has the outbound connectivity required for Systems Manager.

#### Step 3: Verify Systems Manager Connectivity

1. Open AWS Systems Manager.
2. Navigate to **Fleet Manager** or the managed nodes section.
3. Verify that the EC2 instance appears as a managed node.

#### Step 4: Enable Amazon Inspector

1. Open Amazon Inspector.
2. Select **Get started**.
3. Enable EC2 scanning.
4. Review and disable unnecessary scanning types if applicable.

#### Step 5: Verify Resource Coverage

Navigate to the coverage or account management section.

Verify that the EC2 instance is discovered and its scan status is available.

#### Step 6: Review Vulnerability Findings

Navigate to **Findings**.

Review available findings based on:

- CVE identifier
- Severity
- Affected package
- Installed version
- Fixed version
- Exploit availability
- Remediation recommendation

#### Step 7: Update the EC2 Instance

Connect using AWS Systems Manager Session Manager if configured.

Update installed packages:

```bash
sudo dnf update -y
```

Review available security updates:

```bash
sudo dnf updateinfo list security
```

Wait for Inspector to reevaluate the workload.

#### Step 8: Verify Using AWS CLI

```bash
aws inspector2 list-findings \
    --max-results 10
```

Review resource coverage:

```bash
aws inspector2 list-coverage
```

#### Expected Result

Amazon Inspector discovers the EC2 instance and evaluates supported software vulnerabilities.

If vulnerabilities are identified and successfully remediated, Inspector updates the corresponding findings after reevaluation.

> A fully patched instance may not generate significant vulnerability findings.

---

### Lab 04 — Scan Container Images Using Amazon Inspector

#### Prerequisites

- Docker installed
- AWS CLI configured
- Authorized access to Amazon ECR

#### Step 1: Create an ECR Repository

```bash
aws ecr create-repository \
    --repository-name inspector-container-lab
```

#### Step 2: Authenticate Docker with ECR

Configure environment variables:

```bash
AWS_REGION=ap-south-1

AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
    --query Account \
    --output text)
```

Authenticate:

```bash
aws ecr get-login-password \
    --region "$AWS_REGION" | \
docker login \
    --username AWS \
    --password-stdin \
    "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
```

#### Step 3: Pull a Container Image

```bash
docker pull nginx:latest
```

#### Step 4: Tag the Image

```bash
docker tag nginx:latest \
"$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/inspector-container-lab:latest"
```

#### Step 5: Push the Image

```bash
docker push \
"$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/inspector-container-lab:latest"
```

#### Step 6: Configure Enhanced Scanning

1. Open Amazon ECR.
2. Navigate to private registry scanning settings.
3. Select **Enhanced scanning**.
4. Configure a scanning rule for the lab repository.
5. Enable continuous scanning or scan on push as required.

Enhanced scanning integrates Amazon ECR with Amazon Inspector.

#### Step 7: Analyze Container Findings

Open Amazon Inspector and filter findings by ECR container images.

Review:

- Container image
- Image digest
- Vulnerable packages
- CVE identifiers
- Severity
- Available fixes

#### Expected Result

Amazon Inspector evaluates the container image and reports any supported vulnerabilities detected.

> Enhanced scanning can affect registry-level scanning configuration. Use a dedicated learning account.

---

## 5. Amazon Detective

### Overview

Amazon Detective is a security investigation service that helps security teams analyze suspicious activities and understand relationships between AWS resources, identities, network communication, and security findings.

Detective uses graph-based analysis and behavioral information to support security investigations.

### Detective Components

| Component | Description |
|---|---|
| Behavior Graph | Represents relationships and activities between AWS entities |
| Entity | An AWS resource, identity or other supported object |
| Finding | Security event available for investigation |
| Finding Group | Collection of related findings and entities |
| Entity Profile | Historical activity and behavioral information for an entity |

### Common Investigation Scenarios

- Compromised IAM credentials
- Suspicious EC2 network communication
- Unauthorized API activities
- Unexpected role assumptions
- Potentially compromised workloads
- Related GuardDuty security findings

---

### Lab 05 — Investigate Security Findings Using Amazon Detective

#### Step 1: Enable Amazon Detective

1. Open the AWS Management Console.
2. Search for **Amazon Detective**.
3. Select the appropriate AWS Region.
4. Review prerequisites and pricing.
5. Enable Detective if the account is eligible.

#### Step 2: Review the Behavior Graph

Navigate to the Detective console and review the available behavior graph.

#### Step 3: Open GuardDuty Findings

1. Open Amazon GuardDuty.
2. Select an eligible security finding.
3. Select the option to investigate using Detective, if available.

#### Step 4: Analyze the Investigation

Review available information such as:

- Associated IAM identities
- Related AWS resources
- API activities
- Network communication
- Historical activity
- Related security findings

#### Step 5: Review Entity Profiles

Analyze supported entities, such as:

- IAM roles
- IAM users
- EC2 instances
- IP addresses
- AWS accounts

#### Expected Result

Amazon Detective provides contextual information that supports security investigations.

> GuardDuty sample findings may not have sufficient underlying activity for a complete Detective investigation. Detective also requires time to collect behavioral data.

---

## 6. AWS CloudTrail

### Overview

AWS CloudTrail records supported AWS account activities and API operations.

It provides visibility into actions performed through:

- AWS Management Console
- AWS CLI
- AWS SDKs
- AWS services
- Federated identities

CloudTrail is commonly used for security auditing, incident investigation, compliance monitoring, and operational troubleshooting.

### CloudTrail Event Types

| Event Type | Description | Example |
|---|---|---|
| Management Events | Control plane operations | CreateBucket, RunInstances |
| Data Events | Supported resource-level operations | S3 GetObject, PutObject |
| Insights Events | Unusual supported API activity patterns | Abnormal API call rates |
| Network Activity Events | Supported API activity through VPC endpoints | VPC endpoint access-denied events |

### CloudTrail Components

| Component | Purpose |
|---|---|
| Event History | View supported management events from the previous 90 days |
| Trail | Deliver selected CloudTrail events to configured destinations |
| Organization Trail | Record selected events across AWS Organizations accounts |
| CloudTrail Lake | Store and query selected events using event data stores |
| Log File Validation | Detect changes to delivered CloudTrail log files |

### CloudTrail Event Structure

| Field | Description |
|---|---|
| eventTime | Time of the recorded activity |
| eventSource | AWS service associated with the event |
| eventName | API operation or event name |
| userIdentity | Identity associated with the activity |
| sourceIPAddress | Source IP address where available |
| awsRegion | AWS Region associated with the event |
| requestParameters | Recorded request parameters |
| responseElements | Recorded response information |
| errorCode | Error code for failed operations where available |

---

### Lab 06 — Analyze AWS API Activities Using CloudTrail

#### Step 1: Open CloudTrail

1. Open the AWS Management Console.
2. Search for **CloudTrail**.
3. Select **Event history**.

#### Step 2: Generate a Management Event

Create a temporary S3 bucket using a globally unique name.

```text
cloudtrail-lab-unique-bucket
```

Keep S3 Block Public Access enabled.

#### Step 3: Search for the Event

Return to CloudTrail Event history.

Configure the filter:

```text
Lookup attribute: Event name
Event name: CreateBucket
```

Wait for the event to become available.

#### Step 4: Analyze the Event

Open the event and identify:

- Identity that created the bucket
- Event time
- AWS Region
- Source IP address
- Request parameters
- Event ID

#### Step 5: Verify Using AWS CLI

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
    AttributeKey=EventName,AttributeValue=CreateBucket \
    --max-results 10
```

#### Expected Result

CloudTrail records the S3 bucket creation event and provides information about the identity responsible for the activity.

---

### Lab 07 — Configure a Multi-Region CloudTrail Trail

#### Step 1: Open CloudTrail

1. Navigate to the CloudTrail console.
2. Select **Trails**.
3. Select **Create trail**.

#### Step 2: Configure Trail Settings

| Setting | Value |
|---|---|
| Trail Name | aws-security-trail |
| Trail Scope | Multi-Region |
| Storage Location | New or existing dedicated S3 bucket |
| Log File Validation | Enabled |
| Management Events | Read and Write |
| Data Events | Disabled initially |
| Insights Events | Disabled initially |
| Network Activity Events | Disabled initially |

Review the available encryption settings.

Use a supported encryption configuration appropriate for the learning account.

#### Step 3: Create the Trail

Review the configuration and create the trail.

#### Step 4: Generate AWS Activities

Perform authorized management operations such as:

- Create a temporary security group
- Create an S3 bucket
- Modify a resource tag
- Delete a temporary resource

#### Step 5: Verify S3 Log Delivery

1. Open the configured S3 bucket.
2. Navigate to the CloudTrail log prefix.

Example:

```text
AWSLogs/
└── ACCOUNT-ID/
    └── CloudTrail/
        └── REGION/
            └── YEAR/
                └── MONTH/
                    └── DAY/
```

Download and inspect an available compressed JSON log file.

#### Step 6: Verify Using AWS CLI

```bash
aws cloudtrail describe-trails
```

Check logging status:

```bash
aws cloudtrail get-trail-status \
    --name aws-security-trail
```

#### Expected Result

CloudTrail continuously delivers selected management events from supported AWS Regions to the configured S3 bucket.

---

### Lab 08 — Enable S3 Data Event Logging

#### Step 1: Create a Test S3 Bucket

Create a private S3 bucket with a globally unique name.

```text
cloudtrail-data-events-lab-unique
```

#### Step 2: Configure CloudTrail Data Events

1. Open CloudTrail.
2. Select `aws-security-trail`.
3. Edit the event selectors.
4. Enable S3 data events.
5. Restrict logging to the test S3 bucket.
6. Enable read and write events.

#### Step 3: Upload a Test Object

```bash
echo "AWS Security Lab" > test.txt
```

```bash
aws s3 cp test.txt \
    s3://YOUR_TEST_BUCKET/test.txt
```

#### Step 4: Download the Object

```bash
aws s3 cp \
    s3://YOUR_TEST_BUCKET/test.txt \
    downloaded-test.txt
```

#### Step 5: Delete the Object

```bash
aws s3 rm \
    s3://YOUR_TEST_BUCKET/test.txt
```

#### Step 6: Analyze CloudTrail Logs

Inspect the delivered CloudTrail log files for:

```text
PutObject
GetObject
DeleteObject
```

#### Expected Result

CloudTrail records selected object-level activities performed against the test S3 bucket.

> S3 data events are not included in the standard CloudTrail Event history. Review the delivered trail logs or another configured destination.

---

## 7. Amazon CloudWatch

### Overview

Amazon CloudWatch is an AWS monitoring and observability service that collects metrics, logs, and operational information from supported AWS resources and applications.

CloudWatch supports security monitoring through log collection, metric filters, dashboards, alarms, and automated notifications.

### CloudWatch Components

| Component | Description |
|---|---|
| Metrics | Numerical measurements of resource activity |
| Logs | Recorded application, system and security events |
| Log Groups | Logical collections of log streams |
| Log Streams | Sequences of log events from a source |
| Metric Filters | Convert matching log events into metrics |
| Alarms | Evaluate metrics against defined conditions |
| Dashboards | Visualize monitoring information |
| Logs Insights | Query and analyze log data |

---

### Lab 09 — Integrate CloudTrail with CloudWatch Logs

#### Step 1: Open CloudTrail

1. Open the CloudTrail console.
2. Select `aws-security-trail`.
3. Locate the CloudWatch Logs integration settings.

#### Step 2: Configure CloudWatch Logs

Enable CloudWatch Logs delivery.

Configure:

| Setting | Value |
|---|---|
| Log Group | /aws/cloudtrail/security-monitoring |
| IAM Role | CloudTrail-CloudWatchLogs-Role |

Create or select an appropriate IAM role that allows CloudTrail to deliver logs.

#### Step 3: Configure Log Retention

1. Open CloudWatch.
2. Navigate to **Log groups**.
3. Select the configured log group.
4. Set the retention period to 7 days for the lab.

#### Step 4: Generate AWS API Activities

Perform authorized management operations in the AWS account.

#### Step 5: Verify Log Delivery

Open the CloudWatch log group and inspect available log streams.

#### Expected Result

CloudTrail events are delivered to CloudWatch Logs for centralized security monitoring and analysis.

---

### Lab 10 — Create Security Alerts for Unauthorized API Activities

#### Step 1: Create an SNS Topic

Open Amazon SNS and create a standard topic.

```text
aws-security-alerts
```

Create an email subscription and confirm it.

#### Step 2: Open CloudWatch Logs

Navigate to:

```text
/aws/cloudtrail/security-monitoring
```

#### Step 3: Create a Metric Filter

Select **Create metric filter**.

Use the following filter pattern:

```text
{ ($.errorCode = "*UnauthorizedOperation") || ($.errorCode = "AccessDenied*") }
```

Configure:

| Setting | Value |
|---|---|
| Filter Name | UnauthorizedAPICalls |
| Metric Namespace | SecurityMonitoring |
| Metric Name | UnauthorizedAPICallCount |
| Metric Value | 1 |
| Default Value | 0 |

Create the metric filter.

#### Step 4: Create a CloudWatch Alarm

Navigate to CloudWatch alarms.

Configure:

| Setting | Value |
|---|---|
| Alarm Name | Unauthorized-API-Activity-Alarm |
| Metric | UnauthorizedAPICallCount |
| Statistic | Sum |
| Period | 5 minutes |
| Threshold | Greater than or equal to 1 |
| Evaluation Periods | 1 |
| Missing Data | Treat as not breaching |
| Notification | aws-security-alerts |

#### Step 5: Test the Alarm

Use an authorized test identity with restricted permissions.

Attempt a harmless read-only operation that the identity is not permitted to perform.

Example:

```bash
aws ec2 describe-instances \
    --profile restricted-user
```

The test identity must already exist and must not have permission to perform the selected operation.

#### Step 6: Verify Notification

Review:

- CloudTrail event
- CloudWatch log entry
- Metric filter
- CloudWatch alarm state
- SNS email notification

#### Expected Result

CloudWatch detects matching unauthorized API activities and sends an email notification through Amazon SNS.

---

## 8. Amazon CloudWatch Logs Insights

### Overview

CloudWatch Logs Insights enables interactive querying and analysis of log data stored in CloudWatch Logs.

Security teams use Logs Insights to investigate suspicious activities, identify failed API operations, analyze identities, and review resource modifications.

### Common Query Commands

| Command | Purpose |
|---|---|
| fields | Select fields to display |
| filter | Filter matching log events |
| sort | Sort query results |
| limit | Restrict the number of results |
| stats | Aggregate and summarize log data |
| parse | Extract information from log messages |
| dedup | Remove duplicate results |

---

### Lab 11 — Analyze Security Logs Using CloudWatch Logs Insights

#### Step 1: Open Logs Insights

1. Open Amazon CloudWatch.
2. Navigate to **Logs Insights**.
3. Select the CloudTrail log group.
4. Configure an appropriate time range.

#### Query 1 — Recent AWS API Activities

```sql
fields @timestamp, eventName, eventSource,
       userIdentity.arn, sourceIPAddress
| sort @timestamp desc
| limit 20
```

#### Query 2 — Root User Activities

```sql
fields @timestamp, eventName, sourceIPAddress
| filter userIdentity.type = "Root"
| sort @timestamp desc
| limit 50
```

#### Query 3 — Unauthorized API Activities

```sql
fields @timestamp, eventName, userIdentity.arn,
       sourceIPAddress, errorCode
| filter errorCode like /AccessDenied|UnauthorizedOperation/
| sort @timestamp desc
| limit 50
```

#### Query 4 — Failed Console Login Attempts

```sql
fields @timestamp, userIdentity.type,
       sourceIPAddress, responseElements.ConsoleLogin
| filter eventName = "ConsoleLogin"
| filter responseElements.ConsoleLogin = "Failure"
| sort @timestamp desc
```

#### Query 5 — Most Active API Operations

```sql
stats count(*) as totalRequests by eventName
| sort totalRequests desc
| limit 20
```

#### Query 6 — Resource Deletion Activities

```sql
fields @timestamp, eventName,
       userIdentity.arn, sourceIPAddress
| filter eventName like /Delete|Terminate/
| sort @timestamp desc
| limit 50
```

#### Query 7 — IAM Security Modifications

```sql
fields @timestamp, eventName,
       userIdentity.arn, sourceIPAddress
| filter eventSource = "iam.amazonaws.com"
| filter eventName like /Create|Delete|Attach|Detach|Update|Put/
| sort @timestamp desc
```

#### Query 8 — API Activities by Source IP Address

```sql
stats count(*) as requestCount by sourceIPAddress
| sort requestCount desc
| limit 20
```

#### Query 9 — CloudTrail Configuration Changes

```sql
fields @timestamp, eventName,
       userIdentity.arn, sourceIPAddress
| filter eventSource = "cloudtrail.amazonaws.com"
| filter eventName in [
    "StopLogging",
    "DeleteTrail",
    "UpdateTrail",
    "PutEventSelectors"
  ]
| sort @timestamp desc
```

#### Expected Result

CloudWatch Logs Insights provides searchable visibility into AWS security activities and supports security investigation workflows.

> Queries return results only when matching events exist within the selected log groups and time range.

---

## 9. Amazon EventBridge

### Overview

Amazon EventBridge is a serverless event routing service that enables applications and AWS services to communicate through events.

In AWS security architectures, EventBridge is commonly used to route security findings, trigger notifications, and initiate automated incident response workflows.

### EventBridge Components

| Component | Description |
|---|---|
| Event | Structured information describing an activity |
| Event Bus | Receives events from supported sources |
| Rule | Matches events using defined patterns |
| Target | Destination that receives matching events |
| Event Pattern | Defines conditions used to match events |

### Security Automation Architecture

```mermaid
flowchart LR
    A[Amazon GuardDuty] --> B[Amazon EventBridge]
    C[AWS Security Hub] --> B
    D[AWS Config] --> B

    B --> E[Event Pattern]
    E --> F[Amazon SNS]
    E --> G[AWS Lambda]
    E --> H[AWS Systems Manager]

    F --> I[Security Team]
    G --> J[Automated Response]
    H --> K[Remediation Workflow]
```

---

### Lab 12 — Configure Automated GuardDuty Security Notifications

#### Step 1: Create an SNS Topic

Create a standard SNS topic.

```text
guardduty-security-alerts
```

Create and confirm an email subscription.

#### Step 2: Create an EventBridge Rule

1. Open Amazon EventBridge.
2. Select **Rules**.
3. Select **Create rule**.

Configure:

| Setting | Value |
|---|---|
| Rule Name | guardduty-high-severity-alert |
| Event Bus | default |
| Rule Type | Rule with an event pattern |

#### Step 3: Configure the Event Pattern

```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "severity": [
      {
        "numeric": [">=", 7]
      }
    ]
  }
}
```

This pattern matches high and critical GuardDuty findings.

#### Step 4: Configure the Target

| Setting | Value |
|---|---|
| Target Type | AWS Service |
| Target | SNS Topic |
| Topic | guardduty-security-alerts |

Ensure the SNS topic policy permits EventBridge to publish messages.

#### Step 5: Generate Sample Findings

Open Amazon GuardDuty and generate sample findings.

#### Step 6: Verify the Notification

Review:

- GuardDuty findings
- EventBridge rule invocation metrics
- Failed invocation metrics
- SNS email notifications

#### Expected Result

High and critical GuardDuty findings that match the EventBridge rule are routed to Amazon SNS.

---

## 10. AWS Config

### Overview

AWS Config continuously records supported AWS resource configurations and evaluates them against defined configuration rules.

It helps organizations identify configuration changes, security misconfigurations, and non-compliant resources.

### AWS Config Components

| Component | Description |
|---|---|
| Configuration Recorder | Records supported resource configurations |
| Delivery Channel | Delivers configuration information to configured destinations |
| Configuration Item | Represents a recorded resource configuration |
| Configuration History | Historical configuration changes |
| Config Rule | Evaluates resource compliance |
| Conformance Pack | Collection of configuration rules and remediation actions |
| Aggregator | Centralizes configuration and compliance information across accounts and Regions |

### AWS Config Rule Types

| Rule Type | Description |
|---|---|
| AWS Managed Rules | Predefined rules maintained by AWS |
| Custom Lambda Rules | Custom evaluations implemented using Lambda |
| Custom Policy Rules | Custom evaluations using supported policy language |

### Compliance Status

| Status | Description |
|---|---|
| COMPLIANT | Resource satisfies the rule |
| NON_COMPLIANT | Resource violates the rule |
| NOT_APPLICABLE | Rule does not apply to the resource |
| INSUFFICIENT_DATA | Insufficient information to determine compliance |

---

### Lab 13 — Detect Security Misconfigurations Using AWS Config

#### Step 1: Open AWS Config

1. Open the AWS Management Console.
2. Search for **AWS Config**.
3. Select the available setup option.

#### Step 2: Configure Resource Recording

Configure:

| Setting | Value |
|---|---|
| Recording Strategy | Selected resource types |
| Resource Type | AWS::EC2::SecurityGroup |
| Recording Frequency | Continuous |
| IAM Role | AWS Config service-linked role |
| Delivery Channel | Dedicated S3 bucket |

If AWS Config is already configured for Security Hub, retain its required resource recording settings.

#### Step 3: Add a Managed Config Rule

Navigate to **Rules** and select **Add rule**.

Search for:

```text
restricted-ssh
```

Add the rule.

#### Step 4: Create a Test Security Group

Open Amazon EC2 and navigate to **Security Groups**.

Create a security group:

```text
config-security-test-sg
```

Add the following temporary inbound rule:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | 0.0.0.0/0 |

> Do not attach this security group to any EC2 instance or other workload. It is created only to demonstrate configuration compliance.

#### Step 5: Evaluate Compliance

Return to AWS Config.

Wait for the configuration recorder and rule evaluation to complete.

Review the security group's compliance status.

```text
NON_COMPLIANT
```

#### Step 6: Remediate the Misconfiguration

Open the test security group and remove the unrestricted SSH inbound rule.

#### Step 7: Verify Compliance

Return to AWS Config and wait for reevaluation.

Expected status:

```text
COMPLIANT
```

#### Step 8: Verify Using AWS CLI

```bash
aws configservice describe-compliance-by-config-rule \
    --config-rule-names restricted-ssh
```

Retrieve compliance details:

```bash
aws configservice get-compliance-details-by-config-rule \
    --config-rule-name restricted-ssh
```

#### Expected Result

AWS Config identifies the insecure security group configuration and updates its compliance status after remediation.

---

## 11. Centralized Security Monitoring Across AWS Accounts

Enterprise AWS environments commonly use dedicated security and logging accounts to centralize security operations.

### Centralized Security Architecture

```mermaid
flowchart TD
    A[AWS Organizations] --> B[Management Account]
    A --> C[Security Tooling Account]
    A --> D[Log Archive Account]
    A --> E[Production Account]
    A --> F[Development Account]

    E --> G[GuardDuty and Inspector]
    F --> H[GuardDuty and Inspector]

    G --> I[Central Security Hub]
    H --> I

    I --> C

    E --> J[Organization CloudTrail]
    F --> J
    B --> J

    J --> K[Central S3 Log Bucket]
    K --> D

    I --> L[EventBridge]
    L --> M[SNS Notifications]
    L --> N[Incident Response Automation]
```

### Centralized Security Components

| Component | Purpose |
|---|---|
| Security Tooling Account | Centralized security administration and investigation |
| Log Archive Account | Centralized storage of security and audit logs |
| Delegated Administrator | Manage supported security services across member accounts |
| Organization CloudTrail | Centralized AWS activity logging |
| GuardDuty Multi-Account Management | Organization-wide threat detection |
| Security Hub Central Configuration | Centralized security configuration and findings management |
| Inspector Delegated Administration | Centralized vulnerability management |
| Config Aggregator | Centralized configuration compliance visibility |

### Benefits

- Centralized security visibility
- Consistent security configurations
- Organization-wide threat detection
- Separation of security and workload responsibilities
- Improved audit readiness
- Reduced security management complexity
- Centralized incident investigation

---

### Lab 14 — Configure Organization-Wide Security Monitoring

> This lab is optional and requires an AWS Organizations environment with multiple accounts.

#### Step 1: Verify AWS Organizations

Confirm that:

- AWS Organizations is configured with all features enabled.
- A dedicated security tooling account exists.
- Member accounts are available.
- Required administrative permissions are configured.

#### Step 2: Configure GuardDuty Delegated Administration

1. Sign in to the management account.
2. Open Amazon GuardDuty.
3. Navigate to organization administration settings.
4. Designate the security tooling account as the delegated administrator.
5. Sign in to the delegated administrator account.
6. Configure member account enrollment.

Review optional protection plans before enabling organization-wide protection.

#### Step 3: Configure Security Hub Delegated Administration

1. Open Security Hub from the management account.
2. Designate the security tooling account as the delegated administrator.
3. Sign in to the delegated administrator account.
4. Configure the required member account and Region settings.
5. Review central configuration policies.

#### Step 4: Configure Inspector Delegated Administration

1. Open Amazon Inspector from the management account.
2. Designate the security tooling account as the delegated administrator.
3. Configure scanning for selected member accounts.

#### Step 5: Configure an Organization Trail

1. Open CloudTrail using an authorized organization administrator.
2. Create an organization trail.
3. Configure centralized S3 log storage in the log archive account.
4. Ensure the destination bucket and encryption policies permit organization log delivery.
5. Enable log file validation.

#### Step 6: Verify Centralized Findings

Sign in to the security tooling account and review:

- Member account enrollment
- GuardDuty findings
- Inspector findings
- Security Hub findings
- Security service coverage

#### Expected Result

Supported security findings and audit logs are centrally managed across the configured AWS accounts.

> Delegated administration and service configuration may need to be repeated across applicable AWS Regions.

---

## 12. Security Findings Analysis and Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| GuardDuty findings not available | No detected threats or incorrect Region | Verify Region and generate sample findings |
| Security Hub findings missing | Integration or account configuration issue | Verify supported integrations and account settings |
| Inspector EC2 scanning unavailable | Unsupported workload or Systems Manager connectivity issue | Review scan coverage and connectivity |
| ECR image findings missing | Enhanced scanning not configured | Verify registry scanning rules |
| CloudTrail logs not delivered | S3 bucket policy or encryption permissions issue | Review trail status and destination policies |
| CloudWatch logs missing | Incorrect IAM role permissions | Verify CloudTrail log delivery permissions |
| SNS notifications not received | Subscription not confirmed | Confirm email subscription |
| EventBridge rule not triggered | Incorrect event pattern or Region | Review event pattern and invocation metrics |
| AWS Config compliance not updated | Recording or evaluation delay | Verify recorder status and rule scope |
| Detective investigation unavailable | Insufficient behavioral data | Verify account eligibility and allow data collection |

---

## 13. Security Best Practices

- Enable threat detection in applicable AWS Regions.
- Centralize security findings across AWS accounts.
- Use dedicated security tooling and log archive accounts.
- Enable CloudTrail log file validation.
- Protect centralized log storage from unauthorized access and modification.
- Encrypt sensitive security logs.
- Configure appropriate log retention policies.
- Continuously evaluate workload vulnerabilities.
- Prioritize findings based on severity and business impact.
- Monitor root user and privileged identity activities.
- Automate security notifications using EventBridge and SNS.
- Apply least-privilege permissions to monitoring services.
- Regularly review security service coverage.
- Establish incident response procedures for critical findings.
- Monitor security service costs and usage.

---

## Resource Cleanup

After completing the hands-on labs, review and remove unnecessary resources.

| Resource | Cleanup Action |
|---|---|
| Amazon GuardDuty | Disable unnecessary protection plans or disable the service in the lab Region |
| AWS Security Hub | Disable unused standards and lab-only service configurations |
| Amazon Inspector | Disable unused scanning types |
| Amazon Detective | Delete the lab behavior graph if no longer required |
| Amazon EC2 | Terminate the test instance |
| Amazon ECR | Delete test container images and repositories |
| AWS CloudTrail | Stop and delete lab-only trails |
| Amazon S3 | Empty and delete unnecessary test buckets |
| CloudWatch Logs | Delete unused log groups |
| CloudWatch Alarms | Delete lab alarms |
| CloudWatch Metrics | Remove metric filters that publish custom metrics |
| Amazon EventBridge | Delete lab event rules |
| Amazon SNS | Delete lab subscriptions and topics |
| AWS Config | Delete lab rules and stop unnecessary resource recording |
| IAM | Remove unused lab roles and policies |

> [!WARNING]
> Do not disable production security services, delete organizational audit logs, or remove shared security configurations during lab cleanup.

> [!IMPORTANT]
> GuardDuty, Security Hub, Inspector, Detective, CloudTrail, CloudWatch, AWS Config and related services may incur charges. Free trials and free usage allowances depend on service eligibility and account configuration.

---

## References

- [Amazon GuardDuty Documentation](https://docs.aws.amazon.com/guardduty/)
- [AWS Security Hub Documentation](https://docs.aws.amazon.com/securityhub/)
- [Amazon Inspector Documentation](https://docs.aws.amazon.com/inspector/)
- [Amazon Detective Documentation](https://docs.aws.amazon.com/detective/)
- [AWS CloudTrail Documentation](https://docs.aws.amazon.com/cloudtrail/)
- [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [CloudWatch Logs Insights Query Syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
- [Amazon EventBridge Documentation](https://docs.aws.amazon.com/eventbridge/)
- [AWS Config Documentation](https://docs.aws.amazon.com/config/)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [AWS Pricing](https://aws.amazon.com/pricing/)

---

<div align="center">

[← Previous: AWS Security Foundations](../AWS%20Security%20Foundations/README.md) |
[Main Curriculum](../README.md) |
[Next: Incident Response →](../Incident%20Response/README.md)

</div>
