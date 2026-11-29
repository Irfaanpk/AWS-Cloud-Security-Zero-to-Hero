# Security Foundations and Governance

## Overview

Security foundations and governance focus on establishing consistent security controls, organizational policies, compliance requirements, risk management practices, and centralized security operations across AWS environments.

AWS provides governance and compliance services that help organizations manage multiple accounts, enforce security standards, automate compliance assessments, maintain audit readiness, and implement enterprise-grade cloud security architectures.

---

## AWS Services Covered

| Service | Purpose |
|---|---|
| AWS Organizations | Centralized multi-account management |
| AWS Control Tower | Automated landing zone and account governance |
| AWS Config | Resource configuration tracking and compliance evaluation |
| AWS Artifact | Compliance reports and agreements |
| AWS Audit Manager | Automated audit evidence collection |
| AWS Security Hub | Centralized security posture management |
| AWS CloudTrail | API activity monitoring and auditing |
| AWS Trusted Advisor | Security, operational and cost recommendations |
| AWS Service Catalog | Governed resource provisioning |
| AWS Systems Manager | Operational governance and compliance |
| AWS Resource Access Manager | Controlled cross-account resource sharing |
| AWS IAM Access Analyzer | Access analysis and permission validation |
| AWS Firewall Manager | Centralized security policy management |
| Amazon EventBridge | Event-driven compliance automation |
| Amazon SNS | Security and compliance notifications |
| AWS Lambda | Automated governance and remediation |

---

## 1. Cloud Security Governance

### Overview

Cloud security governance is the framework of policies, processes, responsibilities, and technical controls used to manage security across cloud environments.

### Governance Objectives

- Establish organizational security standards.
- Enforce consistent security configurations.
- Manage cloud security risks.
- Maintain regulatory compliance.
- Define ownership and accountability.
- Prevent unauthorized resource deployment.
- Centralize security monitoring.
- Automate compliance assessments.
- Maintain audit evidence.
- Support continuous security improvement.

### Governance Components

| Component | Purpose |
|---|---|
| Security Policies | Define organizational security requirements |
| Security Standards | Establish mandatory technical configurations |
| Security Procedures | Define operational implementation processes |
| Risk Management | Identify and manage security risks |
| Compliance Management | Evaluate regulatory and organizational requirements |
| Access Governance | Control identities and permissions |
| Resource Governance | Manage resource deployment and configuration |
| Audit Management | Collect and maintain security evidence |

---

## 2. Governance, Risk and Compliance (GRC)

Governance, Risk and Compliance is an integrated approach to managing organizational security, business risks, and regulatory obligations.

| Component | Description | AWS Implementation |
|---|---|---|
| Governance | Establish policies and organizational controls | Organizations, Control Tower |
| Risk | Identify, assess and mitigate security risks | Security Hub, GuardDuty, Inspector |
| Compliance | Evaluate adherence to standards and regulations | Config, Audit Manager, Artifact |

### GRC Architecture

```mermaid
flowchart TD
    A[Governance Risk and Compliance] --> B[Governance]
    A --> C[Risk Management]
    A --> D[Compliance]

    B --> E[AWS Organizations]
    B --> F[AWS Control Tower]

    C --> G[AWS Security Hub]
    C --> H[Amazon GuardDuty]
    C --> I[Amazon Inspector]

    D --> J[AWS Config]
    D --> K[AWS Audit Manager]
    D --> L[AWS Artifact]
```

---

## 3. AWS Well-Architected Framework

### Overview

The AWS Well-Architected Framework provides architectural best practices for designing and operating secure, reliable, efficient, cost-effective, and sustainable cloud workloads.

### Six Pillars

| Pillar | Purpose |
|---|---|
| Operational Excellence | Improve operational processes and workload management |
| Security | Protect information, systems and assets |
| Reliability | Maintain workload availability and recovery |
| Performance Efficiency | Optimize computing resource utilization |
| Cost Optimization | Eliminate unnecessary expenditure |
| Sustainability | Minimize environmental impact |

### AWS Well-Architected Security Pillar

The Security Pillar focuses on protecting workloads through security design principles, technical controls, monitoring, and operational processes.

### Security Design Principles

- Implement a strong identity foundation.
- Maintain traceability.
- Apply security at all layers.
- Automate security best practices.
- Protect data in transit and at rest.
- Keep people away from data.
- Prepare for security events.

### Security Pillar Focus Areas

| Focus Area | AWS Services and Controls |
|---|---|
| Security Foundations | Organizations, Control Tower |
| Identity and Access Management | IAM, IAM Identity Center, STS |
| Detection | GuardDuty, CloudTrail, Security Hub |
| Infrastructure Protection | VPC, WAF, Shield, Network Firewall |
| Data Protection | KMS, Macie, Secrets Manager |
| Incident Response | EventBridge, Lambda, Systems Manager |
| Application Security | Secure development and deployment controls |

---

### Lab 01 — Perform an AWS Well-Architected Security Review

#### Step 1: Open AWS Well-Architected Tool

Navigate to:

```text
AWS Well-Architected Tool → Workloads → Define workload
```

#### Step 2: Configure the Workload

| Setting | Value |
|---|---|
| Workload Name | SecurityGovernanceLab |
| Environment | Pre-production |
| Description | AWS security architecture assessment |
| Region | ap-south-1 |

#### Step 3: Select the AWS Well-Architected Framework Lens

Create the workload using the standard AWS Well-Architected Framework lens.

#### Step 4: Start the Security Review

Select the Security Pillar.

Review questions related to:

- Identity management.
- Permissions management.
- Threat detection.
- Infrastructure protection.
- Data protection.
- Incident response.
- Application security.

#### Step 5: Record Implemented Controls

Select the practices that are actually implemented in the test workload.

#### Step 6: Review the Improvement Plan

Identify:

- High-risk issues.
- Medium-risk issues.
- Recommended improvements.
- Missing security controls.

#### Step 7: Save a Milestone

Create a milestone to record the current security assessment.

#### Expected Result

The workload is evaluated against AWS security best practices, and security improvement opportunities are documented.

---

## 4. AWS Organizations

### Overview

AWS Organizations provides centralized management and governance of multiple AWS accounts.

It enables organizations to establish account hierarchies, apply organizational policies, consolidate billing, and centrally manage supported AWS services.

### AWS Organizations Components

| Component | Purpose |
|---|---|
| Organization | Collection of centrally managed AWS accounts |
| Management Account | Manages the organization |
| Member Account | Account belonging to the organization |
| Root | Top-level organizational container |
| Organizational Unit | Logical grouping of AWS accounts |
| Service Control Policy | Defines maximum available permissions |
| Resource Control Policy | Defines permission boundaries for supported resources |
| Tag Policy | Standardizes resource tagging |
| Backup Policy | Centrally manages supported backup configurations |
| Trusted Access | Enables supported AWS service integrations |
| Delegated Administrator | Delegates supported service administration |

### Enterprise Organization Architecture

```mermaid
flowchart TD
    A[Organization Root] --> B[Management Account]
    A --> C[Security OU]
    A --> D[Infrastructure OU]
    A --> E[Workloads OU]
    A --> F[Sandbox OU]
    A --> G[Suspended OU]

    C --> H[Security Tooling Account]
    C --> I[Log Archive Account]

    D --> J[Network Account]
    D --> K[Shared Services Account]

    E --> L[Production OU]
    E --> M[Non-Production OU]

    L --> N[Production Account]
    M --> O[Development Account]
    M --> P[Testing Account]

    F --> Q[Sandbox Account]
```

### Multi-Account Security Benefits

- Isolation between workloads.
- Reduced security blast radius.
- Separation of production and development environments.
- Centralized billing and governance.
- Independent security boundaries.
- Centralized logging.
- Delegated security administration.
- Consistent organizational policies.

---

### Lab 02 — Create an AWS Organization

#### Step 1: Open AWS Organizations

Navigate to:

```text
AWS Organizations → Create organization
```

#### Step 2: Enable All Features

Ensure the organization supports all features.

#### Step 3: Create Organizational Units

Create the following OUs:

```text
Security
Infrastructure
Workloads
Sandbox
```

#### Step 4: Create or Invite a Member Account

Use a dedicated AWS test account.

Do not move production accounts into experimental OUs.

#### Step 5: Move the Member Account

Move the test account into the Sandbox OU.

#### Step 6: Verify the Organization

```bash
aws organizations describe-organization
```

```bash
aws organizations list-roots
```

```bash
aws organizations list-accounts
```

```bash
aws organizations list-organizational-units-for-parent \
    --parent-id YOUR_ROOT_ID
```

#### Expected Result

An AWS organization is established with separate organizational units and a dedicated member account.

---

## 5. Service Control Policies (SCPs)

### Overview

Service Control Policies establish maximum available permissions for applicable IAM principals within AWS Organizations member accounts.

SCPs do not directly grant permissions.

Actual access requires authorization through applicable IAM or resource-based policies.

### SCP Characteristics

- Can be attached to the organization root.
- Can be attached to organizational units.
- Can be attached directly to member accounts.
- Inherited through the organizational hierarchy.
- Apply to member account root users.
- Do not restrict principals in the management account.
- Do not restrict service-linked roles.
- Explicit deny overrides applicable allow permissions.

### SCP Permission Evaluation

```mermaid
flowchart TD
    A[AWS API Request] --> B{Explicit Deny?}
    B -->|Yes| C[Access Denied]
    B -->|No| D{Within SCP Permission Boundary?}
    D -->|No| C
    D -->|Yes| E{Authorized by Applicable Policies?}
    E -->|No| C
    E -->|Yes| F[Access Allowed]
```

### IAM Policy vs SCP

| Feature | IAM Policy | SCP |
|---|---|---|
| Purpose | Identity authorization | Organizational permission boundary |
| Grants Permissions | Yes | No |
| Applied To | IAM identities | Root, OU or member account |
| Scope | Identity or account resources | Organization member accounts |
| Management Account Restriction | Applicable IAM policies | Not supported |
| Explicit Deny | Supported | Supported |

---

### Lab 03 — Restrict AWS Resource Deployment by Region

#### Step 1: Enable SCPs

Navigate to:

```text
AWS Organizations → Policies → Service control policies
```

Enable the policy type if required.

#### Step 2: Create an SCP

Name:

```text
RestrictEC2DeploymentRegions
```

