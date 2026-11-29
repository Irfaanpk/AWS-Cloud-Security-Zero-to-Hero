# Advanced AWS Security Architectures and Projects

## Overview

This module focuses on designing, implementing, integrating, and managing enterprise-grade security architectures on AWS.

It combines the security concepts and AWS services covered in previous modules into real-world projects involving infrastructure protection, identity governance, threat detection, incident response, data protection, centralized monitoring, disaster recovery, and automated security operations.

The projects are designed to develop practical skills required for AWS Cloud Security Engineers, Cloud Security Architects, Security Operations Engineers, and AWS Certified Security – Specialty candidates.

---

## Project Index

| # | Project | Key AWS Services | Difficulty |
| :---: |---|---|---|
| 01 | Secure Three-Tier Web Application | VPC, ALB, EC2, RDS, WAF, KMS | Intermediate |
| 02 | Centralized Security Monitoring Platform | GuardDuty, Security Hub, Inspector, CloudTrail | Intermediate |
| 03 | Automated EC2 Incident Response | GuardDuty, EventBridge, Lambda, Systems Manager | Advanced |
| 04 | Secure Data Lake Architecture | S3, KMS, Macie, Lake Formation | Advanced |
| 05 | Enterprise Multi-Account Security Architecture | Organizations, Control Tower, SCP, Config | Advanced |
| 06 | Centralized Network Security Architecture | Transit Gateway, Network Firewall, VPC | Advanced |
| 07 | Zero Trust Access Architecture | IAM Identity Center, Verified Access, IAM | Advanced |
| 08 | Secure Serverless Application Architecture | API Gateway, Lambda, DynamoDB, WAF, KMS | Intermediate |
| 09 | Secure Container Infrastructure | ECR, ECS, Inspector, IAM, Secrets Manager | Advanced |
| 10 | Secure Amazon EKS Architecture | EKS, IAM, KMS, GuardDuty, VPC | Advanced |
| 11 | Enterprise Secrets Management | Secrets Manager, KMS, RDS, Lambda | Intermediate |
| 12 | Centralized Vulnerability Management | Inspector, Systems Manager, Security Hub | Intermediate |
| 13 | Immutable Backup and Ransomware Protection | AWS Backup, Vault Lock, KMS, S3 | Advanced |
| 14 | Cloud Security Forensics Platform | EC2, EBS, CloudTrail, S3, KMS | Advanced |
| 15 | Automated Compliance and Remediation | Config, EventBridge, Lambda, Systems Manager | Advanced |
| 16 | Enterprise Data Perimeter Architecture | IAM, SCP, RCP, VPC Endpoints, S3 | Advanced |
| 17 | Centralized Security Analytics Platform | Security Lake, Athena, Glue, CloudTrail | Advanced |
| 18 | Enterprise AWS Security Capstone | Integrated AWS Security Services | Expert |

---

## Project Prerequisites

- AWS account with authorized administrative access.
- Dedicated sandbox environment.
- AWS CLI configured using temporary credentials.
- Basic Linux administration knowledge.
- Understanding of AWS networking.
- Understanding of IAM policies and roles.
- Familiarity with AWS security services.
- Basic Python knowledge for Lambda automation.
- Completion of the previous security modules.
- AWS Budgets configured for cost monitoring.

> [!IMPORTANT]
> Perform all security simulations in dedicated test environments. Do not use production resources, confidential information, or unauthorized AWS accounts.

---

# Project 01 — Secure Three-Tier Web Application

## Project Overview

Design and deploy a secure three-tier web application using network segmentation, application-layer protection, encrypted databases, controlled administrative access, and centralized security monitoring.

## Architecture

```mermaid
flowchart TD
    A[Internet Users] --> B[Route 53]
    B --> C[Application Load Balancer]
    D[AWS WAF] -. Protects .-> C

    subgraph VPC
        subgraph Public Subnets
            C
        end

        subgraph Private Application Subnets
            E[EC2 Application Server 1]
            F[EC2 Application Server 2]
        end

        subgraph Isolated Database Subnets
            G[Amazon RDS]
        end

        C --> E
        C --> F
        E --> G
        F --> G
    end

    H[AWS KMS] -. Encryption .-> G
    I[Secrets Manager] --> E
    I --> F
    J[Systems Manager] --> E
    J --> F

    K[CloudTrail] --> L[Central Log Bucket]
    M[GuardDuty] --> N[Security Hub]
    O[Inspector] --> N
```

## AWS Services

- Amazon VPC
- Amazon EC2
- Application Load Balancer
- Amazon RDS
- AWS WAF
- AWS Certificate Manager
- AWS KMS
- AWS Secrets Manager
- AWS Systems Manager
- Amazon GuardDuty
- Amazon Inspector
- AWS Security Hub
- AWS CloudTrail

## Implementation

### Step 1: Create the VPC

| Configuration | Value |
|---|---|
| VPC Name | SecurityThreeTierVPC |
| CIDR | 10.0.0.0/16 |
| Availability Zones | 2 |

### Step 2: Create Subnets

| Subnet | CIDR | Purpose |
|---|---|---|
| Public-A | 10.0.1.0/24 | Load Balancer |
| Public-B | 10.0.2.0/24 | Load Balancer |
| Application-A | 10.0.11.0/24 | Application Server |
| Application-B | 10.0.12.0/24 | Application Server |
| Database-A | 10.0.21.0/24 | Database |
| Database-B | 10.0.22.0/24 | Database |

### Step 3: Configure Routing

- Attach an Internet Gateway to the VPC.
- Configure public subnet routes.
- Provide controlled outbound connectivity for application subnets using a NAT Gateway or appropriate VPC endpoints.
- Keep database subnets isolated from direct internet access.

### Step 4: Configure Security Groups

| Security Group | Port | Allowed Source |
|---|---|---|
| ALB-SG | 443 | Internet |
| ALB-SG | 80 | Internet, for HTTPS redirection |
| Application-SG | 8080 | ALB-SG |
| Database-SG | 3306 | Application-SG |

Do not allow unrestricted SSH access.

### Step 5: Deploy EC2 Application Servers

- Launch EC2 instances in private application subnets.
- Disable public IP assignment.
- Enable EBS encryption.
- Require IMDSv2.
- Attach an application-specific IAM role.
- Configure Systems Manager connectivity.
- Deploy an application listening on port 8080.

### Step 6: Deploy Amazon RDS

Configure:

- MySQL database engine.
- Private database subnet group.
- Public access disabled.
- Storage encryption enabled.
- Database security group.
- Automated backups.
- Multi-AZ deployment for production environments.

### Step 7: Configure Secrets Manager

Store database credentials using AWS Secrets Manager.

Grant the application role access only to the required secret.

### Step 8: Configure Application Load Balancer

- Create an internet-facing ALB.
- Select both public subnets.
- Create an application target group.
- Register application instances.
- Configure health checks.
- Configure HTTPS using an ACM certificate.
- Redirect HTTP requests to HTTPS.

A publicly trusted ACM certificate requires control of an appropriate domain.

### Step 9: Configure AWS WAF

Create a regional Web ACL and associate it with the ALB.

Configure:

- AWS Managed Common Rule Set.
- Known bad inputs rule group.
- SQL injection protection.
- Rate-based rules.

Initially evaluate managed rules in Count mode before enabling blocking.

### Step 10: Configure Security Monitoring

- Enable CloudTrail.
- Enable GuardDuty.
- Enable Inspector EC2 scanning.
- Configure Security Hub.
- Review AWS Config security rules.

## Security Validation

| Test | Expected Result |
|---|---|
| Access application through HTTPS | Successful |
| Direct internet access to EC2 | Denied |
| Direct internet access to RDS | Denied |
| Administrative SSH access from internet | Denied |
| Systems Manager Session Manager access | Successful for authorized users |
| Application database connection | Successful |
| Database credential retrieval by unauthorized role | Denied |
| EBS and RDS encryption | Enabled |
| WAF security evaluation | Requests evaluated against configured rules |

## Resource Cleanup

- Delete the Web ACL association and Web ACL.
- Delete the ALB and target groups.
- Terminate EC2 instances.
- Delete the lab RDS database.
- Delete unused secrets and snapshots.
- Delete NAT Gateway and release unused Elastic IP addresses.
- Delete dedicated VPC resources.
- Remove dedicated monitoring configurations.

---

# Project 02 — Centralized Security Monitoring Platform

## Project Overview

Build a centralized security monitoring platform that collects threat intelligence, vulnerability findings, configuration violations, and API activity across AWS environments.

## Architecture

```mermaid
flowchart TD
    A[AWS Workloads] --> B[GuardDuty]
    A --> C[Inspector]
    A --> D[AWS Config]
    A --> E[Macie]
    A --> F[CloudTrail]

    B --> G[Security Hub]
    C --> G
    D --> G
    E --> G

    F --> H[CloudWatch Logs]
    F --> I[S3 Log Archive]

    G --> J[EventBridge]
    J --> K[SNS]
    J --> L[Lambda]

    K --> M[Security Operations Team]
    L --> N[Security Response Workflow]
```

## Implementation

### Step 1: Enable CloudTrail

