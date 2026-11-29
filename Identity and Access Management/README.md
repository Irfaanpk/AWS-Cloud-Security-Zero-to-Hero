
# 06. Identity and Access Management

## Overview

Identity and Access Management (IAM) is a fundamental component of AWS security that enables organizations to control authentication, authorization, resource access, workload identities, and permissions across AWS environments.

AWS provides identity and access management capabilities to implement least-privilege access, temporary credentials, identity federation, centralized workforce access, cross-account authorization, and enterprise-level permission governance.

---

## AWS Services Covered

| Service | Purpose |
|---|---|
| AWS IAM | Identity and permission management |
| AWS STS | Temporary security credentials |
| AWS IAM Identity Center | Centralized workforce access |
| AWS Organizations | Multi-account management |
| Service Control Policies | Organization-level permission boundaries |
| IAM Access Analyzer | Access analysis and policy validation |
| AWS Directory Service | Directory integration |
| Amazon Cognito | Application user identity management |
| AWS Secrets Manager | Secure credential management |
| AWS CloudTrail | Identity activity auditing |

---

## 1. AWS Identity and Access Management Architecture

```mermaid
flowchart TD
    A[Users and Administrators] --> B[Identity Provider]
    B --> C[IAM Identity Center]
    C --> D[Permission Sets]
    D --> E[IAM Roles]

    F[Application Workloads] --> E
    G[External AWS Accounts] --> H[AWS STS]
    H --> E

    E --> I[Temporary Credentials]
    I --> J[AWS Resources]

    K[AWS Organizations] --> L[Service Control Policies]
    L --> J

    M[IAM Access Analyzer] --> E
    J --> N[AWS CloudTrail]
```

### Identity and Access Management Layers

| Layer | Security Mechanism |
|---|---|
| Authentication | Passwords, MFA, federation |
| Authorization | IAM policies |
| Workforce Access | IAM Identity Center |
| Workload Access | IAM roles |
| Temporary Credentials | AWS STS |
| Organization Governance | SCPs and RCPs |
| Permission Boundaries | Maximum identity permissions |
| Access Analysis | IAM Access Analyzer |
| Identity Monitoring | AWS CloudTrail |

---

## 2. AWS IAM Fundamentals

### Overview

AWS Identity and Access Management enables secure access to AWS services and resources.

IAM is a global AWS service that provides centralized identity and permission management within an AWS account.

### IAM Components

| Component | Description |
|---|---|
| IAM User | Identity representing a user or specific long-term access requirement |
| IAM Group | Collection of IAM users |
| IAM Role | Identity that can be assumed using temporary credentials |
| IAM Policy | JSON document defining permissions |
| Principal | Identity making an AWS request |
| Resource | AWS entity being accessed |
| Permission Boundary | Maximum permissions available to an IAM identity |
| Trust Policy | Defines who can assume an IAM role |

### Authentication and Authorization

| Authentication | Authorization |
|---|---|
| Verifies identity | Determines permitted actions |
| Establishes who you are | Establishes what you can access |
| Passwords, MFA, tokens | IAM policies and permissions |
| Occurs before authorization | Evaluated when accessing resources |

### IAM Identity Types

| Identity | Credentials | Recommended Use |
|---|---|---|
| Root User | Root account credentials | Account-level tasks requiring root |
| IAM User | Long-term credentials | Exceptional access requirements |
| IAM Role | Temporary credentials | Applications and federated access |
| Federated Identity | Temporary credentials | Workforce and external identities |

### Root User Security

- Enable MFA.
- Avoid using the root user for daily administration.
- Do not create root access keys.
- Protect account recovery mechanisms.
- Monitor root account activity.
- Use centralized root access management for eligible organization member accounts.

---

### Lab 01 — Create IAM Users and Groups

> IAM users are used here to demonstrate permission management. IAM Identity Center is preferred for routine workforce access.

#### Step 1: Create an IAM Group

Navigate to:

```text
IAM → User groups → Create group
```

Create:

```text
Security-ReadOnly-Group
```

Attach the AWS managed policy:

```text
ReadOnlyAccess
```

#### Step 2: Create an IAM User

Navigate to:

```text
IAM → Users → Create user
```

Create:

```text
security-test-user
```

Enable console access if required for the demonstration.

#### Step 3: Add the User to the Group

Associate the user with:

```text
Security-ReadOnly-Group
```

#### Step 4: Test User Permissions

Sign in using the test identity.

Attempt to:

- View EC2 instances.
- View S3 buckets.
- View VPC resources.
- Create an EC2 instance.
- Delete an existing resource.

Use dedicated test resources only.

#### Expected Result

The IAM user inherits read-only permissions from the IAM group but cannot perform unauthorized write operations.

---

## 3. IAM Policies and Permissions

### Overview

IAM policies are JSON documents that define whether specific actions are allowed or denied against AWS resources.

### IAM Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ExamplePermission",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-bucket"
    }
  ]
}
```

### Policy Elements

| Element | Description |
|---|---|
| Version | Policy language version |
| Statement | Collection of permission statements |
| Sid | Optional statement identifier |
| Effect | Allow or Deny |
| Action | AWS API operations |
| NotAction | Actions excluded from the statement |
| Resource | Resources affected by the statement |
| NotResource | Resources excluded from the statement |
| Principal | Identity to which a resource or trust policy applies |
| Condition | Additional authorization requirements |

### IAM Policy Types

| Policy Type | Purpose |
|---|---|
| AWS Managed Policy | Reusable policy maintained by AWS |
| Customer Managed Policy | Reusable policy maintained by customers |
| Inline Policy | Policy embedded in a specific IAM identity |
| Identity-Based Policy | Permissions attached to IAM identities |
| Resource-Based Policy | Permissions attached to supported resources |
| Permissions Boundary | Maximum permissions for an IAM user or role |
| Session Policy | Restricts permissions available to a temporary session |
| Service Control Policy | Organization-level principal permission guardrail |
| Resource Control Policy | Organization-level resource permission guardrail |

### Identity-Based vs Resource-Based Policies

| Feature | Identity-Based Policy | Resource-Based Policy |
|---|---|---|
| Attached To | IAM user, group or role | Supported AWS resource |
| Principal Element | Not supported | Required where applicable |
| Cross-Account Access | Works with resource or trust policies | Can authorize external principals |
| Examples | IAM managed policy | S3 bucket policy, KMS key policy |

### Amazon Resource Name

An Amazon Resource Name (ARN) uniquely identifies an AWS resource.

General format:

```text
arn:partition:service:region:account-id:resource
```

Examples:

```text
arn:aws:iam::123456789012:role/SecurityRole
```

```text
arn:aws:s3:::security-lab-bucket
```

```text
arn:aws:ec2:ap-south-1:123456789012:instance/i-0123456789abcdef0
```

ARN formats vary depending on the AWS service and resource type.

---

### Lab 02 — Create a Least-Privilege IAM Policy

#### Step 1: Create an S3 Bucket

Create a private bucket with a globally unique name.

Upload a test object:

```text
security-test.txt
```

#### Step 2: Create a Customer Managed Policy

Navigate to:

```text
IAM → Policies → Create policy → JSON
```

Add:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListApprovedBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME"
    },
    {
      "Sid": "ReadApprovedObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*"
    }
  ]
}
```

Name the policy:

```text
Restricted-S3-Read-Policy
```

#### Step 3: Create a Dedicated Test Identity

Create a test IAM user or role without additional S3 permissions.

Attach the custom policy.

Do not reuse the broad read-only identity from Lab 01.

#### Step 4: Verify Allowed Operations

Using the test identity:

```bash
aws s3 ls s3://YOUR_BUCKET_NAME
```

```bash
aws s3 cp \
s3://YOUR_BUCKET_NAME/security-test.txt \
./security-test.txt
```

#### Step 5: Verify Unauthorized Operations

```bash
aws s3 cp security-test.txt \
s3://YOUR_BUCKET_NAME/new-file.txt
```

Expected result:

```text
AccessDenied
```

#### Expected Result

The identity can list and read objects from the approved bucket but cannot upload objects or access unrelated buckets.

---

## 4. IAM Policy Evaluation Logic

### Overview

AWS evaluates all applicable authorization policies when a principal attempts to perform an action.

### Fundamental Evaluation Rules

- Requests are implicitly denied by default.
- An applicable explicit allow is required.
- An applicable explicit deny overrides an allow.
- Permissions boundaries restrict identity-based permissions.
- Session policies restrict temporary session permissions.
- SCPs restrict applicable principals in organization member accounts.
- RCPs restrict access to supported organization resources.
- Resource-based policies can grant permissions under applicable evaluation rules.

### Policy Evaluation Workflow

