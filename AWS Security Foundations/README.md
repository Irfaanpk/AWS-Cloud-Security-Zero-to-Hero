# AWS Security Foundations

## Overview

AWS Security Foundations introduces the fundamental security architecture, account protection mechanisms, shared responsibility model, and multi-account security practices required to establish a secure AWS environment.

This module combines AWS-specific security concepts with foundational hands-on labs before moving into advanced security services.

---

## 1. AWS Security Architecture

AWS provides a layered security architecture designed to protect cloud infrastructure, applications, identities, networks, and data.

| Security Layer | Purpose | AWS Services |
|---|---|---|
| Identity Security | Manage identities and access permissions | IAM, IAM Identity Center, STS |
| Network Security | Protect network infrastructure and traffic | VPC, Network Firewall, WAF |
| Infrastructure Security | Protect compute resources and workloads | Inspector, Systems Manager |
| Data Security | Protect sensitive data and encryption keys | KMS, CloudHSM, Macie |
| Threat Detection | Identify suspicious activities and threats | GuardDuty, Detective |
| Monitoring and Auditing | Monitor and record resource activities | CloudTrail, CloudWatch |
| Governance and Compliance | Enforce organizational security controls | Organizations, Config, Control Tower |

### AWS Security Architecture Overview

```mermaid
flowchart TD
    A[AWS Cloud Security] --> B[Identity Security]
    A --> C[Infrastructure Security]
    A --> D[Data Protection]
    A --> E[Detection and Monitoring]
    A --> F[Governance and Compliance]

    B --> B1[IAM and STS]
    C --> C1[VPC, WAF and Shield]
    D --> D1[KMS, Macie and CloudHSM]
    E --> E1[GuardDuty and CloudTrail]
    F --> F1[Organizations and Config]
```

---

## 2. AWS Shared Responsibility Model

The AWS Shared Responsibility Model defines the security responsibilities of AWS and its customers.

### AWS — Security of the Cloud

AWS is responsible for protecting the infrastructure that runs AWS cloud services.

AWS responsibilities include:

- Physical data center security
- Physical servers and storage infrastructure
- Physical networking infrastructure
- Hardware maintenance
- Virtualization infrastructure
- AWS-managed service infrastructure
- Global infrastructure protection

### Customer — Security in the Cloud

Customers are responsible for securely configuring and managing the resources they deploy within AWS.

Customer responsibilities include:

- Customer data protection
- Identity and access management
- Application security
- Network security configurations
- Encryption configurations
- Guest operating system patching where applicable
- Resource access permissions
- Security monitoring and incident response

### Responsibility Across AWS Services

| Responsibility | Amazon EC2 | Amazon RDS | Amazon S3 |
|---|---|---|---|
| Physical infrastructure | AWS | AWS | AWS |
| Virtualization infrastructure | AWS | AWS | AWS |
| Guest operating system | Customer | AWS | AWS |
| Database engine maintenance | Customer if self-managed | AWS-managed with customer configuration | Not applicable |
| Application security | Customer | Customer | Customer |
| IAM permissions | Customer | Customer | Customer |
| Customer data | Customer | Customer | Customer |
| Encryption configuration | Customer | Customer | Customer |
| Service infrastructure maintenance | AWS | AWS | AWS |

The customer's operational responsibilities generally decrease when using managed AWS services instead of self-managed infrastructure.

---

## 3. AWS Global Infrastructure Security

AWS operates a global infrastructure consisting of Regions, Availability Zones, edge locations, and other infrastructure components.

| Component | Description |
|---|---|
| AWS Region | A geographical area containing multiple Availability Zones |
| Availability Zone | One or more discrete data centers with independent infrastructure |
| Edge Location | Infrastructure used to deliver content and supported services closer to users |
| Regional Edge Cache | Intermediate caching infrastructure used by Amazon CloudFront |
| AWS Local Zone | Infrastructure that extends supported AWS services closer to metropolitan areas |
| AWS Outposts | AWS-managed infrastructure deployed at customer locations |

### Security Features

- Physical access controls
- Continuous infrastructure monitoring
- Network isolation
- Redundant power and networking
- Fault isolation between Availability Zones
- Environmental protection systems
- Controlled hardware access and disposal

### Regional Security Considerations

Organizations should select AWS Regions based on:

- Data residency requirements
- Regulatory compliance
- Service availability
- Network latency
- Disaster recovery requirements
- Business continuity requirements

---

## 4. AWS Account Security

An AWS account acts as an administrative, billing, resource management, and security boundary within AWS.

Securing the AWS account is one of the first steps in establishing a secure cloud environment.