- Create a multi-Region trail.
- Enable management events.
- Configure private S3 log storage.
- Enable log file validation.
- Integrate with CloudWatch Logs.

### Step 2: Enable GuardDuty

- Enable GuardDuty in the selected Region.
- Review available protection plans.
- Generate sample findings.

### Step 3: Enable Inspector

Configure supported scanning for:

- EC2 instances.
- ECR container images.
- Lambda functions.

### Step 4: Enable AWS Config

Record required resource types and configure security rules.

Recommended rules:

- restricted-ssh
- encrypted-volumes
- cloudtrail-enabled
- s3-bucket-public-read-prohibited
- ec2-imdsv2-check

### Step 5: Enable Security Hub

Enable AWS Foundational Security Best Practices and review service integrations.

### Step 6: Configure SNS

Create an SNS topic:

```text
CentralSecurityAlerts
```

Subscribe an authorized email address.

### Step 7: Configure EventBridge

Create a rule for high-severity GuardDuty findings.

```json
{
  "source": [
    "aws.guardduty"
  ],
  "detail-type": [
    "GuardDuty Finding"
  ],
  "detail": {
    "severity": [
      {
        "numeric": [">=", 7]
      }
    ]
  }
}
```

Configure SNS as the target.

### Step 8: Configure CloudWatch Logs Insights

Query unauthorized API activity.

```sql
fields @timestamp, eventName, userIdentity.arn,
       sourceIPAddress, errorCode
| filter errorCode like /AccessDenied|UnauthorizedOperation/
| sort @timestamp desc
| limit 50
```

Query IAM configuration changes.

```sql
fields @timestamp, eventName, userIdentity.arn
| filter eventSource = "iam.amazonaws.com"
| sort @timestamp desc
| limit 50
```

### Step 9: Validate the Platform

Generate GuardDuty sample findings and create a noncompliant test security group without attaching it to a workload.

Verify findings, notifications, and compliance results.

## Expected Result

A centralized monitoring platform provides visibility into AWS security threats, vulnerabilities, API activity, and configuration compliance.

---

# Project 03 — Automated EC2 Incident Response

## Project Overview

Implement an automated incident response workflow that isolates an approved EC2 test instance when a qualifying security event is received.

## Architecture

```mermaid
flowchart TD
    A[GuardDuty Finding] --> B[EventBridge]
    B --> C[Lambda Response Function]

    C --> D[Validate Finding]
    D --> E[Validate Resource Tags]
    E --> F[Isolation Security Group]
    F --> G[EC2 Test Instance]

    C --> H[CloudWatch Logs]
    C --> I[SNS Notification]

    G --> J[EBS Snapshot]
    J --> K[Forensic Investigation]
```

## Implementation

### Step 1: Create a Test EC2 Instance

Apply the following tags:

```text
Environment = Sandbox
AutoIsolation = Enabled
```

### Step 2: Create an Isolation Security Group

Create a security group in the same VPC.

Configure:

- No inbound rules.
- No outbound rules.

Record the security group ID.

### Step 3: Create a Lambda Execution Role

Configure:

- CloudWatch logging permissions.
- EC2 instance description permissions.
- EC2 network interface modification permissions scoped to approved resources wherever supported.

### Step 4: Create a Lambda Function

```text
Function Name: EC2SecurityIsolation
Runtime: Supported Python Runtime
```

Configure environment variables:

```text
ISOLATION_SG_ID = sg-xxxxxxxx
APPROVED_INSTANCE_ID = i-xxxxxxxx
```

### Step 5: Configure Lambda Code

```python
import boto3
import os

ec2 = boto3.client("ec2")


def lambda_handler(event, context):

    detail = event.get("detail", {})

    if event.get("source") != "aws.guardduty":
        return {"status": "ignored-source"}

    if detail.get("severity", 0) < 7:
        return {"status": "ignored-severity"}

    resource = detail.get("resource", {})

    instance_id = resource.get(
        "instanceDetails", {}
    ).get("instanceId")

    if instance_id != os.environ["APPROVED_INSTANCE_ID"]:
        return {"status": "ignored-instance"}

    response = ec2.describe_instances(
        InstanceIds=[instance_id]
    )

    instance = response["Reservations"][0]["Instances"][0]

    tags = {
        tag["Key"]: tag["Value"]
        for tag in instance.get("Tags", [])
    }

    if tags.get("AutoIsolation") != "Enabled":
        return {"status": "isolation-not-approved"}

    original_groups = {}

    for interface in instance["NetworkInterfaces"]:

        interface_id = interface["NetworkInterfaceId"]

        original_groups[interface_id] = [
            group["GroupId"]
            for group in interface["Groups"]
        ]

    print({
        "instance_id": instance_id,
        "original_security_groups": original_groups
    })

    for interface_id in original_groups:

        ec2.modify_network_interface_attribute(
            NetworkInterfaceId=interface_id,
            Groups=[os.environ["ISOLATION_SG_ID"]]
        )

    return {
        "status": "isolated",
        "instance_id": instance_id,
        "original_security_groups": original_groups
    }
```

### Step 6: Configure EventBridge

```json
{
  "source": [
    "aws.guardduty"
  ],
  "detail-type": [
    "GuardDuty Finding"
  ],
  "detail": {
    "severity": [
      {
        "numeric": [">=", 7]
      }
    ],
    "resource": {
      "resourceType": [
        "Instance"
      ]
    }
  }
}
```

Configure the Lambda function as the target.

### Step 7: Test the Response

Use a synthetic Lambda event.

```json
{
  "source": "aws.guardduty",
  "detail": {
    "severity": 8,
    "resource": {
      "resourceType": "Instance",
      "instanceDetails": {
        "instanceId": "YOUR_TEST_INSTANCE_ID"
      }
    }
  }
}
```

### Step 8: Verify Isolation

Review:

- EC2 network interface security groups.
- Lambda execution logs.
- Original security group information.
- New network connection restrictions.

### Step 9: Preserve Evidence

Create EBS snapshots for the test instance.

Record:

- Instance ID.
- Volume IDs.
- Snapshot IDs.
- Incident timestamp.
- Finding ID.
- Original security groups.

### Step 10: Restore the Instance

After completing the investigation, restore the approved original security groups.

> [!WARNING]
> Security group replacement does not guarantee immediate termination of every existing tracked connection. Production containment requires additional network and identity controls, evidence preservation, and an approved response playbook.

## Expected Result

The automated workflow validates an approved test resource and applies network isolation in response to a qualifying security event.

---

# Project 04 — Secure Data Lake Architecture

## Project Overview

Design a secure data lake using encrypted storage, sensitive data discovery, centralized permissions, and controlled analytical access.

## Architecture

```mermaid
flowchart TD
    A[Data Producers] --> B[S3 Raw Data Bucket]
    B --> C[AWS Glue]
    C --> D[S3 Processed Data Bucket]

    E[AWS KMS] -. Encryption .-> B
    E -. Encryption .-> D

    B --> F[Amazon Macie]
    D --> F

    C --> G[Glue Data Catalog]
    G --> H[Lake Formation]
    H --> I[Amazon Athena]

    J[Authorized Analyst] --> I
    I --> K[Encrypted Query Results]

    F --> L[Security Hub]
    M[CloudTrail] --> N[Audit Logs]
```

## Implementation

### Step 1: Create S3 Buckets

Create dedicated buckets with globally unique names.

```text
security-datalake-raw-ACCOUNT-ID
security-datalake-processed-ACCOUNT-ID
security-datalake-results-ACCOUNT-ID
```

Configure:

- Block Public Access.
- Bucket Owner Enforced object ownership.
- Versioning.
- SSE-KMS encryption.

### Step 2: Create a KMS Key

Create a customer-managed symmetric encryption key.

Configure authorized key administrators and data processing roles.

### Step 3: Enforce Secure Transport

Apply the following bucket policy to each applicable bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::YOUR_BUCKET_NAME",
        "arn:aws:s3:::YOUR_BUCKET_NAME/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

### Step 4: Upload Synthetic Data

Create a sample CSV file containing fictional customer records.

Do not upload actual personal or confidential information.

### Step 5: Configure AWS Glue

- Create a Glue database.
- Create a crawler.
- Configure an authorized service role.
- Discover the uploaded data.
- Create the Data Catalog table.

### Step 6: Configure Lake Formation

- Register the S3 data location.
- Configure authorized data lake administrators.
- Review default IAMAllowedPrincipals permissions.
- Grant database and table permissions.
- Configure column-level access for an analyst role.

### Step 7: Configure Amazon Macie

- Enable Macie.
- Review S3 bucket inventory.
- Create a sensitive data discovery job.
- Select the dedicated test bucket.
- Review generated findings.

### Step 8: Configure Athena

Configure an encrypted query result location.

Execute a query using the authorized analyst identity.

```sql
SELECT *
FROM security_database.customer_records
LIMIT 10;
```

### Step 9: Configure Auditing

Enable appropriate CloudTrail S3 data events for the dedicated data lake buckets.

## Security Validation

| Test | Expected Result |
|---|---|
| Public S3 access | Denied |
| Unencrypted HTTP access | Denied |
| Authorized Athena query | Successful |
| Unauthorized table access | Denied |
| Restricted column access | Denied |
| S3 object encryption | SSE-KMS |
| Sensitive data discovery | Findings generated when matching data is detected |

