# Data Protection

## Overview

Data protection is a critical component of AWS cloud security that focuses on protecting sensitive information throughout its lifecycle, including data creation, storage, processing, transmission, backup, archival, and deletion.

AWS provides multiple security services and encryption mechanisms to ensure data confidentiality, integrity, availability, regulatory compliance, and secure access across cloud environments.

---

## AWS Services Covered

| Service | Purpose |
|---|---|
| AWS Key Management Service (KMS) | Centralized encryption key management |
| AWS CloudHSM | Dedicated hardware security modules |
| Amazon S3 | Secure object storage and data protection |
| Amazon Macie | Sensitive data discovery and classification |
| AWS Certificate Manager (ACM) | SSL/TLS certificate management |
| AWS Private CA | Private certificate authority management |
| AWS Secrets Manager | Secret storage and automatic rotation |
| AWS Systems Manager Parameter Store | Secure configuration and parameter storage |
| Amazon EBS | Block storage encryption |
| Amazon RDS | Database encryption and protection |
| Amazon DynamoDB | NoSQL database encryption |
| Amazon EFS | Secure shared file storage |
| AWS Backup | Centralized backup and recovery |
| AWS CloudTrail | Encryption and data access auditing |

---

## 1. AWS Data Protection Architecture

```mermaid
flowchart TD
    A[Application and User Data] --> B[Data Classification]
    B --> C[Amazon Macie]
    B --> D[Data Protection Controls]

    D --> E[Encryption at Rest]
    D --> F[Encryption in Transit]
    D --> G[Access Control]
    D --> H[Backup and Recovery]

    E --> I[AWS KMS]
    E --> J[AWS CloudHSM]
    F --> K[AWS Certificate Manager]
    G --> L[AWS IAM]
    G --> M[AWS Secrets Manager]
    H --> N[AWS Backup]

    I --> O[Amazon S3]
    I --> P[Amazon EBS]
    I --> Q[Amazon RDS]
    I --> R[Amazon DynamoDB]

    O --> S[AWS CloudTrail]
    P --> S
    Q --> S
    R --> S
```

### Data Protection Layers

| Layer | Security Mechanism |
|---|---|
| Data Classification | Amazon Macie |
| Identity and Authorization | IAM policies and resource policies |
| Encryption at Rest | AWS KMS and service-managed encryption |
| Encryption in Transit | TLS and HTTPS |
| Key Management | AWS KMS and CloudHSM |
| Secret Management | AWS Secrets Manager |
| Data Integrity | Checksums, hashing and digital signatures |
| Data Retention | S3 Object Lock and Backup Vault Lock |
| Data Recovery | AWS Backup and snapshots |
| Data Monitoring | CloudTrail and CloudWatch |

---

## 2. Data Classification and Data Lifecycle

### Data Classification

Data classification categorizes information according to its sensitivity, business value and regulatory requirements.

| Classification | Description | Example |
|---|---|---|
| Public | Information approved for public access | Marketing documents |
| Internal | Information restricted to organizational use | Internal documentation |
| Confidential | Sensitive business information | Financial records |
| Restricted | Highly sensitive or regulated information | Credentials, medical records, payment information |

### Data Lifecycle

```mermaid
flowchart LR
    A[Create] --> B[Classify]
    B --> C[Store]
    C --> D[Process]
    D --> E[Share]
    E --> F[Archive]
    F --> G[Secure Deletion]
```

### Data Protection Requirements

- Identify sensitive information.
- Encrypt sensitive data at rest.
- Encrypt data during transmission.
- Implement least-privilege access.
- Establish data retention policies.
- Maintain secure backups.
- Monitor data access and modifications.
- Securely delete information when retention requirements expire.

---

## 3. Encryption at Rest and Encryption in Transit

### Encryption at Rest

Encryption at rest protects information stored on persistent storage systems.

AWS services supporting encryption at rest include:

- Amazon S3.
- Amazon EBS.
- Amazon RDS.
- Amazon DynamoDB.
- Amazon EFS.
- Amazon Redshift.
- AWS Backup.

### Encryption in Transit

Encryption in transit protects information while it is transmitted between systems, applications and network endpoints.

Common mechanisms include:

- HTTPS.
- TLS.
- Mutual TLS.
- SSH.
- IPsec VPN.

### Encryption at Rest vs Encryption in Transit

| Feature | Encryption at Rest | Encryption in Transit |
|---|---|---|
| Protection | Stored information | Transmitted information |
| Common Technology | AES | TLS |
| AWS Services | KMS, CloudHSM | ACM, ELB, CloudFront |
| Example | Encrypted S3 object | HTTPS request |
| Primary Risk Addressed | Unauthorized storage access | Network interception |

---

## 4. AWS Key Management Service

### Overview

AWS Key Management Service (AWS KMS) is a managed cryptographic service used to create, manage and control encryption keys.

AWS KMS integrates with numerous AWS services to provide centralized encryption and authorization.

### AWS KMS Capabilities

- Symmetric encryption.
- Asymmetric encryption.
- Digital signing and verification.
- HMAC generation and verification.
- Envelope encryption.
- Automatic and on-demand key rotation for eligible keys.
- Key policies and grants.
- Multi-Region keys.
- Imported key material.
- Custom key stores.
- Cryptographic operation auditing.

### AWS KMS Key Types

| Key Type | Description |
|---|---|
| AWS Owned Key | Owned and managed internally by an AWS service |
| AWS Managed Key | Created and managed by AWS for use within a customer account |
| Customer Managed Key | Created and controlled by the customer |

### Key Ownership Comparison

| Feature | AWS Owned | AWS Managed | Customer Managed |
|---|---|---|---|
| Customer Visibility | No | Yes | Yes |
| Key Policy Control | No | No | Yes |
| Rotation Control | No | No | Supported for eligible keys |
| Disable Key | No | No | Yes |
| Schedule Deletion | No | No | Yes |
| Cross-Account Configuration | No | Generally unsupported | Supported |
| Monthly Key Charge | No | No | Yes |

### KMS Key Specifications

| Key Specification | Purpose |
|---|---|
| SYMMETRIC_DEFAULT | Symmetric encryption and decryption |
| RSA | Asymmetric encryption or digital signatures |
| ECC | Digital signatures and supported key agreement |
| HMAC | Message authentication |

### Common AWS KMS API Operations

| Operation | Purpose |
|---|---|
| CreateKey | Create a KMS key |
| Encrypt | Encrypt supported plaintext |
| Decrypt | Decrypt ciphertext |
| GenerateDataKey | Generate plaintext and encrypted data keys |
| GenerateDataKeyWithoutPlaintext | Generate an encrypted data key |
| ReEncrypt | Re-encrypt ciphertext using another KMS key |
| Sign | Generate a digital signature |
| Verify | Verify a digital signature |
| GenerateMac | Generate an HMAC |
| VerifyMac | Verify an HMAC |
| CreateGrant | Delegate supported key permissions |
| DisableKey | Disable cryptographic use |
| ScheduleKeyDeletion | Schedule permanent key deletion |

---

### Lab 01 — Create a Customer Managed KMS Key

#### Step 1: Open AWS KMS

Navigate to:

```text
AWS KMS → Customer managed keys → Create key
```

#### Step 2: Configure the Key

| Setting | Value |
|---|---|
| Key Type | Symmetric |
| Key Usage | Encrypt and decrypt |
| Key Material Origin | AWS KMS |
| Regionality | Single-Region |

#### Step 3: Configure the Alias

```text
alias/security-lab-key
```

#### Step 4: Configure Key Administrators

Select an authorized administrative IAM role.

#### Step 5: Configure Key Users

Select a dedicated IAM role authorized to perform encryption and decryption.

#### Step 6: Create the Key

Review the key configuration and create the key.

#### Step 7: Verify Using AWS CLI

```bash
aws kms list-aliases --region ap-south-1
```

```bash
aws kms describe-key \
    --key-id alias/security-lab-key \
    --region ap-south-1
```

#### Expected Result

A customer managed KMS key is available for encryption and decryption operations.

---

## 5. AWS KMS Key Policies

### Overview

A key policy is a resource-based policy that controls access to a KMS key.

Every KMS key has a key policy.

### KMS Authorization Mechanisms

| Mechanism | Purpose |
|---|---|
| Key Policy | Primary authorization mechanism for a KMS key |
| IAM Policy | Grants identity-based permissions when supported by the key policy |
| KMS Grant | Delegates supported cryptographic permissions |
| SCP | Restricts applicable organization principals |
| VPC Endpoint Policy | Restricts requests through a KMS VPC endpoint |

### Key Administrators vs Key Users

| Key Administrator | Key User |
|---|---|
| Manages key configuration | Performs cryptographic operations |
| Updates key policies | Encrypts and decrypts data |
| Configures rotation | Generates data keys |
| Schedules key deletion | Uses approved cryptographic operations |

Key administrators do not automatically receive cryptographic permissions unless those permissions are granted.

However, administrators with permission to modify key policies may be able to grant themselves additional access.

### Example Key Policy

Replace the account ID and IAM role names.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableAccountIAMPermissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::YOUR_ACCOUNT_ID:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowApprovedKeyUsers",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::YOUR_ACCOUNT_ID:role/SecurityKeyUserRole"
      },
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:GenerateDataKey",
        "kms:DescribeKey"
      ],
      "Resource": "*"
    }
  ]
}
```

The account principal statement enables the account to delegate KMS permissions through IAM policies.

---

### Lab 02 — Configure Least-Privilege KMS Access

#### Step 1: Create an IAM Role

Create:

```text
SecurityKeyUserRole
```

Configure an approved test principal in the trust policy.

#### Step 2: Configure the KMS Key Policy

Open the key created in Lab 01.

Add the approved role to the key policy.

Preserve the existing administrative access statements.

#### Step 3: Create an IAM Policy

Replace the resource with the complete KMS key ARN.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "YOUR_KMS_KEY_ARN"
    }
  ]
}
```

#### Step 4: Attach the Policy

Attach it to the test role.

#### Step 5: Verify Authorized Access

Assume the test role.

```bash
aws kms describe-key \
    --key-id YOUR_KMS_KEY_ARN
```

#### Step 6: Review Administrative Restrictions

Use IAM Policy Simulator to evaluate:

```text
kms:DisableKey
kms:ScheduleKeyDeletion
kms:PutKeyPolicy
```

Do not execute destructive key operations.

#### Expected Result

The approved role can perform authorized cryptographic operations but does not receive key administration permissions.

---

## 6. Encrypting and Decrypting Data Using AWS KMS

AWS KMS supports direct encryption of small amounts of data.

For symmetric KMS encryption, the plaintext limit is 4,096 bytes.

Larger files should use envelope encryption.

---

### Lab 03 — Encrypt and Decrypt a File Using AWS CLI

#### Step 1: Create a Test File

```bash
echo "AWS Security Lab - Confidential Test Data" > confidential.txt
```

#### Step 2: Encrypt the File

```bash
aws kms encrypt \
    --key-id alias/security-lab-key \
    --plaintext fileb://confidential.txt \
    --query CiphertextBlob \
    --output text \
    --region ap-south-1 \
    | base64 --decode > encrypted.bin
```

#### Step 3: Review the Encrypted File

```bash
ls -lh encrypted.bin
```

The encrypted file contains ciphertext rather than readable plaintext.

#### Step 4: Decrypt the File