### AWS Root User

The root user is the identity created when an AWS account is registered.

It has unrestricted access to the account's resources and administrative capabilities, subject to applicable organizational controls.

The root user should not be used for routine administrative activities.

### Root User Security Best Practices

- Enable Multi-Factor Authentication (MFA).
- Avoid creating root user access keys.
- Use a strong and unique password.
- Protect the registered email account.
- Maintain updated account contact information.
- Use IAM Identity Center or IAM roles for routine administration.
- Monitor root user activities.
- Restrict root user usage to tasks that specifically require it.

### Root User vs IAM Administrator

| Feature | Root User | IAM Administrator |
|---|---|---|
| Creation | Created with the AWS account | Configured within AWS |
| Permissions | Inherent account-level access | Determined by assigned policies |
| Permission restrictions | Limited by applicable organizational controls | Controlled through IAM and organizational policies |
| Routine administration | Not recommended | Supported |
| MFA | Required or strongly enforced depending on account configuration | Recommended |
| Access keys | Should not be created | Temporary credentials are preferred |
| Account-specific root tasks | Supported | Some tasks are restricted |

---

## 5. AWS Security Services Overview

AWS provides multiple security services for protecting infrastructure, detecting threats, managing identities, and maintaining compliance.

### Identity and Access Management

| Service | Purpose |
|---|---|
| AWS IAM | Manage identities, roles, policies and permissions |
| AWS STS | Generate temporary security credentials |
| AWS IAM Identity Center | Centralized workforce access and single sign-on |
| IAM Access Analyzer | Identify unintended access and validate IAM policies |
| AWS Organizations | Centrally manage multiple AWS accounts |

### Threat Detection and Monitoring

| Service | Purpose |
|---|---|
| Amazon GuardDuty | Detect suspicious activities and potential threats |
| Amazon Inspector | Identify software vulnerabilities and supported workload exposures |
| AWS Security Hub | Centralize security findings and evaluate security posture |
| Amazon Detective | Investigate security findings and suspicious activities |
| AWS CloudTrail | Record AWS API and account activities |
| Amazon CloudWatch | Monitor logs, metrics and alarms |
| Amazon EventBridge | Route security events to supported targets |

### Infrastructure Protection

| Service | Purpose |
|---|---|
| Amazon VPC | Provide isolated virtual networking |
| AWS Network Firewall | Inspect and filter network traffic |
| AWS WAF | Protect web applications from application-layer attacks |
| AWS Shield | Provide DDoS protection |
| AWS Systems Manager | Securely manage and maintain supported workloads |
| Route 53 Resolver DNS Firewall | Filter DNS queries |

### Data Protection

| Service | Purpose |
|---|---|
| AWS KMS | Manage encryption keys and cryptographic operations |
| AWS CloudHSM | Provide dedicated hardware security modules |
| AWS Secrets Manager | Securely store and rotate secrets |
| Amazon Macie | Discover sensitive data in Amazon S3 |
| AWS Certificate Manager | Provision and manage supported TLS certificates |
| AWS Backup | Centrally manage backup and recovery |

### Governance and Compliance

| Service | Purpose |
|---|---|
| AWS Config | Evaluate resource configurations and compliance |
| AWS Control Tower | Establish and govern multi-account AWS environments |
| AWS Artifact | Access AWS compliance reports and agreements |
| AWS Audit Manager | Collect evidence and support audit assessments |
| AWS Organizations | Implement centralized account governance |

Detailed configurations and implementations of these services are covered in subsequent modules.

---

## 6. AWS Organizations and Multi-Account Security

AWS Organizations enables organizations to centrally manage multiple AWS accounts and apply organizational governance controls.

Instead of deploying all workloads within a single AWS account, enterprises separate resources into multiple accounts based on security, operational, and business requirements.

### AWS Organizations Components

| Component | Description |
|---|---|
| Organization | A collection of centrally managed AWS accounts |
| Management Account | The account used to create and manage the organization |
| Member Account | An AWS account belonging to the organization |
| Organization Root | The top-level container for accounts and organizational units |
| Organizational Unit (OU) | A logical grouping of AWS accounts |
| Service Control Policy (SCP) | Defines the maximum available permissions for affected member accounts |
| Delegated Administrator | A member account authorized to administer supported AWS services |

### Multi-Account Security Architecture

```mermaid
flowchart TD
    A[Management Account] --> B[Organization Root]

    B --> C[Security OU]
    B --> D[Infrastructure OU]
    B --> E[Workloads OU]
    B --> F[Sandbox OU]

    C --> C1[Security Tooling Account]
    C --> C2[Log Archive Account]

    D --> D1[Network Account]
    D --> D2[Shared Services Account]

    E --> E1[Production Account]
    E --> E2[Development Account]
    E --> E3[Testing Account]

    F --> F1[Sandbox Account]
```