## Expected Result

A secure analytical environment provides controlled data access, encryption, sensitive data discovery, and audit visibility.

---

# Project 05 — Enterprise Multi-Account Security Architecture

## Project Overview

Implement an enterprise AWS security foundation using centralized account governance, organizational policies, dedicated security accounts, and centralized audit logging.

## Architecture

```mermaid
flowchart TD
    A[AWS Organizations] --> B[Management Account]

    A --> C[Security OU]
    A --> D[Infrastructure OU]
    A --> E[Workloads OU]
    A --> F[Sandbox OU]

    C --> G[Security Tooling Account]
    C --> H[Log Archive Account]

    D --> I[Network Account]
    D --> J[Shared Services Account]

    E --> K[Production Account]
    E --> L[Development Account]

    G --> M[GuardDuty]
    G --> N[Security Hub]
    G --> O[Inspector]
    G --> P[Config Aggregator]

    K --> H
    L --> H

    A --> Q[SCPs]
    A --> R[RCPs]
    A --> S[Tag Policies]
```

## Implementation

### Step 1: Configure AWS Organizations

Enable all organizational features.

### Step 2: Create Organizational Units

```text
Security
Infrastructure
Workloads
Sandbox
```

### Step 3: Configure Dedicated Accounts

| Account | Responsibility |
|---|---|
| Management | Organizational governance |
| Security Tooling | Security administration |
| Log Archive | Centralized logging |
| Network | Shared network infrastructure |
| Production | Production workloads |
| Development | Development workloads |

For a reduced-cost lab, use a management account and one dedicated sandbox member account.

### Step 4: Configure IAM Identity Center

- Configure workforce identities.
- Create administrative groups.
- Create security auditor groups.
- Configure permission sets.
- Assign account access.

### Step 5: Configure SCPs

Create a policy that prevents applicable member account principals from disabling CloudTrail logging.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectAuditLogging",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail"
      ],
      "Resource": "*"
    }
  ]
}
```

Attach the policy to the Sandbox OU first.

### Step 6: Configure Centralized Logging

- Create an organization CloudTrail trail.
- Configure a protected S3 log destination.
- Enable log file validation.
- Configure log retention.
- Restrict unauthorized log deletion.

### Step 7: Configure Delegated Administration

Configure supported delegated administration for:

- GuardDuty.
- Security Hub.
- Inspector.
- Macie.
- AWS Config.

### Step 8: Configure Compliance Aggregation

Create an organization-level AWS Config aggregator.

### Step 9: Configure AWS Control Tower

Optionally deploy a Control Tower landing zone in a dedicated organization.

Configure:

- Audit account.
- Log Archive account.
- Governed Regions.
- Preventive controls.
- Detective controls.
- Proactive controls.

### Step 10: Validate Governance

Verify organizational policy inheritance, centralized findings, account access, and log delivery.

## Expected Result

An enterprise multi-account architecture establishes centralized security management, account isolation, consistent governance, and protected audit logging.

---

# Project 06 — Centralized Network Security Architecture

## Project Overview

Design a centralized inspection architecture that controls network traffic between AWS VPCs using Transit Gateway and AWS Network Firewall.

## Architecture

```mermaid
flowchart TD
    A[Production VPC] --> B[Transit Gateway]
    C[Development VPC] --> B
    D[Shared Services VPC] --> B

    B --> E[Inspection VPC]

    subgraph Inspection VPC
        F[Firewall Endpoint AZ-A]
        G[Firewall Endpoint AZ-B]
        H[AWS Network Firewall Policy]

        H --> F
        H --> G
    end

    E --> F
    E --> G

    F --> I[Controlled Egress]
    G --> I

    F --> J[Firewall Logs]
    G --> J

    J --> K[CloudWatch Logs]
```

## Implementation

### Step 1: Create VPCs

| VPC | CIDR |
|---|---|
| Production VPC | 10.10.0.0/16 |
| Development VPC | 10.20.0.0/16 |
| Inspection VPC | 10.30.0.0/16 |
| Shared Services VPC | 10.40.0.0/16 |

### Step 2: Create Transit Gateway

Create a Transit Gateway and disable automatic route table association and propagation if using explicit routing control.

### Step 3: Configure VPC Attachments

Attach each VPC to Transit Gateway.

### Step 4: Configure Transit Gateway Route Tables

Create:

- Spoke route table.
- Inspection route table.

Configure spoke traffic to use the inspection attachment.

Configure the inspection route table with routes to destination spoke attachments.

### Step 5: Enable Appliance Mode

Enable appliance mode support on the inspection VPC Transit Gateway attachment to support symmetric inspection routing.

### Step 6: Deploy AWS Network Firewall

Create dedicated firewall subnets in the inspection VPC.

Deploy firewall endpoints in the required Availability Zones.

### Step 7: Configure Firewall Policy

Configure:

- Stateless default actions.
- Stateful rule groups.
- Approved network destinations.
- Traffic logging.
- Alerting rules.

### Step 8: Configure VPC Route Tables

Ensure:

- Spoke traffic routes to Transit Gateway.
- Inspection attachment subnet traffic routes through the appropriate firewall endpoint.
- Inspected traffic returns through Transit Gateway.
- Forward and return traffic traverse the same inspection path.
- No unintended bypass routes exist.

### Step 9: Configure Logging

Enable Network Firewall flow and alert logs.

Send logs to an approved CloudWatch Logs or S3 destination.

### Step 10: Validate Network Inspection

Deploy dedicated test instances in the spoke VPCs.

Verify approved connectivity and configured traffic restrictions.

## Expected Result

Traffic between AWS environments is centrally inspected using a controlled network security architecture.

> [!WARNING]
> Transit Gateway, Network Firewall, NAT Gateway, and data processing charges can be significant. This project is recommended as an instructor-led demonstration or a short-duration advanced lab.

---

# Project 07 — Zero Trust Access Architecture

## Project Overview

Implement identity-aware access to private AWS applications without granting users broad network-level access.

## Architecture

```mermaid
flowchart LR
    A[Authorized User] --> B[Identity Provider]
    B --> C[AWS Verified Access]
    D[Access Policy] --> C
    E[Device Trust Provider] -. Optional .-> C
    C --> F[Verified Access Endpoint]
    F --> G[Private Application]
    C --> H[Access Logs]
```

## Implementation

### Step 1: Configure IAM Identity Center

- Configure the identity source.
- Create test users.
- Create application access groups.
- Configure MFA where applicable.

### Step 2: Deploy a Private Application

Deploy a test application behind a supported internal Application Load Balancer.

Disable direct public access.

### Step 3: Create a Verified Access Trust Provider

Configure a supported user trust provider using IAM Identity Center.

Optionally configure a supported device trust provider.

### Step 4: Create a Verified Access Instance

Associate the user trust provider.

### Step 5: Create a Verified Access Group

Configure a restrictive group-level access policy.

### Step 6: Create a Verified Access Endpoint

Configure:

- Supported load balancer target.
- Application domain.
- ACM certificate.
- Endpoint security group.
- Endpoint access policy.

### Step 7: Configure DNS

Create the required DNS record using a domain under your control.

### Step 8: Configure Access Policies

Implement Cedar-based access policies using the actual identity attributes supplied by the configured trust provider.

Restrict access to the approved application user group.

### Step 9: Enable Access Logging

Configure Verified Access logging.

### Step 10: Validate Access

| Scenario | Expected Result |
|---|---|
| Authorized application user | Allowed |
| Unauthorized application user | Denied |
| Unauthenticated user | Authentication required |
| Direct public access to application | Unavailable |
| Device failing configured trust policy | Denied |

## Expected Result

Private application access is evaluated using identity and applicable device context rather than broad network trust.

> Verified Access endpoints incur charges and require additional domain and certificate configuration. Device posture evaluation requires a supported device trust integration.

---

# Project 08 — Secure Serverless Application Architecture

## Project Overview

Deploy a secure serverless application using authenticated API requests, least-privilege execution roles, encrypted data storage, and application-layer protection.

## Architecture

```mermaid
flowchart TD
    A[Client] --> B[API Gateway REST API]
    C[Amazon Cognito] --> B
    D[AWS WAF] -. Protects .-> B

    B --> E[Lambda Function]
    E --> F[DynamoDB]
    G[AWS KMS] -. Encryption .-> F

    E --> H[CloudWatch Logs]
    I[CloudTrail] --> J[Audit Storage]
    K[Inspector] --> L[Security Hub]
```

## Implementation

### Step 1: Create a DynamoDB Table

```text
Table Name: SecureApplicationData
Partition Key: id
Key Type: String
```

Configure:

- Encryption at rest.
- On-demand capacity.
- Point-in-time recovery where required.

### Step 2: Create a Lambda Execution Role

Grant:

- Basic CloudWatch logging permissions.
- Required DynamoDB operations on the dedicated table.

Example permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem"
      ],
      "Resource": "arn:aws:dynamodb:REGION:ACCOUNT_ID:table/SecureApplicationData"
    }
  ]
}
```

### Step 3: Create a Lambda Function