```bash
aws kms decrypt \
    --ciphertext-blob fileb://encrypted.bin \
    --query Plaintext \
    --output text \
    --region ap-south-1 \
    | base64 --decode > decrypted.txt
```

#### Step 5: Verify the Data

```bash
cat decrypted.txt
```

```bash
cmp confidential.txt decrypted.txt
```

#### Expected Result

AWS KMS successfully encrypts and decrypts the test data using the customer managed key.

---

## 7. Envelope Encryption

### Overview

Envelope encryption protects data using a data encryption key, while the data encryption key itself is protected using another encryption key.

AWS KMS commonly implements envelope encryption through data keys.

### Envelope Encryption Components

| Component | Purpose |
|---|---|
| KMS Key | Protects the data encryption key |
| Plaintext Data Key | Encrypts application data |
| Encrypted Data Key | Stored alongside encrypted application data |
| Ciphertext | Encrypted application data |

### Encryption Workflow

```mermaid
flowchart TD
    A[Application] --> B[AWS KMS GenerateDataKey]
    B --> C[Plaintext Data Key]
    B --> D[Encrypted Data Key]
    C --> E[Encrypt Application Data]
    E --> F[Encrypted Data]
    F --> G[Store Encrypted Data]
    D --> G
    C --> H[Remove Plaintext Key from Memory]
```

### Decryption Workflow

```mermaid
flowchart TD
    A[Encrypted Data and Encrypted Data Key] --> B[AWS KMS Decrypt]
    B --> C[Plaintext Data Key]
    C --> D[Decrypt Application Data]
    D --> E[Original Data]
    C --> F[Remove Plaintext Key from Memory]
```

### Benefits

- Supports encryption of large files.
- Reduces direct KMS cryptographic operations.
- Separates data encryption from key management.
- Provides centralized key authorization.
- Enables scalable application encryption.

---

### Lab 04 — Generate an Encrypted Data Key

#### Step 1: Generate an Encrypted Data Key

```bash
aws kms generate-data-key-without-plaintext \
    --key-id alias/security-lab-key \
    --key-spec AES_256 \
    --query CiphertextBlob \
    --output text \
    | base64 --decode > encrypted-data-key.bin
```

#### Step 2: Verify the Encrypted Data Key

```bash
ls -lh encrypted-data-key.bin
```

#### Step 3: Review the Key Metadata

```bash
aws kms describe-key \
    --key-id alias/security-lab-key
```

#### Expected Result

An encrypted AES-256 data key is generated without exposing the plaintext key.

> For production client-side envelope encryption, use the AWS Encryption SDK or another reviewed cryptographic implementation rather than implementing custom encryption algorithms.

---

## 8. AWS KMS Encryption Context

### Overview

An encryption context is a collection of non-secret key-value pairs that provides additional authenticated information for supported symmetric KMS cryptographic operations.

The same encryption context must be supplied during decryption when it was used during encryption.

### Use Cases

- Application-specific encryption.
- Tenant isolation.
- Environment-based access restrictions.
- Cryptographic auditing.
- Context-aware key authorization.

### Example Encryption Context

```json
{
  "Application": "PaymentService",
  "Environment": "Production"
}
```

Encryption context values are not encrypted and may appear in CloudTrail logs.

Never include passwords, credentials or sensitive personal information in an encryption context.

---

### Lab 05 — Encrypt Data Using an Encryption Context

#### Step 1: Encrypt the Test File

```bash
aws kms encrypt \
    --key-id alias/security-lab-key \
    --plaintext fileb://confidential.txt \
    --encryption-context Environment=Development \
    --query CiphertextBlob \
    --output text \
    | base64 --decode > context-encrypted.bin
```

#### Step 2: Decrypt Using the Correct Context

```bash
aws kms decrypt \
    --ciphertext-blob fileb://context-encrypted.bin \
    --encryption-context Environment=Development \
    --query Plaintext \
    --output text \
    | base64 --decode
```

#### Step 3: Test an Incorrect Context

```bash
aws kms decrypt \
    --ciphertext-blob fileb://context-encrypted.bin \
    --encryption-context Environment=Production
```

Expected result:

```text
InvalidCiphertextException
```

#### Expected Result

The encrypted data can only be decrypted when the required encryption context matches.

---

## 9. AWS KMS Key Rotation

### Overview

Key rotation replaces the cryptographic key material used by an eligible KMS key.

The logical key ID and ARN remain unchanged during automatic or on-demand rotation.

Previously encrypted data remains decryptable using retained key material.

### Rotation Methods

| Method | Description |
|---|---|
| Automatic Rotation | AWS periodically rotates eligible key material |
| On-Demand Rotation | Initiates rotation for an eligible key |
| Manual Rotation | Creates a replacement key and updates application references |

### Rotation Considerations

- Automatic rotation does not re-encrypt existing application data.
- Rotation does not change the logical KMS key ID.
- AWS retains previous key material for supported decryption operations.
- Rotation does not automatically rotate application passwords or secrets.
- Rotation eligibility depends on key type and key material origin.

---

### Lab 06 — Enable Automatic KMS Key Rotation

#### Step 1: Open the Customer Managed Key

Navigate to:

```text
AWS KMS → Customer managed keys → security-lab-key
```

#### Step 2: Open Key Rotation

Enable automatic rotation for the eligible symmetric key.

#### Step 3: Configure the Rotation Period

Use a supported rotation period, such as 365 days.

#### Step 4: Verify Using AWS CLI

```bash
aws kms get-key-rotation-status \
    --key-id alias/security-lab-key
```

Alternatively:

```bash
aws kms enable-key-rotation \
    --key-id alias/security-lab-key \
    --rotation-period-in-days 365
```

#### Expected Result

Automatic key rotation is enabled for the eligible customer managed key.

---

## 10. AWS KMS Grants

### Overview

KMS grants provide a mechanism for delegating supported permissions to use a KMS key.

AWS services frequently use grants to perform cryptographic operations on behalf of customers.

### Grant Components

| Component | Purpose |
|---|---|
| Grantee Principal | Identity receiving grant permissions |
| Operations | Permitted cryptographic operations |
| Retiring Principal | Identity authorized to retire the grant |
| Constraints | Additional grant restrictions |
| Grant Token | Supports immediate grant use before eventual consistency |

### Common Use Cases

- Amazon EBS encryption.
- Temporary cryptographic authorization.
- Service-integrated encryption.
- Application-specific key delegation.

---

### Lab 07 — Create and Revoke a KMS Grant

#### Step 1: Identify the Test Role ARN

```text
arn:aws:iam::YOUR_ACCOUNT_ID:role/SecurityKeyUserRole
```

#### Step 2: Create a Grant

```bash
aws kms create-grant \
    --key-id alias/security-lab-key \
    --grantee-principal arn:aws:iam::YOUR_ACCOUNT_ID:role/SecurityKeyUserRole \
    --operations Encrypt Decrypt \
    --name SecurityLabGrant
```

Record the returned GrantId.

#### Step 3: List Grants

```bash
aws kms list-grants \
    --key-id alias/security-lab-key
```

#### Step 4: Revoke the Grant

```bash
aws kms revoke-grant \
    --key-id alias/security-lab-key \
    --grant-id YOUR_GRANT_ID
```

#### Step 5: Verify Grant Removal

```bash
aws kms list-grants \
    --key-id alias/security-lab-key
```

#### Expected Result

The grant is created and revoked successfully.

Revoking a grant does not remove permissions independently provided by IAM or key policies.

---

## 11. AWS KMS Multi-Region Keys

### Overview

Multi-Region keys are related KMS keys deployed across multiple AWS Regions.

Related multi-Region keys share key material and key IDs, enabling compatible ciphertext to be decrypted in another Region without re-encryption.

### Multi-Region Architecture

```mermaid
flowchart LR
    subgraph Mumbai
        A[Primary KMS Key]
        B[Encrypted Application Data]
        A --> B
    end

    A --> C[Replicate Key]
    B --> D[Replicate Encrypted Data]

    subgraph Hyderabad
        C --> E[Replica KMS Key]
        D --> F[Replicated Ciphertext]
        E --> G[Decrypt Data]
        F --> G
    end
```

### Single-Region vs Multi-Region Keys

| Feature | Single-Region Key | Multi-Region Key |
|---|---|---|
| Key Scope | One Region | Related keys across Regions |
| Key Material | Independent | Shared between related keys |
| Key Policy | Regional | Independently managed per Region |
| Disaster Recovery | Requires additional planning | Supports compatible cross-Region decryption |
| Pricing | Per key | Primary and replica keys charged separately |

---

### Lab 08 — Configure a Multi-Region KMS Key

#### Step 1: Create a Multi-Region Primary Key

Navigate to AWS KMS in Mumbai.

Configure:

| Setting | Value |
|---|---|
| Key Type | Symmetric |
| Regionality | Multi-Region |
| Alias | security-multi-region-key |

#### Step 2: Create a Replica Key

Open the primary key.

Select the option to create a replica key.

Choose:

```text
Asia Pacific (Hyderabad) — ap-south-2
```

#### Step 3: Configure Replica Permissions

Configure the replica key policy and authorized key users.

#### Step 4: Encrypt Data in Mumbai

```bash
aws kms encrypt \
    --key-id YOUR_PRIMARY_KEY_ARN \
    --plaintext fileb://confidential.txt \
    --region ap-south-1 \
    --query CiphertextBlob \
    --output text \
    | base64 --decode > multi-region-encrypted.bin
```

#### Step 5: Decrypt Data in Hyderabad

```bash
aws kms decrypt \
    --key-id YOUR_REPLICA_KEY_ARN \
    --ciphertext-blob fileb://multi-region-encrypted.bin \
    --region ap-south-2 \
    --query Plaintext \
    --output text \
    | base64 --decode
```

#### Expected Result

Ciphertext encrypted using the primary key can be decrypted using its related replica key in another AWS Region.

> Both primary and replica keys incur separate charges. Remove lab keys when no longer required.

---

## 12. Cross-Account KMS Access

### Overview

Cross-account KMS access allows an authorized principal in one AWS account to perform supported cryptographic operations using a customer managed key in another account.

### Authorization Requirements

- A customer managed KMS key.
- A key policy authorizing the external principal or account.
- An IAM policy authorizing the external identity.
- Appropriate service and resource permissions.
- No applicable explicit deny.

### Cross-Account Architecture

```mermaid
flowchart LR
    subgraph Account A
        A[Customer Managed KMS Key]
        B[Key Policy]
        B --> A
    end

    subgraph Account B
        C[IAM Role]
        D[IAM Permissions]
        D --> C
    end

    C --> E[Authorized KMS Request]
    E --> A
```

---

### Lab 09 — Configure Cross-Account KMS Permissions

#### Step 1: Create a Key in Account A

Create a symmetric customer managed key.

#### Step 2: Create a Role in Account B

```text
CrossAccountKeyUserRole
```

#### Step 3: Update the Key Policy in Account A

Add the following statement without removing existing administrative permissions.

```json
{
  "Sid": "AllowExternalAccountRole",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::ACCOUNT_B_ID:role/CrossAccountKeyUserRole"
  },
  "Action": [
    "kms:Encrypt",
    "kms:Decrypt",
    "kms:DescribeKey"
  ],
  "Resource": "*"
}
```

#### Step 4: Configure the IAM Policy in Account B

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "YOUR_ACCOUNT_A_KMS_KEY_ARN"
    }
  ]
}
```

#### Step 5: Verify Access

Using the role in Account B:

```bash
aws kms describe-key \
    --key-id YOUR_ACCOUNT_A_KMS_KEY_ARN \
    --region ap-south-1