#### Step 3: Configure the Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RestrictEC2Regions",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "ap-south-1",
            "ap-south-2"
          ]
        }
      }
    }
  ]
}
```

#### Step 4: Attach the SCP

Attach the policy to the Sandbox OU.

#### Step 5: Test an Approved Region

Using an authorized identity in the member account, attempt to launch an EC2 instance in Mumbai.

#### Step 6: Test a Restricted Region

Attempt to launch an EC2 instance in another Region.

Expected result:

```text
UnauthorizedOperation
```

#### Expected Result

EC2 instance creation is restricted to the approved AWS Regions.

> This example restricts EC2 instance creation only. A comprehensive regional restriction policy must account for global services and other regional API operations.

---

### Lab 04 — Prevent CloudTrail Logging Modifications

#### Step 1: Create an SCP

Name:

```text
ProtectCloudTrailLogging
```

#### Step 2: Configure the Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectCloudTrail",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail",
        "cloudtrail:PutEventSelectors"
      ],
      "Resource": "*"
    }
  ]
}
```

#### Step 3: Attach the Policy

Attach the SCP to the Sandbox OU.

#### Step 4: Verify the Policy

```bash
aws organizations list-policies-for-target \
    --target-id YOUR_OU_ID \
    --filter SERVICE_CONTROL_POLICY
```

#### Step 5: Test the Restriction

Using an authorized member account test identity, attempt to stop a dedicated lab trail.

```bash
aws cloudtrail stop-logging \
    --name SecurityGovernanceLabTrail
```

Expected result:

```text
AccessDeniedException
```

#### Expected Result

Applicable member account principals cannot stop or modify the protected CloudTrail configuration.

---

### Lab 05 — Prevent IAM User Access Key Creation

#### Step 1: Create an SCP

Name:

```text
RestrictIAMAccessKeys
```

#### Step 2: Configure the Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAccessKeyCreation",
      "Effect": "Deny",
      "Action": "iam:CreateAccessKey",
      "Resource": "*"
    }
  ]
}
```

#### Step 3: Attach the SCP

Attach it to the Sandbox OU.

#### Step 4: Test the Restriction

Using a member account identity with otherwise sufficient IAM permissions, attempt to create an access key for a dedicated test IAM user.

#### Expected Result

The SCP prevents new IAM access keys from being created by applicable member account principals.

> Existing access keys are not automatically disabled or deleted by this policy.

---

## 6. Resource Control Policies (RCPs)

### Overview

Resource Control Policies are organizational policies that establish maximum available permissions for supported AWS resources within member accounts.

Unlike SCPs, which restrict applicable principals, RCPs focus on access to supported resources.

### SCP vs RCP

| Feature | SCP | RCP |
|---|---|---|
| Primary Focus | IAM principals | Supported AWS resources |
| Permission Boundary | Principal-centric | Resource-centric |
| Grants Permissions | No | No |
| External Principal Restrictions | Limited by principal scope | Supported for applicable resource access |
| Organization Integration | Yes | Yes |

### Common Use Cases

- Restrict access from external AWS accounts.
- Protect sensitive S3 resources.
- Establish organization-wide resource boundaries.
- Reduce unintended external access.
- Enforce data perimeter requirements.

### Resource Data Perimeter

```mermaid
flowchart LR
    A[Internal Organization Principal] --> B[Resource Control Policy]
    C[External Principal] --> B
    B --> D{Approved Access?}
    D -->|Yes| E[Protected AWS Resource]
    D -->|No| F[Access Denied]
```

---

### Lab 06 — Restrict External Access to S3 Resources

#### Step 1: Enable Resource Control Policies

Navigate to:

```text
AWS Organizations → Policies → Resource control policies
```

#### Step 2: Create an RCP

Name:

```text
RestrictExternalS3Access
```

#### Step 3: Configure the Policy

Replace `o-EXAMPLEORGID` with your organization ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RestrictExternalS3Principals",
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

#### Step 4: Attach the Policy

Attach the RCP to the Sandbox OU only.

#### Step 5: Verify Internal Access

Use an authorized principal belonging to the organization.

#### Step 6: Verify External Access

Use an authorized test principal outside the organization that would otherwise have access to the test object.

#### Expected Result

The RCP denies applicable external principals from retrieving protected S3 objects.

> Evaluate service integrations, external partners and required exceptions before applying resource perimeter policies to production environments.

---

## 7. AWS Organizations Tag Policies

### Overview

Tag policies help standardize resource tags across AWS accounts.

Tags support resource identification, cost allocation, access control, ownership tracking, and governance.

### Recommended Enterprise Tags

| Tag Key | Example Value |
|---|---|
| Environment | Production |
| Application | PaymentService |
| Owner | PlatformTeam |
| CostCenter | Engineering |
| DataClassification | Confidential |
| ManagedBy | Terraform |
| BusinessUnit | Finance |
| BackupRequired | True |

### Tag Governance Benefits

- Consistent resource identification.
- Improved cost allocation.
- Attribute-based access control.
- Automated backup selection.
- Security ownership tracking.
- Compliance reporting.

---

### Lab 07 — Configure an Organization Tag Policy

#### Step 1: Enable Tag Policies

Navigate to:

```text
AWS Organizations → Policies → Tag policies
```

#### Step 2: Create a Tag Policy

Name:

```text
EnterpriseEnvironmentTagPolicy
```

#### Step 3: Configure the Policy

```json
{
  "tags": {
    "Environment": {
      "tag_key": {
        "@@assign": "Environment"
      },
      "tag_value": {
        "@@assign": [
          "Production",
          "Development",
          "Testing",
          "Sandbox"
        ]
      },
      "enforced_for": {
        "@@assign": [
          "ec2:instance"
        ]
      }
    }
  }
}
```

#### Step 4: Attach the Policy

Attach it to the Sandbox OU.

#### Step 5: Review Tag Compliance

Use AWS Resource Groups Tagging API or the Tag Editor compliance reporting capabilities.

#### Step 6: Test a Noncompliant Tag

Attempt to assign an unsupported Environment value to a supported test resource.

#### Expected Result

Supported resource tagging operations follow the configured organizational tag standard.

> Tag policies do not universally require resources to have tags. Use additional controls such as SCPs or AWS Config rules to enforce mandatory tagging.

---

## 8. AWS Control Tower

### Overview

AWS Control Tower simplifies the deployment and governance of secure multi-account AWS environments through an automated landing zone.

### AWS Control Tower Components

| Component | Purpose |
|---|---|
| Landing Zone | Governed multi-account AWS environment |
| Account Factory | Standardized AWS account provisioning |
| Organizational Units | Logical grouping of accounts |
| Controls | Governance and compliance guardrails |
| Audit Account | Centralized security and audit access |
| Log Archive Account | Centralized log storage |
| Home Region | Primary Control Tower management Region |
| Governed Regions | Regions included in landing zone governance |

### AWS Control Tower Architecture

```mermaid
flowchart TD
    A[AWS Control Tower] --> B[AWS Organizations]
    B --> C[Management Account]
    B --> D[Security OU]
    B --> E[Workloads OU]

    D --> F[Audit Account]
    D --> G[Log Archive Account]

    E --> H[Production Account]
    E --> I[Development Account]

    A --> J[Account Factory]
    A --> K[Governance Controls]

    K --> L[Preventive Controls]
    K --> M[Detective Controls]
    K --> N[Proactive Controls]

    H --> G
    I --> G
```

### Control Types

| Control Type | Description | Implementation |
|---|---|---|
| Preventive | Prevents prohibited actions | SCPs and RCPs |
| Detective | Detects noncompliant configurations | AWS Config rules |
| Proactive | Evaluates supported resources before provisioning | CloudFormation Hooks |

### Control Guidance Categories

| Category | Description |
|---|---|
| Mandatory | Required landing zone controls |
| Strongly Recommended | Important security and governance controls |
| Elective | Additional organization-specific controls |

---

### Lab 08 — Configure an AWS Control Tower Landing Zone

#### Prerequisites

- Dedicated AWS organization.
- Authorized management account access.
- Unique email addresses for shared accounts where required.
- Supported AWS home Region.
- Sufficient budget for underlying services.

#### Step 1: Open AWS Control Tower

Navigate to:

```text
AWS Control Tower → Set up landing zone
```

#### Step 2: Select the Home Region

Choose a supported Region.

#### Step 3: Configure Governed Regions

Select the Regions that require governance.

#### Step 4: Configure Shared Accounts

Configure the Audit and Log Archive accounts according to the landing zone requirements.

#### Step 5: Configure Logging

Review:

- Organization-level CloudTrail configuration.
- AWS Config recording.
- Centralized log storage.
- Log retention.
- Encryption configuration.

#### Step 6: Deploy the Landing Zone

Review the configuration and initiate deployment.

#### Step 7: Verify Landing Zone Status

Wait until deployment completes successfully.

#### Expected Result

A governed multi-account landing zone is established with centralized security and logging capabilities.

> This is an optional advanced lab. AWS Control Tower does not have an additional service charge, but its underlying services and resources may incur recurring costs.

---

### Lab 09 — Enable an AWS Control Tower Control

#### Step 1: Open the Controls Library

Navigate to:

```text
AWS Control Tower → Controls library
```

#### Step 2: Select a Security Control

Choose an available control related to:

- S3 public access protection.
- EBS encryption.
- CloudTrail protection.
- Root account security.
- Restricted resource configurations.

#### Step 3: Select the Target OU

Choose a registered Sandbox OU.

#### Step 4: Enable the Control

Review dependencies and enable the control.

#### Step 5: Monitor Deployment

Wait for the control status to become enabled.

#### Step 6: Review Compliance

Inspect the control status and applicable resource compliance information.

#### Expected Result

The selected security control is centrally applied to the governed organizational unit.

---

## 9. AWS Control Tower Account Factory

### Overview

Account Factory enables standardized provisioning of AWS accounts within a governed landing zone.

### Account Provisioning Workflow

```mermaid
flowchart LR
    A[Account Request] --> B[Account Factory]
    B --> C[AWS Organizations]
    C --> D[New AWS Account]
    D --> E[Organizational Unit]
    E --> F[Governance Controls]
    F --> G[Centralized Logging]
    G --> H[Account Ready]