```python
import boto3
import json
import os

table = boto3.resource("dynamodb").Table(
    os.environ["TABLE_NAME"]
)


def lambda_handler(event, context):

    item_id = event.get(
        "pathParameters", {}
    ).get("id")

    if not item_id:
        return {
            "statusCode": 400,
            "body": json.dumps({
                "message": "Missing item ID"
            })
        }

    result = table.get_item(
        Key={"id": item_id}
    )

    item = result.get("Item")

    if not item:
        return {
            "statusCode": 404,
            "body": json.dumps({
                "message": "Item not found"
            })
        }

    return {
        "statusCode": 200,
        "body": json.dumps(item, default=str)
    }
```

Configure:

```text
TABLE_NAME = SecureApplicationData
```

Use shared, non-sensitive test records. User-specific records require additional object-level authorization.

### Step 4: Configure Amazon Cognito

- Create a user pool.
- Create an application client.
- Configure authentication.
- Create an authorized test user.

### Step 5: Create API Gateway

Create a REST API.

Configure:

```text
GET /items/{id}
```

Integrate the method with Lambda using proxy integration.

### Step 6: Configure Authentication

Create a Cognito user pool authorizer.

Associate the authorizer with the API method.

### Step 7: Configure AWS WAF

Associate a regional Web ACL with the REST API stage.

Configure managed rules and rate-based protection.

### Step 8: Configure Monitoring

- Enable API Gateway access logs.
- Enable Lambda monitoring.
- Configure CloudWatch alarms.
- Enable Inspector Lambda scanning where supported.

### Step 9: Validate Security

| Test | Expected Result |
|---|---|
| API request without valid token | Unauthorized |
| API request with valid token | Successful |
| Unauthorized DynamoDB operation | Denied |
| Excessive requests | Subject to throttling or WAF controls |
| Application errors | Recorded in monitoring logs |

## Expected Result

The serverless application provides authenticated access, controlled permissions, encrypted storage, and centralized security monitoring.

---

# Project 09 — Secure Container Infrastructure

## Project Overview

Deploy a secure containerized application using Amazon ECR and Amazon ECS with image vulnerability scanning, workload identity, private networking, and secrets management.

## Architecture

```mermaid
flowchart TD
    A[Container Image] --> B[Amazon ECR]
    B --> C[Amazon Inspector]
    C --> D[Security Hub]

    B --> E[Amazon ECS Fargate]

    F[Application Load Balancer] --> E
    G[AWS WAF] -. Protects .-> F

    H[Task Execution Role] --> E
    I[Task Role] --> E
    J[Secrets Manager] --> E

    E --> K[CloudWatch Logs]
```

## Implementation

### Step 1: Create an ECR Repository

```bash
aws ecr create-repository \
    --repository-name secure-container-app \
    --image-tag-mutability IMMUTABLE
```

### Step 2: Configure Enhanced Scanning

Enable enhanced ECR scanning through Amazon Inspector.

### Step 3: Build a Container Image

Create a Dockerfile.

```dockerfile
FROM nginxinc/nginx-unprivileged:stable-alpine

EXPOSE 8080
```

Build the image.

```bash
docker build -t secure-container-app:v1 .
```

For production, pin the approved base image by digest.

### Step 4: Authenticate to ECR

```bash
aws ecr get-login-password \
    --region ap-south-1 | \
docker login \
    --username AWS \
    --password-stdin \
    ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
```

### Step 5: Push the Image

```bash
docker tag secure-container-app:v1 \
    ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/secure-container-app:v1
```

```bash
docker push \
    ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/secure-container-app:v1
```

### Step 6: Review Vulnerability Findings

Review Inspector findings before deployment.

Evaluate:

- Critical vulnerabilities.
- High-severity vulnerabilities.
- Available package fixes.
- Image remediation requirements.

### Step 7: Create ECS Roles

| Role | Purpose |
|---|---|
| Task Execution Role | Image retrieval, logging and startup secret retrieval |
| Task Role | Application-specific AWS API permissions |

### Step 8: Create ECS Cluster

Create an ECS cluster using AWS Fargate.

### Step 9: Configure Task Definition

Configure:

- Approved ECR image.
- Non-root container user.
- Container port 8080.
- CPU and memory limits.
- CloudWatch logging.
- Read-only root filesystem where supported by the application.
- Dedicated writable mounts where required.

### Step 10: Deploy ECS Service

- Deploy tasks in private subnets.
- Disable public IP assignment.
- Configure required outbound connectivity.
- Associate an ALB target group.
- Restrict task security group access to the ALB security group.

### Step 11: Configure Secrets Manager

For applications requiring secrets, configure ECS secret injection or authorized runtime retrieval.

Do not embed credentials inside container images.

### Step 12: Configure Monitoring

Review Inspector findings, Security Hub findings, ECS service events, and CloudWatch logs.

## Expected Result

A containerized application is deployed with controlled networking, image vulnerability assessment, workload-specific permissions, and centralized monitoring.

---

# Project 10 — Secure Amazon EKS Architecture

## Project Overview

Implement a security-focused Kubernetes architecture on Amazon EKS using private networking, workload identity, Kubernetes access controls, image scanning, and runtime threat detection.

## Architecture

```mermaid
flowchart TD
    A[Authorized Administrator] --> B[EKS API Endpoint]
    C[IAM Access Entries] --> B

    subgraph Private VPC
        B --> D[EKS Cluster]
        D --> E[Managed Node Group]
        E --> F[Application Pods]
        G[Network Policies] -. Restrict .-> F
    end

    H[Amazon ECR] --> F
    I[EKS Pod Identity] --> F
    F --> J[Authorized AWS Resources]

    K[Inspector] --> H
    L[GuardDuty] --> D
    D --> M[CloudWatch Logs]
```

## Implementation

### Step 1: Create a Dedicated VPC

Configure private worker node subnets across multiple Availability Zones.

Provide required service connectivity through NAT or supported VPC endpoints.

### Step 2: Create the EKS Cluster

Configure:

- Supported Kubernetes version.
- Private API endpoint access.
- Restricted public endpoint access if required for the lab.
- EKS control plane logging.
- Appropriate encryption configuration.
- Dedicated cluster IAM role.

### Step 3: Configure Managed Node Groups

Configure:

- Private subnets.
- Encrypted EBS volumes.
- IMDSv2.
- Restricted node security groups.
- Least-privilege node IAM role.

### Step 4: Configure EKS Access Entries

Grant access to approved IAM principals.

Separate:

- Cluster administrators.
- Application developers.
- Read-only security auditors.

### Step 5: Configure EKS Pod Identity

Install the EKS Pod Identity Agent add-on.

Create an application IAM role with only required permissions.

Create a Kubernetes service account.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: secure-app
  namespace: security-demo
```

Create the Pod Identity association.

```bash
aws eks create-pod-identity-association \
    --cluster-name secure-eks \
    --namespace security-demo \
    --service-account secure-app \
    --role-arn arn:aws:iam::ACCOUNT_ID:role/SecureApplicationRole
```

### Step 6: Configure Namespace Security

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: security-demo
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

### Step 7: Deploy a Restricted Application

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-app
  namespace: security-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: secure-app
  template:
    metadata:
      labels:
        app: secure-app
    spec:
      serviceAccountName: secure-app

      securityContext:
        runAsNonRoot: true
        runAsUser: 101
        seccompProfile:
          type: RuntimeDefault

      containers:
        - name: nginx
          image: nginxinc/nginx-unprivileged:stable-alpine

          ports:
            - containerPort: 8080

          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop:
                - ALL

          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 250m
              memory: 256Mi
```

### Step 8: Configure Network Policies

Enable network policy enforcement using a supported CNI configuration.

Apply a default-deny policy.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: security-demo
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

Add explicit policies for approved application communication, DNS, Pod Identity credential retrieval, and required AWS service endpoints.

### Step 9: Configure Image Security

- Store approved images in ECR.
- Enable enhanced scanning.
- Review Inspector findings.
- Use immutable image tags or image digests.

### Step 10: Configure GuardDuty

Enable applicable EKS Protection and Runtime Monitoring capabilities.

Configure required monitoring agents where applicable.

### Step 11: Validate Security

```bash
kubectl get pods -n security-demo
```

```bash
kubectl get networkpolicies -n security-demo
```

```bash
kubectl get serviceaccounts -n security-demo
```

Verify:

- Restricted pod security enforcement.
- Approved Kubernetes access.
- Workload-specific IAM permissions.
- Network policy enforcement.
- Control plane audit logging.
- Container vulnerability findings.

## Expected Result

A Kubernetes environment implements identity-based workload permissions, restricted container execution, network segmentation, and AWS-native security monitoring.

> [!WARNING]
> EKS clusters, worker nodes, networking resources, and monitoring services incur charges. Delete dedicated lab clusters after completion.

---

# Project 11 — Enterprise Secrets Management

## Project Overview

Implement centralized database credential management with encrypted secret storage, least-privilege access, and automated rotation.

## Architecture

```mermaid
flowchart TD
    A[Application] --> B[Secrets Manager]
    C[IAM Application Role] --> B
    D[AWS KMS] -. Encryption .-> B

    B --> E[Database Credentials]
    E --> A
    A --> F[Amazon RDS]

    B --> G[Rotation Workflow]
    G --> F

    H[CloudTrail] --> I[Audit Logs]
```