```

#### Step 6: Test Encryption

```bash
aws kms encrypt \
    --key-id YOUR_ACCOUNT_A_KMS_KEY_ARN \
    --plaintext fileb://confidential.txt \
    --region ap-south-1 \
    --query CiphertextBlob \
    --output text \
    | base64 --decode > cross-account-encrypted.bin
```

#### Expected Result

The approved external role can use the customer managed KMS key across AWS accounts.

---

## 13. AWS KMS Imported Key Material and Custom Key Stores

### Imported Key Material

AWS KMS supports importing customer-generated cryptographic key material into supported KMS keys.

### Imported Key Material Considerations

- Customers control the original key material.
- Imported material can have an expiration time.
- Customers are responsible for maintaining secure copies where required.
- Expired or deleted material can make the key unavailable.
- Rotation capabilities depend on the supported key configuration.

### Custom Key Stores

Custom key stores provide additional control over the cryptographic infrastructure associated with KMS keys.

| Key Store | Description |
|---|---|
| Standard KMS Key Store | AWS-managed cryptographic infrastructure |
| CloudHSM Key Store | KMS integration with an AWS CloudHSM cluster |
| External Key Store | KMS integration with an external key management system |

### External Key Store Considerations

- External key material remains outside standard AWS KMS infrastructure.
- Customers manage the external key manager and proxy.
- External system availability affects cryptographic operations.
- Additional network latency and operational complexity may apply.

---

## 14. AWS CloudHSM

### Overview

AWS CloudHSM provides dedicated hardware security modules for customers requiring direct control over cryptographic keys and operations.

### CloudHSM Capabilities

- Dedicated hardware security modules.
- Customer-controlled cryptographic keys.
- Cryptographic user management.
- Hardware-backed encryption.
- Digital signatures.
- PKCS#11 integration.
- Java Cryptography Extension integration.
- Microsoft CNG integration.
- High-availability cluster deployment.

### AWS KMS vs AWS CloudHSM

| Feature | AWS KMS | AWS CloudHSM |
|---|---|---|
| Infrastructure | Managed cryptographic infrastructure | Dedicated HSMs |
| Administration | AWS-managed service | Customer-managed cryptographic users |
| AWS Integration | Extensive native integration | Application integration and custom key stores |
| Key Management | KMS policies and grants | HSM users and cryptographic controls |
| Operational Complexity | Lower | Higher |
| Pricing | Key and API request charges | Hourly HSM charges |
| Typical Use Case | General cloud encryption | Specialized cryptographic and compliance requirements |

### CloudHSM Architecture

```mermaid
flowchart TD
    A[Application] --> B[CloudHSM Client SDK]

    subgraph VPC
        B --> C[CloudHSM Cluster]
        C --> D[HSM - Availability Zone A]
        C --> E[HSM - Availability Zone B]
    end

    D --> F[Cryptographic Operations]
    E --> F
```

### CloudHSM Deployment Workflow

1. Create a CloudHSM cluster.
2. Select VPC subnets across Availability Zones.
3. Add hardware security modules.
4. Initialize and activate the cluster.
5. Configure the CloudHSM Client SDK.
6. Create cryptographic users.
7. Generate cryptographic keys.
8. Perform encryption and signing operations.
9. Configure backup and recovery procedures.

> AWS CloudHSM is covered conceptually because dedicated HSMs incur significant hourly charges.

---

## 15. Amazon S3 Data Protection

### Overview

Amazon S3 provides multiple security mechanisms for protecting object storage.

### Amazon S3 Security Features

| Feature | Purpose |
|---|---|
| Block Public Access | Restricts unintended public access |
| Object Ownership | Controls object ownership and ACL behavior |
| Bucket Policy | Resource-based access control |
| Default Encryption | Encrypts newly uploaded objects |
| Versioning | Maintains multiple object versions |
| Object Lock | Protects object versions against deletion or overwrite |
| Replication | Copies objects to another bucket |
| Access Points | Simplifies application-specific access management |
| Lifecycle Rules | Manages storage transitions and expiration |
| Access Logging | Records supported bucket access requests |
| CloudTrail Data Events | Audits object-level API activity |

### Amazon S3 Encryption Types

| Encryption Type | Description |
|---|---|
| SSE-S3 | Server-side encryption using S3-managed keys |
| SSE-KMS | Server-side encryption using AWS KMS keys |
| DSSE-KMS | Dual-layer server-side encryption using AWS KMS |
| SSE-C | Server-side encryption using customer-provided keys, where supported and enabled |
| Client-Side Encryption | Encrypts data before uploading to S3 |

Amazon S3 automatically applies SSE-S3 encryption to new objects unless another supported encryption configuration is selected.

### SSE-S3 vs SSE-KMS

| Feature | SSE-S3 | SSE-KMS |
|---|---|---|
| Key Management | Amazon S3 | AWS KMS |
| Customer Key Control | No | Supported |
| Key Policy | No customer-managed policy | Supported |
| KMS Auditing | No | Yes |
| Additional KMS Charges | No | May apply |
| Cross-Account Key Access | Not applicable | Supported with customer managed keys |

---

### Lab 10 — Configure S3 Encryption Using AWS KMS

#### Step 1: Create an S3 Bucket

Create a general-purpose bucket with a globally unique name.

Keep Block Public Access enabled.

#### Step 2: Configure Default Encryption

Navigate to:

```text
S3 → Bucket → Properties → Default encryption
```

Select:

```text
Server-side encryption with AWS KMS keys (SSE-KMS)
```

#### Step 3: Select the KMS Key

```text
alias/security-lab-key
```

#### Step 4: Enable S3 Bucket Key

Enable S3 Bucket Key to reduce supported KMS request volume.

#### Step 5: Upload a Test File

```bash
aws s3 cp confidential.txt \
    s3://YOUR_BUCKET_NAME/confidential.txt
```

#### Step 6: Verify Encryption

```bash
aws s3api head-object \
    --bucket YOUR_BUCKET_NAME \
    --key confidential.txt \
    --query '{Encryption:ServerSideEncryption,KMSKey:SSEKMSKeyId,BucketKey:BucketKeyEnabled}'
```

Expected encryption type:

```text
aws:kms
```

#### Expected Result

Newly uploaded objects are encrypted using the configured KMS key.

---

## 16. Amazon S3 Bucket Policies and Encryption Enforcement

### Overview

S3 bucket policies can enforce data protection requirements such as secure transport and approved encryption configurations.

### Common Security Conditions

| Condition Key | Purpose |
|---|---|
| aws:SecureTransport | Requires HTTPS |
| s3:TlsVersion | Evaluates the TLS version |
| s3:x-amz-server-side-encryption | Evaluates requested encryption type |
| s3:x-amz-server-side-encryption-aws-kms-key-id | Evaluates requested KMS key |
| aws:PrincipalOrgID | Restricts access by organization |
| aws:SourceVpce | Restricts supported requests to a VPC endpoint |

---

### Lab 11 — Enforce SSE-KMS Encryption Using a Bucket Policy

#### Step 1: Open the Test Bucket

Navigate to:

```text
S3 → Bucket → Permissions → Bucket policy
```

#### Step 2: Configure the Bucket Policy

Replace the bucket name and KMS key ARN.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyIncorrectEncryptionType",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    },
    {
      "Sid": "DenyIncorrectKMSKey",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption-aws-kms-key-id": "YOUR_KMS_KEY_ARN"
        }
      }
    }
  ]
}
```

This policy requires clients to explicitly specify the approved encryption type and KMS key ARN.

#### Step 3: Test Without Encryption Headers

```bash
aws s3 cp confidential.txt \
    s3://YOUR_BUCKET_NAME/test-denied.txt
```

Expected result:

```text
AccessDenied
```

#### Step 4: Upload Using the Approved KMS Key

```bash
aws s3 cp confidential.txt \
    s3://YOUR_BUCKET_NAME/test-encrypted.txt \
    --sse aws:kms \
    --sse-kms-key-id YOUR_KMS_KEY_ARN
```

#### Step 5: Verify Object Encryption

```bash
aws s3api head-object \
    --bucket YOUR_BUCKET_NAME \
    --key test-encrypted.txt
```

#### Expected Result

The bucket accepts uploads only when the required encryption headers specify the approved KMS key.

---

## 17. Amazon S3 Block Public Access and Object Ownership

### Block Public Access Settings

| Setting | Purpose |
|---|---|
| BlockPublicAcls | Rejects supported requests creating public ACLs |
| IgnorePublicAcls | Ignores public ACL permissions |
| BlockPublicPolicy | Rejects new public bucket policies |
| RestrictPublicBuckets | Restricts access when a bucket has a public policy |

### S3 Object Ownership Modes

| Mode | Description |
|---|---|
| Bucket Owner Enforced | Disables ACLs and makes the bucket owner own objects |
| Bucket Owner Preferred | Bucket owner can own objects uploaded with the appropriate ACL |
| Object Writer | Uploading account owns the object |

Bucket Owner Enforced is recommended for most modern S3 architectures.

---

### Lab 12 — Configure S3 Public Access Protection

#### Step 1: Open the Test Bucket

Navigate to:

```text
S3 → Bucket → Permissions
```

#### Step 2: Enable Block Public Access

Enable all four Block Public Access settings.

#### Step 3: Configure Object Ownership

Select:

```text
Bucket owner enforced
```

#### Step 4: Verify Using AWS CLI

```bash
aws s3api get-public-access-block \
    --bucket YOUR_BUCKET_NAME
```

```bash
aws s3api get-bucket-ownership-controls \
    --bucket YOUR_BUCKET_NAME
```

#### Step 5: Verify Anonymous Access

Use a harmless test object and its object URL without authentication.

The request should be denied.

#### Expected Result

The bucket remains private, and object access is managed through policies rather than ACLs.

---

## 18. Amazon S3 Versioning

### Overview

S3 Versioning maintains multiple versions of objects stored in a bucket.

It helps protect against accidental deletion, unintended modifications and application errors.

### Versioning States

| State | Description |
|---|---|
| Unversioned | Versioning has never been enabled |
| Enabled | New object versions are maintained |
| Suspended | New versioning behavior is suspended while existing versions remain |

### Versioning Workflow

```mermaid
flowchart TD
    A[Upload Object] --> B[Version 1]
    B --> C[Update Object]
    C --> D[Version 2]
    D --> E[Update Object]
    E --> F[Version 3]
    F --> G[Delete Object]
    G --> H[Delete Marker]
    H --> I[Remove Delete Marker or Restore Version]
```

---

### Lab 13 — Configure S3 Versioning and Restore an Object

#### Step 1: Enable Versioning

```bash
aws s3api put-bucket-versioning \
    --bucket YOUR_VERSIONING_BUCKET \
    --versioning-configuration Status=Enabled
```

#### Step 2: Upload Version 1

```bash
echo "Version 1" > document.txt

aws s3 cp document.txt \
    s3://YOUR_VERSIONING_BUCKET/document.txt
```

#### Step 3: Upload Version 2

```bash
echo "Version 2" > document.txt

aws s3 cp document.txt \
    s3://YOUR_VERSIONING_BUCKET/document.txt
```

#### Step 4: List Object Versions

```bash
aws s3api list-object-versions \
    --bucket YOUR_VERSIONING_BUCKET \
    --prefix document.txt
```