### Account Separation

| Account | Purpose |
|---|---|
| Management Account | Organization management and consolidated billing |
| Security Tooling Account | Centralized threat detection and security operations |
| Log Archive Account | Centralized security and audit log storage |
| Network Account | Centralized networking and connectivity |
| Shared Services Account | Common infrastructure and shared services |
| Production Account | Production applications and workloads |
| Development Account | Application development |
| Testing Account | Testing and validation |
| Sandbox Account | Learning and experimentation |

### Benefits of Multi-Account Architecture

- Improved resource isolation
- Reduced security blast radius
- Centralized security governance
- Separation of production and development environments
- Simplified compliance management
- Independent account-level permissions
- Centralized billing and cost management
- Improved security monitoring

---

## 7. Service Control Policies (SCPs)

Service Control Policies are AWS Organizations policies that define the maximum permissions available to IAM identities in affected member accounts.

SCPs provide organizational guardrails but do not directly grant permissions.

### Common SCP Use Cases

- Restrict resource deployment to approved AWS Regions.
- Prevent unauthorized modification of security configurations.
- Prevent disabling supported security monitoring services.
- Restrict access to specific AWS services.
- Prevent unauthorized deletion of critical resources.
- Enforce organization-wide security boundaries.

### IAM Policies vs SCPs

| Feature | IAM Policy | Service Control Policy |
|---|---|---|
| Purpose | Defines identity or resource permissions | Defines organizational permission boundaries |
| Scope | IAM identities or supported resources | Organization root, OUs and member accounts |
| Grants Permissions | Yes, through applicable allow statements | No |
| Restricts Permissions | Yes | Yes |
| Applies to Member Account Root User | IAM identity policies do not | Yes, subject to documented exceptions |
| Applies to Management Account | Yes, where applicable | No |

Detailed SCP implementation and policy evaluation are covered in the Identity and Access Management module.

---

# Hands-on Labs

> [!IMPORTANT]
> Perform these labs using a dedicated AWS learning account. Do not modify production accounts or organizational security settings without authorization.

## Lab 01 — Secure the AWS Root Account with MFA

### Step 1: Sign in to the AWS Account

1. Open the AWS Management Console.
2. Select **Root user**.
3. Enter the registered email address.
4. Enter the root user password.

### Step 2: Open Security Credentials

1. Select the account name in the top-right corner.
2. Select **Security credentials**.
3. Locate **Multi-factor authentication (MFA)**.
4. Select **Assign MFA device**.

### Step 3: Configure MFA

1. Enter a device name.

   ```text
   aws-root-mfa
   ```

2. Select a supported MFA device type.

   - Passkey or security key
   - Authenticator application
   - Hardware TOTP token

3. If using an authenticator application, scan the displayed QR code.
4. Enter the requested authentication codes.
5. Complete the MFA registration.

### Step 4: Verify MFA

1. Sign out of the AWS Management Console.
2. Sign in again using the root user credentials.
3. Complete the MFA verification.

### Expected Result

The AWS root account is protected using Multi-Factor Authentication.

> [!NOTE]
> Do not remove root user MFA after completing the lab. Maintain a secure account recovery method and consider registering an additional supported MFA device.

---

## Lab 02 — Configure AWS Account Security Settings

### Step 1: Open Account Settings

1. Sign in using an authorized administrative identity.
2. Select the account name in the top-right corner.
3. Select **Account**.

### Step 2: Configure Alternate Contacts

Locate the **Alternate contacts** section and configure the following contacts:

| Contact Type | Purpose |
|---|---|
| Billing Contact | Receives billing-related communications |
| Operations Contact | Receives operational communications |
| Security Contact | Receives security-related communications |

Provide valid contact details for each applicable contact.

### Step 3: Review Account Information

Verify the following information:

- Account name
- Primary contact information
- Registered email address
- Registered phone number
- Alternate security contact

### Step 4: Review Root User Access Keys

1. Access the root user's **Security credentials** page when necessary.
2. Locate the **Access keys** section.
3. Verify that no unnecessary root user access keys exist.

If an existing root access key is found, identify its dependencies and migrate them to safer credentials before deactivating and deleting the key.

### Expected Result

The AWS account has updated security contact information and unnecessary root user access keys have been identified for safe removal.

---

## Lab 03 — Configure AWS IAM Account Password Policy

### Step 1: Open AWS IAM