## Implementation

### Step 1: Create a Customer-Managed KMS Key

Configure authorized key administrators and secret users.

### Step 2: Create an RDS Database

Deploy a private encrypted database.

Enable RDS-managed master credentials in Secrets Manager where appropriate.

### Step 3: Create an Application Database User

Create a separate database user with application-specific permissions.

Do not use the master database account for normal application operations.

### Step 4: Store Application Credentials

Create a Secrets Manager secret.

```json
{
  "username": "application_user",
  "password": "REPLACE_WITH_GENERATED_PASSWORD",
  "engine": "mysql",
  "host": "YOUR_RDS_ENDPOINT",
  "port": 3306,
  "dbname": "applicationdb"
}
```

### Step 5: Configure Application IAM Permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "YOUR_SECRET_ARN"
    },
    {
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt"
      ],
      "Resource": "YOUR_KMS_KEY_ARN"
    }
  ]
}
```

Ensure the KMS key policy permits the intended usage.

### Step 6: Retrieve Secrets Programmatically

```python
import boto3
import json

client = boto3.client("secretsmanager")

response = client.get_secret_value(
    SecretId="application/database"
)

credentials = json.loads(
    response["SecretString"]
)
```

Do not print retrieved credentials.

### Step 7: Configure Rotation

Use the supported Secrets Manager database rotation workflow.

Configure:

- Rotation schedule.
- Rotation permissions.
- Database network connectivity.
- Required service endpoints.
- Appropriate rotation strategy.

### Step 8: Validate Rotation

Verify secret version stages and confirm that the application can retrieve updated credentials.

### Step 9: Configure Auditing

Review CloudTrail events associated with:

- GetSecretValue.
- PutSecretValue.
- RotateSecret.
- UpdateSecret.
- DeleteSecret.

## Expected Result

Database credentials are securely stored, retrieved through authorized identities, rotated, and audited without embedding secrets in application source code.

---

# Project 12 — Centralized Vulnerability Management

## Project Overview

Implement a vulnerability management lifecycle covering asset discovery, vulnerability scanning, prioritization, patching, and remediation verification.

## Architecture

```mermaid
flowchart TD
    A[EC2 Instances] --> D[Amazon Inspector]
    B[ECR Images] --> D
    C[Lambda Functions] --> D

    D --> E[Security Hub]
    E --> F[Security Team]

    F --> G[Risk Prioritization]
    G --> H[Systems Manager Patch Manager]
    G --> I[Container Image Rebuild]
    G --> J[Lambda Dependency Update]

    H --> K[Rescan]
    I --> K
    J --> K

    K --> D
```

## Implementation

### Step 1: Enable Amazon Inspector

Enable supported EC2, ECR, and Lambda scanning.

### Step 2: Deploy Test Resources

- Managed EC2 instance.
- ECR container image.
- Lambda function with supported dependencies.

Do not intentionally deploy known vulnerable resources to publicly accessible environments.

### Step 3: Review Vulnerability Findings

Evaluate:

- CVE identifier.
- Severity.
- Affected package.
- Installed package version.
- Available fix.
- Network exposure.
- Exploitability information.

### Step 4: Configure Security Hub Integration

Review imported Inspector findings.

### Step 5: Configure Patch Manager

Configure an appropriate patch baseline and managed node permissions.

### Step 6: Perform a Patch Scan

```bash
aws ssm send-command \
    --instance-ids YOUR_INSTANCE_ID \
    --document-name AWS-RunPatchBaseline \
    --parameters '{"Operation":["Scan"]}'
```

### Step 7: Install Approved Patches

During an approved lab maintenance window:

```bash
aws ssm send-command \
    --instance-ids YOUR_INSTANCE_ID \
    --document-name AWS-RunPatchBaseline \
    --parameters '{"Operation":["Install"],"RebootOption":["RebootIfNeeded"]}'
```

### Step 8: Remediate Container Findings

- Update the base image.
- Update affected packages.
- Rebuild the image.
- Push a new immutable image version.
- Review the new scan results.
- Redeploy the approved image.

### Step 9: Remediate Lambda Findings

Update vulnerable application dependencies and deploy a new function version.

### Step 10: Verify Remediation

Review updated Inspector findings and patch compliance.

## Vulnerability Prioritization

| Severity | Example Treatment |
|---|---|
| Critical | Immediate assessment and expedited remediation |
| High | Prioritized remediation |
| Medium | Scheduled remediation |
| Low | Routine maintenance |

Prioritization must also consider business impact, exploitability, exposure, and compensating controls.

## Expected Result

A centralized vulnerability management process continuously identifies, prioritizes, remediates, and verifies AWS workload vulnerabilities.

---

# Project 13 — Immutable Backup and Ransomware Protection

## Project Overview

Design a resilient backup architecture using encrypted backups, protected recovery points, cross-account isolation, and controlled recovery workflows.

## Architecture

```mermaid
flowchart TD
    A[EC2 and EBS] --> D[AWS Backup]
    B[Amazon RDS] --> D
    C[Supported S3 Resources] --> D

    D --> E[Primary Backup Vault]
    E --> F[Cross-Account Backup Copy]
    F --> G[Protected Backup Account]
    G --> H[Backup Vault Lock]

    I[AWS KMS] -. Encryption .-> E
    I -. Encryption .-> H

    H --> J[Isolated Recovery Environment]
    J --> K[Recovery Validation]
```

## Implementation

### Step 1: Create a Backup Vault

```text
Vault Name: SecurityRecoveryVault
```

Configure an appropriate KMS key.

### Step 2: Create a Backup Plan

Configure:

- Backup schedule.
- Retention period.
- Recovery point lifecycle.
- Resource selection.

### Step 3: Assign Test Resources

Use resource tags.

```text
BackupRequired = True
```

### Step 4: Create an On-Demand Backup

Create a backup for a dedicated test EC2 instance or EBS volume.

### Step 5: Configure Backup Vault Access

Restrict backup administration and recovery point deletion to approved roles.

### Step 6: Configure Vault Lock

For the lab, use Governance mode rather than irreversible Compliance mode.

Review:

- Minimum retention.
- Maximum retention.
- Administrative permissions.
- Recovery point lifecycle.

### Step 7: Configure Cross-Account Backup

Where supported:

- Enable organization-level cross-account backup.
- Configure a dedicated backup account.
- Configure the destination vault policy.
- Configure required KMS permissions.
- Copy an eligible recovery point.

### Step 8: Perform a Restore Test

Restore a dedicated test resource into an isolated recovery environment.

### Step 9: Validate Recovery

Verify:

- Resource availability.
- Data integrity.
- Application functionality.
- Recovery permissions.
- Recovery duration.

### Step 10: Document Recovery Objectives

| Metric | Description |
|---|---|
| RPO | Maximum acceptable data loss measured in time |
| RTO | Maximum acceptable recovery duration |
| Backup Retention | Required backup storage duration |
| Recovery Validation | Confirmation that restored data is usable |

> [!CAUTION]
> AWS Backup Vault Lock Compliance mode becomes immutable after its configured grace period. Do not enable irreversible retention controls in a temporary training environment.

## Expected Result

A protected backup architecture supports recovery from accidental deletion, infrastructure failure, and destructive security incidents.

---

# Project 14 — Cloud Security Forensics Platform

## Project Overview

Implement a forensic investigation environment for collecting, preserving, and analyzing AWS security evidence.

## Architecture

```mermaid
flowchart TD
    A[Security Finding] --> B[Incident Response Team]
    B --> C[Suspected EC2 Instance]

    C --> D[EBS Snapshots]
    D --> E[Protected Evidence Storage]
    E --> F[Forensic Volume]

    F --> G[Isolated Forensic Instance]
    G --> H[Evidence Analysis]

    I[CloudTrail] --> J[Audit Evidence]
    K[VPC Flow Logs] --> J
    L[CloudWatch Logs] --> J

    J --> H
    H --> M[Incident Report]
```

## Implementation

### Step 1: Create a Forensic VPC

Configure:

- Isolated subnets.
- No direct public access.
- Restricted security groups.
- Controlled administrative connectivity.
- Dedicated forensic IAM roles.

### Step 2: Identify the Test Instance

Record:

- Instance ID.
- Account ID.
- Region.
- Private IP address.
- Network interfaces.
- Attached EBS volumes.
- IAM instance profile.
- Incident timestamp.

### Step 3: Collect EC2 Metadata

```bash
aws ec2 describe-instances \
    --instance-ids YOUR_INSTANCE_ID \
    > instance-evidence.json
```

### Step 4: Create EBS Snapshots

```bash
aws ec2 create-snapshot \
    --volume-id YOUR_VOLUME_ID \
    --description "Authorized forensic evidence snapshot"
```

For instances with multiple volumes, evaluate multi-volume snapshots.

### Step 5: Protect Evidence

- Restrict snapshot deletion.
- Configure appropriate encryption.
- Record snapshot ownership.
- Maintain evidence access logs.
- Copy evidence to a dedicated forensic account where required.

### Step 6: Create a Forensic Working Volume

Create a new EBS volume from the evidence snapshot.

Attach it to an isolated forensic EC2 instance in the same Availability Zone.

### Step 7: Analyze the Working Copy

Identify attached devices.

```bash
lsblk -f
```

For an ext4 working volume, an example read-only mount is:

```bash
sudo mkdir -p /mnt/evidence
```

```bash
sudo mount -o ro,noload \
    /dev/YOUR_DEVICE_PARTITION \
    /mnt/evidence