```

### Account Factory Benefits

- Standardized account provisioning.
- Automatic governance configuration.
- Consistent security controls.
- Reduced manual configuration.
- Centralized account lifecycle management.

### Account Factory for Terraform (AFT)

Account Factory for Terraform provides a Terraform-based account provisioning and customization workflow for AWS Control Tower environments.

### AFT Capabilities

- Git-based account requests.
- Terraform-driven account customization.
- Standardized security configurations.
- Automated account provisioning.
- Global and account-specific customizations.

---

### Lab 10 — Provision a Governed AWS Account

#### Step 1: Open Account Factory

Navigate to the account provisioning capabilities in AWS Control Tower.

#### Step 2: Configure Account Information

| Setting | Value |
|---|---|
| Account Name | SecuritySandbox |
| Account Email | Unique test account email |
| Organizational Unit | Sandbox |
| Account Owner | Authorized lab administrator |

#### Step 3: Submit the Account Request

Review the account information and initiate provisioning.

#### Step 4: Verify Account Enrollment

Review the new account in AWS Control Tower and AWS Organizations.

#### Step 5: Verify Governance Controls

Confirm that applicable organizational policies and landing zone controls are inherited.

#### Expected Result

A new AWS account is provisioned using standardized governance configurations.

---

## 10. AWS Config

### Overview

AWS Config continuously records supported AWS resource configurations and evaluates them against defined compliance requirements.

### AWS Config Components

| Component | Purpose |
|---|---|
| Configuration Recorder | Records supported resource configurations |
| Delivery Channel | Delivers configuration information |
| Configuration Item | Represents a resource configuration at a point in time |
| Configuration History | Records resource configuration changes |
| Configuration Snapshot | Collection of recorded resource configurations |
| Config Rule | Evaluates resource compliance |
| Conformance Pack | Collection of compliance rules and remediation actions |
| Aggregator | Centralizes multi-account and multi-Region information |
| Remediation Action | Corrects supported noncompliant configurations |

### AWS Config Architecture

```mermaid
flowchart TD
    A[AWS Resources] --> B[Configuration Recorder]
    B --> C[Configuration History]
    B --> D[Configuration Snapshot]
    B --> E[AWS Config Rules]

    E --> F{Compliance Evaluation}
    F -->|Compliant| G[Compliant Resource]
    F -->|Noncompliant| H[Noncompliant Resource]

    H --> I[EventBridge]
    H --> J[Systems Manager Automation]

    I --> K[SNS Notification]
    J --> L[Remediation]

    C --> M[S3 Configuration Storage]
    D --> M
```

### AWS Config vs AWS CloudTrail

| Feature | AWS Config | AWS CloudTrail |
|---|---|---|
| Primary Purpose | Resource configuration and compliance | API activity auditing |
| Tracks | Resource configuration state | API requests and events |
| Compliance Evaluation | Yes | Not directly |
| Configuration History | Yes | API event history |
| Identity Information | Limited configuration context | Detailed caller identity |
| Automated Remediation | Supported | Through integrations |

---

### Lab 11 — Enable AWS Config

#### Step 1: Open AWS Config

Navigate to:

```text
AWS Config → Get started
```

#### Step 2: Configure Resource Recording

Select the resource types required for the lab.

Examples:

- EC2 instances.
- Security groups.
- EBS volumes.
- S3 buckets.

#### Step 3: Configure the IAM Role

Use the supported service-linked role or an appropriately authorized Config role.

#### Step 4: Configure the Delivery Channel

Select or create a private S3 bucket for configuration information.

#### Step 5: Enable Recording

Complete the configuration.

#### Step 6: Verify Recorder Status

```bash
aws configservice describe-configuration-recorders
```

```bash
aws configservice describe-configuration-recorder-status
```

```bash
aws configservice describe-delivery-channels
```

#### Expected Result

AWS Config records the selected AWS resource configurations.

---

## 11. AWS Config Managed Rules

### Overview

AWS Config managed rules provide predefined compliance evaluations for common AWS security requirements.

### Important Security Rules

| Managed Rule | Purpose |
|---|---|
| restricted-ssh | Detects unrestricted SSH access |
| restricted-common-ports | Detects unrestricted access to specified ports |
| encrypted-volumes | Evaluates attached EBS volume encryption |
| rds-storage-encrypted | Evaluates RDS storage encryption |
| s3-bucket-public-read-prohibited | Evaluates public S3 read access |
| s3-bucket-public-write-prohibited | Evaluates public S3 write access |
| s3-bucket-ssl-requests-only | Evaluates secure S3 transport |
| s3-bucket-versioning-enabled | Evaluates S3 Versioning |
| root-account-mfa-enabled | Evaluates root account MFA |
| iam-user-mfa-enabled | Evaluates IAM user MFA |
| iam-password-policy | Evaluates IAM password requirements |
| cloudtrail-enabled | Evaluates CloudTrail availability |
| required-tags | Evaluates required resource tags |
| ec2-imdsv2-check | Evaluates EC2 IMDSv2 requirements |
| cmk-backing-key-rotation-enabled | Evaluates applicable KMS key rotation |

### Compliance States

| State | Description |
|---|---|
| COMPLIANT | Resource satisfies the rule |
| NON_COMPLIANT | Resource violates the rule |
| NOT_APPLICABLE | Rule does not apply to the resource |
| INSUFFICIENT_DATA | Insufficient information for evaluation |

---

### Lab 12 — Detect Unrestricted SSH Access

#### Step 1: Create a Dedicated Security Group

Create a test security group without attaching it to an instance.

#### Step 2: Add an Inbound Rule

| Setting | Value |
|---|---|
| Protocol | TCP |
| Port | 22 |
| Source | 0.0.0.0/0 |

#### Step 3: Add an AWS Config Rule

Navigate to:

```text
AWS Config → Rules → Add rule
```

Select:

```text
restricted-ssh
```

#### Step 4: Evaluate Compliance

Wait for the test security group to become noncompliant.

#### Step 5: Review Resource Details

Inspect:

- Resource ID.
- Rule name.
- Compliance status.
- Configuration timeline.

#### Step 6: Remediate the Security Group

Remove the unrestricted SSH rule or replace it with an approved source.

#### Step 7: Verify Compliance

Wait for the next applicable evaluation.

#### Expected Result

AWS Config detects unrestricted SSH access and updates the compliance status after remediation.

---

### Lab 13 — Detect Unencrypted EBS Volumes

#### Step 1: Add the Managed Rule

```text
encrypted-volumes
```

#### Step 2: Identify a Test Volume

Use an existing dedicated unencrypted EBS volume attached to a test instance, if available.

Do not disable account-wide encryption controls merely to create a noncompliant resource.

#### Step 3: Evaluate Compliance

Review the rule results.

#### Step 4: Review Noncompliant Resources

Identify applicable unencrypted volumes.

#### Step 5: Remediate the Volume

Create an encrypted snapshot copy and restore it to an encrypted volume.

#### Step 6: Verify Compliance

Attach the encrypted replacement volume where appropriate and verify the resource evaluation.

#### Expected Result

AWS Config identifies applicable unencrypted EBS volumes and tracks compliance after remediation.

---

### Lab 14 — Enforce Resource Tag Compliance

#### Step 1: Add a Managed Rule

Select:

```text
required-tags
```

#### Step 2: Configure Rule Parameters

```text
tag1Key: Environment
tag2Key: Owner
tag3Key: CostCenter
```

#### Step 3: Configure Resource Scope

Select supported test resource types.

#### Step 4: Create a Test Resource

Create a resource without the required tags.

#### Step 5: Review Compliance

Identify the noncompliant resource.

#### Step 6: Add the Required Tags

```text
Environment = Sandbox
Owner = SecurityTeam
CostCenter = Training
```

#### Step 7: Verify Compliance

Wait for reevaluation.

#### Expected Result

AWS Config detects missing mandatory tags and reports compliance after the required tags are added.

---

## 12. AWS Config Custom Rules

### Overview

Custom rules allow organizations to evaluate security requirements that are not fully addressed by predefined managed rules.

### Custom Rule Types

| Type | Description |
|---|---|
| Custom Lambda Rule | Uses AWS Lambda to evaluate custom compliance logic |
| Custom Policy Rule | Uses CloudFormation Guard policy language |

### Custom Rule Use Cases

- Organization-specific tagging standards.
- Approved EC2 instance configurations.
- Custom network restrictions.
- Application-specific security requirements.
- Approved resource naming conventions.
- Custom encryption requirements.

---

### Lab 15 — Create a Custom Config Rule Using Guard

#### Step 1: Open AWS Config

Navigate to:

```text
AWS Config → Rules → Add rule
```

#### Step 2: Select Custom Policy Rule

Configure:

```text
Rule Name: require-ec2-imdsv2
```

#### Step 3: Configure the Resource Scope

```text
AWS::EC2::Instance
```

#### Step 4: Configure the Guard Policy

```text
rule require_imdsv2 when
    resourceType == "AWS::EC2::Instance" {
        configuration.metadataOptions.httpTokens == "required"
}
```

#### Step 5: Configure Evaluation

Select configuration change evaluation.

#### Step 6: Create the Rule

Save the configuration.

#### Step 7: Review Compliance

Evaluate dedicated EC2 instances with recorded metadata options.

#### Step 8: Remediate a Noncompliant Instance

```bash
aws ec2 modify-instance-metadata-options \
    --instance-id YOUR_INSTANCE_ID \
    --http-tokens required \
    --http-endpoint enabled
```

#### Expected Result

The custom rule evaluates whether supported EC2 instances require IMDSv2.

---

## 13. AWS Config Remediation

### Overview

AWS Config remediation enables organizations to correct supported noncompliant resource configurations using AWS Systems Manager Automation.

### Remediation Types

| Type | Description |
|---|---|
| Manual Remediation | Administrator initiates the corrective action |
| Automatic Remediation | Config initiates configured corrective actions automatically |

### Remediation Architecture

```mermaid
flowchart TD
    A[Resource Configuration Change] --> B[AWS Config]
    B --> C[Compliance Rule]
    C --> D{Compliant?}

    D -->|Yes| E[No Action]
    D -->|No| F[Remediation Configuration]

    F --> G[Systems Manager Automation]
    G --> H[Automation IAM Role]
    H --> I[Correct Resource Configuration]
    I --> J[Config Reevaluation]
```

---

### Lab 16 — Remediate S3 Versioning Compliance

#### Step 1: Create a Test S3 Bucket

Keep Block Public Access enabled.

Leave versioning disabled.

#### Step 2: Add a Config Rule

```text
s3-bucket-versioning-enabled
```

#### Step 3: Verify Noncompliance

Wait for the bucket to be evaluated.

#### Step 4: Configure Remediation

Select the available Systems Manager Automation document:

```text
AWS-ConfigureS3BucketVersioning
```

#### Step 5: Configure Parameters

Provide:

- Resource ID as the bucket name.
- Versioning state as Enabled.
- An authorized Automation execution role.

#### Step 6: Select Manual Remediation

Initiate remediation against the dedicated test bucket.

#### Step 7: Verify Versioning

```bash
aws s3api get-bucket-versioning \
    --bucket YOUR_BUCKET_NAME