#### Step 5: Delete the Current Object

```bash
aws s3 rm \
    s3://YOUR_VERSIONING_BUCKET/document.txt
```

A delete marker is created.

#### Step 6: Retrieve an Earlier Version

```bash
aws s3api get-object \
    --bucket YOUR_VERSIONING_BUCKET \
    --key document.txt \
    --version-id YOUR_VERSION_ID \
    restored-document.txt
```

#### Step 7: Verify the Restored Data

```bash
cat restored-document.txt
```

#### Expected Result

Previous object versions remain recoverable after an ordinary object deletion.

---

## 19. Amazon S3 Object Lock

### Overview

S3 Object Lock uses a Write Once Read Many (WORM) model to protect object versions from unauthorized deletion or modification.

Object Lock requires S3 Versioning.

### Object Lock Modes

| Mode | Description |
|---|---|
| Governance Mode | Authorized principals can bypass retention with the required permissions |
| Compliance Mode | Protected versions cannot be deleted before retention expires, including by the root user |
| Legal Hold | Protects an object version without a predefined expiration date |

### Governance vs Compliance Mode

| Feature | Governance | Compliance |
|---|---|---|
| Retention Enforcement | Yes | Yes |
| Authorized Bypass | Supported | Not supported |
| Shorten Retention | With appropriate permissions | Not supported |
| Typical Use Case | Internal retention requirements | Strict regulatory retention |

---

### Lab 14 — Configure S3 Object Lock in Governance Mode

#### Step 1: Create a Dedicated Test Bucket

Enable Object Lock during bucket creation.

Versioning must be enabled.

#### Step 2: Upload a Test Object

```bash
aws s3 cp document.txt \
    s3://YOUR_OBJECT_LOCK_BUCKET/document.txt
```

#### Step 3: Identify the Object Version

```bash
aws s3api list-object-versions \
    --bucket YOUR_OBJECT_LOCK_BUCKET \
    --prefix document.txt
```

#### Step 4: Configure Object Retention

Use a short future retention date.

```bash
aws s3api put-object-retention \
    --bucket YOUR_OBJECT_LOCK_BUCKET \
    --key document.txt \
    --version-id YOUR_VERSION_ID \
    --retention 'Mode=GOVERNANCE,RetainUntilDate=YOUR_FUTURE_UTC_TIMESTAMP'
```

#### Step 5: Review Retention

```bash
aws s3api get-object-retention \
    --bucket YOUR_OBJECT_LOCK_BUCKET \
    --key document.txt \
    --version-id YOUR_VERSION_ID
```

#### Step 6: Attempt Version Deletion

Using a test identity without governance bypass permissions:

```bash
aws s3api delete-object \
    --bucket YOUR_OBJECT_LOCK_BUCKET \
    --key document.txt \
    --version-id YOUR_VERSION_ID
```

Expected result:

```text
AccessDenied
```

#### Expected Result

The protected object version cannot be deleted by an ordinary authorized S3 user during the retention period.

> Do not use long compliance-mode retention periods in temporary lab accounts. Protected object versions may remain undeletable until retention expires.

---

### Lab 15 — Configure S3 Legal Hold

#### Step 1: Select an Object Version

Use the Object Lock-enabled test bucket.

#### Step 2: Enable Legal Hold

```bash
aws s3api put-object-legal-hold \
    --bucket YOUR_OBJECT_LOCK_BUCKET \
    --key document.txt \
    --version-id YOUR_VERSION_ID \
    --legal-hold Status=ON
```

#### Step 3: Verify Legal Hold

```bash
aws s3api get-object-legal-hold \
    --bucket YOUR_OBJECT_LOCK_BUCKET \
    --key document.txt \
    --version-id YOUR_VERSION_ID
```

#### Step 4: Remove the Lab Legal Hold

Using an appropriately authorized identity:

```bash
aws s3api put-object-legal-hold \
    --bucket YOUR_OBJECT_LOCK_BUCKET \
    --key document.txt \
    --version-id YOUR_VERSION_ID \
    --legal-hold Status=OFF
```

#### Expected Result

Legal hold protects an object version independently of a predefined retention expiration date.

Any separately configured retention remains applicable after legal hold removal.

---

## 20. Amazon S3 Replication and Data Recovery

### Overview

Amazon S3 Replication automatically copies eligible objects between configured source and destination buckets.

### Replication Types

| Type | Purpose |
|---|---|
| Same-Region Replication | Replicates objects within the same Region |
| Cross-Region Replication | Replicates objects across Regions |
| S3 Batch Replication | Replicates eligible existing objects |
| Replication Time Control | Provides a replication-time SLA for eligible objects |

### Replication Requirements

- Versioning enabled on source and destination buckets.
- An authorized replication IAM role.
- Appropriate destination bucket permissions.
- Additional KMS permissions for SSE-KMS encrypted objects.
- Explicit replication configuration for eligible encrypted objects.

### Cross-Region Replication Architecture

```mermaid
flowchart LR
    subgraph Mumbai
        A[Source S3 Bucket]
        B[Source KMS Key]
        B --> A
    end

    A --> C[S3 Replication Role]

    subgraph Hyderabad
        C --> D[Destination S3 Bucket]
        E[Destination KMS Key]
        E --> D
    end
```

---

### Lab 16 — Configure Encrypted S3 Cross-Region Replication

#### Step 1: Create the Source Bucket

```text
Region: ap-south-1
Versioning: Enabled
Encryption: SSE-KMS
```

#### Step 2: Create the Destination Bucket

```text
Region: ap-south-2
Versioning: Enabled
Encryption: SSE-KMS
```

#### Step 3: Create a Destination KMS Key

Create an approved customer managed key in the destination Region.

#### Step 4: Create a Replication Rule

Navigate to:

```text
S3 → Source bucket → Management → Replication rules
```

#### Step 5: Configure the Destination

Select the destination bucket.

#### Step 6: Configure the IAM Role

Create or select an authorized replication role.

Ensure the role has the required:

- Source object version read permissions.
- Destination replication permissions.
- Source KMS decryption permissions.
- Destination KMS encryption permissions.

#### Step 7: Enable KMS-Encrypted Object Replication

Select the option to replicate SSE-KMS encrypted objects.

Specify the destination KMS key.

#### Step 8: Upload a Test Object

```bash
aws s3 cp confidential.txt \
    s3://YOUR_SOURCE_BUCKET/confidential.txt
```

#### Step 9: Verify Replication

```bash
aws s3api head-object \
    --bucket YOUR_SOURCE_BUCKET \
    --key confidential.txt \
    --query ReplicationStatus
```

After replication completes:

```bash
aws s3 ls s3://YOUR_DESTINATION_BUCKET/
```

#### Expected Result

Eligible encrypted objects are replicated to the destination Region and protected using the destination encryption configuration.

---

## 21. Amazon S3 Presigned URLs

### Overview

A presigned URL provides temporary access to an S3 operation using the permissions of the identity that generated the URL.

### Security Characteristics

- Time-limited access.
- Does not require the bucket to be public.
- Uses the permissions of the signing identity.
- May expire earlier when the signing credentials expire.
- Can be reused until expiration unless access is otherwise restricted.
- Should be treated as a sensitive bearer URL.

---

### Lab 17 — Generate a Secure S3 Presigned URL

#### Step 1: Upload a Test Object

```bash
aws s3 cp confidential.txt \
    s3://YOUR_PRIVATE_BUCKET/confidential.txt
```

#### Step 2: Generate a Presigned URL

```bash
aws s3 presign \
    s3://YOUR_PRIVATE_BUCKET/confidential.txt \
    --expires-in 300 \
    --region ap-south-1
```

#### Step 3: Test the URL

Open the generated URL in a private browser window.

#### Step 4: Test After Expiration

Wait until the five-minute expiration period has passed.

Access the URL again.

#### Expected Result

The private object is temporarily accessible through the signed URL and becomes inaccessible through that URL after expiration.

---

## 22. Amazon Macie

### Overview

Amazon Macie is a managed data security service that uses machine learning and pattern matching to discover sensitive information in Amazon S3.

### Amazon Macie Capabilities

- Sensitive data discovery.
- Automated sensitive data discovery.
- Sensitive data discovery jobs.
- Managed data identifiers.
- Custom data identifiers.
- S3 bucket security posture assessment.
- Sensitive data findings.
- Integration with EventBridge and Security Hub.

### Sensitive Data Examples

| Category | Example |
|---|---|
| Personally Identifiable Information | Identification numbers |
| Financial Information | Credit card numbers |
| Credentials | Supported access keys and private key patterns |
| Healthcare Information | Supported medical identifiers |
| Custom Business Information | Organization-specific identifiers |

### Macie Finding Types

| Finding Category | Description |
|---|---|
| Policy Findings | Potential S3 bucket security and configuration risks |
| Sensitive Data Findings | Sensitive information discovered in supported S3 objects |

### Amazon Macie Architecture

```mermaid
flowchart TD
    A[Amazon S3 Buckets] --> B[Amazon Macie]
    B --> C[Bucket Inventory]
    B --> D[Sensitive Data Discovery]
    D --> E[Managed Data Identifiers]
    D --> F[Custom Data Identifiers]
    E --> G[Security Findings]
    F --> G
    G --> H[AWS Security Hub]
    G --> I[Amazon EventBridge]
    I --> J[Notification or Remediation]
```

---

### Lab 18 — Discover Sensitive Data Using Amazon Macie

#### Step 1: Enable Amazon Macie

Navigate to:

```text
Amazon Macie → Get started
```

Review pricing and trial eligibility before enabling the service.

#### Step 2: Create an S3 Test Bucket

Create a private bucket.

#### Step 3: Create Synthetic Test Data

Create `customer-data.csv`.

```csv
customer_id,name,email
LAB-100001,Test User,test@example.com
LAB-100002,Demo User,demo@example.com
```

Use synthetic information only.

#### Step 4: Upload the File

```bash
aws s3 cp customer-data.csv \
    s3://YOUR_MACIE_BUCKET/customer-data.csv
```

#### Step 5: Create a Discovery Job

Navigate to:

```text
Macie → Jobs → Create job
```

Select the test bucket.

#### Step 6: Configure Job Settings

| Setting | Value |
|---|---|
| Job Type | One-time job |
| Scope | Dedicated test bucket |
| Data Identifiers | Appropriate managed or custom identifiers |

#### Step 7: Run the Job

Wait for job completion.

#### Step 8: Review Findings

Review:

- Affected bucket.
- Object name.
- Sensitive data category.
- Finding severity.
- Data identifier.
- Discovery details.

Managed identifiers may not classify every synthetic value. Use the custom identifier in Lab 19 for a more controlled demonstration.

#### Expected Result

Amazon Macie analyzes supported S3 objects and generates findings when configured sensitive data patterns are detected.

---

### Lab 19 — Configure a Custom Macie Data Identifier

#### Step 1: Open Custom Data Identifiers

Navigate to:

```text
Amazon Macie → Custom data identifiers
```

#### Step 2: Create an Identifier

```text
Name: Internal-Customer-Identifier
```

#### Step 3: Configure a Regular Expression

```regex
LAB-[0-9]{6}
```

#### Step 4: Test the Identifier

Use:

```text
LAB-100001
LAB-100002
```

#### Step 5: Create a Discovery Job

Select the custom data identifier and the previously created test bucket.

#### Step 6: Review Findings

Wait for the job to complete and review the detected customer identifiers.

#### Expected Result