```

Use filesystem-specific forensic mount options. Do not mount or modify the original evidence volume.

Review authorized evidence such as:

- System logs.
- Authentication records.
- Application logs.
- Installed software.
- File metadata.
- Configuration changes.

### Step 8: Calculate Evidence Hashes

```bash
sha256sum instance-evidence.json
```

Record the hash with the evidence inventory.

### Step 9: Review CloudTrail

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
    AttributeKey=ResourceName,AttributeValue=YOUR_INSTANCE_ID
```

Review relevant network and application logs.

### Step 10: Document Chain of Custody

| Field | Description |
|---|---|
| Evidence ID | Unique evidence identifier |
| Source | Original resource |
| Collection Time | UTC timestamp |
| Collected By | Authorized investigator |
| Storage Location | Protected evidence destination |
| Hash | Integrity verification value |
| Access History | Evidence handling records |

### Step 11: Prepare an Incident Report

Include:

- Incident summary.
- Affected resources.
- Evidence inventory.
- Investigation findings.
- Containment actions.
- Recovery recommendations.
- Lessons learned.

> EBS snapshots preserve disk state but do not capture volatile memory. Live evidence collection requires a separately approved forensic procedure.

## Expected Result

AWS security evidence is collected, preserved, and analyzed through a controlled forensic investigation workflow.

---

# Project 15 — Automated Compliance and Remediation

## Project Overview

Build a continuous compliance platform that detects security configuration violations and performs approved remediation actions.

## Architecture

```mermaid
flowchart TD
    A[AWS Resources] --> B[AWS Config]
    B --> C[Compliance Rules]
    C --> D[Noncompliant Resource]

    D --> E[EventBridge]
    E --> F[SNS Notification]
    E --> G[Lambda Remediation]

    D --> H[Systems Manager Automation]
    G --> I[Corrected Configuration]
    H --> I

    I --> B
    B --> J[Compliance Dashboard]
```

## Implementation

### Step 1: Enable AWS Config

Configure required resource recording.

### Step 2: Deploy Compliance Rules

| Rule | Requirement |
|---|---|
| restricted-ssh | Restrict unrestricted SSH |
| encrypted-volumes | Require applicable EBS encryption |
| required-tags | Require mandatory resource tags |
| s3-bucket-versioning-enabled | Require S3 Versioning |
| ec2-imdsv2-check | Require IMDSv2 |

### Step 3: Create a Test S3 Bucket

Create a private bucket with versioning disabled.

### Step 4: Configure a Remediation Lambda

Create an execution role with:

```text
s3:GetBucketVersioning
s3:PutBucketVersioning
```

Scope permissions to the dedicated test bucket.

Configure the environment variable:

```text
APPROVED_BUCKET = YOUR_TEST_BUCKET
```

### Step 5: Configure Lambda Code

```python
import boto3
import os

s3 = boto3.client("s3")


def lambda_handler(event, context):

    detail = event.get("detail", {})

    if detail.get("configRuleName") != \
            "s3-bucket-versioning-enabled":
        return {"status": "ignored-rule"}

    evaluation = detail.get(
        "newEvaluationResult", {}
    )

    if evaluation.get("complianceType") != "NON_COMPLIANT":
        return {"status": "ignored-compliance"}

    bucket = detail.get("resourceId")

    if bucket != os.environ["APPROVED_BUCKET"]:
        return {"status": "ignored-resource"}

    s3.put_bucket_versioning(
        Bucket=bucket,
        VersioningConfiguration={
            "Status": "Enabled"
        }
    )

    return {
        "status": "remediated",
        "bucket": bucket
    }
```

### Step 6: Configure EventBridge

```json
{
  "source": [
    "aws.config"
  ],
  "detail-type": [
    "Config Rules Compliance Change"
  ],
  "detail": {
    "configRuleName": [
      "s3-bucket-versioning-enabled"
    ],
    "newEvaluationResult": {
      "complianceType": [
        "NON_COMPLIANT"
      ]
    }
  }
}
```

Use the exact deployed Config rule name.

### Step 7: Configure SNS Notifications

Create a compliance notification topic and associate it with an appropriate EventBridge rule.

### Step 8: Test Remediation

Use a synthetic Lambda event before enabling automatic event delivery.

Then generate an actual compliance state change on the approved test resource.

### Step 9: Verify Compliance

```bash
aws s3api get-bucket-versioning \
    --bucket YOUR_TEST_BUCKET
```

Expected output:

```json
{
  "Status": "Enabled"
}
```

### Step 10: Review Remediation Logs

Review:

- Config compliance history.
- Lambda execution logs.
- EventBridge invocation metrics.
- CloudTrail configuration changes.
- SNS notifications.

## Expected Result

Security configuration violations are automatically detected, reported, and corrected for explicitly approved resources.

---

# Project 16 — Enterprise Data Perimeter Architecture

## Project Overview

Establish identity, resource, and network boundaries that reduce unintended access to organizational AWS resources.

## Architecture

```mermaid
flowchart TD
    A[Organization IAM Principal] --> B[Approved VPC]
    B --> C[S3 VPC Endpoint]
    C --> D[Protected S3 Bucket]

    E[Service Control Policy] -. Identity Boundary .-> A
    F[Endpoint Policy] -. Network Boundary .-> C
    G[Resource Control Policy] -. Resource Boundary .-> D
    H[Bucket Policy] -. Resource Authorization .-> D

    I[External Principal] --> J[Access Evaluation]
    J --> K[Access Denied]
```

## Implementation

### Step 1: Configure AWS Organizations

Use a dedicated organization and sandbox member account.

### Step 2: Create a Private S3 Bucket

Enable:

- Block Public Access.
- Encryption.
- Versioning.
- Bucket Owner Enforced object ownership.

### Step 3: Create an S3 Gateway Endpoint

Associate the endpoint with the approved private subnet route tables.

### Step 4: Configure an Endpoint Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR_BUCKET",
        "arn:aws:s3:::YOUR_BUCKET/*"
      ]
    }
  ]
}
```

### Step 5: Configure the Bucket Network Boundary

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequireApprovedEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::YOUR_BUCKET/*",
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "vpce-xxxxxxxx"
        }
      }
    }
  ]
}
```

This lab policy restricts object reads and writes to the approved endpoint. It can also block AWS service integrations that do not use that endpoint.

### Step 6: Configure an Identity Boundary

Use an SCP to restrict applicable principals from accessing S3 objects outside approved resource ownership boundaries.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RestrictExternalS3Resources",
      "Effect": "Deny",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:ResourceOrgID": "o-EXAMPLEORGID"
        }
      }
    }
  ]
}
```

Attach only to the dedicated Sandbox OU.

### Step 7: Configure a Resource Boundary

Create an RCP restricting applicable external principals from accessing protected S3 objects.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:PrincipalOrgID": "o-EXAMPLEORGID"
        },
        "BoolIfExists": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

### Step 8: Validate Access Boundaries

| Scenario | Expected Result |
|---|---|
| Authorized internal role through approved endpoint | Allowed |
| Authorized role outside approved endpoint | Object access denied |
| Applicable external principal | Denied |
| Applicable sandbox principal accessing external S3 objects | Denied |
| Principal without IAM authorization | Denied |

### Step 9: Review Access Analyzer

Review external access findings and validate applicable resource policies.

> [!IMPORTANT]
> Production data perimeters require carefully designed exceptions for AWS-managed resources, service integrations, service roles, external partners, and recovery workflows.

## Expected Result

A layered data perimeter restricts access based on identity, resource ownership, and approved network paths.

---

# Project 17 — Centralized Security Analytics Platform

## Project Overview

Implement a centralized security data lake that normalizes supported security telemetry and enables security investigations using analytical queries.

## Architecture

```mermaid
flowchart TD
    A[CloudTrail] --> G[Amazon Security Lake]
    B[VPC Flow Logs] --> G
    C[Route 53 Resolver Logs] --> G
    D[Security Hub Findings] --> G
    E[Supported Security Sources] --> G

    G --> H[OCSF Normalization]
    H --> I[Amazon S3]
    I --> J[AWS Glue Data Catalog]
    J --> K[Lake Formation]
    K --> L[Amazon Athena]

    L --> M[Security Analysts]
    L --> N[Investigation Reports]