```

Expected output:

```json
{
  "Status": "Enabled"
}
```

#### Step 8: Review Compliance

Wait for the next applicable evaluation.

#### Expected Result

AWS Systems Manager Automation enables S3 Versioning and the resource becomes compliant.

> Validate remediation actions manually before enabling automatic remediation in production environments.

---

## 14. AWS Config Conformance Packs

### Overview

A conformance pack is a collection of AWS Config rules and optional remediation actions deployed as a single compliance package.

### Conformance Pack Benefits

- Standardized compliance requirements.
- Consistent multi-account governance.
- Reusable security configurations.
- Centralized compliance evaluation.
- Simplified compliance deployment.
- Infrastructure-as-code-based governance.

### Common Use Cases

- Operational security baselines.
- PCI DSS control assessments.
- NIST-aligned security assessments.
- CIS-aligned configuration assessments.
- Organization-specific security requirements.

---

### Lab 17 — Deploy a Security Conformance Pack

#### Step 1: Create a YAML Template

Create `security-conformance-pack.yaml`.

```yaml
Resources:
  RestrictedSSH:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: governance-restricted-ssh
      Source:
        Owner: AWS
        SourceIdentifier: INCOMING_SSH_DISABLED

  EncryptedVolumes:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: governance-encrypted-volumes
      Source:
        Owner: AWS
        SourceIdentifier: ENCRYPTED_VOLUMES

  S3PublicReadProhibited:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: governance-s3-public-read-prohibited
      Source:
        Owner: AWS
        SourceIdentifier: S3_BUCKET_PUBLIC_READ_PROHIBITED

  S3Versioning:
    Type: AWS::Config::ConfigRule
    Properties:
      ConfigRuleName: governance-s3-versioning
      Source:
        Owner: AWS
        SourceIdentifier: S3_BUCKET_VERSIONING_ENABLED
```

#### Step 2: Deploy the Conformance Pack

```bash
aws configservice put-conformance-pack \
    --conformance-pack-name SecurityGovernancePack \
    --template-body file://security-conformance-pack.yaml
```

#### Step 3: Verify Deployment

```bash
aws configservice describe-conformance-packs
```

```bash
aws configservice describe-conformance-pack-status
```

#### Step 4: Review Compliance

```bash
aws configservice describe-conformance-pack-compliance \
    --conformance-pack-name SecurityGovernancePack
```

#### Expected Result

Multiple security compliance rules are deployed and evaluated as a single conformance pack.

---

## 15. AWS Config Aggregators

### Overview

AWS Config aggregators collect configuration and compliance information from multiple AWS accounts and Regions into a centralized view.

Aggregators do not automatically enable Config recording in source accounts.

### Aggregator Types

| Type | Description |
|---|---|
| Individual Account Aggregator | Collects data from authorized accounts |
| Organization Aggregator | Collects data from AWS Organizations member accounts |

### Centralized Compliance Architecture

```mermaid
flowchart TD
    subgraph Production Account
        A[AWS Resources] --> B[AWS Config]
    end

    subgraph Development Account
        C[AWS Resources] --> D[AWS Config]
    end

    subgraph Testing Account
        E[AWS Resources] --> F[AWS Config]
    end

    B --> G[Central Config Aggregator]
    D --> G
    F --> G

    G --> H[Compliance Dashboard]
    G --> I[Security Administrators]
    G --> J[Advanced Queries]
```

---

### Lab 18 — Configure a Centralized Config Aggregator

#### Step 1: Enable Config Recording

Ensure AWS Config is enabled in the selected source accounts and Regions.

#### Step 2: Open the Aggregator Configuration

Navigate to:

```text
AWS Config → Aggregators → Create aggregator
```

#### Step 3: Configure the Aggregator

```text
Aggregator Name: SecurityComplianceAggregator
```

#### Step 4: Select Source Accounts

Choose authorized individual accounts or the organization.

Configure the required aggregation permissions.

#### Step 5: Select Regions

Select the required AWS Regions.

#### Step 6: Verify Aggregation

```bash
aws configservice describe-configuration-aggregators
```

#### Step 7: Review Compliance

Inspect centralized resource inventory and compliance results.

#### Expected Result

Resource configuration and compliance information is available through a centralized AWS Config aggregator.

---

## 16. AWS Config Advanced Queries

### Overview

AWS Config Advanced Queries provides SQL-like queries for supported recorded resource configuration data.

### Common Use Cases

- Resource inventory.
- Encryption configuration assessment.
- Security configuration analysis.
- Multi-account resource discovery.
- Resource tagging analysis.
- Compliance investigations.

---

### Lab 19 — Query AWS Resource Inventory

#### Step 1: Open Advanced Queries

Navigate to:

```text
AWS Config → Advanced queries
```

#### Step 2: Query EC2 Instances

```sql
SELECT
    accountId,
    awsRegion,
    resourceId,
    resourceType
WHERE
    resourceType = 'AWS::EC2::Instance'
```

#### Step 3: Query S3 Buckets

```sql
SELECT
    accountId,
    awsRegion,
    resourceId,
    resourceName
WHERE
    resourceType = 'AWS::S3::Bucket'
```

#### Step 4: Identify Unencrypted EBS Volumes

```sql
SELECT
    accountId,
    awsRegion,
    resourceId,
    configuration.encrypted
WHERE
    resourceType = 'AWS::EC2::Volume'
    AND configuration.encrypted = false
```

#### Step 5: Identify Publicly Accessible RDS Instances

```sql
SELECT
    accountId,
    awsRegion,
    resourceId,
    configuration.publiclyAccessible
WHERE
    resourceType = 'AWS::RDS::DBInstance'
    AND configuration.publiclyAccessible = true
```

#### Step 6: Query Using AWS CLI

```bash
aws configservice select-resource-config \
    --expression "SELECT resourceId, resourceType WHERE resourceType = 'AWS::EC2::Instance'"
```

#### Expected Result

Recorded AWS resource configurations can be queried for inventory and security assessment purposes.

---

## 17. AWS Artifact

### Overview

AWS Artifact provides on-demand access to AWS compliance reports, certifications, and applicable agreements.

### AWS Artifact Components

| Component | Purpose |
|---|---|
| Artifact Reports | Access AWS compliance documentation |
| Artifact Agreements | Review and manage applicable agreements |

### Compliance Documentation Examples

- SOC reports.
- ISO certifications.
- PCI DSS documentation.
- Compliance attestations.
- Independent security assessment reports.
- Applicable regulatory agreements.

### AWS Artifact Use Cases

- Vendor security assessments.
- Regulatory compliance reviews.
- Internal security audits.
- Third-party risk assessments.
- Customer assurance requirements.
- Procurement security reviews.

### AWS Artifact vs AWS Audit Manager

| Feature | AWS Artifact | AWS Audit Manager |
|---|---|---|
| Purpose | AWS compliance documentation | Customer workload audit evidence |
| Evidence Source | AWS compliance reports | AWS resources and supported evidence sources |
| Continuous Assessment | No | Supported |
| Custom Frameworks | No | Yes |
| Audit Evidence Collection | AWS-provided reports | Automated and manual evidence |

---

### Lab 20 — Access AWS Compliance Reports

#### Step 1: Open AWS Artifact

Navigate to:

```text
AWS Artifact → Reports
```

#### Step 2: Review Available Reports

Search for:

- SOC reports.
- ISO 27001 certification.
- PCI DSS documentation.

#### Step 3: Review Access Requirements

Review any applicable terms and confidentiality requirements.

#### Step 4: Download an Authorized Report

Select an available report relevant to the compliance assessment.

#### Step 5: Review Artifact Agreements

Navigate to:

```text
AWS Artifact → Agreements
```

Review available agreements without accepting legal terms unless explicitly authorized.

#### Expected Result

AWS compliance documentation is accessible for authorized security and audit assessments.

---

## 18. AWS Audit Manager

### Overview

AWS Audit Manager helps organizations collect and organize evidence for security, risk, and compliance assessments.

### AWS Audit Manager Components

| Component | Purpose |
|---|---|
| Framework | Collection of audit controls |
| Control | Individual compliance requirement |
| Control Set | Logical grouping of controls |
| Assessment | Evaluation against a selected framework |
| Evidence | Information supporting a control assessment |
| Assessment Report | Organized audit evidence output |
| Audit Owner | Authorized assessment administrator |
| Delegate | Individual assigned specific assessment responsibilities |

### Evidence Sources

- AWS CloudTrail.
- AWS Config.
- AWS Security Hub.
- Supported AWS API calls.
- Manually uploaded evidence.

### Audit Manager Architecture

```mermaid
flowchart TD
    A[AWS Environment] --> B[AWS CloudTrail]
    A --> C[AWS Config]
    A --> D[AWS Security Hub]
    A --> E[AWS API Evidence]

    B --> F[AWS Audit Manager]
    C --> F
    D --> F
    E --> F

    G[Manual Evidence] --> F

    F --> H[Assessment Framework]
    H --> I[Compliance Controls]
    I --> J[Evidence Review]
    J --> K[Assessment Report]
```

---

### Lab 21 — Create a Security Compliance Assessment

#### Step 1: Open AWS Audit Manager

Navigate to:

```text
AWS Audit Manager → Get started
```

#### Step 2: Configure the Service

Review:

- Service permissions.
- Evidence encryption.
- Assessment report destination.
- Supported account configuration.

#### Step 3: Create an Assessment

```text
Assessment Name: AWS-Security-Governance-Assessment
```

#### Step 4: Select a Framework

Choose an available security or compliance framework relevant to the lab.

#### Step 5: Configure Assessment Scope

Select the supported AWS accounts and applicable services.

#### Step 6: Configure Audit Owners

Select an authorized assessment owner.

#### Step 7: Start the Assessment

Allow Audit Manager to collect evidence.

#### Step 8: Review Evidence

Inspect collected evidence for selected controls.

#### Step 9: Generate an Assessment Report

Select relevant evidence and generate the report.

#### Expected Result

AWS Audit Manager collects and organizes evidence for the selected security assessment.

> Audit Manager assessments assist compliance activities but do not independently certify an organization as compliant.

---

## 19. AWS Audit Manager Custom Frameworks

### Overview

Custom frameworks allow organizations to create assessments based on internal security standards, regulatory requirements, and organization-specific controls.

### Example Custom Security Framework

| Control | Requirement |
|---|---|
| Identity Security | MFA enabled for applicable identities |
| Storage Security | Sensitive data encrypted at rest |
| Network Security | No unrestricted administrative access |
| Logging | Centralized CloudTrail logging |
| Backup Security | Critical workloads protected by backups |
| Resource Governance | Mandatory ownership and environment tags |

---

### Lab 22 — Create a Custom Audit Framework

#### Step 1: Open Framework Library

Navigate to:

```text
AWS Audit Manager → Framework library
```

#### Step 2: Create a Custom Framework

```text
Framework Name: Enterprise-AWS-Security-Baseline
```

#### Step 3: Create a Control Set

```text
Control Set: Infrastructure Security
```

#### Step 4: Add Relevant Controls

Include available standard or custom controls related to:

- EBS encryption.
- S3 public access.
- CloudTrail logging.
- Security group restrictions.
- IAM security.

#### Step 5: Configure Evidence Sources

Select supported automated evidence sources or manual evidence requirements.

#### Step 6: Save the Framework

Review and create the custom framework.

#### Step 7: Create an Assessment

Use the custom framework to create a dedicated test assessment.

#### Expected Result

An organization-specific audit framework is available for reusable security assessments.

---

## 20. AWS Security Hub and Centralized Security Posture Management

### Overview

AWS Security Hub provides centralized security findings, security posture assessments, and security control evaluations.

### Governance Capabilities

- Centralized security findings.
- Security standards and controls.
- Compliance status evaluation.
- Multi-account security administration.
- Cross-Region finding aggregation.
- Integration with AWS security services.
- Security finding prioritization.
- Automated response integrations.

### Security Standards

Examples include:

- AWS Foundational Security Best Practices.
- CIS AWS Foundations Benchmark.
- PCI DSS-related security standards.
- Other supported security frameworks.

### Security Hub Governance Architecture

```mermaid
flowchart TD
    A[Member AWS Accounts] --> B[Amazon GuardDuty]
    A --> C[Amazon Inspector]
    A --> D[Amazon Macie]
    A --> E[AWS Config]

    B --> F[Security Hub]
    C --> F
    D --> F
    E --> F

    F --> G[Central Security Account]
    G --> H[Security Findings]
    G --> I[Security Standards]
    G --> J[Compliance Dashboard]

    H --> K[EventBridge]
    K --> L[Security Notifications]
    K --> M[Automated Response]