Amazon Macie identifies organization-specific sensitive information using the configured custom pattern.

---

## 23. AWS Certificate Manager

### Overview

AWS Certificate Manager (ACM) provides centralized provisioning, management and renewal of supported SSL/TLS certificates.

### ACM Certificate Types

| Type | Description |
|---|---|
| ACM Public Certificate | Publicly trusted TLS certificate |
| Imported Certificate | Certificate imported from an external certificate authority |
| Private Certificate | Certificate issued through AWS Private CA |
| Exportable Public Certificate | Eligible public certificate that can be exported for supported external deployment |

### ACM Integrations

- Application Load Balancer.
- Network Load Balancer TLS listeners.
- Amazon CloudFront.
- Amazon API Gateway.
- Other supported AWS services.

### Certificate Validation Methods

| Method | Description |
|---|---|
| DNS Validation | Validates domain control through DNS records |
| Email Validation | Validates domain control through supported approval emails |

DNS validation is generally preferred for automated certificate renewal.

### HTTPS Architecture

```mermaid
flowchart LR
    A[Client Browser] -->|HTTPS 443| B[Application Load Balancer]
    C[AWS Certificate Manager] --> B
    B -->|HTTP or HTTPS| D[Application Targets]
```

TLS termination at the load balancer does not automatically encrypt traffic between the load balancer and backend targets.

Configure HTTPS target groups when backend encryption is required.

---

### Lab 20 — Request an ACM Public Certificate

#### Prerequisites

- A registered domain that you control.
- Access to the domain DNS configuration.

#### Step 1: Open AWS Certificate Manager

Select the Region where the certificate will be used.

For CloudFront, request or import the viewer certificate in `us-east-1`.

#### Step 2: Request a Public Certificate

Enter:

```text
app.example.com
```

Replace the example with your actual domain.

#### Step 3: Select DNS Validation

Request the certificate.

#### Step 4: Configure DNS Validation

Copy the ACM-provided CNAME record.

Create the record in your DNS provider.

#### Step 5: Verify Certificate Status

Wait until the certificate status becomes:

```text
Issued
```

#### Expected Result

A publicly trusted TLS certificate is issued for the verified domain.

---

### Lab 21 — Configure HTTPS Using an Application Load Balancer

#### Step 1: Deploy a Test Application

Deploy a simple web application on an EC2 instance.

#### Step 2: Create a Target Group

Register the application instance.

#### Step 3: Create an Application Load Balancer

Select the appropriate VPC and at least two supported Availability Zones.

#### Step 4: Configure Security Groups

Allow:

```text
TCP 443 from approved clients
```

Allow backend application traffic from the load balancer security group.

#### Step 5: Create an HTTPS Listener

| Setting | Value |
|---|---|
| Protocol | HTTPS |
| Port | 443 |
| Certificate | ACM certificate |
| Default Action | Forward to target group |

Select a supported modern TLS security policy.

#### Step 6: Configure DNS

Create a DNS record pointing your application domain to the load balancer.

#### Step 7: Verify HTTPS

```bash
curl -I https://YOUR_APPLICATION_DOMAIN
```

#### Step 8: Verify TLS

```bash
openssl s_client \
    -connect YOUR_APPLICATION_DOMAIN:443 \
    -servername YOUR_APPLICATION_DOMAIN
```

#### Expected Result

The application is accessible through HTTPS using the ACM-managed certificate.

---

## 24. AWS Private Certificate Authority

### Overview

AWS Private CA provides managed private certificate authority infrastructure for issuing and managing private certificates.

### Private CA Use Cases

- Internal application encryption.
- Mutual TLS authentication.
- Service-to-service authentication.
- Device authentication.
- Enterprise private PKI.
- Internal Kubernetes and workload certificates.

### Private PKI Architecture

```mermaid
flowchart TD
    A[Root Certificate Authority] --> B[Subordinate Certificate Authority]
    B --> C[Application Certificate]
    B --> D[Client Certificate]
    B --> E[Service Certificate]

    C --> F[Internal Applications]
    D --> G[Authorized Clients]
    E --> H[Internal Services]
```

### Public CA vs Private CA

| Feature | Public CA | Private CA |
|---|---|---|
| Browser Trust | Publicly trusted | Requires private trust configuration |
| Typical Use | Public websites | Internal applications |
| Certificate Issuance | Public domain validation | Organization-defined trust |
| Mutual TLS | Supported | Common enterprise use case |
| Administration | Public certificate provider | Organization-controlled PKI |

> AWS Private CA is covered conceptually because private certificate authorities and certificate issuance can incur additional charges.

---

## 25. AWS Secrets Manager

### Overview

AWS Secrets Manager securely stores, retrieves and manages sensitive application credentials.

### Supported Secret Types

- Database credentials.
- API keys.
- Application passwords.
- Authentication tokens.
- Third-party service credentials.
- Custom application secrets.

### Secrets Manager Features

- Encryption using AWS KMS.
- IAM and resource-based access control.
- Automatic rotation for supported configurations.
- Secret versioning.
- Cross-Region replication.
- CloudTrail auditing.
- Integration with AWS services.

### Secret Version Stages

| Stage | Purpose |
|---|---|
| AWSCURRENT | Current active secret version |
| AWSPREVIOUS | Previous secret version |
| AWSPENDING | Pending version used during rotation |

### Secrets Manager Architecture

```mermaid
flowchart TD
    A[Application] --> B[IAM Role]
    B --> C[AWS Secrets Manager]
    C --> D[AWS KMS]
    C --> E[Retrieve Secret]
    E --> F[Database or External Service]
    C --> G[Rotation Function]
    G --> F
    C --> H[AWS CloudTrail]
```

---

### Lab 22 — Store and Retrieve an Application Secret

#### Step 1: Open Secrets Manager

Navigate to:

```text
AWS Secrets Manager → Store a new secret
```

#### Step 2: Select Secret Type

Select:

```text
Other type of secret
```

#### Step 3: Configure Dummy Secret Values

```json
{
  "username": "application-user",
  "password": "dummy-lab-password"
}
```

#### Step 4: Configure Encryption

Select the approved KMS key or the default Secrets Manager encryption key.

#### Step 5: Configure Secret Name

```text
security-lab/application-secret
```

#### Step 6: Create the Secret

Review the configuration and store the secret.

#### Step 7: Verify Secret Metadata

```bash
aws secretsmanager describe-secret \
    --secret-id security-lab/application-secret
```

#### Step 8: Verify Secret Retrieval

```bash
aws secretsmanager get-secret-value \
    --secret-id security-lab/application-secret \
    --query ARN \
    --output text
```

#### Expected Result

The secret is stored securely and can be retrieved by an authorized identity.

---

### Lab 23 — Configure Application Access to Secrets Manager

#### Step 1: Create an IAM Role

```text
ApplicationSecretsRole
```

Configure EC2 or Lambda as the trusted service according to the selected workload.

#### Step 2: Configure Least-Privilege Permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "YOUR_COMPLETE_SECRET_ARN"
    }
  ]
}
```

For a customer managed KMS key, configure the required `kms:Decrypt` authorization.

#### Step 3: Associate the Role

Attach the role to the test application workload.

#### Step 4: Install Boto3

```bash
pip install boto3
```

#### Step 5: Create a Python Application

Create `app.py`.

```python
import boto3
import json

client = boto3.client(
    "secretsmanager",
    region_name="ap-south-1"
)

response = client.get_secret_value(
    SecretId="security-lab/application-secret"
)

secret = json.loads(response["SecretString"])

username = secret["username"]
password = secret["password"]

print("Application credentials retrieved successfully.")
```

#### Step 6: Execute the Application

```bash
python app.py
```

#### Expected Result

The application retrieves credentials using its IAM role without hardcoding AWS access keys or application passwords.

---

## 26. AWS Secrets Manager Rotation

### Overview

Secret rotation periodically replaces sensitive credentials to reduce the risk associated with long-lived secrets.

Secrets Manager supports managed rotation for applicable integrations and Lambda-based rotation for supported custom configurations.

### Rotation Workflow

```mermaid
flowchart TD
    A[Rotation Schedule] --> B[Create New Secret]
    B --> C[Update Target System]
    C --> D[Test New Credentials]
    D --> E[Promote New Secret]
    E --> F[AWSCURRENT]
    E --> G[AWSPREVIOUS]
```

### Lambda-Based Rotation Stages

| Stage | Purpose |
|---|---|
| createSecret | Creates a pending secret version |
| setSecret | Updates credentials in the target system |
| testSecret | Validates the new credentials |
| finishSecret | Promotes the pending version to current |

---

### Lab 24 — Demonstrate Secret Version Management

#### Step 1: Create a Dummy Secret

Use the secret created in Lab 22.

#### Step 2: Review Existing Versions

```bash
aws secretsmanager list-secret-version-ids \
    --secret-id security-lab/application-secret
```

#### Step 3: Create a New Dummy Secret Value

Create `new-secret.json`.

```json
{
  "username": "application-user",
  "password": "updated-dummy-lab-password"
}
```

#### Step 4: Update the Secret

```bash
aws secretsmanager put-secret-value \
    --secret-id security-lab/application-secret \
    --secret-string file://new-secret.json
```

#### Step 5: Review Version Stages

```bash
aws secretsmanager list-secret-version-ids \
    --secret-id security-lab/application-secret \
    --query 'Versions[].{Version:VersionId,Stages:VersionStages}'
```

#### Step 6: Verify the Application

Run the application created in Lab 23.

#### Expected Result

The application retrieves the current secret version while the previous version remains available according to Secrets Manager version management.

> Updating a secret value alone does not rotate credentials in an external database or application. Actual rotation must update and validate the target system.

---

### Lab 25 — Configure Automatic Database Secret Rotation

#### Prerequisites

- A dedicated supported RDS database.
- A Secrets Manager secret associated with the database.
- Appropriate IAM, KMS and network permissions.

#### Step 1: Create an RDS Database

Use a dedicated test database with private network access.

#### Step 2: Configure Secret Management

Use RDS-managed master credentials where supported, or create an appropriately configured database secret.

#### Step 3: Configure Rotation

Open the associated secret in Secrets Manager.

Enable automatic rotation using the supported managed or Lambda-based configuration.

#### Step 4: Configure the Rotation Schedule

Select a supported rotation interval.

#### Step 5: Initiate Rotation

Use the supported Rotate secret option.

#### Step 6: Verify Rotation Status

Review secret metadata and version stages.

#### Step 7: Test Database Connectivity

Connect using the current secret through an authorized application or database client.

#### Expected Result

The database credential and corresponding secret are updated through the configured rotation mechanism.

> RDS, Secrets Manager, Lambda and supporting infrastructure may incur charges.

---

## 27. AWS Systems Manager Parameter Store

### Overview

Parameter Store provides centralized storage for application configuration values and sensitive parameters.

### Parameter Types

| Type | Description |
|---|---|
| String | Plain text configuration value |
| StringList | Comma-separated configuration values |
| SecureString | KMS-encrypted parameter value |

### Secrets Manager vs Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---|---|---|
| Primary Purpose | Secret lifecycle management | Configuration management |
| Encryption | KMS | KMS for SecureString |
| Automatic Rotation | Supported | Requires separate implementation |
| Versioning | Supported | Supported |
| Hierarchical Paths | Supported naming conventions | Native hierarchical parameters |
| Pricing | Secret and API charges | Depends on tier and throughput |

---

### Lab 26 — Store an Encrypted SecureString Parameter

#### Step 1: Create a SecureString Parameter

```bash
aws ssm put-parameter \
    --name /security-lab/application/password \
    --value "dummy-test-password" \
    --type SecureString \
    --key-id alias/security-lab-key