```mermaid
flowchart TD
    A[AWS API Request] --> B[Identify Applicable Policies]
    B --> C{Explicit Deny?}
    C -->|Yes| D[Access Denied]
    C -->|No| E{Applicable Guardrails Permit?}
    E -->|No| D
    E -->|Yes| F{Applicable Allow?}
    F -->|Yes| G[Access Allowed]
    F -->|No| D
```

This diagram represents the general evaluation process. Exact evaluation depends on the principal type, resource policy, account relationship and applicable policy types.

### Implicit Deny vs Explicit Deny

| Implicit Deny | Explicit Deny |
|---|---|
| No applicable permission grants access | A policy explicitly denies access |
| Default authorization behavior | Overrides applicable allow statements |
| Can be resolved by an applicable allow | Requires removal or modification of the deny condition |

---

### Lab 03 — Demonstrate Explicit Deny

#### Step 1: Create a Test Policy

Replace the bucket name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowObjectOperations",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::YOUR_TEST_BUCKET/*"
    },
    {
      "Sid": "DenyObjectDeletion",
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::YOUR_TEST_BUCKET/*"
    }
  ]
}
```

#### Step 2: Attach the Policy

Attach the policy to a dedicated test identity.

#### Step 3: Upload a Test Object

```bash
aws s3 cp security-test.txt \
s3://YOUR_TEST_BUCKET/security-test.txt
```

#### Step 4: Download the Object

```bash
aws s3 cp \
s3://YOUR_TEST_BUCKET/security-test.txt \
./downloaded-file.txt
```

#### Step 5: Attempt Object Deletion

```bash
aws s3api delete-object \
    --bucket YOUR_TEST_BUCKET \
    --key security-test.txt
```

Expected result:

```text
AccessDenied
```

#### Expected Result

The explicit deny overrides the allow permission for object deletion.

---

## 5. IAM Roles

### Overview

An IAM role is an AWS identity with permissions that can be assumed by trusted principals.

Unlike IAM users, IAM roles do not have permanent passwords or long-term access keys.

### IAM Role Types and Use Cases

| Role | Purpose |
|---|---|
| EC2 Instance Role | AWS access from EC2 instances |
| Lambda Execution Role | AWS access from Lambda functions |
| ECS Task Role | Application access from ECS containers |
| Cross-Account Role | Access between AWS accounts |
| Federated Role | Access for external identities |
| Service Role | Allows an AWS service to perform operations |
| Service-Linked Role | Service-specific role linked to an AWS service |

### IAM Role Components

| Component | Purpose |
|---|---|
| Trust Policy | Defines who can assume the role |
| Permissions Policy | Defines actions available to the role |
| Permissions Boundary | Restricts maximum identity-based permissions |
| Session Duration | Defines temporary session lifetime |

### Trust Policy Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### IAM Role Workflow

```mermaid
flowchart LR
    A[Trusted Principal] --> B[IAM Role]
    B --> C[Trust Policy Evaluation]
    C --> D[AWS STS]
    D --> E[Temporary Credentials]
    E --> F[AWS Resources]
```

---

### Lab 04 — Access Amazon S3 Using an EC2 IAM Role

#### Step 1: Create an IAM Role

Navigate to:

```text
IAM → Roles → Create role
```

Configure:

| Setting | Value |
|---|---|
| Trusted Entity | AWS Service |
| Use Case | EC2 |
| Role Name | EC2-Secure-S3-Role |

#### Step 2: Attach Permissions

Attach the restricted S3 read policy created in Lab 02.

#### Step 3: Launch an EC2 Instance

Launch an Amazon Linux 2023 instance.

Associate:

```text
EC2-Secure-S3-Role
```

Use Systems Manager or another authorized management method to connect.

#### Step 4: Verify the Identity

```bash
aws sts get-caller-identity
```

The returned ARN should represent an assumed role session.

#### Step 5: Access Amazon S3

```bash
aws s3 ls s3://YOUR_BUCKET_NAME
```

#### Step 6: Test Unauthorized Access

```bash
aws s3 cp security-test.txt \
s3://YOUR_BUCKET_NAME/new-file.txt
```

The upload should be denied.

#### Expected Result

The EC2 instance accesses Amazon S3 using automatically managed temporary credentials without storing permanent AWS access keys.

---

## 6. AWS Security Token Service

### Overview

AWS Security Token Service (STS) provides temporary security credentials for trusted identities and applications.

Temporary credentials reduce the security risks associated with permanent access keys.

### Temporary Credential Components

| Component | Description |
|---|---|
| Access Key ID | Temporary credential identifier |
| Secret Access Key | Temporary request-signing secret |
| Session Token | Required temporary session token |
| Expiration | Credential expiration timestamp |

### AWS STS API Operations

| Operation | Purpose |
|---|---|
| AssumeRole | Assume an IAM role |
| AssumeRoleWithSAML | Obtain credentials through SAML federation |
| AssumeRoleWithWebIdentity | Obtain credentials through OIDC federation |
| GetSessionToken | Obtain temporary session credentials |
| GetFederationToken | Obtain temporary federated credentials |
| GetCallerIdentity | Identify the current AWS principal |

### Long-Term vs Temporary Credentials

| Feature | Long-Term Credentials | Temporary Credentials |
|---|---|---|
| Expiration | No automatic expiration | Automatically expire |
| Rotation | Must be managed | New sessions issue new credentials |
| Session Token | Not required | Required |
| Typical Identity | IAM user | IAM role |
| Recommended | Exceptional use cases | Preferred for most workloads |

---

### Lab 05 — Assume an IAM Role Using AWS STS

#### Step 1: Create an IAM Role

Create:

```text
SecurityAuditRole
```

Configure the trust policy to permit an approved test principal.

#### Step 2: Attach Permissions

Attach:

```text
SecurityAudit
```

#### Step 3: Configure Caller Permissions

Grant the source identity permission to assume the role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::YOUR_ACCOUNT_ID:role/SecurityAuditRole"
    }
  ]
}
```

#### Step 4: Configure an AWS CLI Role Profile

Add the following to `~/.aws/config`.

```ini
[profile security-audit]
role_arn = arn:aws:iam::YOUR_ACCOUNT_ID:role/SecurityAuditRole
source_profile = default
region = ap-south-1
role_session_name = security-audit-session
```

The source profile must contain a valid authorized credential configuration.

#### Step 5: Verify the Assumed Identity

```bash
aws sts get-caller-identity \
    --profile security-audit
```

#### Step 6: Test Audit Permissions

```bash
aws ec2 describe-instances \
    --profile security-audit
```

```bash
aws iam list-roles \
    --profile security-audit
```

#### Expected Result

AWS CLI obtains and manages temporary role credentials without manually copying secret keys or session tokens.

---

## 7. Cross-Account IAM Access

### Overview

Cross-account access allows identities from one AWS account to access authorized resources in another AWS account.

IAM roles are commonly used to implement secure cross-account access.

### Cross-Account Architecture

```mermaid
flowchart LR
    subgraph Account A
        A[Authorized Source Identity]
        B[AssumeRole Permission]
        A --> B
    end

    B --> C[AWS STS]

    subgraph Account B
        C --> D[Cross-Account IAM Role]
        D --> E[Trust Policy]
        D --> F[Permissions Policy]
        F --> G[Target AWS Resources]
    end
```

### Cross-Account Requirements

- A trusted principal in the source account.
- An IAM role in the destination account.
- A trust policy permitting the source principal.
- Source identity permission to call `sts:AssumeRole`.
- Destination role permissions for the required resources.

---

### Lab 06 — Configure Cross-Account IAM Access

#### Prerequisites

Two AWS accounts that you own or are authorized to administer.

| Account | Purpose |
|---|---|
| Account A | Source account |
| Account B | Destination account |

#### Step 1: Create a Source IAM Role

In Account A, create an authorized role named:

```text
SourceSecurityRole
```

#### Step 2: Create a Destination IAM Role

In Account B, create:

```text
CrossAccountSecurityRole
```

#### Step 3: Configure the Destination Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT_A_ID:role/SourceSecurityRole"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

#### Step 4: Attach Destination Permissions

Attach:

```text
SecurityAudit
```

#### Step 5: Configure Source Role Permissions

In Account A, attach:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::ACCOUNT_B_ID:role/CrossAccountSecurityRole"
    }
  ]
}
```

#### Step 6: Configure a Cross-Account CLI Profile

```ini
[profile cross-account-security]
role_arn = arn:aws:iam::ACCOUNT_B_ID:role/CrossAccountSecurityRole
source_profile = account-a
role_session_name = cross-account-security
region = ap-south-1
```

The `account-a` profile must resolve to the trusted source role.

#### Step 7: Verify Cross-Account Identity

```bash
aws sts get-caller-identity \
    --profile cross-account-security
```

#### Step 8: Verify Destination Access

```bash
aws ec2 describe-instances \
    --profile cross-account-security
```

#### Expected Result

An authorized identity from Account A can perform approved security audit operations in Account B using temporary credentials.

---

## 8. External ID and the Confused Deputy Problem

### Overview

The confused deputy problem occurs when a trusted third-party service is unintentionally manipulated into using its authorized permissions on behalf of an unauthorized party.

AWS supports external IDs and service-specific condition keys to mitigate confused deputy risks.

### External ID Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::THIRD_PARTY_ACCOUNT_ID:role/ProviderRole"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "customer-unique-external-id"
        }
      }
    }
  ]
}
```

### Confused Deputy Protection Mechanisms

| Condition Key | Purpose |
|---|---|
| sts:ExternalId | Protect third-party cross-account role access |
| aws:SourceArn | Restrict supported service requests to a specific source resource |
| aws:SourceAccount | Restrict supported service requests to a source account |
| aws:SourceOrgID | Restrict supported service requests to an organization |
| aws:SourceOrgPaths | Restrict supported requests to organization paths |

External IDs should be unique per customer and generated or controlled by the third-party provider.

An external ID is not a secret or a replacement for a trusted principal.

---

### Lab 07 — Configure External ID Protection

#### Step 1: Create a Test Cross-Account Role

Use the cross-account architecture from Lab 06.

Create a separate role:

```text
ExternalIdSecurityRole
```

#### Step 2: Configure the Trust Policy

Require:

```text
security-customer-001
```

as the external ID.

Restrict the principal to the approved source role.

#### Step 3: Grant Source Permissions

Allow the source role to assume `ExternalIdSecurityRole`.

#### Step 4: Configure a Test CLI Profile

```ini
[profile external-id-test]
role_arn = arn:aws:iam::ACCOUNT_B_ID:role/ExternalIdSecurityRole
source_profile = account-a
external_id = security-customer-001
role_session_name = external-id-test
```

#### Step 5: Test Valid Access

```bash
aws sts get-caller-identity \
    --profile external-id-test
```

#### Step 6: Test Without the External ID

```bash
aws sts assume-role \
    --profile account-a \
    --role-arn arn:aws:iam::ACCOUNT_B_ID:role/ExternalIdSecurityRole \
    --role-session-name missing-external-id \
    --query 'AssumedRoleUser.Arn'
```

Expected result:

```text
AccessDenied
```

#### Expected Result

The destination role can only be assumed when the trusted principal supplies the required external ID.

---

## 9. Multi-Factor Authentication

### Overview

Multi-Factor Authentication (MFA) provides additional identity verification beyond passwords or primary credentials.

### Supported Authentication Methods

| Method | Description |
|---|---|
| Virtual MFA | Time-based authentication application |
| Security Key | FIDO-compatible hardware security key |
| Passkey | Supported passwordless authentication credential |
| Hardware TOTP Token | Physical time-based authentication device |

### MFA Security Benefits

- Reduces password compromise risks.
- Protects privileged accounts.
- Adds authentication assurance.
- Supports sensitive operation restrictions.
- Reduces unauthorized console access.

---

### Lab 08 — Enable MFA for an IAM User

#### Step 1: Open IAM

Navigate to:

```text
IAM → Users → security-test-user
```

#### Step 2: Open Security Credentials

Locate:

```text
Multi-factor authentication (MFA)
```

#### Step 3: Assign an MFA Device

Choose a supported authenticator application or security key.

Complete device registration.

#### Step 4: Test Authentication

Sign out and sign in again using the test identity.

Complete the MFA verification.

#### Expected Result

The IAM user's console authentication requires the configured additional authentication factor.

---

### Lab 09 — Require MFA for Sensitive IAM Operations

#### Step 1: Create a Customer Managed Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenySensitiveActionsWithoutMFA",
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser",
        "iam:DeleteUser",
        "iam:CreateAccessKey",
        "iam:AttachUserPolicy"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": {
          "aws:MultiFactorAuthPresent": "false"
        }
      }
    }
  ]
}
```

#### Step 2: Attach the Policy

Attach it to a dedicated IAM test user with an existing permission to perform a selected test operation.

#### Step 3: Test Without MFA

Using an authorized IAM user session without MFA, attempt to create a test IAM user.

The operation should be denied.

#### Step 4: Test With MFA

Sign in using MFA or obtain an MFA-authenticated temporary session.

Repeat the authorized operation.

#### Expected Result

Sensitive IAM operations require an MFA-authenticated session in the demonstrated IAM user scenario.

> The aws:MultiFactorAuthPresent condition key is not a universal MFA indicator for federated identities. Federation-based MFA enforcement should be configured through the identity provider and appropriate session attributes.

---

## 10. IAM Permissions Boundaries

### Overview

A permissions boundary defines the maximum identity-based permissions that an IAM user or role can receive.

A permissions boundary does not independently grant permissions.

### Permissions Boundary Architecture

```mermaid
flowchart TD
    A[Identity-Based Policy] --> C[Effective Identity Permissions]
    B[Permissions Boundary] --> C
    C --> D[Authorized AWS Operations]
```

### Permissions Boundary Use Cases

- Delegated IAM administration.
- Restricting developer-created IAM roles.
- Preventing unauthorized permission expansion.
- Enforcing workload permission limits.
- Establishing application security boundaries.

---

### Lab 10 — Configure an IAM Permissions Boundary

#### Step 1: Create a Boundary Policy

Create:

```text
Developer-Permissions-Boundary
```

Add:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": "*"
    }
  ]
}
```

#### Step 2: Create a Dedicated Test Role

Create:

```text
BoundaryTestRole
```

Configure an appropriate trusted test principal.

#### Step 3: Attach a Permissions Policy

For this demonstration, attach:

```text
PowerUserAccess
```

#### Step 4: Configure the Permissions Boundary

Select:

```text
Developer-Permissions-Boundary
```

#### Step 5: Test Permissions

Assume the test role and attempt:

```bash
aws ec2 describe-instances
```

```bash
aws s3 ls
```

These operations should succeed when the other applicable policies permit them.

#### Step 6: Test a Restricted Operation

Use a dry-run request against a dedicated EC2 test instance.

```bash
aws ec2 stop-instances \
    --instance-ids YOUR_TEST_INSTANCE_ID \
    --dry-run
```

Expected result:

```text
UnauthorizedOperation
```

#### Expected Result

The permissions boundary restricts the role's effective identity-based permissions even when a broader managed policy is attached.

> Certain resource-based grants have different evaluation behavior. Permissions boundaries should not be treated as universal resource access restrictions.

---

## 11. IAM Session Policies

### Overview

Session policies restrict permissions available during a temporary AWS role or federated session.

The session policy cannot grant permissions beyond those available through the underlying role or identity.

### Session Policy Use Cases

- Temporary privileged access.
- Restricted third-party sessions.
- Application-specific access.
- Short-lived administrative operations.
- Fine-grained access delegation.

### Example Session Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_TEST_BUCKET/reports/*"
    }
  ]
}
```

---

### Lab 11 — Restrict Temporary Credentials Using a Session Policy

#### Step 1: Create a Test IAM Role

Create:

```text
SessionPolicyTestRole
```

Attach:

```text
AmazonS3ReadOnlyAccess
```

Configure the trust policy and source permissions.

#### Step 2: Create a Session Policy

Save the following as `session-policy.json`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_TEST_BUCKET/reports/*"
    }
  ]
}
```

#### Step 3: Prepare Test Objects

Upload:

```text
reports/report.txt
private/private.txt
```

#### Step 4: Assume the Role

Using an authorized source identity:

```bash
SESSION=$(aws sts assume-role \
    --role-arn arn:aws:iam::YOUR_ACCOUNT_ID:role/SessionPolicyTestRole \
    --role-session-name restricted-session \
    --policy file://session-policy.json \
    --duration-seconds 900)
```

#### Step 5: Configure Temporary Credentials

Run the following in a dedicated Bash session with `jq` installed.

```bash
export AWS_ACCESS_KEY_ID=$(echo "$SESSION" | \
    jq -r '.Credentials.AccessKeyId')

export AWS_SECRET_ACCESS_KEY=$(echo "$SESSION" | \
    jq -r '.Credentials.SecretAccessKey')

export AWS_SESSION_TOKEN=$(echo "$SESSION" | \
    jq -r '.Credentials.SessionToken')

unset SESSION
```

Do not print or store the credentials in source code or logs.

#### Step 6: Test Approved Access

```bash
aws s3 cp \
s3://YOUR_TEST_BUCKET/reports/report.txt \
./report.txt
```

#### Step 7: Test Restricted Access

```bash
aws s3 cp \
s3://YOUR_TEST_BUCKET/private/private.txt \
./private.txt
```

Expected result:

```text
AccessDenied
```

#### Step 8: Remove Temporary Credentials

```bash
unset AWS_ACCESS_KEY_ID
unset AWS_SECRET_ACCESS_KEY
unset AWS_SESSION_TOKEN
```

#### Expected Result

The temporary session is restricted to the approved S3 object prefix.

---

## 12. Role-Based and Attribute-Based Access Control

### Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions according to job responsibilities or organizational roles.

Examples:

- Security Administrator.
- Cloud Engineer.
- Database Administrator.
- Developer.
- Security Auditor.

### Attribute-Based Access Control

Attribute-Based Access Control (ABAC) uses attributes such as principal tags, resource tags and session tags to determine access.

### RBAC vs ABAC

| Feature | RBAC | ABAC |
|---|---|---|
| Authorization Basis | Roles | Attributes |
| Permission Management | Role-specific policies | Attribute-based policies |
| Scalability | May require additional roles | Supports dynamic access |
| Common Use Case | Department-based access | Project and environment-based access |
| AWS Implementation | IAM roles and policies | IAM tags and condition keys |

### Common ABAC Condition Keys

| Condition Key | Purpose |
|---|---|
| aws:PrincipalTag | Evaluates principal attributes |
| aws:ResourceTag | Evaluates supported resource attributes |
| aws:RequestTag | Evaluates tags included in a request |
| aws:TagKeys | Restricts tag keys |
| aws:PrincipalArn | Evaluates principal ARN |

---

### Lab 12 — Configure Attribute-Based Access Control

#### Step 1: Create Two EC2 Test Instances

Configure resource tags.

| Instance | Tag Key | Tag Value |
|---|---|---|
| Instance A | Project | Alpha |
| Instance B | Project | Beta |

#### Step 2: Create a Test IAM Role

Create:

```text
ProjectAlphaRole
```

Add the IAM role tag:

```text
Project = Alpha
```

#### Step 3: Create an ABAC Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeInstances",
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    },
    {
      "Sid": "ManageMatchingProjectInstances",
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Project": "${aws:PrincipalTag/Project}"
        }
      }
    }
  ]
}
```

#### Step 4: Attach the Policy

Attach it to `ProjectAlphaRole`.

Do not grant the test role permissions to modify authorization-related tags.

#### Step 5: Assume the Role

Use an authorized test principal.

#### Step 6: Test Instance A

```bash
aws ec2 stop-instances \
    --instance-ids INSTANCE_A_ID \
    --dry-run
```

Expected result:

```text
DryRunOperation
```

This indicates that the operation would be authorized.

#### Step 7: Test Instance B

```bash
aws ec2 stop-instances \
    --instance-ids INSTANCE_B_ID \
    --dry-run
```

Expected result:

```text
UnauthorizedOperation
```

#### Expected Result

The IAM role can manage only EC2 instances whose Project tag matches the role's Project attribute.

---

## 13. IAM Policy Conditions

### Overview

IAM policy conditions provide context-aware authorization based on request attributes, identity attributes, resource attributes, network origin and authentication context.

### Common Condition Operators

| Operator | Purpose |
|---|---|
| StringEquals | Exact string comparison |
| StringNotEquals | Negative string comparison |
| StringLike | Wildcard string comparison |
| ArnEquals | Exact ARN comparison |
| ArnLike | Wildcard ARN comparison |
| Bool | Boolean comparison |
| IpAddress | IP address or CIDR matching |
| NotIpAddress | Negative IP address matching |
| DateGreaterThan | Date comparison |
| NumericLessThan | Numeric comparison |
| Null | Checks whether a condition key exists |

### Common Global Condition Keys

| Condition Key | Purpose |
|---|---|
| aws:SourceIp | Source public IP address |
| aws:SourceVpc | Source VPC for supported endpoint requests |
| aws:SourceVpce | Source VPC endpoint |
| aws:SecureTransport | Whether HTTPS is used |
| aws:RequestedRegion | Requested AWS Region |
| aws:PrincipalOrgID | Principal's AWS organization |
| aws:PrincipalTag | Principal attributes |
| aws:ResourceTag | Supported resource attributes |
| aws:MultiFactorAuthPresent | Applicable MFA session context |

---

### Lab 13 — Restrict AWS Access Based on Region

#### Step 1: Create a Test Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "ap-south-1"
        }
      }
    }
  ]
}
```

#### Step 2: Attach the Policy

Attach it to a dedicated test role without additional EC2 permissions.

#### Step 3: Test the Approved Region

```bash
aws ec2 describe-instances \
    --region ap-south-1
```

#### Step 4: Test Another Region

```bash
aws ec2 describe-instances \
    --region us-east-1
```

Expected result:

```text
UnauthorizedOperation
```

#### Expected Result

The test identity can describe EC2 instances only in the approved Region.

---

### Lab 14 — Enforce Secure Transport Using an S3 Bucket Policy

#### Step 1: Create a Private S3 Test Bucket

Use a dedicated lab bucket.

#### Step 2: Configure the Bucket Policy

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
        "arn:aws:s3:::YOUR_TEST_BUCKET",
        "arn:aws:s3:::YOUR_TEST_BUCKET/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false",
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

#### Step 3: Verify Secure Access

Using an authorized identity:

```bash
aws s3 ls s3://YOUR_TEST_BUCKET
```

AWS CLI uses HTTPS by default.

#### Step 4: Review the Policy

Verify that the explicit deny applies to insecure requests from non-service principals.

Do not transmit real AWS credentials over unencrypted HTTP for testing.

#### Expected Result

The bucket policy enforces encrypted transport for applicable S3 requests.

---

## 14. AWS IAM Identity Center

### Overview

AWS IAM Identity Center provides centralized workforce access to AWS accounts and supported business applications.

It enables users to access multiple AWS accounts without maintaining separate IAM users in every account.

### IAM Identity Center Components

| Component | Purpose |
|---|---|
| Identity Source | Stores or supplies workforce identities |
| User | Workforce identity |
| Group | Collection of workforce identities |
| Permission Set | Defines AWS account access permissions |
| Account Assignment | Associates identities with accounts and permission sets |
| AWS Access Portal | Centralized workforce sign-in portal |
| Provisioned IAM Role | Role created in assigned AWS accounts |

### Supported Identity Sources

- IAM Identity Center directory.
- Microsoft Active Directory.
- External SAML 2.0 identity providers.

### IAM Identity Center Architecture

```mermaid
flowchart TD
    A[Workforce Users] --> B[Identity Provider]
    B --> C[IAM Identity Center]
    C --> D[Users and Groups]
    D --> E[Permission Sets]

    E --> F[Development Account]
    E --> G[Production Account]
    E --> H[Security Account]

    F --> I[Temporary Role Credentials]
    G --> I
    H --> I
```

### IAM vs IAM Identity Center

| Feature | AWS IAM | IAM Identity Center |
|---|---|---|
| Primary Scope | AWS account identities and permissions | Centralized workforce access |
| Workforce Management | IAM users or federated roles | Centralized users and groups |
| Multi-Account Access | Manually configured roles | Account assignments |
| Credentials | Long-term or temporary | Temporary AWS account credentials |
| Recommended Use | Workloads and authorization | Human workforce access |

---

### Lab 15 — Configure IAM Identity Center

#### Step 1: Enable IAM Identity Center

Open the AWS IAM Identity Center console.

For multi-account access, use an organization instance integrated with AWS Organizations.

Enable it in the selected supported Region.

#### Step 2: Configure the Identity Source

Select the IAM Identity Center directory for this demonstration.

#### Step 3: Create a User

Create:

```text
security-analyst
```

Use a valid email address that you control.

#### Step 4: Create a Group

```text
Security-Auditors
```

Add the user to the group.

#### Step 5: Create a Permission Set

Navigate to:

```text
IAM Identity Center → Permission sets
```

Configure:

| Setting | Value |
|---|---|
| Permission Set Name | SecurityAuditAccess |
| Policy | SecurityAudit |
| Session Duration | 1 hour |

#### Step 6: Assign AWS Account Access

Navigate to:

```text
IAM Identity Center → AWS accounts
```

Select a dedicated test account.

Assign:

- Group: Security-Auditors
- Permission Set: SecurityAuditAccess

#### Step 7: Access the AWS Portal

Open the AWS access portal URL.

Complete user registration and authentication.

Select the assigned account and permission set.

#### Step 8: Verify Access

Attempt to review authorized security configurations.

Verify that unauthorized administrative operations are restricted.

#### Expected Result

The workforce user accesses an AWS account through centralized identity management and temporary role credentials.

---

### Lab 16 — Configure AWS CLI Using IAM Identity Center

#### Step 1: Install AWS CLI Version 2

Verify:

```bash
aws --version
```

#### Step 2: Configure an SSO Profile

```bash
aws configure sso
```

Provide:

- SSO session name.
- AWS access portal URL.
- IAM Identity Center Region.
- Assigned AWS account.
- Assigned permission set.
- Default AWS Region.
- CLI profile name.

Use:

```text
security-sso
```

as the CLI profile name.

#### Step 3: Authenticate

```bash
aws sso login \
    --profile security-sso
```

#### Step 4: Verify Identity

```bash
aws sts get-caller-identity \
    --profile security-sso
```

#### Step 5: Access AWS Resources

```bash
aws ec2 describe-instances \
    --profile security-sso
```

#### Step 6: End the Session

```bash
aws sso logout
```

#### Expected Result

AWS CLI access is established through IAM Identity Center without manually creating permanent IAM access keys.

---

## 15. Identity Federation

### Overview

Identity federation enables users and applications authenticated by external identity providers to access AWS resources without maintaining separate long-term AWS credentials.

### Federation Standards

| Standard | Purpose |
|---|---|
| SAML 2.0 | Enterprise identity federation |
| OpenID Connect | Identity federation using signed identity tokens |
| OAuth 2.0 | Delegated authorization framework |
| SCIM | Automated user and group provisioning |

### SAML vs OIDC

| Feature | SAML | OIDC |
|---|---|---|
| Token Format | XML-based assertions | JSON Web Tokens |
| Typical Use | Enterprise workforce federation | Applications and workload federation |
| AWS STS Operation | AssumeRoleWithSAML | AssumeRoleWithWebIdentity |
| Identity Provider | Enterprise directory or IdP | OIDC-compatible provider |

### Supported Federation Integrations

- Microsoft Entra ID.
- Okta.
- Active Directory Federation Services.
- GitHub Actions OIDC.
- Kubernetes service account federation.
- Other supported SAML and OIDC identity providers.

### SAML Federation Workflow

```mermaid
sequenceDiagram
    participant User
    participant IdP as Identity Provider
    participant AWS as AWS Federation
    participant STS as AWS STS
    participant Resource as AWS Resources

    User->>IdP: Authenticate
    IdP-->>User: SAML Assertion
    User->>AWS: Submit SAML Assertion
    AWS->>STS: AssumeRoleWithSAML
    STS-->>User: Temporary Credentials
    User->>Resource: Authorized Access
```

### OIDC Federation Workflow

```mermaid
flowchart LR
    A[External Workload] --> B[OIDC Identity Provider]
    B --> C[Signed Identity Token]
    C --> D[AWS STS]
    D --> E[IAM Role]
    E --> F[Temporary Credentials]
    F --> G[AWS Resources]
```

---

### Lab 17 — Configure GitHub Actions OIDC Federation

#### Step 1: Create an IAM OIDC Provider

Navigate to:

```text
IAM → Identity providers → Add provider
```

Configure:

| Setting | Value |
|---|---|
| Provider Type | OpenID Connect |
| Provider URL | https://token.actions.githubusercontent.com |
| Audience | sts.amazonaws.com |

#### Step 2: Create an IAM Role

Create:

```text
GitHub-OIDC-SecurityRole
```

#### Step 3: Configure the Trust Policy

Replace the AWS account ID, GitHub username and repository name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::YOUR_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:YOUR_USERNAME/YOUR_REPOSITORY:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

#### Step 4: Attach Restricted Permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:DescribeInstances",
      "Resource": "*"
    }
  ]
}
```

#### Step 5: Create a GitHub Actions Workflow

Create:

```text
.github/workflows/aws-oidc.yml
```

```yaml
name: AWS OIDC Authentication

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  aws-authentication:
    runs-on: ubuntu-latest

    steps:
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::YOUR_ACCOUNT_ID:role/GitHub-OIDC-SecurityRole
          aws-region: ap-south-1

      - name: Verify AWS Identity
        run: aws sts get-caller-identity

      - name: Review EC2 Instances
        run: |
          aws ec2 describe-instances \
            --query 'Reservations[].Instances[].InstanceId'
```

#### Step 6: Execute the Workflow

Open:

```text
GitHub Repository → Actions
```

Run the workflow from the main branch.

#### Step 7: Verify Authentication

Review the workflow output.

Confirm that the AWS identity represents the assumed IAM role.

#### Expected Result

GitHub Actions authenticates to AWS using OIDC federation and temporary credentials without storing permanent AWS access keys in GitHub secrets.

> For production workflows, pin third-party GitHub Actions to reviewed full commit SHAs and configure appropriate repository and branch protection.

---

## 16. AWS Organizations and Service Control Policies

### Overview

AWS Organizations enables centralized management and governance across multiple AWS accounts.

Service Control Policies (SCPs) establish maximum available permissions for applicable principals in organization member accounts.

### AWS Organizations Components

| Component | Description |
|---|---|
| Management Account | Account responsible for organization management |
| Member Account | AWS account belonging to the organization |
| Organizational Unit | Logical grouping of accounts |
| Organization Root | Top-level organization container |
| SCP | Principal permission guardrail |
| RCP | Resource permission guardrail |
| Delegated Administrator | Member account authorized to manage supported services |

### SCP Characteristics

- SCPs do not independently grant permissions.
- SCPs apply to applicable principals in member accounts.
- SCPs can restrict member account root users.
- SCPs do not restrict principals in the management account.
- SCPs do not restrict service-linked roles.
- SCPs can be attached to roots, OUs and member accounts.
- Explicit deny statements override applicable allows.

### AWS Organizations Architecture

```mermaid
flowchart TD
    A[Organization Root] --> B[Security OU]
    A --> C[Infrastructure OU]
    A --> D[Workloads OU]
    A --> E[Sandbox OU]

    B --> F[Security Account]
    B --> G[Log Archive Account]

    C --> H[Network Account]

    D --> I[Production Account]
    D --> J[Development Account]

    E --> K[Test Account]

    L[Service Control Policies] -.-> D
    M[Restricted Sandbox Policies] -.-> E
```

---

### Lab 18 — Configure an AWS Service Control Policy

#### Prerequisites

- AWS Organizations with all features enabled.
- A dedicated member account.
- Appropriate organization administration permissions.

#### Step 1: Create an Organizational Unit

Create:

```text
Security-Lab-OU
```

#### Step 2: Move a Test Account

Move a dedicated member account into the lab OU.

Do not use a production account.

#### Step 3: Enable SCPs

Open:

```text
AWS Organizations → Policies → Service control policies
```

Enable SCPs if they are not already enabled.

#### Step 4: Create an SCP

Name:

```text
Deny-EC2-Instance-Termination
```

Add:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PreventInstanceTermination",
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*"
    }
  ]
}
```

#### Step 5: Attach the SCP

Attach the policy to:

```text
Security-Lab-OU
```

Retain the applicable FullAWSAccess policies for this deny-list demonstration.

#### Step 6: Test From the Member Account

Use an otherwise authorized test identity.

```bash
aws ec2 terminate-instances \
    --instance-ids YOUR_TEST_INSTANCE_ID \
    --dry-run
```

Expected result:

```text
UnauthorizedOperation
```

#### Step 7: Remove the Lab Policy

Detach the custom SCP after testing.

#### Expected Result

The organization-level policy prevents EC2 termination by applicable member account principals, even when their IAM policies allow the operation.

---

### Lab 19 — Restrict AWS Regions Using SCPs

#### Step 1: Create a Region Restriction Policy

Create:

```text
Restrict-EC2-Regions
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyEC2OutsideApprovedRegions",
      "Effect": "Deny",
      "Action": "ec2:*",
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

#### Step 2: Attach the Policy

Attach it to the dedicated lab OU.

#### Step 3: Test an Approved Region

```bash
aws ec2 describe-instances \
    --region ap-south-1
```

#### Step 4: Test an Unapproved Region

```bash
aws ec2 describe-instances \
    --region us-east-1
```

Expected result:

```text
UnauthorizedOperation
```

#### Step 5: Detach the Policy

Remove the lab policy after verification.

#### Expected Result

Applicable EC2 operations are restricted to the approved AWS Regions.

> Enterprise-wide Region restriction policies require careful handling of global services, service dependencies and disaster recovery requirements.

---

## 17. Resource Control Policies

### Overview

Resource Control Policies (RCPs) provide centralized authorization guardrails for supported AWS resources within organization member accounts.

Unlike SCPs, which focus on principals, RCPs focus on resources.

### SCP vs RCP

| Feature | SCP | RCP |
|---|---|---|
| Primary Scope | Principals | Resources |
| Purpose | Restrict principal permissions | Restrict resource access |
| Grants Permissions | No | No |
| External Principal Requests | Not directly restricted by destination SCP | Can restrict applicable external access |
| Attachment | Root, OU or account | Root, OU or account |
| Service Coverage | Broad applicable AWS operations | Supported AWS services |

### RCP Architecture

```mermaid
flowchart LR
    A[Internal Principal] --> B[SCP Evaluation]
    B --> C[Resource Access Request]
    D[External Principal] --> C
    C --> E[RCP Evaluation]
    E --> F[Protected AWS Resource]
```

### RCP Example

The following policy denies insecure S3 requests from applicable non-service principals.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureS3Transport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false",
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

---

### Lab 20 — Configure a Resource Control Policy

#### Step 1: Enable RCPs

Open:

```text
AWS Organizations → Policies → Resource control policies
```

Enable the policy type if required.

#### Step 2: Create a Test RCP

Name:

```text
Deny-S3-Insecure-Transport
```

Use the example policy above.

#### Step 3: Attach the Policy

Attach the RCP to the dedicated lab OU.

#### Step 4: Verify Applicable Resources

Review S3 resources belonging to the member account.

#### Step 5: Verify Normal HTTPS Access

Using an authorized member account identity:

```bash
aws s3 ls s3://YOUR_TEST_BUCKET
```

#### Step 6: Review the Policy Configuration

Verify the RCP attachment and explicit deny condition.

Do not send credentials over HTTP to demonstrate the deny.

#### Step 7: Detach the RCP

Remove the custom policy after completing the demonstration.

#### Expected Result

A centralized resource-level guardrail is established for applicable S3 resources in the selected organization scope.

---

## 18. IAM Access Analyzer

### Overview

IAM Access Analyzer helps organizations identify unintended access, analyze IAM permissions, validate policies and improve least-privilege configurations.

### IAM Access Analyzer Capabilities

| Capability | Purpose |
|---|---|
| External Access Analysis | Identifies access outside a defined zone of trust |
| Internal Access Analysis | Analyzes access paths within the supported scope |
| Unused Access Analysis | Identifies unused identities and permissions |
| Policy Validation | Identifies policy errors and security warnings |
| Policy Generation | Generates policies using supported CloudTrail activity |
| Access Preview | Evaluates potential external access before supported policy changes |
| Custom Policy Checks | Evaluates policies against specified security requirements |

### Zone of Trust

A zone of trust defines the account or organization boundary used by an external access analyzer.

Access granted outside this boundary can generate findings for supported resource types.

### Supported Resource Examples

- Amazon S3 buckets.
- IAM roles.
- AWS KMS keys.
- AWS Lambda functions.
- Amazon SQS queues.
- AWS Secrets Manager secrets.
- Other supported resource types.

---

### Lab 21 — Configure IAM Access Analyzer

#### Step 1: Create an Analyzer

Navigate to:

```text
IAM → Access Analyzer → Create analyzer
```

Configure:

| Setting | Value |
|---|---|
| Analyzer Name | security-external-access-analyzer |
| Analyzer Type | External Access |
| Zone of Trust | Current Account |

Select the appropriate Region.

#### Step 2: Create a Dedicated Test IAM Role

Create:

```text
ExternalAccessAnalysisRole
```

Do not attach resource access permissions.

#### Step 3: Configure External Trust

Use an approved second AWS account.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::YOUR_SECOND_ACCOUNT_ID:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This delegates trust to the specified external account. It does not mean only that account's root user can assume the role.

#### Step 4: Review Findings

Open the Access Analyzer findings dashboard.

Wait for analysis to complete.

Review:

- Resource ARN.
- External principal.
- Finding status.
- Granted access.
- Conditions.

#### Step 5: Remediate External Trust

Replace the external trust with an approved same-account principal or delete the test role.

#### Step 6: Verify Finding Status

Allow time for Access Analyzer to reevaluate the resource.

#### Expected Result

IAM Access Analyzer identifies supported external access and updates the finding after remediation.

---

### Lab 22 — Validate IAM Policies

#### Step 1: Create a Policy File

Create `test-policy.json`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:*",
      "Resource": "*"
    }
  ]
}
```

Do not attach this broad policy to an identity.

#### Step 2: Validate the Policy

```bash
aws accessanalyzer validate-policy \
    --policy-document file://test-policy.json \
    --policy-type IDENTITY_POLICY
```

#### Step 3: Review Validation Results

Review any:

- Errors.
- Security warnings.
- Warnings.
- Suggestions.

Policy validation does not guarantee that a policy is least privilege.

#### Step 4: Create a Restricted Policy

Replace the broad permissions with:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "iam:GetRole",
        "iam:ListRoles"
      ],
      "Resource": "*"
    }
  ]
}
```

#### Step 5: Validate Again

```bash
aws accessanalyzer validate-policy \
    --policy-document file://test-policy.json \
    --policy-type IDENTITY_POLICY
```

#### Expected Result

IAM Access Analyzer validates policy structure and provides supported security recommendations before deployment.

---

### Lab 23 — Identify Unused IAM Access

> Unused access analysis is a paid IAM Access Analyzer capability. Review pricing before enabling it.

#### Step 1: Create an Unused Access Analyzer

Navigate to IAM Access Analyzer.

Select:

```text
Unused Access
```

#### Step 2: Configure Analysis

Select the appropriate account or organization scope.

Configure the supported tracking period.

#### Step 3: Review Findings

After sufficient analysis and activity history are available, review:

- Unused IAM roles.
- Unused IAM user credentials.
- Unused permissions.
- Last accessed information.

#### Step 4: Evaluate Remediation

Before removing permissions, verify:

- Application dependencies.
- Disaster recovery requirements.
- Scheduled workloads.
- Infrequent administrative operations.
- Business ownership.

#### Step 5: Remove the Lab Analyzer

Delete the unused access analyzer after the demonstration if continuous analysis is not required.

#### Expected Result

Unused access analysis provides information that can support permission reduction and identity security improvements.

---

## 19. IAM Access Advisor and Credential Reports

### Overview

AWS IAM provides reporting capabilities that help administrators review credential configurations and service access activity.

### IAM Access Advisor

Access Advisor provides service last-accessed information for supported IAM identities and policies.

This information helps identify potentially unnecessary permissions.

### IAM Credential Report

The IAM credential report provides account-level information about IAM user and root credentials.

### Credential Report Fields

| Field | Description |
|---|---|
| user | IAM username |
| arn | Identity ARN |
| user_creation_time | User creation timestamp |
| password_enabled | Console password status |
| password_last_used | Last recorded password usage |
| mfa_active | MFA configuration status |
| access_key_1_active | First access key status |
| access_key_1_last_rotated | First key rotation timestamp |
| access_key_1_last_used_date | Last recorded key usage |
| access_key_2_active | Second access key status |

---

### Lab 24 — Generate and Analyze an IAM Credential Report

#### Step 1: Generate the Report

```bash
aws iam generate-credential-report
```

Wait until the report state is complete.

#### Step 2: Download the Report

```bash
aws iam get-credential-report \
    --query Content \
    --output text | base64 --decode \
    > credential-report.csv
```

#### Step 3: Review the Report

```bash
cat credential-report.csv
```

Identify:

- IAM users without MFA.
- Active access keys.
- Unused passwords.
- Old access keys.
- Root credential security status.

#### Step 4: Review Access Advisor

Navigate to:

```text
IAM → Roles → Select Role → Last Accessed
```

Review available service and action access information.

#### Expected Result

The credential report and Access Advisor provide visibility into identity security and potentially unnecessary access.

> Last-accessed information has coverage and reporting limitations. Lack of recorded usage alone is not sufficient justification to remove production permissions.

---

## 20. AWS Directory Service

### Overview

AWS Directory Service provides managed directory capabilities and integration with Microsoft Active Directory environments.

### Directory Service Options

| Directory Type | Purpose |
|---|---|
| AWS Managed Microsoft AD | Managed Microsoft Active Directory |
| AD Connector | Connects supported AWS services to an existing Active Directory |
| Simple AD | Samba-based directory for supported smaller environments |

### Directory Integration Architecture

```mermaid
flowchart LR
    A[Enterprise Users] --> B[Microsoft Active Directory]
    B --> C[AWS Directory Service]
    C --> D[IAM Identity Center]
    D --> E[AWS Account Access]
    C --> F[Supported AWS Applications]
```

### Security Use Cases

- Centralized enterprise authentication.
- Hybrid identity integration.
- Directory-based group management.
- Windows workload domain integration.
- Workforce access federation.
- Enterprise identity lifecycle management.

> AWS Directory Service is covered conceptually in this module because managed directories can incur continuous hourly charges and may require existing enterprise infrastructure.

---

## 21. Amazon Cognito

### Overview

Amazon Cognito provides identity management and authentication capabilities for web and mobile applications.

Unlike IAM Identity Center, which primarily manages workforce access, Amazon Cognito is designed for application users.

### Cognito Components

| Component | Purpose |
|---|---|
| User Pool | Application user directory and authentication |
| Identity Pool | Provides temporary AWS credentials to authorized identities |
| App Client | Application integration configuration |
| Identity Provider | External authentication provider |
| User Pool Group | Application user grouping |
| Lambda Trigger | Custom authentication and user lifecycle logic |

### User Pool vs Identity Pool

| Feature | User Pool | Identity Pool |
|---|---|---|
| Primary Purpose | User authentication | AWS resource authorization |
| Output | Authentication tokens | Temporary AWS credentials |
| User Directory | Supported | Not a user directory |
| AWS IAM Integration | Indirect through supported integrations | IAM role-based access |

### Cognito Authentication Architecture

```mermaid
flowchart TD
    A[Application User] --> B[Cognito User Pool]
    B --> C[Authentication Tokens]
    C --> D[Application API]
    C --> E[Cognito Identity Pool]
    E --> F[AWS STS]
    F --> G[Temporary IAM Credentials]
    G --> H[Approved AWS Resources]
```

---

### Lab 25 — Configure a Cognito User Pool

#### Step 1: Create a User Pool

Open Amazon Cognito.

Create a user pool for a test application.

#### Step 2: Configure Authentication

Configure:

- Email-based sign-in.
- Appropriate password requirements.
- Email verification.
- MFA where required.

#### Step 3: Configure an Application Client

Create a public application client for a browser-based test application.

Do not generate a client secret for an application that cannot securely store it.

#### Step 4: Configure Managed Login

Configure a Cognito domain and supported callback URL.

Use an authorized application callback address.

#### Step 5: Create a Test User

Use an email address that you control.

Complete verification and any required password change.

#### Step 6: Test Authentication

Use the configured managed login experience.

Verify successful authentication and the configured MFA behavior.

#### Expected Result

Amazon Cognito provides centralized application user authentication without creating IAM users for application customers.

---

## 22. Secrets and Credential Management

### Overview

Credential management protects passwords, API keys, database credentials, application secrets and other sensitive authentication information.

### AWS Credential Management Services

| Service | Purpose |
|---|---|
| AWS Secrets Manager | Secure secret storage and supported automatic rotation |
| Systems Manager Parameter Store | Configuration and secure parameter storage |
| AWS KMS | Encryption key management |
| AWS STS | Temporary AWS credentials |
| IAM Roles | Credential-free workload identity configuration |

### Secrets Manager vs Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---|---|---|
| Primary Purpose | Secret lifecycle management | Configuration and parameter management |
| Encryption | AWS KMS | KMS for SecureString |
| Automatic Rotation | Supported through applicable integrations | Requires separate implementation |
| Versioning | Supported | Supported |
| Pricing | Secret storage and API usage charges | Depends on parameter tier and throughput |

### Credential Security Best Practices

- Avoid hardcoded credentials.
- Prefer temporary AWS credentials.
- Store application secrets securely.
- Restrict secret retrieval permissions.
- Rotate credentials when required.
- Monitor secret access.
- Avoid exposing credentials in application logs.
- Revoke compromised credentials immediately.

---

### Lab 26 — Configure Least-Privilege Secret Access

#### Step 1: Create a Test Secret

Open AWS Secrets Manager.

Create:

```text
security-lab/application
```

Store dummy values only.

```json
{
  "username": "lab-user",
  "password": "example-test-value"
}
```

#### Step 2: Identify the Secret ARN

```bash
aws secretsmanager describe-secret \
    --secret-id security-lab/application \
    --query ARN \
    --output text
```

#### Step 3: Create an IAM Policy

Replace the resource with the complete secret ARN.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "YOUR_COMPLETE_SECRET_ARN"
    }
  ]
}
```

#### Step 4: Attach the Policy

Attach it to a dedicated test IAM role.

If using a customer-managed KMS key, configure the required KMS permissions and key policy.

#### Step 5: Verify Authorized Access

Using the test role:

```bash
aws secretsmanager get-secret-value \
    --secret-id security-lab/application \
    --query ARN \
    --output text
```

The query confirms successful retrieval without displaying the secret value.

#### Step 6: Test Unauthorized Access

Attempt to retrieve a different dedicated test secret.

```bash
aws secretsmanager get-secret-value \
    --secret-id security-lab/restricted \
    --query ARN \
    --output text
```

Expected result:

```text
AccessDeniedException
```

#### Expected Result

The test identity can retrieve only the explicitly authorized secret.

Detailed secret rotation and encryption are covered in Module 07 — Data Protection.

---

## 23. IAM Monitoring Using AWS CloudTrail

### Overview

AWS CloudTrail records supported AWS API activity, including identity creation, permission modifications, role assumptions and authentication-related events.

### Important IAM Security Events

| Event | Purpose |
|---|---|
| CreateUser | Detect IAM user creation |
| DeleteUser | Detect IAM user deletion |
| CreateAccessKey | Detect access key creation |
| UpdateAccessKey | Detect access key status changes |
| AttachUserPolicy | Detect user permission changes |
| AttachRolePolicy | Detect role permission changes |
| PutRolePolicy | Detect inline role policy changes |
| CreatePolicyVersion | Detect managed policy changes |
| SetDefaultPolicyVersion | Detect active policy version changes |
| UpdateAssumeRolePolicy | Detect trust policy changes |
| AssumeRole | Monitor role assumption |
| ConsoleLogin | Monitor console authentication |
| DeactivateMFADevice | Detect MFA removal |

---

### Lab 27 — Monitor IAM Activity Using CloudTrail

#### Step 1: Open CloudTrail

Navigate to:

```text
AWS CloudTrail → Event history
```

#### Step 2: Generate a Test IAM Event

Using an authorized administrator, create a dedicated test IAM role.

#### Step 3: Review Event History

Search for:

```text
CreateRole
```

For IAM global service events, check the applicable Region, commonly US East (N. Virginia).

#### Step 4: Inspect Event Details

Review:

- Event time.
- Event source.
- Event name.
- User identity.
- Source IP address.
- Request parameters.
- Response elements.
- Error information.

#### Step 5: Query Using AWS CLI

```bash
aws cloudtrail lookup-events \
    --region us-east-1 \
    --lookup-attributes \
    AttributeKey=EventName,AttributeValue=CreateRole
```

#### Step 6: Review Role Assumption Events

```bash
aws cloudtrail lookup-events \
    --region ap-south-1 \
    --lookup-attributes \
    AttributeKey=EventName,AttributeValue=AssumeRole
```

Use the Region where the relevant STS activity was recorded.

#### Expected Result

CloudTrail provides visibility into IAM configuration changes and role assumption activity.

---

## 24. IAM Privilege Escalation Prevention

### Overview

Privilege escalation occurs when an identity obtains permissions beyond its intended authorization level.

IAM security requires controlling sensitive permission-management operations and preventing unauthorized changes to roles, policies and trust relationships.

### Sensitive IAM Permissions

| Permission | Security Concern |
|---|---|
| iam:PassRole | Delegation of privileged roles to AWS services |
| iam:AttachUserPolicy | Modification of user permissions |
| iam:AttachRolePolicy | Modification of role permissions |
| iam:PutUserPolicy | Creation of inline user permissions |
| iam:PutRolePolicy | Creation of inline role permissions |
| iam:CreatePolicyVersion | Modification of managed policies |
| iam:SetDefaultPolicyVersion | Activation of different policy permissions |
| iam:UpdateAssumeRolePolicy | Modification of role trust |
| iam:CreateAccessKey | Creation of long-term credentials |
| iam:UpdateLoginProfile | Modification of console credentials |
| iam:TagRole | Modification of authorization-related attributes |

### IAM PassRole

The `iam:PassRole` permission allows an authorized identity to pass an IAM role to a supported AWS service.

It does not allow the identity to directly assume the role.

### PassRole Security Controls

- Restrict PassRole to approved role ARNs.
- Restrict destination services using iam:PassedToService.
- Separate deployment and administrative roles.
- Apply permissions boundaries to delegated role creation.
- Protect authorization-related tags.
- Monitor AWS service operations that receive IAM roles.

---

### Lab 28 — Restrict IAM PassRole Permissions

#### Step 1: Create an Approved Execution Role

Create:

```text
ApprovedLambdaExecutionRole
```

Configure Lambda as the trusted service.

Attach:

```text
AWSLambdaBasicExecutionRole
```

#### Step 2: Create a Restricted PassRole Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PassApprovedLambdaRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::YOUR_ACCOUNT_ID:role/ApprovedLambdaExecutionRole",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "lambda.amazonaws.com"
        }
      }
    }
  ]
}
```

#### Step 3: Attach the Policy

Attach it to a dedicated deployment test identity.

Grant separately scoped Lambda deployment permissions if performing an actual deployment.

#### Step 4: Open IAM Policy Simulator

Select the test identity.

Choose:

```text
iam:PassRole
```

#### Step 5: Test the Approved Role

Provide:

```text
arn:aws:iam::YOUR_ACCOUNT_ID:role/ApprovedLambdaExecutionRole
```

Set the condition context:

```text
iam:PassedToService = lambda.amazonaws.com
```

The result should be allowed.

#### Step 6: Test an Unapproved Role

Change the resource ARN to another role.

The result should be implicitly denied.

#### Expected Result

The deployment identity can pass only the explicitly approved role to the approved AWS service.

---

## 25. IAM Policy Simulator and Troubleshooting

### Overview

IAM Policy Simulator helps administrators evaluate identity-based permissions and supported policy conditions before applying changes or troubleshooting authorization failures.

### Policy Simulator Capabilities

- Test IAM actions.
- Evaluate resource-specific permissions.
- Identify explicit and implicit denies.
- Evaluate supported condition keys.
- Review permissions boundaries.
- Analyze supported policy combinations.

### Policy Simulator Limitations

- Does not execute actual AWS API requests.
- Does not fully reproduce every authorization scenario.
- Has limitations for cross-account access.
- Has limitations for resource-based policies and organization policies.
- May differ from live authorization results.

---

### Lab 29 — Troubleshoot IAM Permissions Using Policy Simulator

#### Step 1: Open IAM Policy Simulator

Navigate to:

```text
https://policysim.aws.amazon.com/
```

#### Step 2: Select a Test Identity

Select the dedicated S3 read-only identity created earlier.

#### Step 3: Select Amazon S3

Choose:

```text
GetObject
PutObject
DeleteObject
```

#### Step 4: Configure the Resource ARN

```text
arn:aws:s3:::YOUR_TEST_BUCKET/security-test.txt
```

#### Step 5: Run the Simulation

Review the results.

| Action | Expected Result |
|---|---|
| s3:GetObject | Allowed |
| s3:PutObject | Implicitly Denied |
| s3:DeleteObject | Implicitly Denied |

Use the exact bucket and policy associated with the test identity.

#### Step 6: Validate Using AWS CLI

Perform the corresponding authorized test operations against the dedicated bucket.

Compare the actual results with the simulation.

#### Expected Result

IAM Policy Simulator helps identify missing permissions and evaluate expected authorization behavior.

---

## 26. IAM Access Denied Troubleshooting

### Authorization Troubleshooting Workflow

```mermaid
flowchart TD
    A[AccessDenied Error] --> B[Identify Current Principal]
    B --> C[Identify Action and Resource]
    C --> D[Review Identity Policies]
    D --> E[Review Resource and Trust Policies]
    E --> F[Review Permissions Boundary]
    F --> G[Review Session Policy]
    G --> H[Review SCPs and RCPs]
    H --> I[Review Policy Conditions]
    I --> J[Review Endpoint and KMS Policies]
    J --> K[Analyze CloudTrail Events]
    K --> L[Apply Least-Privilege Remediation]
```

### Verify Current AWS Identity

```bash
aws sts get-caller-identity
```

### Review IAM Role Policies

```bash
aws iam list-attached-role-policies \
    --role-name YOUR_ROLE_NAME
```

### Review Inline Role Policies

```bash
aws iam list-role-policies \
    --role-name YOUR_ROLE_NAME
```

### Review Role Trust Policy

```bash
aws iam get-role \
    --role-name YOUR_ROLE_NAME
```

### Review Managed Policy Versions

```bash
aws iam list-policy-versions \
    --policy-arn YOUR_POLICY_ARN
```

### Decode Encoded Authorization Messages

For AWS operations that return an encoded authorization failure message:

```bash
aws sts decode-authorization-message \
    --encoded-message YOUR_ENCODED_MESSAGE
```

The calling identity requires:

```text
sts:DecodeAuthorizationMessage
```

### Common IAM Issues

| Issue | Possible Cause | Resolution |
|---|---|---|
| AccessDenied | Missing applicable allow | Review required permissions |
| Explicit deny | IAM or resource policy deny | Identify applicable deny statement |
| AssumeRole failure | Incorrect trust or source permissions | Review both authorization sides |
| ExpiredToken | Temporary credentials expired | Refresh the session |
| InvalidClientTokenId | Invalid credential configuration | Verify AWS CLI credentials |
| Cross-account failure | Missing trust or resource permissions | Review source and destination policies |
| S3 access denied | IAM, bucket or endpoint policy | Evaluate all applicable policies |
| KMS access denied | Key policy or IAM permissions | Review KMS authorization |
| Region access denied | SCP or IAM condition | Review Region restrictions |
| MFA operation denied | Missing MFA session context | Authenticate using required MFA |
| Identity Center access missing | Incorrect account assignment | Review permission set provisioning |
| PassRole denied | Role or service not approved | Review PassRole permissions |
| ABAC access denied | Principal or resource tag mismatch | Review tags and conditions |
| Boundary restriction | Action exceeds boundary | Review maximum identity permissions |
| Session restriction | Action exceeds session policy | Review temporary session configuration |
| OIDC authentication failed | Incorrect audience or subject | Review identity provider and trust policy |

---

## 27. IAM Security Best Practices

- Protect the AWS root user with MFA.
- Avoid root access keys.
- Prefer IAM Identity Center for workforce access.
- Use IAM roles for application workloads.
- Prefer temporary security credentials.
- Implement least-privilege permissions.
- Avoid unnecessary wildcard actions and resources.
- Restrict cross-account role trust.
- Use external IDs for applicable third-party access.
- Implement permissions boundaries for delegated administration.
- Use session policies for temporary access restrictions.
- Protect authorization-related resource and principal tags.
- Implement SCPs for organization-level principal governance.
- Implement RCPs for supported resource-level governance.
- Validate policies before deployment.
- Monitor external access using IAM Access Analyzer.
- Review unused identities and permissions.
- Restrict iam:PassRole permissions.
- Protect IAM policy modification operations.
- Avoid storing credentials in source code.
- Use OIDC federation for supported CI/CD workloads.
- Store application secrets in approved secret management services.
- Monitor IAM activity using AWS CloudTrail.
- Regularly review credential reports.
- Implement separation of duties.
- Establish emergency access procedures.
- Revoke compromised credentials and sessions.
- Review identity lifecycle and offboarding procedures.

---

## Resource Cleanup

After completing the hands-on labs, remove unnecessary resources.

| Resource | Cleanup Action |
|---|---|
| IAM Users | Delete dedicated test users |
| IAM Groups | Remove test users and delete unused groups |
| IAM Roles | Remove instance profiles and delete test roles |
| IAM Policies | Detach and delete unused customer managed policies |
| Access Keys | Deactivate and delete unused test credentials |
| MFA Devices | Remove test MFA registrations where required |
| Permissions Boundaries | Remove lab boundaries before deleting policies |
| IAM Identity Center | Remove test account assignments and permission sets |
| Identity Center Users | Delete dedicated test users and groups |
| AWS Organizations | Remove lab-only policies and OUs where appropriate |
| SCPs | Detach and delete custom lab policies |
| RCPs | Detach and delete custom lab policies |
| IAM Access Analyzer | Delete dedicated lab analyzers |
| OIDC Providers | Delete unused lab identity providers |
| Amazon Cognito | Delete dedicated test user pools |
| AWS Secrets Manager | Schedule deletion of lab secrets |
| Amazon EC2 | Terminate dedicated test instances |
| Amazon EBS | Delete unused lab volumes |
| Amazon S3 | Empty and delete test buckets |
| GitHub Actions | Remove unused lab workflows |
| Local Credentials | Remove temporary environment variables and unused profiles |
| Credential Reports | Securely remove unnecessary downloaded reports |

> [!WARNING]
> IAM, STS, IAM Identity Center and AWS Organizations generally do not have additional service charges. However, unused and internal access analyzers, Secrets Manager, Directory Service, Cognito usage, EC2, S3 and other supporting services may incur charges.

> [!IMPORTANT]
> Do not delete shared IAM roles, organization guardrails, identity providers, production permission sets or existing security configurations during lab cleanup.

---

## References

- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM Policy Evaluation Logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM Policy Elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html)
- [AWS Global Condition Context Keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [IAM Permissions Boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
- [AWS Security Token Service](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html)
- [AWS IAM Identity Center](https://docs.aws.amazon.com/singlesignon/)
- [AWS Organizations Documentation](https://docs.aws.amazon.com/organizations/)
- [Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [Resource Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [IAM Policy Simulator](https://policysim.aws.amazon.com/)
- [AWS Directory Service](https://docs.aws.amazon.com/directoryservice/)
- [Amazon Cognito](https://docs.aws.amazon.com/cognito/)
- [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/)
- [AWS CloudTrail](https://docs.aws.amazon.com/cloudtrail/)
- [GitHub Actions OIDC with AWS](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [AWS Pricing](https://aws.amazon.com/pricing/)

---

<div align="center">

[← Previous: Infrastructure Security](../Infrastructure%20Security/README.md) |
[Main Curriculum](../README.md) |
[Next: Data Protection →](../Data%20Protection/README.md)

</div>