```

---

### Lab 23 — Enable a Security Standard

#### Step 1: Open AWS Security Hub

Enable the applicable security posture management capabilities.

#### Step 2: Configure Security Standards

Select:

```text
AWS Foundational Security Best Practices
```

#### Step 3: Review AWS Config Dependencies

Ensure required resource types are recorded where applicable.

#### Step 4: Wait for Security Evaluations

Allow initial security control evaluations to complete.

#### Step 5: Review Failed Controls

Inspect:

- Control ID.
- Severity.
- Compliance status.
- Affected resources.
- Remediation recommendations.

#### Step 6: Remediate a Dedicated Test Resource

Select a safe noncompliant lab resource.

#### Step 7: Verify Updated Status

Wait for the next applicable security control evaluation.

#### Expected Result

AWS Security Hub evaluates the environment against the selected security standard.

---

## 21. Delegated Security Administration

### Overview

Delegated administration allows supported AWS services to be centrally managed from a designated member account instead of performing all security administration from the organization management account.

### Supported Security Service Examples

| Service | Centralized Administration Purpose |
|---|---|
| Amazon GuardDuty | Organization-wide threat detection |
| AWS Security Hub | Centralized security posture management |
| Amazon Inspector | Vulnerability management |
| Amazon Macie | Sensitive data discovery |
| AWS Config | Centralized configuration governance |
| AWS Audit Manager | Organization-level audit management |
| AWS Firewall Manager | Centralized security policies |
| IAM Access Analyzer | Organization-wide access analysis |

### Benefits

- Separation of administrative responsibilities.
- Reduced management account usage.
- Centralized security visibility.
- Consistent security configurations.
- Improved operational accountability.

---

### Lab 24 — Configure Delegated Security Administration

#### Step 1: Identify the Security Account

Use a dedicated member account.

```text
SecurityToolingAccount
```

#### Step 2: Enable Trusted Access

Use the selected security service's supported organization integration workflow.

#### Step 3: Register the Delegated Administrator

For GuardDuty:

```bash
aws guardduty enable-organization-admin-account \
    --admin-account-id YOUR_SECURITY_ACCOUNT_ID \
    --region ap-south-1
```

Run the command from the authorized organization management account.

#### Step 4: Verify the Administrator

```bash
aws guardduty list-organization-admin-accounts \
    --region ap-south-1
```

#### Step 5: Access the Security Account

Sign in using the authorized delegated administrator role.

#### Step 6: Review Organization Configuration

Configure member account monitoring according to the lab requirements.

#### Expected Result

The designated security account can centrally administer the selected AWS security service.

---

## 22. Centralized Logging and Audit Governance

### Overview

Centralized logging collects security and operational logs from multiple AWS accounts into a dedicated logging environment.

### Recommended Log Sources

| Log Source | Purpose |
|---|---|
| AWS CloudTrail | API activity auditing |
| AWS Config | Configuration history |
| VPC Flow Logs | Network traffic metadata |
| Route 53 Resolver Query Logs | DNS activity monitoring |
| AWS WAF Logs | Web request security analysis |
| Elastic Load Balancing Logs | Application traffic visibility |
| CloudFront Logs | Edge request visibility |
| S3 Access Logs | Supported storage access records |
| CloudWatch Logs | Application and system logs |

### Centralized Logging Architecture

```mermaid
flowchart TD
    subgraph Workload Accounts
        A[Production Account]
        B[Development Account]
        C[Testing Account]
    end

    A --> D[Organization CloudTrail]
    B --> D
    C --> D

    A --> E[Configuration and Network Logs]
    B --> E
    C --> E

    subgraph Log Archive Account
        D --> F[Central S3 Log Bucket]
        E --> F
        G[AWS KMS] --> F
        F --> H[Retention and Lifecycle]
        F --> I[Log Integrity Protection]
    end

    F --> J[Security Analysis]
    J --> K[Security Operations Team]
```

### Logging Security Requirements

- Dedicated log archive account.
- Restricted log bucket policies.
- Encryption at rest.
- Secure transport.
- Log file integrity validation where supported.
- Controlled retention.
- Separation of log administration and analysis.
- Monitoring of logging configuration changes.

---

### Lab 25 — Create an Organization CloudTrail Trail

#### Step 1: Open CloudTrail

Sign in to the organization management account or an appropriately authorized delegated administrator account.

#### Step 2: Create a Trail

```text
Trail Name: OrganizationSecurityTrail
```

#### Step 3: Enable Organization Trail

Select the organization-wide trail option.

#### Step 4: Configure Multi-Region Logging

Enable multi-Region logging.

#### Step 5: Configure Log Storage

Select a private S3 log bucket with the required organization trail bucket policy.

#### Step 6: Configure Encryption

Use an appropriately authorized KMS key where required.

#### Step 7: Enable Log File Validation

Enable CloudTrail log file integrity validation.

#### Step 8: Configure Management Events

Enable required read and write management events.

#### Step 9: Verify Trail Status

```bash
aws cloudtrail describe-trails \
    --include-shadow-trails
```

```bash
aws cloudtrail get-trail-status \
    --name OrganizationSecurityTrail
```

#### Expected Result

Supported AWS management activity across organization accounts is delivered to the centralized logging destination.

---

## 23. AWS CloudTrail Log File Integrity Validation

### Overview

CloudTrail log file integrity validation uses cryptographic digest files and digital signatures to help detect modification or deletion of delivered CloudTrail log files.

### Validation Workflow

```mermaid
flowchart LR
    A[CloudTrail Events] --> B[Log Files]
    B --> C[Digest Files]
    C --> D[Digital Signature]
    D --> E[Central S3 Bucket]
    E --> F[Integrity Validation]
```

---

### Lab 26 — Validate CloudTrail Log Integrity

#### Step 1: Enable Log File Validation

```bash
aws cloudtrail update-trail \
    --name SecurityGovernanceLabTrail \
    --enable-log-file-validation
```

#### Step 2: Generate Test Activity

Perform harmless AWS API operations.

#### Step 3: Wait for Digest Delivery

CloudTrail delivers digest files periodically.

#### Step 4: Validate Logs

Use a start time covering a period for which digest files have been delivered.

```bash
aws cloudtrail validate-logs \
    --trail-arn YOUR_TRAIL_ARN \
    --start-time YOUR_START_TIME_UTC \
    --region ap-south-1
```

#### Step 5: Review Validation Results

Review:

- Valid digest files.
- Valid log files.
- Missing files.
- Invalid files.

#### Expected Result

CloudTrail log integrity can be validated using the delivered digest files.

> Enabling log file validation does not itself prevent log modification or automatically perform continuous validation.

---

## 24. AWS Trusted Advisor

### Overview

AWS Trusted Advisor evaluates supported AWS resources and provides recommendations for improving cloud environments.

### Recommendation Categories

| Category | Purpose |
|---|---|
| Security | Identify potential security weaknesses |
| Cost Optimization | Identify unnecessary expenditure |
| Performance | Improve resource performance |
| Fault Tolerance | Improve workload resilience |
| Service Limits | Monitor service quota utilization |
| Operational Excellence | Improve operational practices |

### Security Recommendation Examples

- Unrestricted administrative ports.
- Root account MFA.
- IAM security configurations.
- S3 permission risks.
- Other supported security checks.

---

### Lab 27 — Perform a Trusted Advisor Security Assessment

#### Step 1: Open AWS Trusted Advisor

Navigate to:

```text
AWS Trusted Advisor → Recommendations
```

#### Step 2: Select Security

Review available security recommendations.

#### Step 3: Inspect Findings

Identify:

- Affected resources.
- Recommendation status.
- Security risks.
- Suggested remediation.

#### Step 4: Remediate a Test Finding

Apply the recommended security configuration to a dedicated lab resource.

#### Step 5: Refresh or Review the Check

Wait for the recommendation status to update.

#### Expected Result

Available Trusted Advisor security recommendations are reviewed and applicable risks are addressed.

> Available checks and refresh capabilities depend on the AWS Support plan.

---

## 25. AWS Service Catalog

### Overview

AWS Service Catalog enables organizations to provide approved and standardized infrastructure products to authorized users.

### Service Catalog Components

| Component | Purpose |
|---|---|
| Portfolio | Collection of approved products |
| Product | Governed infrastructure definition |
| Provisioning Artifact | Version of a product template |
| Launch Constraint | Controls the role used for provisioning |
| Template Constraint | Restricts supported template parameters |
| TagOption | Standardized product tagging |
| Provisioned Product | Deployed product instance |

### Governed Provisioning Architecture

```mermaid
flowchart TD
    A[Platform Engineering Team] --> B[Approved Infrastructure Template]
    B --> C[AWS Service Catalog Product]
    C --> D[Portfolio]
    D --> E[Authorized User]
    E --> F[Launch Constraint]
    F --> G[CloudFormation]
    G --> H[Approved AWS Resources]