```

Use dummy values only for command-line demonstrations.

#### Step 2: Retrieve Without Decryption

```bash
aws ssm get-parameter \
    --name /security-lab/application/password
```

#### Step 3: Verify Authorized Decryption

```bash
aws ssm get-parameter \
    --name /security-lab/application/password \
    --with-decryption \
    --query Parameter.Name \
    --output text
```

#### Step 4: Configure Restricted IAM Access

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ssm:GetParameter",
      "Resource": "arn:aws:ssm:ap-south-1:YOUR_ACCOUNT_ID:parameter/security-lab/application/password"
    },
    {
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "YOUR_KMS_KEY_ARN"
    }
  ]
}
```

#### Expected Result

The application parameter is encrypted using KMS and accessible only through the required authorization.

---

## 28. Amazon EBS Encryption

### Overview

Amazon EBS encryption protects block storage volumes and associated snapshots.

### EBS Encryption Protects

- Data stored on encrypted volumes.
- Supported data transferred between EC2 instances and encrypted EBS volumes.
- Snapshots created from encrypted volumes.
- Volumes created from encrypted snapshots.

### EBS Encryption Architecture

```mermaid
flowchart TD
    A[EC2 Instance] --> B[Encrypted EBS Volume]
    C[AWS KMS] --> B
    B --> D[Encrypted Snapshot]
    D --> E[Encrypted Restored Volume]
```

---

### Lab 27 — Enable EBS Encryption by Default

#### Step 1: Open the EC2 Dashboard

Navigate to the EBS encryption account settings.

#### Step 2: Enable Encryption by Default

Select the default encryption key.

Use the approved customer managed KMS key if required.

#### Step 3: Verify Using AWS CLI

```bash
aws ec2 get-ebs-encryption-by-default \
    --region ap-south-1
```

```bash
aws ec2 get-ebs-default-kms-key-id \
    --region ap-south-1
```

#### Expected Result

New EBS volumes and applicable snapshot copies in the selected Region are encrypted by default.

Existing unencrypted volumes are not automatically encrypted.

---

### Lab 28 — Convert an Unencrypted EBS Volume to an Encrypted Volume

#### Step 1: Identify an Unencrypted Test Volume

Use a dedicated non-production EBS volume.

#### Step 2: Create a Snapshot

```bash
aws ec2 create-snapshot \
    --volume-id YOUR_VOLUME_ID \
    --description "Security lab source snapshot"
```

Wait for snapshot completion.

#### Step 3: Create an Encrypted Snapshot Copy

```bash
aws ec2 copy-snapshot \
    --source-region ap-south-1 \
    --source-snapshot-id YOUR_SOURCE_SNAPSHOT_ID \
    --encrypted \
    --kms-key-id YOUR_KMS_KEY_ARN \
    --region ap-south-1
```

Wait for the copied snapshot to complete.

#### Step 4: Create an Encrypted Volume

```bash
aws ec2 create-volume \
    --snapshot-id YOUR_ENCRYPTED_SNAPSHOT_ID \
    --availability-zone ap-south-1a \
    --volume-type gp3 \
    --region ap-south-1
```

#### Step 5: Verify Encryption

```bash
aws ec2 describe-volumes \
    --volume-ids YOUR_NEW_VOLUME_ID \
    --query 'Volumes[].{Encrypted:Encrypted,KMSKey:KmsKeyId}'
```

#### Step 6: Attach the Encrypted Volume

Attach the volume to an authorized test EC2 instance in the same Availability Zone.

Verify the filesystem and data before removing the original volume.

#### Expected Result

Data from the unencrypted volume is migrated to an encrypted EBS volume using an encrypted snapshot copy.

---

## 29. Amazon RDS Data Protection

### Overview

Amazon RDS provides encryption, network isolation, authentication, backup and recovery capabilities for relational databases.

### RDS Security Features

| Feature | Purpose |
|---|---|
| Storage Encryption | Protects database storage using KMS |
| TLS | Encrypts database connections |
| IAM Database Authentication | Temporary database authentication for supported engines |
| Secrets Manager | Secure database credential management |
| Automated Backups | Supports point-in-time recovery |
| Database Snapshots | Creates recoverable database copies |
| Security Groups | Restricts database network access |
| Database Logging | Provides operational and security visibility |

### RDS Encryption Coverage

- Database storage.
- Automated backups.
- Encrypted database snapshots.
- Supported read replicas.
- Database logs stored within encrypted database storage.

---

### Lab 29 — Create an Encrypted RDS Database

#### Step 1: Open Amazon RDS

Navigate to:

```text
RDS → Databases → Create database
```

#### Step 2: Select a Database Engine

Select MySQL or PostgreSQL.

#### Step 3: Configure Database Settings

| Setting | Value |
|---|---|
| Deployment | Single-AZ test deployment |
| Public Access | No |
| Storage Encryption | Enabled |
| KMS Key | Approved KMS key |
| Credentials | Securely managed |
| Backup Retention | Short lab retention period |

#### Step 4: Configure Network Access

Allow database traffic only from the approved application security group.

#### Step 5: Create the Database

Wait until the database becomes available.

#### Step 6: Verify Encryption

```bash
aws rds describe-db-instances \
    --db-instance-identifier YOUR_DB_IDENTIFIER \
    --query 'DBInstances[].{Encrypted:StorageEncrypted,KMSKey:KmsKeyId,Public:PubliclyAccessible}'
```

#### Expected Result

The RDS database uses encrypted storage and restricted network access.

---

### Lab 30 — Encrypt an Existing Unencrypted RDS Database

#### Step 1: Create a Snapshot

Create a manual snapshot of a dedicated unencrypted test database.

#### Step 2: Copy the Snapshot

Select the snapshot and choose Copy snapshot.

Enable encryption and select the approved KMS key.

#### Step 3: Restore the Encrypted Snapshot

Restore the encrypted snapshot to a new database instance.

#### Step 4: Verify Encryption

```bash
aws rds describe-db-instances \
    --db-instance-identifier YOUR_ENCRYPTED_DB_IDENTIFIER \
    --query 'DBInstances[].{Encrypted:StorageEncrypted,KMSKey:KmsKeyId}'
```

#### Step 5: Validate the Restored Database

Verify application connectivity, database contents and security settings.

#### Expected Result

An encrypted database is created from the original database snapshot.

The existing unencrypted database is not modified in place.

---

### Lab 31 — Configure an Encrypted RDS MySQL Connection

#### Step 1: Download the RDS CA Bundle

```bash
curl -O \
https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
```

#### Step 2: Connect Using TLS

Using a compatible MySQL client:

```bash
mysql \
    --host=YOUR_RDS_ENDPOINT \
    --user=YOUR_DATABASE_USER \
    --password \
    --ssl-mode=VERIFY_IDENTITY \
    --ssl-ca=global-bundle.pem
```

#### Step 3: Verify TLS

Inside the MySQL session:

```sql
SHOW SESSION STATUS LIKE 'Ssl_cipher';
```

#### Step 4: Review the Result

A negotiated TLS cipher should be displayed.

#### Expected Result

The database connection is encrypted and the server identity is verified using the trusted RDS CA bundle.

---

## 30. Amazon DynamoDB Encryption

### Overview

Amazon DynamoDB encrypts stored table data at rest.

### DynamoDB Encryption Options

| Key Type | Description |
|---|---|
| AWS Owned Key | Default service-managed encryption |
| AWS Managed Key | AWS-managed KMS key |
| Customer Managed Key | Customer-controlled KMS key |

### Additional Security Features

- IAM-based authorization.
- Fine-grained access control.
- VPC endpoints.
- Point-in-time recovery.
- On-demand backups.
- CloudTrail auditing for supported events.

---

### Lab 32 — Create an Encrypted DynamoDB Table

#### Step 1: Open DynamoDB

Navigate to:

```text
DynamoDB → Tables → Create table
```

#### Step 2: Configure the Table

| Setting | Value |
|---|---|
| Table Name | SecurityLabTable |
| Partition Key | id |
| Key Type | String |
| Capacity Mode | On-demand |

#### Step 3: Configure Encryption

Select the customer managed KMS key.

#### Step 4: Create the Table

Wait until the table becomes active.

#### Step 5: Insert a Test Item

```bash
aws dynamodb put-item \
    --table-name SecurityLabTable \
    --item '{"id":{"S":"001"},"data":{"S":"Security Lab"}}'
```

#### Step 6: Verify Encryption

```bash
aws dynamodb describe-table \
    --table-name SecurityLabTable \
    --query 'Table.SSEDescription'
```

#### Expected Result

The DynamoDB table uses the configured customer managed KMS key for encryption at rest.

---

## 31. Amazon EFS Encryption

### Overview

Amazon Elastic File System provides managed shared file storage for supported compute workloads.

### EFS Security Mechanisms

- Encryption at rest using AWS KMS.
- Encryption in transit using TLS.
- IAM authorization.
- File system resource policies.
- POSIX permissions.
- EFS access points.
- Mount target security groups.

### EFS Security Architecture

```mermaid
flowchart LR
    A[EC2 Instance] -->|TLS| B[EFS Mount Target]
    B --> C[Encrypted EFS File System]
    D[AWS KMS] --> C
    E[EFS Access Point] --> C
    F[IAM and File System Policy] --> C
```

---

### Lab 33 — Configure an Encrypted EFS File System

#### Step 1: Create an EFS File System

Enable encryption at rest.

Select an approved KMS key.

#### Step 2: Configure Mount Targets

Create mount targets in the appropriate VPC subnets.

#### Step 3: Configure Security Groups

Allow NFS traffic:

```text
TCP 2049
```

Restrict the source to the approved EC2 security group.

#### Step 4: Install EFS Utilities

On Amazon Linux 2023:

```bash
sudo dnf install -y amazon-efs-utils
```

#### Step 5: Create a Mount Directory

```bash
sudo mkdir -p /mnt/efs
```

#### Step 6: Mount Using TLS

```bash
sudo mount -t efs \
    -o tls \
    YOUR_FILE_SYSTEM_ID:/ \
    /mnt/efs
```

#### Step 7: Verify the Mount

```bash
df -h
```

#### Step 8: Create a Test File

```bash
echo "Encrypted EFS Lab" \
    | sudo tee /mnt/efs/security-test.txt
```

#### Expected Result

The EFS file system provides encrypted storage and TLS-protected client communication.

---

## 32. AWS Backup

### Overview

AWS Backup provides centralized backup management and recovery for supported AWS resources.

### Supported Resource Examples

- Amazon EBS.
- Amazon EC2.
- Amazon RDS.
- Amazon DynamoDB.
- Amazon EFS.
- Amazon S3.
- Amazon FSx.
- Other supported AWS workloads.

### AWS Backup Components

| Component | Purpose |
|---|---|
| Backup Plan | Defines backup schedules and retention |
| Backup Rule | Defines individual backup requirements |
| Backup Vault | Stores recovery points |
| Recovery Point | Recoverable backup |
| Resource Assignment | Selects resources for protection |
| Backup Job | Creates a recovery point |
| Restore Job | Restores data from a recovery point |
| Copy Job | Copies supported recovery points |

### AWS Backup Architecture