```

## Implementation

### Step 1: Enable Amazon Security Lake

Select a supported AWS Region.

### Step 2: Configure Security Sources

Enable applicable sources:

- CloudTrail management events.
- VPC Flow Logs.
- Route 53 Resolver query logs.
- Security Hub findings.
- Other supported AWS sources.

### Step 3: Configure Storage

Review:

- Security Lake S3 storage.
- Encryption configuration.
- Data retention.
- Storage lifecycle.
- Rollup Region configuration where required.

### Step 4: Review OCSF

Open Cybersecurity Schema Framework provides a standardized schema for security event representation.

Review normalized event categories and attributes.

### Step 5: Configure Lake Formation Access

Grant an authorized security analyst access to the required Security Lake tables.

### Step 6: Configure Athena

Create a dedicated Athena workgroup.

Configure:

- Encrypted query results.
- Approved result storage.
- Query usage limits where appropriate.

### Step 7: Discover Security Tables

```sql
SHOW DATABASES;
```

```sql
SHOW TABLES IN YOUR_SECURITY_LAKE_DATABASE;
```

Inspect the selected table schema.

```sql
DESCRIBE YOUR_SECURITY_LAKE_DATABASE.YOUR_TABLE;
```

### Step 8: Query Security Events

```sql
SELECT *
FROM YOUR_SECURITY_LAKE_DATABASE.YOUR_TABLE
LIMIT 20;
```

### Step 9: Analyze Security Event Distribution

For an OCSF table containing the applicable fields:

```sql
SELECT
    severity_id,
    COUNT(*) AS event_count
FROM YOUR_SECURITY_LAKE_DATABASE.YOUR_TABLE
GROUP BY severity_id
ORDER BY event_count DESC;
```

### Step 10: Perform Security Investigations

Use the appropriate source tables to investigate:

- Authentication activity.
- API access failures.
- Security findings.
- Network traffic metadata.
- DNS query activity.
- Resource configuration changes where available.

Use partition filters to reduce Athena query costs.

### Step 11: Configure Subscriber Access

Optionally configure a Security Lake subscriber for an approved external security analytics platform.

## Expected Result

Security telemetry is centralized, normalized, and available for controlled analytical investigations.

---

# Project 18 — Enterprise AWS Security Capstone

## Project Overview

Design and implement a complete AWS enterprise security platform integrating organizational governance, network security, identity management, data protection, threat detection, vulnerability management, incident response, compliance, and disaster recovery.

## Enterprise Architecture

```mermaid
flowchart TD
    A[AWS Organizations] --> B[AWS Control Tower]

    B --> C[Security OU]
    B --> D[Infrastructure OU]
    B --> E[Workloads OU]

    C --> F[Security Tooling Account]
    C --> G[Log Archive Account]
    C --> H[Backup Account]

    D --> I[Network Account]
    E --> J[Production Account]
    E --> K[Development Account]

    L[Internet Users] --> M[CloudFront]
    N[AWS WAF] -. Protects .-> M
    M --> O[Application Load Balancer]

    O --> P[Private Application Workloads]
    P --> Q[Encrypted Database]

    J --> O
    I --> R[Transit Gateway]
    R --> S[Network Firewall]

    T[IAM Identity Center] --> J
    T --> K

    U[KMS] -. Encryption .-> Q
    V[Secrets Manager] --> P

    F --> W[GuardDuty]
    F --> X[Security Hub]
    F --> Y[Inspector]
    F --> Z[Macie]
    F --> AA[Config Aggregator]
    F --> AB[Security Lake]

    J --> AC[Organization CloudTrail]
    K --> AC
    AC --> G

    W --> X
    Y --> X
    Z --> X

    X --> AD[EventBridge]
    AD --> AE[SNS]
    AD --> AF[Lambda Response]
    AD --> AG[Systems Manager]

    J --> AH[AWS Backup]
    AH --> H
```

## Business Scenario

An enterprise organization hosts business-critical applications and confidential customer information on AWS.

The organization requires:

- Centralized account governance.
- Secure application infrastructure.
- Controlled administrative access.
- Network segmentation.
- Encryption of sensitive information.
- Centralized threat detection.
- Vulnerability management.
- Automated incident response.
- Continuous compliance monitoring.
- Protected backup and recovery.
- Security audit readiness.

---

## Phase 1 — Security Foundation

Implement:

- AWS Organizations.
- Dedicated organizational units.
- Security Tooling account.
- Log Archive account.
- Network account.
- Workload accounts.
- IAM Identity Center.
- SCPs and RCPs.
- Tag governance.

### Deliverables

- Organization hierarchy.
- Account responsibility matrix.
- Organizational policy documents.
- Access management design.

---

## Phase 2 — Infrastructure Security

Implement:

- Multi-AZ VPC architecture.
- Public and private subnet separation.
- Isolated database subnets.
- Application Load Balancer.
- AWS WAF.
- Transit Gateway where required.
- Centralized Network Firewall where required.
- VPC endpoints.
- Systems Manager administrative access.

### Deliverables

- Network architecture diagram.
- Route table documentation.
- Security group matrix.
- Firewall policy documentation.

---

## Phase 3 — Identity and Access Security

Implement:

- Federated workforce access.
- MFA.
- IAM permission sets.
- Application-specific IAM roles.
- Temporary credentials.
- IAM Access Analyzer.
- Least-privilege policies.
- Separation of administrative duties.

### Deliverables

- Identity architecture.
- IAM permission matrix.
- Access review report.
- External access assessment.

---

## Phase 4 — Data Protection

Implement:

- Customer-managed KMS keys.
- S3 encryption.
- EBS encryption.
- RDS encryption.
- TLS certificates.
- Secrets Manager.
- Secret rotation.
- Macie sensitive data discovery.
- S3 Block Public Access.

### Deliverables

- Encryption architecture.
- KMS key policy documentation.
- Data classification matrix.
- Secrets management design.

---

## Phase 5 — Threat Detection and Monitoring

Implement:

- GuardDuty.
- Security Hub.
- Inspector.
- CloudTrail.
- CloudWatch Logs.
- VPC Flow Logs.
- EventBridge.
- SNS notifications.
- Security Lake where required.

### Deliverables

- Security monitoring architecture.
- Security findings dashboard.
- Log source inventory.
- Security notification workflow.

---

## Phase 6 — Incident Response

Implement:

- Security incident response playbooks.
- GuardDuty finding notifications.
- Approved EC2 isolation automation.
- Evidence collection workflows.
- EBS forensic snapshots.
- Controlled credential revocation procedures.
- Recovery and post-incident reporting.

### Deliverables

- Incident response plan.
- EC2 containment workflow.
- Forensic evidence inventory.
- Sample incident report.

---

## Phase 7 — Compliance and Governance

Implement:

- AWS Config.
- Managed compliance rules.
- Conformance packs.
- Config aggregation.
- Automated compliance notifications.
- Approved remediation workflows.
- AWS Artifact report review.
- Audit Manager where available.
- Well-Architected security review.

### Deliverables

- Compliance dashboard.
- Security control matrix.
- Audit evidence report.
- Remediation documentation.

---

## Phase 8 — Backup and Disaster Recovery

Implement:

- AWS Backup.
- Encrypted backup vaults.
- Approved retention policies.
- Cross-account backup where supported.
- Backup access restrictions.
- Recovery testing.
- RPO and RTO documentation.

### Deliverables

- Backup architecture.
- Backup retention matrix.
- Recovery validation report.
- Disaster recovery plan.

---

## Phase 9 — Security Validation

| Security Scenario | Expected Result |
|---|---|
| Unauthorized AWS API request | Access denied |
| Unauthorized application access | Authentication or authorization failure |
| Public S3 object access | Denied |
| Direct database access from internet | Denied |
| Unrestricted SSH configuration | Detected by compliance controls |
| Unauthorized CloudTrail modification | Denied by applicable SCP |
| High-severity GuardDuty sample finding | Security notification generated |
| Approved EC2 isolation test | Isolation security group applied |
| Vulnerable workload | Inspector finding generated when detected |
| Missing mandatory resource tags | Config noncompliance |
| Disabled S3 Versioning | Approved remediation triggered |
| Unauthorized secret retrieval | Denied |
| External resource access | Restricted by applicable data perimeter |
| Backup recovery test | Dedicated resource successfully restored |
| Security audit assessment | Evidence collected and reviewed |

---

## Phase 10 — Security Documentation

Prepare the following documentation:

```text
Enterprise AWS Security Project/
│
├── README.md
│
├── Architecture/
│   ├── Enterprise-Architecture.md
│   ├── Network-Architecture.md
│   ├── Identity-Architecture.md
│   └── Security-Monitoring-Architecture.md
│
├── IAM/
│   ├── Identity-Policies/
│   ├── Service-Control-Policies/
│   ├── Resource-Control-Policies/
│   └── Role-Configurations/
│
├── Infrastructure/
│   ├── VPC/
│   ├── EC2/
│   ├── RDS/
│   └── Network-Firewall/
│
├── Data-Protection/
│   ├── KMS/
│   ├── Secrets-Manager/
│   └── S3-Security/
│
├── Monitoring/
│   ├── GuardDuty/
│   ├── Security-Hub/
│   ├── Inspector/
│   └── CloudTrail/
│
├── Incident-Response/
│   ├── Lambda/
│   ├── EventBridge/
│   ├── Playbooks/
│   └── Forensics/
│
├── Compliance/
│   ├── Config-Rules/
│   ├── Conformance-Packs/
│   └── Audit-Reports/
│
├── Disaster-Recovery/
│   ├── Backup-Plan.md
│   └── Recovery-Validation.md
│
├── Testing/
│   ├── Security-Test-Cases.md
│   └── Validation-Results.md
│
└── Documentation/
    ├── Risk-Register.md
    ├── Security-Control-Matrix.md
    ├── Incident-Report.md
    └── Resource-Cleanup.md