1. Open the AWS Management Console.
2. Search for **IAM**.
3. Open the IAM dashboard.
4. Select **Account settings**.

### Step 2: Configure Password Policy

Under **Password policy**, select the option to edit the policy.

Configure the following example settings:

| Setting | Value |
|---|---|
| Minimum password length | 14 characters |
| Require uppercase letters | Enabled |
| Require lowercase letters | Enabled |
| Require numbers | Enabled |
| Require special characters | Enabled |
| Allow users to change their own passwords | Enabled |
| Prevent password reuse | Last 5 passwords |
| Password expiration | Disabled unless required by organizational policy |

Save the password policy.

### Step 3: Verify the Configuration

Using AWS CLI with an authorized identity:

```bash
aws iam get-account-password-policy
```

Review the returned password policy configuration.

### Expected Result

The AWS account enforces the configured password requirements for IAM users with console passwords.

> [!NOTE]
> IAM account password policies do not apply to the AWS root user, federated identities, or IAM Identity Center users. AWS recommends federation and temporary credentials instead of creating IAM users for routine workforce access.

---

## Lab 04 — Create AWS Organizations

### Step 1: Open AWS Organizations

1. Sign in to a dedicated AWS learning account using an authorized identity.
2. Search for **AWS Organizations**.
3. Open the AWS Organizations console.

### Step 2: Create an Organization

1. Select **Create an organization**.
2. Complete the organization creation process.
3. Verify that the organization has all features enabled.
4. Complete any required email verification.

The current AWS account becomes the management account.

### Step 3: Review the Organization

Navigate to the **AWS accounts** section.

Verify the following:

- Organization ID
- Organization root
- Management account
- Organization feature set

### Step 4: Verify Using AWS CLI

```bash
aws organizations describe-organization
```

List the accounts within the organization:

```bash
aws organizations list-accounts
```

### Expected Result

An AWS Organization has been created with the current AWS account as its management account.

> [!NOTE]
> AWS Organizations does not have an additional service charge. Resources deployed within member accounts may incur charges.

---

## Lab 05 — Create Organizational Units (OUs)

### Step 1: Open AWS Organizations

1. Open the AWS Organizations console.
2. Select **AWS accounts**.
3. Select the organization root.

### Step 2: Create the Security OU

1. Select **Actions**.
2. Select **Create new** under the organizational unit options.
3. Enter the OU name.

   ```text
   Security
   ```

4. Create the organizational unit.

### Step 3: Create Additional Organizational Units

Repeat the process to create the following OUs:

| Organizational Unit | Purpose |
|---|---|
| Security | Centralized security and logging accounts |
| Infrastructure | Networking and shared services |
| Workloads | Application and workload accounts |
| Sandbox | Learning and experimental accounts |

### Step 4: Create Nested Organizational Units

Under the **Workloads** OU, create:

- Production
- Development
- Testing

### Expected Organization Structure

```text
Organization Root
│
├── Management Account
│
├── Security OU
│
├── Infrastructure OU
│
├── Workloads OU
│   ├── Production OU
│   ├── Development OU
│   └── Testing OU
│
└── Sandbox OU
```

### Step 5: Verify Using AWS CLI

List the organization root:

```bash
aws organizations list-roots
```

Copy the returned root ID and run:

```bash
aws organizations list-organizational-units-for-parent \
    --parent-id <ROOT_ID>
```

Replace `<ROOT_ID>` with your actual organization root ID.

### Expected Result

The AWS Organization contains a structured OU hierarchy for security, infrastructure, workloads, and sandbox environments.

---

## Lab 06 — Configure Multi-Account Security Architecture

> [!IMPORTANT]
> This lab is optional for learners using a single AWS account. Creating additional AWS accounts requires unique email addresses and may introduce billing and account management responsibilities.

### Step 1: Open AWS Organizations

1. Navigate to **AWS Organizations**.
2. Select **AWS accounts**.
3. Select **Add an AWS account**.
4. Select **Create an AWS account**.

### Step 2: Create Member Accounts

Create the required learning accounts using unique email addresses that you control.

| Account Name | Organizational Unit |
|---|---|
| Security-Tooling | Security |
| Log-Archive | Security |
| Development | Development |
| Sandbox | Sandbox |

Wait for each account creation request to complete.

### Step 3: Move Accounts into Organizational Units

1. Select the newly created member account.
2. Select **Actions**.
3. Select **Move**.
4. Select the appropriate destination OU.
5. Confirm the account movement.

### Step 4: Verify the Architecture