```mermaid
flowchart TD
    A[Protected AWS Resources] --> B[AWS Backup Plan]
    B --> C[Backup Rules]
    C --> D[Backup Vault]
    E[AWS KMS] --> D
    D --> F[Recovery Points]
    F --> G[Cross-Region Backup Copy]
    F --> H[Cross-Account Backup Copy]
    F --> I[Restore Job]
```

---

### Lab 34 — Configure an AWS Backup Plan

#### Step 1: Create a Backup Vault

Navigate to:

```text
AWS Backup → Backup vaults → Create backup vault
```

Configure:

```text
Vault Name: SecurityLabBackupVault
```

Select an approved KMS key.

Backup encryption behavior varies by protected resource type.

#### Step 2: Create a Backup Plan

```text
Plan Name: SecurityLabBackupPlan
```

#### Step 3: Configure the Backup Rule

| Setting | Value |
|---|---|
| Frequency | Daily |
| Backup Vault | SecurityLabBackupVault |
| Retention | Short lab retention period |

#### Step 4: Assign Resources

Select a dedicated EBS volume or another supported test resource.

#### Step 5: Create an On-Demand Backup

Initiate a backup for the selected test resource.

#### Step 6: Monitor Backup Jobs

Wait until the job status becomes:

```text
Completed
```

#### Step 7: Verify the Recovery Point

Review the backup vault and recovery point details.

#### Expected Result

AWS Backup creates a recoverable backup of the selected resource.

---

### Lab 35 — Restore a Resource Using AWS Backup

#### Step 1: Open the Backup Vault

Select:

```text
SecurityLabBackupVault
```

#### Step 2: Select a Recovery Point

Choose the completed EBS backup.

#### Step 3: Initiate Restore

Configure:

- Target Availability Zone.
- Volume type.
- Appropriate IAM restore role.
- Supported encryption configuration.

#### Step 4: Monitor Restore Jobs

Wait for successful completion.

#### Step 5: Verify the Restored Volume

Open the EC2 console and review the newly restored EBS volume.

#### Step 6: Validate Data

Attach the restored volume to an authorized test instance.

Verify the expected filesystem and test data.

#### Expected Result

The selected resource is successfully recovered from its AWS Backup recovery point.

---

## 33. AWS Backup Vault Lock

### Overview

AWS Backup Vault Lock protects supported recovery points against unauthorized deletion and retention modification.

### Vault Lock Modes

| Mode | Description |
|---|---|
| Governance Mode | Authorized administrators can modify or remove the lock |
| Compliance Mode | Lock becomes immutable after the configured grace period |

### Vault Lock Use Cases

- Ransomware recovery protection.
- Regulatory backup retention.
- Protection against accidental backup deletion.
- Immutable recovery architecture.
- Separation of backup administration duties.

---

### Lab 36 — Configure Backup Vault Lock in Governance Mode

#### Step 1: Create a Dedicated Backup Vault

```text
SecurityGovernanceVault
```

#### Step 2: Configure Governance Lock

```bash
aws backup put-backup-vault-lock-configuration \
    --backup-vault-name SecurityGovernanceVault \
    --min-retention-days 1 \
    --max-retention-days 7
```

Omitting the compliance-mode changeable period creates a governance-mode configuration.

#### Step 3: Verify the Configuration

```bash
aws backup describe-backup-vault \
    --backup-vault-name SecurityGovernanceVault
```

#### Step 4: Remove the Lab Lock

Using an authorized administrator:

```bash
aws backup delete-backup-vault-lock-configuration \
    --backup-vault-name SecurityGovernanceVault
```

#### Expected Result

The backup vault retention guardrail is configured and removed successfully in governance mode.

> Do not configure permanent compliance-mode Vault Lock in temporary lab environments without understanding its irreversible retention implications.

---

## 34. Cross-Account and Cross-Region Backup

### Overview

Cross-account and cross-Region backup strategies help protect recovery points from account compromise, accidental deletion and regional disruptions.

### Enterprise Backup Architecture

```mermaid
flowchart TD
    subgraph Production Account
        A[Production Workloads]
        A --> B[Primary Backup Vault]
    end

    subgraph Backup Account
        B --> C[Cross-Account Backup Vault]
        C --> D[Vault Lock]
    end

    subgraph Secondary Region
        B --> E[Disaster Recovery Vault]
    end

    F[Security Administrators] --> C
    G[Recovery Team] --> H[Authorized Restore]
    C --> H
    E --> H
```

### Security Requirements

- Supported resource types and copy operations.
- Appropriate AWS Organizations configuration for cross-account backup.
- Destination backup vault access policy.
- Appropriate KMS key permissions.
- Separate backup administration roles.
- Recovery testing.
- Immutable retention controls where required.

### Logically Air-Gapped Vault

AWS Backup logically air-gapped vaults provide additional isolation for supported recovery points.

They support immutable backup protection and supported recovery-sharing workflows.

### Standard vs Logically Air-Gapped Vault

| Feature | Standard Vault | Logically Air-Gapped Vault |
|---|---|---|
| Primary Purpose | Centralized backup storage | Additional backup isolation |
| Encryption | Depends on resource and vault configuration | AWS-owned encryption key |
| Vault Lock | Optional configuration | Compliance-mode protection |
| Recovery Sharing | Standard supported mechanisms | Supported AWS RAM sharing |
| Typical Use Case | General backup management | Cyber resilience and ransomware recovery |

---

## 35. Data Integrity and Digital Signatures

### Overview

Data integrity ensures that information remains accurate and has not been modified without authorization.

### Data Integrity Mechanisms

| Mechanism | Purpose |
|---|---|
| Hashing | Detects data changes |
| Checksums | Verifies data integrity |
| Digital Signatures | Verifies authenticity and integrity |
| HMAC | Provides keyed message authentication |
| S3 Versioning | Maintains previous object versions |
| Object Lock | Prevents unauthorized object version modification |

---

### Lab 37 — Verify File Integrity Using SHA-256

#### Step 1: Create a Test File

```bash
echo "Original security document" > integrity-test.txt
```

#### Step 2: Generate a SHA-256 Checksum

```bash
sha256sum integrity-test.txt > checksum.sha256
```

#### Step 3: Verify File Integrity

```bash
sha256sum -c checksum.sha256
```

Expected result:

```text
integrity-test.txt: OK
```

#### Step 4: Modify the File

```bash
echo "Modified content" >> integrity-test.txt
```

#### Step 5: Verify Again

```bash
sha256sum -c checksum.sha256
```

Expected result:

```text
integrity-test.txt: FAILED
```

#### Expected Result

The checksum detects changes made to the original file.

A checksum must itself be protected from unauthorized modification.

---

### Lab 38 — Generate and Verify a Digital Signature Using AWS KMS

#### Step 1: Create an Asymmetric KMS Key

Configure:

| Setting | Value |
|---|---|
| Key Type | Asymmetric |
| Key Specification | RSA_2048 |
| Key Usage | Sign and verify |
| Alias | security-signing-key |

#### Step 2: Create a Test Document

```bash
echo "Approved security document" > signed-document.txt
```

#### Step 3: Generate a Digital Signature

```bash
aws kms sign \
    --key-id alias/security-signing-key \
    --message fileb://signed-document.txt \
    --message-type RAW \
    --signing-algorithm RSASSA_PSS_SHA_256 \
    --query Signature \
    --output text \
    | base64 --decode > signature.bin
```

#### Step 4: Verify the Signature

```bash
aws kms verify \
    --key-id alias/security-signing-key \
    --message fileb://signed-document.txt \
    --message-type RAW \
    --signature fileb://signature.bin \
    --signing-algorithm RSASSA_PSS_SHA_256
```

Expected result:

```json
{
  "SignatureValid": true
}
```

Additional response fields may also be returned.

#### Step 5: Modify the Document

```bash
echo "Unauthorized modification" >> signed-document.txt
```

#### Step 6: Verify Again

Repeat the verification command.

Expected result:

```text
KMSInvalidSignatureException
```

#### Expected Result

The digital signature verifies the original document and detects subsequent unauthorized modifications.

---

## 36. Data Protection Monitoring Using AWS CloudTrail

### Overview

AWS CloudTrail records supported AWS API operations associated with encryption, secret access, backup management and storage configuration.

### Important Data Protection Events

| Event | Service | Purpose |
|---|---|---|
| CreateKey | KMS | Detect key creation |
| DisableKey | KMS | Detect key disabling |
| ScheduleKeyDeletion | KMS | Detect scheduled key deletion |
| PutKeyPolicy | KMS | Detect key policy modification |
| CreateGrant | KMS | Detect cryptographic permission delegation |
| Decrypt | KMS | Monitor supported decryption activity |
| GetSecretValue | Secrets Manager | Monitor secret retrieval |
| RotateSecret | Secrets Manager | Monitor secret rotation |
| PutBucketPolicy | S3 | Detect bucket policy modification |
| PutBucketEncryption | S3 | Detect encryption configuration changes |
| DeleteObject | S3 | Monitor object deletion through data events |
| DeleteRecoveryPoint | AWS Backup | Detect backup deletion |
| DeleteBackupVaultLockConfiguration | AWS Backup | Detect retention guardrail removal |

---

### Lab 39 — Monitor KMS Activity Using CloudTrail

#### Step 1: Perform a Test Encryption Operation

Use the KMS key created earlier.

#### Step 2: Open CloudTrail Event History

Navigate to:

```text
AWS CloudTrail → Event history
```

#### Step 3: Filter KMS Events

Search for:

```text
Event source: kms.amazonaws.com
```

#### Step 4: Review Event Details

Review:

- Event name.
- Event time.
- User identity.
- Source IP address.
- Request parameters.
- KMS key ARN.
- Error details.

#### Step 5: Query Using AWS CLI

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
    AttributeKey=EventSource,AttributeValue=kms.amazonaws.com \
    --region ap-south-1
```

#### Expected Result

CloudTrail provides visibility into supported KMS management and cryptographic API operations.

---

### Lab 40 — Monitor S3 Object-Level Access

#### Step 1: Create a CloudTrail Trail

Configure a dedicated trail with a private log destination.

#### Step 2: Enable S3 Data Events

Select the dedicated S3 test bucket.

Configure the required read and write event selectors.

#### Step 3: Generate Test Activity

```bash
aws s3 cp document.txt \
    s3://YOUR_MONITORED_BUCKET/document.txt
```

```bash
aws s3 cp \
    s3://YOUR_MONITORED_BUCKET/document.txt \
    ./downloaded-document.txt
```

#### Step 4: Review Delivered CloudTrail Logs

Inspect the configured log destination or supported log analysis integration.

Search for:

```text
PutObject
GetObject
```

S3 object-level data events are not displayed in the standard CloudTrail Event history.

#### Expected Result

CloudTrail records configured object-level access events for the selected bucket.

> CloudTrail data events, log storage and additional analysis services may incur charges.

---

## 37. Automated Data Protection Monitoring

### Overview

AWS security services can be integrated to detect data protection violations and notify security teams.

### Monitoring Architecture

```mermaid
flowchart TD
    A[AWS Resources] --> B[AWS Config]
    A --> C[AWS CloudTrail]
    A --> D[Amazon Macie]

    B --> E[AWS Security Hub]
    D --> E

    C --> F[Amazon EventBridge]
    E --> F

    F --> G[Amazon SNS]
    F --> H[AWS Lambda]

    G --> I[Security Team]
    H --> J[Approved Remediation]