```

---

## Enterprise Security Control Matrix

| Security Domain | Security Requirement | AWS Implementation |
|---|---|---|
| Governance | Centralized account management | Organizations, Control Tower |
| Identity | Federated workforce access | IAM Identity Center |
| Authorization | Least-privilege permissions | IAM, SCP, RCP |
| Network Security | Network segmentation | VPC, Security Groups |
| Network Inspection | Centralized traffic inspection | Network Firewall |
| Application Security | Application-layer protection | AWS WAF |
| DDoS Protection | Distributed denial-of-service protection | AWS Shield |
| Data Encryption | Encryption at rest | AWS KMS |
| Transport Security | Encryption in transit | ACM, TLS |
| Credential Protection | Centralized secrets | Secrets Manager |
| Threat Detection | Continuous threat monitoring | GuardDuty |
| Vulnerability Management | Workload vulnerability scanning | Inspector |
| Data Discovery | Sensitive data identification | Macie |
| Security Posture | Centralized security findings | Security Hub |
| Audit Logging | API activity monitoring | CloudTrail |
| Compliance | Resource configuration assessment | AWS Config |
| Security Analytics | Centralized telemetry analysis | Security Lake, Athena |
| Incident Response | Automated response workflows | EventBridge, Lambda |
| Operational Security | Patch and configuration management | Systems Manager |
| Audit Evidence | Compliance evidence collection | Audit Manager |
| Disaster Recovery | Protected backup and restoration | AWS Backup |

---

## AWS Certified Security – Specialty Alignment

| Exam Domain | Related Projects |
|---|---|
| Detection | Projects 02, 12, 17, 18 |
| Incident Response | Projects 03, 14, 15, 18 |
| Infrastructure Security | Projects 01, 06, 07, 08, 09, 10, 18 |
| Identity and Access Management | Projects 05, 07, 10, 11, 16, 18 |
| Data Protection | Projects 04, 11, 13, 16, 18 |
| Security Foundations and Governance | Projects 05, 13, 15, 16, 18 |

---

## Recommended Project Execution Order

| Stage | Projects | Focus |
|---|---|---|
| Stage 1 | 01, 02, 08 | Core security architectures |
| Stage 2 | 03, 11, 12, 15 | Security operations and automation |
| Stage 3 | 04, 09, 13, 14 | Workload security and data protection |
| Stage 4 | 05, 06, 07, 10, 16, 17 | Enterprise security architecture |
| Stage 5 | 18 | Integrated enterprise capstone |

---

## Cost Management

AWS security architectures may include resources that incur hourly, request-based, storage-based, or data-processing charges.

| Service | Cost Consideration |
|---|---|
| Amazon EC2 | Instance runtime and storage |
| Amazon RDS | Database runtime, storage and backups |
| NAT Gateway | Hourly and data processing charges |
| Application Load Balancer | Hourly and capacity charges |
| AWS WAF | Web ACL, rules and request charges |
| AWS Network Firewall | Endpoint and data processing charges |
| Transit Gateway | Attachment and data processing charges |
| Amazon EKS | Cluster and compute charges |
| AWS Verified Access | Endpoint and data processing charges |
| AWS Config | Configuration recording and evaluations |
| GuardDuty | Analyzed data and enabled protection plans |
| Inspector | Workload scanning |
| Macie | Sensitive data discovery |
| Security Hub | Applicable security capabilities and usage |
| Security Lake | Data ingestion, normalization and storage |
| AWS Backup | Backup storage, copies and restores |
| AWS KMS | Customer-managed keys and API usage |
| Secrets Manager | Stored secrets and API requests |
| Amazon Athena | Data scanned or configured capacity |

### Cost Optimization Guidelines

- Configure AWS Budgets before deploying resources.
- Use a dedicated sandbox account.
- Complete one project at a time.
- Reuse compatible security services across projects.
- Avoid unnecessary Multi-AZ deployments in temporary labs.
- Restrict AWS Config recording to required resource types.
- Limit Macie discovery jobs to dedicated test buckets.
- Configure CloudWatch log retention.
- Limit Athena queries using partitions.
- Delete unused NAT Gateways and load balancers.
- Delete dedicated EKS clusters after validation.
- Remove Network Firewall endpoints and Transit Gateway attachments.
- Review enabled security service protection plans.
- Do not assume that every service is covered by the AWS Free Tier.

---

## Resource Cleanup

| Resource | Cleanup Action |
|---|---|
| EC2 | Terminate dedicated instances |
| EBS | Delete unused volumes and snapshots |
| RDS | Delete dedicated databases and unwanted snapshots |
| ECS | Delete services, tasks and clusters |
| EKS | Delete workloads, node groups and clusters |
| ECR | Delete dedicated images and repositories |
| VPC | Remove dependent resources and delete dedicated VPCs |
| NAT Gateway | Delete and release unused Elastic IP addresses |
| Transit Gateway | Delete dedicated attachments and gateways |
| Network Firewall | Delete dedicated firewall resources |
| Load Balancer | Delete load balancers and target groups |
| AWS WAF | Remove associations and delete Web ACLs |
| Verified Access | Delete dedicated endpoints and associated resources |
| API Gateway | Delete dedicated APIs |
| Lambda | Delete dedicated functions |
| DynamoDB | Delete dedicated tables |
| Cognito | Delete dedicated user pools |
| S3 | Remove objects, versions and dedicated buckets |
| KMS | Schedule deletion only after dependency review |
| Secrets Manager | Remove unused lab secrets |
| AWS Config | Remove dedicated rules and recording configurations |
| GuardDuty | Disable dedicated lab configurations where appropriate |
| Inspector | Disable unused lab scanning configurations |
| Macie | Remove lab jobs and unused configurations |
| Security Hub | Remove lab-only security configurations |
| Security Lake | Follow the official source and data lake cleanup procedure |
| AWS Backup | Remove eligible recovery points and lab backup plans |
| EventBridge | Remove dedicated rules and targets |
| SNS | Delete dedicated topics and subscriptions |
| CloudWatch | Delete unnecessary lab log groups |
| IAM | Remove dedicated roles and policies |
| Organizations | Remove lab policies and accounts through approved procedures |

> [!CAUTION]
> Never delete production security logs, protected backup recovery points, forensic evidence, shared IAM roles, or organization-wide security configurations as part of lab cleanup.

---

## Enterprise AWS Security Best Practices

- Design security using defense-in-depth principles.
- Use dedicated AWS accounts for workload isolation.
- Implement centralized security governance.
- Use federated access and temporary credentials.
- Enforce least-privilege permissions.
- Avoid long-lived access keys.
- Restrict public resource exposure.
- Encrypt sensitive information at rest and in transit.
- Use centralized secrets management.
- Implement network segmentation.
- Protect internet-facing applications using AWS WAF.
- Enable centralized threat detection.
- Continuously evaluate workload vulnerabilities.
- Maintain protected audit logs.
- Implement automated compliance monitoring.
- Validate security automation before production deployment.
- Preserve forensic evidence during security investigations.
- Maintain protected and tested backup environments.
- Perform regular security architecture reviews.
- Document security controls and operational procedures.
- Continuously improve security based on findings and incidents.

---

## References

- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [AWS Security Documentation](https://docs.aws.amazon.com/security/)
- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [AWS Security Workshops](https://workshops.aws/)
- [AWS Organizations](https://docs.aws.amazon.com/organizations/)
- [AWS Control Tower](https://docs.aws.amazon.com/controltower/)
- [AWS IAM](https://docs.aws.amazon.com/iam/)
- [AWS Network Firewall](https://docs.aws.amazon.com/network-firewall/)
- [AWS Verified Access](https://docs.aws.amazon.com/verified-access/)
- [AWS WAF](https://docs.aws.amazon.com/waf/)
- [Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/)
- [AWS Security Hub](https://docs.aws.amazon.com/securityhub/)
- [Amazon Inspector](https://docs.aws.amazon.com/inspector/)
- [Amazon Macie](https://docs.aws.amazon.com/macie/)
- [AWS CloudTrail](https://docs.aws.amazon.com/cloudtrail/)
- [AWS Config](https://docs.aws.amazon.com/config/)
- [AWS KMS](https://docs.aws.amazon.com/kms/)
- [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/)
- [Amazon EKS Best Practices](https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html)
- [Amazon ECS](https://docs.aws.amazon.com/ecs/)
- [AWS Backup](https://docs.aws.amazon.com/aws-backup/)
- [Amazon Security Lake](https://docs.aws.amazon.com/security-lake/)
- [AWS Lake Formation](https://docs.aws.amazon.com/lake-formation/)
- [AWS Security Incident Response Guide](https://docs.aws.amazon.com/security-ir/latest/userguide/what-is-incident-response.html)
- [AWS Certified Security Specialty SCS-C03](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03.html)
- [AWS Pricing Calculator](https://calculator.aws/)

---

<div align="center">

[← Previous: Security Foundations and Governance](../Security%20Foundations%20and%20Governance/README.md) |
[Main Curriculum](../README.md)

**AWS Cloud Security — Zero to Hero**

</div>