```text
Organization Root
│
├── Management Account
│
├── Security OU
│   ├── Security-Tooling Account
│   └── Log-Archive Account
│
├── Infrastructure OU
│
├── Workloads OU
│   ├── Production OU
│   ├── Development OU
│   │   └── Development Account
│   └── Testing OU
│
└── Sandbox OU
    └── Sandbox Account
```

### Step 5: Verify Member Accounts

```bash
aws organizations list-accounts
```

### Expected Result

A multi-account AWS environment has been established with separate accounts for security, logging, development, and experimentation.

Centralized logging, delegated administration, and organization-wide threat detection will be implemented in subsequent modules.

---

## Lab 07 — Configure AWS Security and Billing Alerts

### Part A — Configure AWS Budget Alerts

#### Step 1: Open AWS Budgets

1. Open the AWS Management Console.
2. Search for **Billing and Cost Management**.
3. Select **Budgets**.
4. Select **Create budget**.

#### Step 2: Configure a Cost Budget

| Setting | Value |
|---|---|
| Budget Type | Cost budget |
| Budget Name | AWS-Security-Lab-Budget |
| Period | Monthly |
| Budget Amount | 5 USD |
| Budget Scope | All applicable costs |

#### Step 3: Configure Alert Thresholds

| Alert | Threshold |
|---|---|
| Actual Cost Alert | 50% |
| Actual Cost Alert | 80% |
| Actual Cost Alert | 100% |
| Forecasted Cost Alert | 100% |

Enter a valid email address for notifications and create the budget.

### Part B — Configure Root User Activity Alerts

#### Step 1: Create an SNS Topic

1. Open **Amazon SNS**.
2. Select **Topics**.
3. Select **Create topic**.
4. Choose **Standard**.

   ```text
   aws-root-security-alerts
   ```

5. Create the topic.

#### Step 2: Create an Email Subscription

1. Open the newly created SNS topic.
2. Select **Create subscription**.
3. Select **Email** as the protocol.
4. Enter your email address.
5. Create the subscription.
6. Confirm the subscription from your email inbox.

#### Step 3: Create an EventBridge Rule

1. Open Amazon EventBridge in `us-east-1`.
2. Select **Rules**.
3. Select **Create rule**.

Configure the rule:

| Setting | Value |
|---|---|
| Rule Name | root-user-activity-alert |
| Event Bus | default |
| Rule Type | Rule with an event pattern |

Use the following custom event pattern:

```json
{
  "source": ["aws.signin"],
  "detail-type": ["AWS Console Sign In via CloudTrail"],
  "detail": {
    "userIdentity": {
      "type": ["Root"]
    },
    "eventName": ["ConsoleLogin"],
    "responseElements": {
      "ConsoleLogin": ["Success"]
    }
  }
}
```

#### Step 4: Configure the Target

1. Select **AWS service** as the target type.
2. Select **SNS topic**.
3. Select `aws-root-security-alerts`.
4. Ensure the SNS topic policy permits EventBridge to publish notifications.
5. Create the rule.

#### Step 5: Verify the Configuration

1. Confirm that the SNS email subscription is active.
2. Test the SNS topic by publishing a sample notification.
3. Perform a controlled root user console sign-in using MFA.
4. Verify EventBridge invocation metrics and email delivery.

### Expected Result

- AWS Budgets sends notifications when configured cost thresholds are reached.
- Amazon EventBridge routes matching successful root console sign-in events to Amazon SNS.
- Amazon SNS delivers security notifications to the configured email address.

> [!NOTE]
> This rule monitors successful root console sign-ins, not all root user API activities. CloudTrail-based monitoring of additional root activities is covered in Module 03.

> [!WARNING]
> AWS Budgets notifications are not real-time spending limits and do not automatically stop AWS resources. EventBridge, SNS, and related monitoring services may incur charges depending on usage.

---

## Resource Cleanup

After completing the labs:

- Delete unnecessary EventBridge rules.
- Delete unused SNS subscriptions and topics.
- Retain budget alerts for future labs.
- Retain root user MFA and security contact settings.
- Retain the IAM password policy if appropriate.
- Review and remove unnecessary member accounts only after checking resources, billing, and account dependencies.
- Delete the AWS Organization only if it is no longer required and all prerequisites for deletion are satisfied.

Do not remove essential account security configurations simply to complete resource cleanup.

---

## References

- [AWS Cloud Security](https://aws.amazon.com/security/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS Organizations Documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [AWS Budgets Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Amazon EventBridge Documentation](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)

---

<div align="center">

[← Previous: Cloud Security Fundamentals](../Fundamentals/README.md) |
[Next: Threat Detection and Continuous Monitoring →](../03-threat-detection-and-monitoring/README.md)

</div>