```

---

### Lab 28 — Create an Approved S3 Product

#### Step 1: Create a CloudFormation Template

Create `secure-s3.yaml`.

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: Governed private S3 bucket

Resources:
  SecureBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256

      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true

      OwnershipControls:
        Rules:
          - ObjectOwnership: BucketOwnerEnforced

      VersioningConfiguration:
        Status: Enabled

      Tags:
        - Key: Environment
          Value: Sandbox
        - Key: ManagedBy
          Value: ServiceCatalog

Outputs:
  BucketName:
    Value: !Ref SecureBucket
```

#### Step 2: Open AWS Service Catalog

Navigate to:

```text
AWS Service Catalog → Administration
```

#### Step 3: Create a Portfolio

```text
Portfolio Name: ApprovedSecurityProducts
```

#### Step 4: Create a Product

```text
Product Name: SecureS3Bucket
```

Upload the CloudFormation template.

#### Step 5: Associate the Product

Add the product to the portfolio.

#### Step 6: Configure Access

Grant portfolio access to an authorized test role.

#### Step 7: Configure a Launch Constraint

Use an approved provisioning role with the required CloudFormation and S3 permissions.

#### Step 8: Launch the Product

Using the authorized identity, provision the approved S3 product.

#### Step 9: Verify the Resource

Review:

- Bucket encryption.
- Block Public Access.
- Versioning.
- Object Ownership.
- Mandatory tags.

#### Expected Result

Authorized users can provision a standardized S3 bucket using an approved infrastructure template.

---

## 26. AWS Resource Access Manager

### Overview

AWS Resource Access Manager (AWS RAM) enables controlled sharing of supported AWS resources across accounts and organizational boundaries.

### Supported Resource Examples

- VPC subnets.
- Transit gateways.
- Route 53 Resolver rules.
- AWS Network Firewall resources where supported.
- License configurations.
- Other supported AWS resources.

### Governance Benefits

- Centralized infrastructure ownership.
- Reduced resource duplication.
- Controlled cross-account sharing.
- Standardized networking architectures.
- Separation of resource ownership and consumption.

---

### Lab 29 — Share a VPC Subnet Across Accounts

#### Prerequisites

- AWS organization.
- Two dedicated AWS accounts.
- Supported non-default VPC subnet.
- AWS RAM organization sharing enabled.

#### Step 1: Open AWS RAM

Navigate to:

```text
AWS Resource Access Manager → Settings
```

#### Step 2: Enable Organization Sharing

Use the authorized management account workflow.

#### Step 3: Create a Resource Share

```text
Resource Share Name: SharedInfrastructureSubnet
```

#### Step 4: Select the Subnet

Choose a dedicated test subnet.

#### Step 5: Configure Principals

Select the authorized member account.

#### Step 6: Create the Resource Share

Review the supported resource permissions.

#### Step 7: Verify the Share

```bash
aws ram get-resource-shares \
    --resource-owner SELF
```

#### Step 8: Verify Member Account Access

Sign in to the authorized participant account and review the shared subnet.

#### Expected Result

The participant account can use the shared subnet according to supported resource sharing permissions.

---

## 27. AWS Systems Manager Compliance

### Overview

AWS Systems Manager provides operational governance capabilities for supported managed nodes and workloads.

### Governance Capabilities

- Patch compliance.
- State Manager associations.
- Inventory collection.
- Automation.
- Operational issue management.
- Configuration enforcement.
- Centralized managed node administration.

### Systems Manager Governance Components

| Component | Purpose |
|---|---|
| Patch Manager | Patch assessment and installation |
| State Manager | Maintains desired node configurations |
| Inventory | Collects managed node information |
| Automation | Executes operational workflows |
| Compliance | Reports supported compliance information |
| OpsCenter | Centralizes operational issues |

---

### Lab 30 — Evaluate EC2 Patch Compliance

#### Step 1: Create a Managed EC2 Instance

Configure:

- Supported operating system.
- Systems Manager Agent.
- Required instance role.
- Network access to Systems Manager endpoints.

#### Step 2: Verify Managed Node Registration

```bash
aws ssm describe-instance-information
```

#### Step 3: Run a Patch Scan

```bash
aws ssm send-command \
    --instance-ids YOUR_INSTANCE_ID \
    --document-name AWS-RunPatchBaseline \
    --parameters '{"Operation":["Scan"]}'
```

#### Step 4: Review Command Execution

```bash
aws ssm list-command-invocations \
    --command-id YOUR_COMMAND_ID \
    --details
```

#### Step 5: Review Patch Compliance

```bash
aws ssm describe-instance-patch-states \
    --instance-ids YOUR_INSTANCE_ID
```

#### Step 6: Review Missing Patches

```bash
aws ssm describe-instance-patches \
    --instance-id YOUR_INSTANCE_ID
```

#### Expected Result

Systems Manager evaluates the managed node against the applicable patch baseline and reports patch compliance.

---

## 28. AWS IAM Access Analyzer for Governance

### Overview

IAM Access Analyzer helps organizations identify unintended access, validate IAM policies, and analyze permissions.

### Governance Use Cases

- Identify supported resources shared externally.
- Review unintended cross-account access.
- Validate IAM policies.
- Identify unused access through supported analyzers.
- Generate policies based on observed access activity.
- Review access before resource policy deployment.

### Analyzer Categories

| Analyzer | Purpose |
|---|---|
| External Access | Identifies supported resource access outside the trust zone |
| Unused Access | Identifies supported unused permissions and identities |
| Internal Access | Analyzes supported access within the configured scope |

---

### Lab 31 — Configure an Organization Access Analyzer

#### Step 1: Open IAM Access Analyzer

Navigate to:

```text
IAM → Access Analyzer
```

#### Step 2: Create an Analyzer

```text
Analyzer Name: OrganizationExternalAccessAnalyzer
```

#### Step 3: Select the Analyzer Type

Select external access analysis.

#### Step 4: Configure the Trust Zone

Select the organization using an authorized management or delegated administrator account.

#### Step 5: Review Findings

Inspect:

- Resource ARN.
- External principal.
- Access permissions.
- Finding status.
- Access conditions.

#### Step 6: Remediate Unintended Access

Review and correct the affected resource policy where appropriate.

#### Expected Result

Supported unintended external access is identified relative to the organization trust zone.

---

### Lab 32 — Validate an IAM Policy

#### Step 1: Create a Test Policy

Create `test-policy.json`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    }
  ]
}
```

#### Step 2: Validate the Policy

```bash
aws accessanalyzer validate-policy \
    --policy-document file://test-policy.json \
    --policy-type IDENTITY_POLICY
```

#### Step 3: Review Findings

Review any returned:

- Errors.
- Security warnings.
- General warnings.
- Suggestions.

#### Step 4: Refine the Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/reports/*"
    }
  ]
}
```

#### Step 5: Validate Again

Repeat the validation command.

#### Expected Result

IAM policy validation is used to identify supported policy issues and improve permission design.

> A policy with no validation findings is not necessarily least privilege. Review the permissions against actual application requirements.

---

## 29. AWS Firewall Manager

### Overview

AWS Firewall Manager enables centralized configuration and management of supported network and application security policies across AWS Organizations accounts.

### Supported Policy Categories

- AWS WAF.
- AWS Shield Advanced.
- VPC security groups.
- AWS Network Firewall.
- Route 53 Resolver DNS Firewall.
- Other supported firewall integrations.

### Firewall Manager Architecture

```mermaid
flowchart TD
    A[AWS Organizations] --> B[Firewall Manager Administrator]
    B --> C[Central Security Policies]

    C --> D[AWS WAF Policy]
    C --> E[Security Group Policy]
    C --> F[Network Firewall Policy]
    C --> G[DNS Firewall Policy]

    D --> H[Production Account]
    E --> H
    F --> I[Development Account]
    G --> J[Testing Account]
```

### Governance Benefits

- Consistent firewall configurations.
- Centralized policy enforcement.
- Automatic resource discovery.
- Organization-wide security visibility.
- Reduced configuration drift.
- Centralized compliance monitoring.

### Deployment Workflow

1. Configure AWS Organizations.
2. Designate a Firewall Manager administrator.
3. Enable required AWS Config recording.
4. Create a centralized security policy.
5. Define account and resource scope.
6. Configure remediation behavior.
7. Review policy compliance.

> Firewall Manager deployment is covered conceptually because Firewall Manager policies and underlying firewall resources can incur significant recurring charges.

---

## 30. Automated Governance Using EventBridge and SNS

### Overview

AWS governance services can generate events when resources become noncompliant.

Amazon EventBridge can route these events to notification and remediation services.

### Automated Governance Architecture

```mermaid
flowchart TD
    A[AWS Resource] --> B[AWS Config]
    B --> C[Compliance Evaluation]
    C --> D[Noncompliant Resource]
    D --> E[Amazon EventBridge]

    E --> F[Amazon SNS]
    E --> G[AWS Lambda]
    E --> H[Systems Manager Automation]

    F --> I[Security Team]
    G --> J[Approved Remediation]
    H --> J
    J --> K[Compliance Reevaluation]
```

---

### Lab 33 — Send Compliance Violation Notifications

#### Step 1: Create an SNS Topic

```text
Topic Name: SecurityComplianceAlerts
```

#### Step 2: Configure Email Subscription

Subscribe an authorized email address and confirm the subscription.

#### Step 3: Create an EventBridge Rule

```text
Rule Name: ConfigNonComplianceNotification
```

#### Step 4: Configure the Event Pattern

```json
{
  "source": [
    "aws.config"
  ],
  "detail-type": [
    "Config Rules Compliance Change"
  ],
  "detail": {
    "newEvaluationResult": {
      "complianceType": [
        "NON_COMPLIANT"
      ]
    }
  }
}
```

#### Step 5: Configure the Target

Select the SNS topic.

Ensure the SNS topic policy permits EventBridge publishing.

#### Step 6: Generate a Compliance Violation

Create a dedicated noncompliant resource covered by an active Config rule.

For example, create a test resource without required tags.

#### Step 7: Review Notifications

Wait for the compliance change event and review the email notification.

#### Expected Result

New AWS Config noncompliance events generate security notifications.

---

## 31. Automated Security Remediation Using Lambda

### Overview

AWS Lambda can implement organization-specific security remediation workflows in response to supported governance events.

### Common Remediation Use Cases

- Enable S3 Block Public Access.
- Apply required resource tags.
- Notify resource owners.
- Restore approved security configurations.
- Create operational security tickets.
- Trigger approved investigation workflows.

---

### Lab 34 — Automatically Enable S3 Block Public Access

#### Step 1: Create a Dedicated S3 Test Bucket