```

### Common AWS Config Rules

| Rule | Purpose |
|---|---|
| s3-bucket-server-side-encryption-enabled | Evaluates S3 default encryption |
| s3-bucket-ssl-requests-only | Evaluates HTTPS enforcement |
| encrypted-volumes | Evaluates attached EBS volume encryption |
| rds-storage-encrypted | Evaluates RDS storage encryption |
| cmk-backing-key-rotation-enabled | Evaluates applicable KMS key rotation |
| s3-bucket-versioning-enabled | Evaluates S3 Versioning |
| dynamodb-table-encryption-enabled | Evaluates DynamoDB encryption configuration |
| secretsmanager-rotation-enabled-check | Evaluates secret rotation configuration |

---

### Lab 41 — Monitor Data Protection Compliance Using AWS Config

#### Step 1: Enable AWS Config

Configure resource recording for the required test resource types.

Review AWS Config pricing before enabling recording.

#### Step 2: Add Managed Rules

Select:

```text
encrypted-volumes
rds-storage-encrypted
s3-bucket-ssl-requests-only
s3-bucket-versioning-enabled
```

#### Step 3: Evaluate Resources

Wait for the initial compliance evaluation.

#### Step 4: Review Compliance Results

Review:

- Compliant resources.
- Noncompliant resources.
- Resource identifiers.
- Evaluation timestamps.

#### Step 5: Remediate a Test Resource

For example, enable versioning on a dedicated unversioned S3 bucket.

#### Step 6: Verify Compliance

Wait for the next applicable rule evaluation.

#### Expected Result

AWS Config identifies data protection configuration violations and tracks remediation status.

---

### Lab 42 — Configure KMS Key Deletion Notifications

#### Step 1: Create an SNS Topic

```text
security-data-protection-alerts
```

#### Step 2: Create an Email Subscription

Subscribe an authorized email address and confirm the subscription.

#### Step 3: Create an EventBridge Rule

Select the default event bus.

Configure the following event pattern:

```json
{
  "source": [
    "aws.kms"
  ],
  "detail-type": [
    "AWS API Call via CloudTrail"
  ],
  "detail": {
    "eventSource": [
      "kms.amazonaws.com"
    ],
    "eventName": [
      "ScheduleKeyDeletion",
      "DisableKey",
      "PutKeyPolicy"
    ]
  }
}
```

#### Step 4: Configure the Target

Select the SNS topic.

Ensure the topic policy permits EventBridge to publish notifications.

Configure the required CloudTrail logging for these API events.

#### Step 5: Test the Event Pattern

Use EventBridge Sandbox with a synthetic event.

```json
{
  "version": "0",
  "id": "security-lab-event",
  "detail-type": "AWS API Call via CloudTrail",
  "source": "aws.kms",
  "account": "123456789012",
  "time": "2026-01-01T00:00:00Z",
  "region": "ap-south-1",
  "resources": [],
  "detail": {
    "eventSource": "kms.amazonaws.com",
    "eventName": "ScheduleKeyDeletion"
  }
}
```

#### Step 6: Verify Pattern Matching

Confirm that the synthetic event matches the configured rule.

Do not schedule deletion of an active encryption key merely to test notifications.

#### Expected Result

The EventBridge rule matches supported sensitive KMS API events and is configured to forward them to the security notification topic.

---

## 38. Data Protection Troubleshooting

### Troubleshooting Workflow

```mermaid
flowchart TD
    A[Data Protection Failure] --> B[Identify Affected Resource]
    B --> C[Verify IAM Permissions]
    C --> D[Review KMS Key Policy]
    D --> E[Review Key State and Region]
    E --> F[Review Resource Policy]
    F --> G[Review Encryption Context]
    G --> H[Review Grants and Endpoint Policies]
    H --> I[Analyze CloudTrail Events]
    I --> J[Apply Least-Privilege Remediation]
```

### Verify the Current Identity

```bash
aws sts get-caller-identity
```

### Review KMS Key State

```bash
aws kms describe-key \
    --key-id YOUR_KMS_KEY_ARN
```

### Review KMS Key Policy

```bash
aws kms get-key-policy \
    --key-id YOUR_KMS_KEY_ARN \
    --policy-name default
```

### Review KMS Grants

```bash
aws kms list-grants \
    --key-id YOUR_KMS_KEY_ARN
```

### Review S3 Encryption

```bash
aws s3api get-bucket-encryption \
    --bucket YOUR_BUCKET_NAME
```

### Review Secret Configuration

```bash
aws secretsmanager describe-secret \
    --secret-id YOUR_SECRET_NAME
```

### Review Backup Jobs

```bash
aws backup list-backup-jobs
```

### Common Data Protection Issues

| Issue | Possible Cause | Resolution |
|---|---|---|
| KMS AccessDeniedException | Missing key or IAM permissions | Review applicable authorization policies |
| DisabledException | KMS key is disabled | Review key state and approved recovery procedures |
| KMSInvalidStateException | Key state does not support the operation | Review key lifecycle configuration |
| InvalidCiphertextException | Incorrect encryption context or ciphertext | Verify cryptographic inputs |
| S3 upload denied | Bucket encryption policy restriction | Specify the approved encryption configuration |
| S3 download denied | Missing S3 or KMS permissions | Review object and key authorization |
| Replication failure | Missing replication or KMS permissions | Review replication role and destination policies |
| Secret retrieval denied | Missing secret or KMS permissions | Review secret authorization |
| Secret rotation failure | Network, IAM or database issue | Review rotation configuration and logs |
| ACM validation pending | Incorrect or missing DNS record | Verify domain validation records |
| TLS connection failure | Certificate or client configuration issue | Review certificate trust and TLS settings |
| EBS volume unencrypted | Encryption not enabled at creation | Migrate through encrypted snapshots |
| RDS storage unencrypted | Encryption not enabled at creation | Restore an encrypted snapshot copy |
| Backup job failure | IAM, resource or KMS issue | Review backup job details |
| Recovery point deletion denied | Vault Lock retention | Review retention and lock configuration |
| Object deletion denied | Object Lock or legal hold | Review version-specific protection settings |

---

## 39. AWS Data Protection Best Practices

- Classify sensitive information before storage.
- Encrypt sensitive data at rest and in transit.
- Use customer managed KMS keys when additional control is required.
- Implement least-privilege key policies.
- Separate key administration from key usage.
- Enable rotation for eligible KMS keys.
- Monitor key policy changes and deletion requests.
- Use encryption context where appropriate.
- Avoid implementing custom cryptographic algorithms.
- Use envelope encryption for large application data.
- Enable S3 Block Public Access.
- Disable unnecessary S3 ACL usage.
- Configure approved S3 encryption requirements.
- Enable S3 Versioning for critical data.
- Use Object Lock for immutable retention requirements.
- Protect sensitive S3 data using Amazon Macie.
- Use modern TLS security policies.
- Validate server certificates for database connections.
- Store application credentials in Secrets Manager.
- Implement automatic credential rotation where supported.
- Avoid exposing secrets in application logs.
- Use IAM roles instead of permanent access keys.
- Enable EBS encryption by default where appropriate.
- Encrypt database storage and backups.
- Establish cross-account backup protection.
- Implement immutable backup retention.
- Regularly test backup restoration.
- Monitor data protection compliance using AWS Config.
- Audit cryptographic and data access operations using CloudTrail.
- Establish secure key deletion and recovery procedures.
- Define data retention and secure disposal requirements.

---

## Resource Cleanup

After completing the hands-on labs, remove unnecessary resources.

| Resource | Cleanup Action |
|---|---|
| KMS Keys | Schedule deletion of dedicated lab keys after dependency verification |
| KMS Grants | Revoke unused lab grants |
| Multi-Region Keys | Remove replica keys before completing primary key deletion |
| CloudHSM | Delete dedicated lab HSMs and clusters if created |
| S3 Buckets | Remove object versions and delete markers before deleting buckets |
| S3 Object Lock | Remove authorized lab legal holds and governance retention where permitted |
| S3 Replication | Remove replication rules and unused roles |
| Amazon Macie | Delete discovery jobs where supported and disable unnecessary monitoring |
| ACM | Remove unused lab certificates after detaching service associations |
| AWS Private CA | Disable and delete dedicated lab CAs if created |
| Secrets Manager | Schedule deletion of lab secrets |
| Parameter Store | Delete dedicated lab parameters |
| Amazon EC2 | Terminate dedicated test instances |
| Amazon EBS | Delete unused volumes and snapshots |
| Amazon RDS | Delete test databases and unnecessary snapshots |
| DynamoDB | Delete dedicated test tables and backups |
| Amazon EFS | Unmount and delete test file systems |
| AWS Backup | Remove lab recovery points, plans and vaults where retention permits |
| AWS Config | Remove lab rules and stop unnecessary recording |
| CloudTrail | Remove lab-only trails and unnecessary log storage |
| EventBridge | Remove dedicated notification rules |
| Amazon SNS | Delete unused lab topics and subscriptions |
| IAM | Remove dedicated lab roles and policies |
| Local Files | Securely remove unnecessary test secrets and plaintext files |

> [!WARNING]
> AWS KMS customer managed keys, CloudHSM, Macie, Secrets Manager, Private CA, RDS, EC2, EBS, EFS, AWS Backup, CloudTrail data events and AWS Config may incur charges.

> [!IMPORTANT]
> Never delete a KMS key before verifying that no required encrypted resources depend on it. Permanent key deletion can make encrypted data unrecoverable.

> [!CAUTION]
> S3 Object Lock compliance retention and AWS Backup compliance-mode Vault Lock can prevent resource deletion. Use governance mode and short retention periods for temporary training environments.

---

## References

- [AWS Key Management Service](https://docs.aws.amazon.com/kms/)
- [AWS KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS KMS Key Policies](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html)
- [AWS KMS Grants](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html)
- [AWS KMS Key Rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)
- [AWS KMS Multi-Region Keys](https://docs.aws.amazon.com/kms/latest/developerguide/multi-region-keys-overview.html)
- [AWS Encryption SDK](https://docs.aws.amazon.com/encryption-sdk/)
- [AWS CloudHSM](https://docs.aws.amazon.com/cloudhsm/)
- [Amazon S3 Security](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security.html)
- [Amazon S3 Encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryption.html)
- [Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [Amazon S3 Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [Amazon Macie](https://docs.aws.amazon.com/macie/)
- [AWS Certificate Manager](https://docs.aws.amazon.com/acm/)
- [AWS Private CA](https://docs.aws.amazon.com/privateca/)
- [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/)
- [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/)
- [Amazon EBS Encryption](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-encryption.html)
- [Amazon RDS Security](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html)
- [Amazon DynamoDB Encryption](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/EncryptionAtRest.html)
- [Amazon EFS](https://docs.aws.amazon.com/efs/)
- [AWS Backup](https://docs.aws.amazon.com/aws-backup/)
- [AWS Backup Vault Lock](https://docs.aws.amazon.com/aws-backup/latest/devguide/vault-lock.html)
- [AWS CloudTrail](https://docs.aws.amazon.com/cloudtrail/)
- [AWS Config](https://docs.aws.amazon.com/config/)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [AWS Pricing](https://aws.amazon.com/pricing/)

---

<div align="center">

[← Previous: Identity and Access Management](../Identity%20and%20Access%20Management/README.md) |
[Main Curriculum](../README.md) |
[Next: Security Foundations and Governance →](../Security%20Foundations%20and%20Governance/README.md)

</div>