Use a private bucket with no sensitive data.

#### Step 2: Create a Lambda Execution Role

Configure Lambda trust permissions and basic CloudWatch logging permissions.

Add the following policy for the dedicated test bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetBucketPublicAccessBlock",
        "s3:PutBucketPublicAccessBlock"
      ],
      "Resource": "arn:aws:s3:::YOUR_TEST_BUCKET_NAME"
    }
  ]
}
```

#### Step 3: Create a Lambda Function

```text
Function Name: RemediateS3PublicAccess
Runtime: Supported Python runtime
```

#### Step 4: Configure an Environment Variable

```text
APPROVED_BUCKET = YOUR_TEST_BUCKET_NAME
```

#### Step 5: Add the Lambda Code

```python
import boto3
import os

s3 = boto3.client("s3")


def lambda_handler(event, context):

    detail = event.get("detail", {})

    if detail.get("configRuleName") != \
            "s3-bucket-level-public-access-prohibited":
        return {"status": "ignored-rule"}

    evaluation = detail.get(
        "newEvaluationResult", {}
    )

    if evaluation.get("complianceType") != "NON_COMPLIANT":
        return {"status": "ignored-compliance"}

    bucket_name = detail.get("resourceId")

    if bucket_name != os.environ["APPROVED_BUCKET"]:
        return {"status": "ignored-resource"}

    s3.put_public_access_block(
        Bucket=bucket_name,
        PublicAccessBlockConfiguration={
            "BlockPublicAcls": True,
            "IgnorePublicAcls": True,
            "BlockPublicPolicy": True,
            "RestrictPublicBuckets": True
        }
    )

    return {
        "status": "remediated",
        "bucket": bucket_name
    }
```

#### Step 6: Configure an AWS Config Rule

```text
s3-bucket-level-public-access-prohibited
```

Use the same Config rule name expected by the Lambda function.

#### Step 7: Configure an EventBridge Rule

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
      "s3-bucket-level-public-access-prohibited"
    ],
    "newEvaluationResult": {
      "complianceType": [
        "NON_COMPLIANT"
      ]
    }
  }
}
```

#### Step 8: Configure Lambda as the Target

Ensure EventBridge has permission to invoke the function.

#### Step 9: Test the Function

Use a synthetic Lambda test event.

```json
{
  "detail": {
    "configRuleName": "s3-bucket-level-public-access-prohibited",
    "resourceId": "YOUR_TEST_BUCKET_NAME",
    "newEvaluationResult": {
      "complianceType": "NON_COMPLIANT"
    }
  }
}
```

#### Step 10: Verify the Configuration

```bash
aws s3api get-public-access-block \
    --bucket YOUR_TEST_BUCKET_NAME
```

#### Expected Result

The Lambda function enables all four bucket-level Block Public Access settings for the approved test bucket.

> The synthetic test verifies the remediation function. End-to-end EventBridge delivery must be validated separately using an actual applicable Config compliance change.

---

## 32. Cloud Security Risk Management

### Overview

Cloud security risk management identifies, evaluates, prioritizes, and addresses risks affecting cloud workloads and business operations.

### Risk Management Lifecycle

```mermaid
flowchart LR
    A[Identify Assets] --> B[Identify Threats]
    B --> C[Identify Vulnerabilities]
    C --> D[Assess Risk]
    D --> E[Select Treatment]
    E --> F[Implement Controls]
    F --> G[Monitor Risk]
    G --> A
```

### Risk Assessment Formula

A simplified qualitative risk model is:

```text
Risk Score = Likelihood × Impact
```

### Risk Rating Example

| Likelihood | Impact | Risk Score | Classification |
|---|---|---|---|
| 1 | 2 | 2 | Low |
| 2 | 3 | 6 | Medium |
| 3 | 4 | 12 | High |
| 5 | 5 | 25 | Critical |

The scoring thresholds should be defined according to organizational risk requirements.

### Risk Treatment Methods

| Method | Description |
|---|---|
| Risk Avoidance | Eliminate the activity creating the risk |
| Risk Mitigation | Implement controls to reduce the risk |
| Risk Transfer | Transfer selected financial or operational risk |
| Risk Acceptance | Formally accept the remaining risk |

### Example AWS Risk Register

| Risk | Impact | Mitigation | AWS Service |
|---|---|---|---|
| Public S3 exposure | Data leakage | Block Public Access | S3, Config |
| Compromised credentials | Unauthorized access | MFA and temporary credentials | IAM, STS |
| Unencrypted storage | Confidentiality loss | Storage encryption | KMS |
| Missing security logs | Reduced investigation capability | Centralized logging | CloudTrail |
| Unpatched EC2 instances | Vulnerability exploitation | Patch management | Inspector, Systems Manager |
| Backup deletion | Data loss | Immutable backups | AWS Backup |
| Excessive permissions | Privilege abuse | Least-privilege access | IAM Access Analyzer |
| Unauthorized network access | Workload compromise | Network filtering | VPC, Network Firewall |

---

## 33. Security Policies and Compliance Frameworks

### Overview

Security policies establish organizational requirements for protecting cloud infrastructure, applications, identities, and data.

### Common Enterprise Security Policies

| Policy | Purpose |
|---|---|
| Identity and Access Policy | Defines authentication and authorization requirements |
| Data Classification Policy | Defines information sensitivity levels |
| Encryption Policy | Defines encryption requirements |
| Network Security Policy | Defines approved connectivity and filtering |
| Logging Policy | Defines audit and monitoring requirements |
| Incident Response Policy | Defines security incident procedures |
| Backup Policy | Defines backup and recovery requirements |
| Vulnerability Management Policy | Defines vulnerability assessment and remediation |
| Resource Tagging Policy | Defines mandatory resource metadata |
| Third-Party Access Policy | Defines external access requirements |

### Common Compliance Frameworks

| Framework | Purpose |
|---|---|
| ISO 27001 | Information security management systems |
| SOC 2 | Trust services criteria and assurance reporting |
| PCI DSS | Payment card data security |
| HIPAA | Applicable healthcare information protection |
| GDPR | Personal data protection and privacy |
| NIST CSF | Cybersecurity risk management |
| NIST SP 800-53 | Security and privacy controls |
| CIS Benchmarks | Secure configuration recommendations |
| CSA CCM | Cloud security control framework |

### AWS Compliance Control Mapping

| Requirement | AWS Implementation |
|---|---|
| Access Management | IAM, IAM Identity Center |
| Authentication | MFA, federation |
| Encryption | AWS KMS, ACM |
| Security Monitoring | GuardDuty, Security Hub |
| Configuration Compliance | AWS Config |
| Audit Logging | AWS CloudTrail |
| Evidence Collection | AWS Audit Manager |
| Compliance Documentation | AWS Artifact |
| Backup and Recovery | AWS Backup |
| Organizational Governance | Organizations, Control Tower |

> Using AWS security services does not automatically make a workload compliant. Customers remain responsible for applicable workload controls, processes, evidence, and regulatory obligations.

---

## 34. Preventive, Detective and Corrective Controls

### Security Control Categories

| Control | Purpose | AWS Examples |
|---|---|---|
| Preventive | Prevents prohibited actions | SCP, IAM, WAF, RCP |
| Detective | Identifies security violations | Config, GuardDuty, CloudTrail |
| Corrective | Corrects identified violations | Lambda, Systems Manager |
| Proactive | Evaluates configurations before deployment | CloudFormation Hooks |
| Recovery | Restores systems and information | AWS Backup |
| Compensating | Provides alternative risk reduction | Additional monitoring and isolation |

### Integrated Security Control Workflow

```mermaid
flowchart TD
    A[Infrastructure Deployment] --> B[Proactive Controls]
    B --> C[Preventive Controls]
    C --> D[Deployed AWS Resources]
    D --> E[Detective Controls]
    E --> F{Security Violation?}
    F -->|No| G[Continuous Monitoring]
    F -->|Yes| H[Corrective Controls]
    H --> I[Recovery Controls if Required]
    I --> G
```

### Example Control Mapping

| Security Requirement | Preventive | Detective | Corrective |
|---|---|---|---|
| Restrict public S3 access | S3 Block Public Access | Config, Macie | Lambda |
| Protect audit logging | SCP | CloudTrail, Config | Approved automation |
| Require encrypted storage | IAM, SCP | Config | Snapshot migration |
| Restrict SSH access | Security groups | Config | Systems Manager |
| Protect credentials | IAM, MFA | GuardDuty | Credential revocation |
| Maintain patch compliance | Approved deployment baseline | Inspector | Patch Manager |

---

## 35. Enterprise AWS Security Governance Architecture

### Architecture Overview

An enterprise AWS governance architecture combines organizational boundaries, identity management, centralized security services, logging, compliance monitoring, and automated remediation.

```mermaid
flowchart TD
    A[AWS Organizations] --> B[AWS Control Tower]

    B --> C[Security OU]
    B --> D[Infrastructure OU]
    B --> E[Workloads OU]
    B --> F[Sandbox OU]

    C --> G[Security Tooling Account]
    C --> H[Log Archive Account]

    D --> I[Network Account]
    D --> J[Shared Services Account]

    E --> K[Production Account]
    E --> L[Development Account]

    G --> M[Security Hub]
    G --> N[GuardDuty]
    G --> O[Inspector]
    G --> P[Macie]
    G --> Q[Config Aggregator]
    G --> R[Audit Manager]

    K --> S[CloudTrail]
    L --> S
    S --> H

    M --> T[EventBridge]
    Q --> T

    T --> U[SNS Notifications]
    T --> V[Lambda Remediation]
    T --> W[Systems Manager Automation]

    A --> X[Service Control Policies]
    A --> Y[Resource Control Policies]
    A --> Z[Tag Policies]
```

### Account Responsibilities

| Account | Responsibility |
|---|---|
| Management Account | Organization and account governance |
| Security Tooling Account | Centralized security services |
| Log Archive Account | Protected centralized log storage |
| Network Account | Shared network and connectivity services |
| Shared Services Account | Common infrastructure services |
| Production Account | Production application workloads |
| Development Account | Development workloads |
| Sandbox Account | Controlled experimentation |

---

## 36. Integrated Governance and Compliance Project

### Project — Automated AWS Security Governance Platform

### Project Requirements

- Centralized organizational governance.
- Preventive security policies.
- Resource compliance monitoring.
- Standardized resource provisioning.
- Security posture assessment.
- Automated compliance notifications.
- Controlled remediation.
- Audit evidence collection.

### Project Architecture

```mermaid
flowchart TD
    A[AWS Organizations] --> B[Sandbox OU]
    A --> C[Security Account]

    B --> D[Governance SCPs]
    B --> E[Workload Account]

    E --> F[EC2 Resources]
    E --> G[S3 Resources]
    E --> H[EBS Resources]

    F --> I[AWS Config]
    G --> I
    H --> I

    I --> J[Config Conformance Pack]
    I --> K[Security Hub]

    J --> L[Compliance Findings]
    K --> L

    L --> M[EventBridge]
    M --> N[SNS Notifications]
    M --> O[Lambda Remediation]

    E --> P[CloudTrail]
    P --> Q[Central Log Bucket]

    I --> R[Audit Manager]
    K --> R
    P --> R
```

### Implementation Phases

#### Phase 1 — Organization Governance

- Create an AWS organization.
- Create a Sandbox OU.
- Configure a dedicated member account.
- Apply approved SCPs.
- Configure tag governance.

#### Phase 2 — Security Baseline

- Enable AWS Config.
- Configure security managed rules.
- Deploy a conformance pack.
- Enable applicable Security Hub standards.

#### Phase 3 — Centralized Logging

- Configure CloudTrail.
- Enable log file validation.
- Configure private log storage.
- Restrict logging modifications.

#### Phase 4 — Compliance Automation

- Configure EventBridge.
- Create an SNS notification topic.
- Configure Lambda remediation.
- Validate remediation using dedicated resources.

#### Phase 5 — Audit Management

- Configure AWS Audit Manager.
- Create a security assessment.
- Review collected evidence.
- Generate an assessment report.

#### Phase 6 — Validation

Test the following scenarios:

| Scenario | Expected Result |
|---|---|
| Restricted EC2 deployment Region | SCP denies deployment |
| Missing mandatory resource tags | Config reports noncompliance |
| Unrestricted SSH rule | Config detects violation |
| Disabled S3 Versioning | Config reports noncompliance |
| Approved S3 remediation event | Lambda restores required configuration |
| CloudTrail modification attempt | Applicable SCP denies action |
| New compliance violation | SNS notification generated |
| Security assessment | Audit evidence collected |

#### Expected Result

An integrated AWS governance platform establishes preventive, detective, and corrective security controls with centralized compliance visibility.

---

## 37. Security Governance Troubleshooting

### Troubleshooting Workflow

```mermaid
flowchart TD
    A[Governance Failure] --> B[Identify Affected Account]
    B --> C[Review Organizational Hierarchy]
    C --> D[Review SCP and RCP Policies]
    D --> E[Review IAM Permissions]
    E --> F[Review Service Trusted Access]
    F --> G[Review Config Recording]
    G --> H[Review Compliance Evaluations]
    H --> I[Review CloudTrail Events]
    I --> J[Apply Approved Remediation]
```

### Verify Current Identity

```bash
aws sts get-caller-identity
```

### Review Organization Information

```bash
aws organizations describe-organization
```

### Review Organizational Policies

```bash
aws organizations list-policies \
    --filter SERVICE_CONTROL_POLICY
```

### Review Attached Policies

```bash
aws organizations list-policies-for-target \
    --target-id YOUR_TARGET_ID \
    --filter SERVICE_CONTROL_POLICY
```

Review inherited policies at every applicable level of the organization hierarchy.

### Review Delegated Administrators

```bash
aws organizations list-delegated-administrators
```

### Review Trusted Service Access

```bash
aws organizations list-aws-service-access-for-organization
```

### Review Config Recording

```bash
aws configservice describe-configuration-recorder-status
```

### Review Config Rules

```bash
aws configservice describe-config-rules
```

### Review Compliance Status

```bash
aws configservice describe-compliance-by-config-rule
```

### Review Noncompliant Resources

```bash
aws configservice get-compliance-details-by-config-rule \
    --config-rule-name YOUR_RULE_NAME \
    --compliance-types NON_COMPLIANT
```

### Review Remediation Configurations

```bash
aws configservice describe-remediation-configurations \
    --config-rule-names YOUR_RULE_NAME
```

### Review EventBridge Rules

```bash
aws events list-rules
```

### Review CloudTrail Events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
    AttributeKey=EventName,AttributeValue=AttachPolicy
```

### Common Governance Issues

| Issue | Possible Cause | Resolution |
|---|---|---|
| Access denied despite IAM permissions | SCP or RCP restriction | Review applicable organizational policies |
| SCP not affecting management account | Management account exemption | Apply appropriate IAM controls |
| Policy not affecting service-linked role | SCP exemption | Review supported service controls |
| Tag policy not requiring missing tags | Tag policy limitation | Use Config or applicable SCP controls |
| Control Tower deployment failure | Missing permissions or account conflicts | Review landing zone prerequisites |
| Account enrollment failure | Existing configuration conflicts | Review enrollment requirements |
| Config not recording resources | Recorder stopped or resource type excluded | Review recording configuration |
| Config rule not evaluating | Missing resources or incorrect scope | Review rule configuration |
| Aggregator missing resources | Source Config recording unavailable | Enable required source recording |
| Remediation failure | Missing Automation permissions | Review execution role and parameters |
| Security Hub findings unavailable | Region or integration configuration | Review service settings |
| Audit Manager missing evidence | Unsupported or unconfigured evidence source | Review assessment controls |
| SNS notification not received | Subscription or topic policy issue | Verify subscription and publishing permissions |
| Lambda remediation failure | Missing IAM permissions or incorrect event data | Review function logs |
| Service Catalog provisioning failure | Invalid template or launch role permissions | Review CloudFormation stack events |

---

## 38. AWS Security Governance Best Practices

- Use a multi-account AWS architecture.
- Separate production and non-production workloads.
- Minimize usage of the organization management account.
- Establish dedicated security and log archive accounts.
- Use delegated administration for supported security services.
- Apply least-privilege organizational policies.
- Test SCPs and RCPs in a Sandbox OU before production deployment.
- Establish approved AWS Region requirements.
- Implement centralized identity management.
- Use temporary credentials wherever possible.
- Establish consistent resource tagging standards.
- Configure centralized CloudTrail logging.
- Protect logging configurations from unauthorized modification.
- Enable CloudTrail log file integrity validation.
- Encrypt sensitive audit and security information.
- Enable AWS Config for required resource types.
- Deploy standardized security conformance packs.
- Centralize multi-account compliance information.
- Implement approved infrastructure provisioning templates.
- Continuously evaluate security posture.
- Automate compliance violation notifications.
- Validate remediation workflows before automatic execution.
- Establish separation of security administration duties.
- Review external and unused access.
- Maintain an organizational security risk register.
- Define security incident response procedures.
- Maintain compliance evidence and audit documentation.
- Perform periodic Well-Architected security reviews.
- Review security policies regularly.
- Monitor governance service costs.
- Establish continuous security improvement processes.

---

## Resource Cleanup

Remove dedicated lab resources after completing the exercises.

| Resource | Cleanup Action |
|---|---|
| AWS Organizations | Remove lab policies and OUs after reviewing dependencies |
| Member Accounts | Remove or close dedicated accounts only through approved procedures |
| SCPs | Detach and delete custom lab policies |
| RCPs | Detach and delete custom lab policies |
| Tag Policies | Detach and delete lab tag policies |
| Control Tower | Follow the official landing zone decommissioning procedure |
| Config Rules | Delete dedicated lab rules |
| Config Conformance Packs | Delete lab conformance packs |
| Config Aggregators | Delete unused lab aggregators |
| Config Remediation | Remove dedicated remediation configurations |
| Config Recorder | Stop and remove lab-only recording where appropriate |
| Audit Manager | Stop and remove dedicated lab assessments |
| Security Hub | Disable lab-only standards or service configurations |
| GuardDuty | Remove dedicated lab organization configurations where appropriate |
| CloudTrail | Delete dedicated lab trails after dependency review |
| S3 Buckets | Remove lab objects, versions and buckets |
| Service Catalog | Terminate provisioned products and remove lab portfolios |
| AWS RAM | Remove dedicated resource shares |
| Systems Manager | Remove lab associations and automation configurations |
| IAM Access Analyzer | Delete unused lab analyzers |
| Lambda | Delete dedicated remediation functions |
| EventBridge | Delete dedicated rules and targets |
| SNS | Delete lab topics and subscriptions |
| IAM | Remove dedicated lab roles and policies |
| EC2 | Terminate dedicated test instances |
| EBS | Delete unused test volumes and snapshots |
| CloudWatch | Remove unnecessary lab log groups |

> [!WARNING]
> AWS Config, Audit Manager, Security Hub, GuardDuty, Inspector, Macie, CloudTrail data events, Lambda, Firewall Manager and underlying Control Tower resources may incur charges.

> [!IMPORTANT]
> Never apply experimental organizational policies directly to production accounts or the organization root without testing their impact.

> [!CAUTION]
> Do not disable centralized security services, remove organization-wide logging, or decommission an existing production landing zone as part of lab cleanup.

---

## References

- [AWS Security Documentation](https://docs.aws.amazon.com/security/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/)
- [AWS Organizations](https://docs.aws.amazon.com/organizations/)
- [Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Resource Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)
- [AWS Organizations Tag Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html)
- [AWS Control Tower](https://docs.aws.amazon.com/controltower/)
- [AWS Config](https://docs.aws.amazon.com/config/)
- [AWS Config Managed Rules](https://docs.aws.amazon.com/config/latest/developerguide/managed-rules-by-aws-config.html)
- [AWS Config Conformance Packs](https://docs.aws.amazon.com/config/latest/developerguide/conformance-packs.html)
- [AWS Config Aggregation](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html)
- [AWS Artifact](https://docs.aws.amazon.com/artifact/)
- [AWS Audit Manager](https://docs.aws.amazon.com/audit-manager/)
- [AWS Security Hub](https://docs.aws.amazon.com/securityhub/)
- [AWS CloudTrail](https://docs.aws.amazon.com/cloudtrail/)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/awssupport/)
- [AWS Service Catalog](https://docs.aws.amazon.com/servicecatalog/)
- [AWS Resource Access Manager](https://docs.aws.amazon.com/ram/)
- [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [AWS Firewall Manager](https://docs.aws.amazon.com/waf/)
- [Amazon EventBridge](https://docs.aws.amazon.com/eventbridge/)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [AWS Compliance Programs](https://aws.amazon.com/compliance/programs/)
- [AWS Certified Security Specialty SCS-C03](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03.html)
- [AWS Pricing](https://aws.amazon.com/pricing/)

---

<div align="center">

[← Previous: Data Protection](../Data%20Protection/README.md) |
[Main Curriculum](../README.md) |
[Next: Advanced AWS Security Architectures and Projects →](../Advanced%20AWS%20Security%20Architectures%20and%20Projects/README.md)

</div>
