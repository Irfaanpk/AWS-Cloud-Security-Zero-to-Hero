# Incident Response

## Overview

Incident response is a structured approach to detecting, investigating, containing, and recovering from security incidents.

AWS provides security monitoring, automation, investigation, and remediation services that enable organizations to respond to compromised identities, unauthorized activities, malicious workloads, and security misconfigurations.

This module focuses on AWS incident response strategies, forensic investigation, compromised resource isolation, evidence preservation, and automated security response.

---

## AWS Services Covered

| Service | Purpose |
|---|---|
| Amazon GuardDuty | Detect potential security incidents |
| AWS Security Hub | Centralize and prioritize security findings |
| AWS CloudTrail | Investigate AWS API activities |
| Amazon Detective | Investigate suspicious activities and relationships |
| Amazon CloudWatch | Monitor security events and logs |
| AWS Systems Manager | Investigate and remediate affected workloads |
| Amazon EventBridge | Route security events |
| AWS Lambda | Automate incident response actions |
| Amazon SNS | Deliver security notifications |
| Amazon EBS | Preserve disk-based forensic evidence |
| Amazon S3 | Store security logs and forensic evidence |
| AWS Step Functions | Orchestrate multi-step incident response workflows |

---

## 1. Incident Response Fundamentals

A security incident is an event that potentially compromises the confidentiality, integrity, or availability of information systems and resources.

### Common AWS Security Incidents

| Incident | Description |
|---|---|
| Compromised IAM Credentials | Unauthorized usage of AWS credentials |
| Compromised EC2 Instance | Unauthorized access or malicious activity within an instance |
| Data Exposure | Sensitive information exposed to unauthorized identities |
| Unauthorized API Activity | AWS operations performed without authorization |
| Malware Infection | Malicious software detected within a workload |
| Privilege Escalation | Unauthorized acquisition of elevated permissions |
| Resource Hijacking | Unauthorized use of cloud resources |
| Data Exfiltration | Unauthorized transfer of sensitive information |
| DDoS Attack | Distributed traffic intended to disrupt service availability |
| Security Misconfiguration | Insecure resource configuration resulting in security exposure |

### Security Event vs Security Incident

| Feature | Security Event | Security Incident |
|---|---|---|
| Definition | Observable security-related activity | Activity that threatens security |
| Impact | May not cause damage | Potential or confirmed security impact |
| Example | Failed login attempt | Confirmed account compromise |
| Response | Monitoring and evaluation | Investigation and remediation |
| Priority | Depends on context | Based on severity and business impact |

---

## 2. Incident Response Lifecycle

Incident response consists of multiple phases that help organizations manage security incidents systematically.

```mermaid
flowchart LR
    A[Preparation] --> B[Detection and Analysis]
    B --> C[Containment]
    C --> D[Eradication]
    D --> E[Recovery]
    E --> F[Lessons Learned]
    F --> A
```

| Phase | Description | AWS Services |
|---|---|---|
| Preparation | Establish tools, permissions and response procedures | IAM, Organizations, Systems Manager |
| Detection and Analysis | Identify and investigate suspicious activities | GuardDuty, CloudTrail, Detective |
| Containment | Limit the impact of compromised resources | IAM, VPC, Security Groups |
| Eradication | Remove malicious activity and security weaknesses | Systems Manager, Inspector |
| Recovery | Restore workloads to secure operational conditions | AWS Backup, EBS, EC2 |
| Lessons Learned | Review incidents and improve security controls | Security Hub, CloudWatch, Config |

### Incident Response Categories

| Category | Description |
|---|---|
| Identity Incident | Compromise involving users, roles or credentials |
| Infrastructure Incident | Compromise involving compute or network resources |
| Data Incident | Unauthorized access, modification or disclosure of data |
| Application Incident | Security compromise affecting applications |
| Configuration Incident | Security exposure caused by resource misconfiguration |

---

## 3. AWS Incident Response Preparation

Incident response preparation ensures that organizations have the required permissions, tools, logging configurations, and operational procedures before a security incident occurs.

### Preparation Requirements

- Establish a dedicated security response team.
- Define incident response roles and responsibilities.
- Configure centralized security monitoring.
- Enable AWS CloudTrail logging.
- Configure Amazon GuardDuty.
- Establish secure forensic evidence storage.
- Create dedicated incident response IAM roles.
- Prepare isolation security groups.
- Configure security notification channels.
- Develop incident response runbooks and playbooks.
- Establish backup and recovery procedures.
- Conduct periodic incident response simulations.

### Incident Response Runbook vs Playbook

| Feature | Runbook | Playbook |
|---|---|---|
| Purpose | Execute a specific operational task | Coordinate an incident response scenario |
| Scope | Individual procedure | Multiple response procedures |
| Example | Isolate an EC2 instance | Respond to a compromised EC2 instance |
| Automation | Frequently automated | Manual, automated or combined |
| AWS Implementation | Systems Manager Automation | Step Functions, Lambda and Systems Manager |

### Incident Response Architecture

```mermaid
flowchart TD
    A[AWS Resources] --> B[Security Monitoring]
    B --> C[Amazon GuardDuty]
    B --> D[AWS CloudTrail]
    B --> E[Amazon Inspector]

    C --> F[AWS Security Hub]
    E --> F

    F --> G[Amazon EventBridge]
    G --> H[Amazon SNS]
    G --> I[AWS Lambda]
    G --> J[AWS Step Functions]

    H --> K[Security Response Team]
    I --> L[Containment]
    J --> M[Response Workflow]

    D --> N[Security Investigation]
    N --> O[Evidence Collection]
    O --> P[Secure Evidence Storage]

    K --> Q[Recovery and Remediation]
```

---

### Lab 01 — Prepare an Incident Response Environment

#### Step 1: Select an AWS Region

Use a consistent AWS Region throughout the module.

Example:

```text
ap-south-1
```

#### Step 2: Verify Security Monitoring Services

Verify the following services configured in Module 03:

- AWS CloudTrail
- Amazon GuardDuty
- Amazon CloudWatch
- Amazon EventBridge

Enable only the services required for the lab.

#### Step 3: Create an Incident Response SNS Topic

1. Open Amazon SNS.
2. Navigate to Topics.
3. Select Create topic.
4. Select Standard.

Topic name:

```text
incident-response-alerts
```

5. Create an email subscription.
6. Confirm the subscription from your email inbox.

#### Step 4: Create an Evidence Storage Bucket

Open Amazon S3 and create a bucket using a globally unique name.

Example:

```text
aws-incident-evidence-ACCOUNT-ID
```

Configure:

| Setting | Value |
|---|---|
| Block Public Access | Enabled |
| Bucket Versioning | Enabled |
| Default Encryption | SSE-S3 or SSE-KMS |
| Object Ownership | Bucket owner enforced |
| Public Access | Disabled |

Restrict bucket access to authorized incident response identities.

#### Step 5: Create an Isolation Security Group

Open Amazon EC2 and navigate to Security Groups.

Configure:

| Setting | Value |
|---|---|
| Security Group Name | incident-isolation-sg |
| VPC | Lab workload VPC |
| Inbound Rules | None |
| Outbound Rules | None |

Remove the default outbound rule.

Do not attach this security group to any workload at this stage.

#### Step 6: Verify the Environment

Confirm that:

- Security notifications are configured.
- Evidence storage is private and encrypted.
- CloudTrail logging is available.
- The isolation security group exists.

#### Expected Result

A foundational incident response environment is prepared for investigation, evidence preservation, and resource containment.

---

## 4. Compromised IAM Credentials and Accounts

Compromised AWS credentials may allow unauthorized identities to access resources, modify configurations, retrieve sensitive information, or deploy unauthorized infrastructure.

### Common Indicators of Credential Compromise

- Unexpected API activities
- API requests from unusual locations
- Unauthorized IAM policy modifications
- Unexpected IAM user or role creation
- Unrecognized access keys
- Suspicious role assumptions
- Unexpected resource creation
- Abnormal AWS billing activity
- GuardDuty credential-related findings

### Credential Compromise Response Workflow

```mermaid
flowchart TD
    A[Detect Suspicious Credentials] --> B[Identify Affected Identity]
    B --> C[Preserve CloudTrail Evidence]
    C --> D[Contain Credential Access]
    D --> E[Investigate API Activities]
    E --> F[Review Permissions and Resources]
    F --> G[Remove Unauthorized Changes]
    G --> H[Rotate or Replace Credentials]
    H --> I[Restore Authorized Access]
    I --> J[Continuous Monitoring]
```

### Credential Types and Response Actions

| Credential Type | Response Action |
|---|---|
| IAM Access Key | Deactivate compromised key and replace it securely |
| IAM Console Password | Reset password and review active sessions |
| Temporary STS Credentials | Apply appropriate session revocation or deny controls |
| IAM Role Session | Revoke affected sessions where supported and investigate trust policies |
| Root User Credentials | Secure root password, MFA and recovery channels |
| Federated Credentials | Coordinate response with the identity provider |

> Deactivating an IAM access key does not automatically invalidate every temporary session previously obtained using that key. Existing sessions must be investigated and contained separately.

---

### Lab 02 — Simulate and Respond to a Compromised IAM Access Key

> [!IMPORTANT]
> Use a dedicated IAM test user with limited read-only permissions. Never use production credentials or expose access keys publicly.

#### Step 1: Create a Test IAM User

Open AWS IAM and create a user.

```text
incident-test-user
```

Attach the following managed policy:

```text
AmazonS3ReadOnlyAccess
```

Console access is not required.

#### Step 2: Create a Temporary Lab Access Key

1. Open the IAM user.
2. Navigate to Security credentials.
3. Create an access key for the CLI lab.
4. Store the credentials securely.

Do not commit credentials to GitHub or store them in application source code.

#### Step 3: Configure an AWS CLI Profile

```bash
aws configure --profile incident-test
```

Enter the test credentials and Region.

Verify the identity:

```bash
aws sts get-caller-identity \
    --profile incident-test
```

#### Step 4: Generate Authorized Test Activity

```bash
aws s3 ls --profile incident-test
```

This represents controlled activity performed using the test credentials.

#### Step 5: Investigate CloudTrail Events

Using an administrative identity, open CloudTrail Event history.

Configure:

```text
Lookup attribute: Username
Value: incident-test-user
```

Review:

- Event name
- Event time
- Source IP address
- Access key ID
- User identity
- Requested AWS service

Alternatively, use AWS CLI:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
    AttributeKey=Username,AttributeValue=incident-test-user
```

#### Step 6: Identify the Access Key

```bash
aws iam list-access-keys \
    --user-name incident-test-user
```

Review the access key's last-used information:

```bash
aws iam get-access-key-last-used \
    --access-key-id YOUR_ACCESS_KEY_ID
```

#### Step 7: Contain the Compromised Credential

Deactivate the test access key:

```bash
aws iam update-access-key \
    --user-name incident-test-user \
    --access-key-id YOUR_ACCESS_KEY_ID \
    --status Inactive
```

#### Step 8: Verify Containment

Attempt the previous operation:

```bash
aws s3 ls --profile incident-test
```

The request should fail because the access key is inactive.

#### Step 9: Investigate Additional Security Exposure

Review:

- IAM policies attached to the user
- Group memberships
- Other active access keys
- CloudTrail activity
- Unexpected resource modifications
- Potential temporary sessions

#### Step 10: Remove the Compromised Key

```bash
aws iam delete-access-key \
    --user-name incident-test-user \
    --access-key-id YOUR_ACCESS_KEY_ID
```

#### Expected Result

The simulated compromised access key is identified, investigated, deactivated, and removed.

This lab demonstrates credential containment without creating an actual security breach.

---

### Lab 03 — Investigate Unauthorized IAM Configuration Changes

#### Step 1: Create a Test IAM Role

Create an IAM role named:

```text
incident-investigation-role
```

Use an appropriate AWS service trust policy, such as EC2.

Do not attach the role to a workload.

#### Step 2: Generate a Controlled IAM Policy Change

Attach a read-only managed policy:

```bash
aws iam attach-role-policy \
    --role-name incident-investigation-role \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

This represents a simulated configuration change requiring investigation.

#### Step 3: Investigate CloudTrail

Search for:

```text
AttachRolePolicy
```

Using AWS CLI:

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
    AttributeKey=EventName,AttributeValue=AttachRolePolicy \
    --region us-east-1 \
    --max-results 10
```

IAM global service events are commonly investigated in the US East (N. Virginia) Region.

#### Step 4: Analyze the Event

Identify:

- Identity responsible for the change
- Role name
- Attached policy ARN
- Event timestamp
- Source IP address
- User agent

#### Step 5: Review Current Permissions

```bash
aws iam list-attached-role-policies \
    --role-name incident-investigation-role
```

#### Step 6: Revert the Test Configuration

```bash
aws iam detach-role-policy \
    --role-name incident-investigation-role \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

#### Expected Result

CloudTrail identifies the identity responsible for an IAM configuration change, and the test configuration is successfully reverted.

---

## 5. Compromised EC2 Instances

A compromised EC2 instance may contain malicious processes, unauthorized connections, modified system files, or compromised application credentials.

### Common Indicators

- Unexpected outbound network connections
- Unusual CPU or memory utilization
- Unknown running processes
- Unauthorized operating system users
- Unexpected scheduled tasks
- Modified system configurations
- Malware detection findings
- Suspicious DNS requests
- Unusual authentication activities

### EC2 Incident Response Workflow

```mermaid
flowchart TD
    A[Compromised EC2 Detected] --> B[Identify Instance]
    B --> C[Record Instance Metadata]
    C --> D[Preserve Volatile Evidence if Required]
    D --> E[Isolate Network Access]
    E --> F[Create EBS Snapshots]
    F --> G[Collect Security Logs]
    G --> H[Forensic Investigation]
    H --> I[Identify Root Cause]
    I --> J[Deploy Clean Replacement]
    J --> K[Restore Secure Operations]
```

The order of containment and evidence collection depends on incident severity, operational impact, and forensic requirements.

### EC2 Containment Methods

| Method | Purpose |
|---|---|
| Isolation Security Group | Restrict network communication |
| IAM Role Restriction | Limit compromised workload permissions |
| Load Balancer Deregistration | Remove the instance from application traffic |
| Auto Scaling Standby | Prevent normal workload traffic while retaining the instance |
| Network ACL Restrictions | Apply subnet-level traffic restrictions where appropriate |
| Instance Shutdown | Stop execution when required by the response strategy |

> [!WARNING]
> Do not immediately terminate a compromised instance. Termination may destroy valuable forensic evidence. Stopping or rebooting an instance may also destroy volatile memory evidence.

---

### Lab 04 — Simulate EC2 Compromise and Isolate the Instance

#### Step 1: Launch an EC2 Instance

| Setting | Value |
|---|---|
| Name | incident-response-ec2 |
| AMI | Amazon Linux 2023 |
| Instance Type | Smallest suitable low-cost instance |
| VPC | Lab VPC |
| Security Group | Dedicated lab security group |
| IAM Role | Systems Manager-enabled EC2 role |

Use Session Manager for administrative access where possible.

#### Step 2: Verify Instance Information

```bash
aws ec2 describe-instances \
    --instance-ids YOUR_INSTANCE_ID
```

Record:

- Instance ID
- Private IP address
- Public IP address, if assigned
- VPC ID
- Subnet ID
- Security group IDs
- Network interface IDs
- IAM instance profile
- Attached EBS volume IDs

#### Step 3: Identify the Isolation Security Group

Use the isolation security group created in Lab 01.

```bash
aws ec2 describe-security-groups \
    --filters Name=group-name,Values=incident-isolation-sg
```

Copy the security group ID.

Ensure it belongs to the same VPC as the test instance.

#### Step 4: Isolate the EC2 Instance

Replace the instance's existing security groups with the isolation security group.

```bash
aws ec2 modify-instance-attribute \
    --instance-id YOUR_INSTANCE_ID \
    --groups YOUR_ISOLATION_SG_ID
```

For instances with multiple network interfaces, investigate and update each applicable interface separately.

#### Step 5: Verify Isolation

```bash
aws ec2 describe-instances \
    --instance-ids YOUR_INSTANCE_ID \
    --query 'Reservations[].Instances[].SecurityGroups'
```

Verify that only the intended isolation security group is associated with the test instance.

#### Step 6: Test Network Connectivity

Verify that new network connections requiring security group permission are blocked.

> Existing tracked connections may not terminate immediately. Security groups also do not filter certain AWS-provided network services. Additional containment controls may be required during a real incident.

#### Step 7: Restore the Test Instance

After completing the simulation, restore the original security group.

```bash
aws ec2 modify-instance-attribute \
    --instance-id YOUR_INSTANCE_ID \
    --groups YOUR_ORIGINAL_SG_ID
```

#### Expected Result

The EC2 instance is isolated without terminating the instance or deleting its attached storage.

---

## 6. AWS Systems Manager for Incident Response

AWS Systems Manager provides centralized operational management capabilities for supported workloads.

Security teams can use Systems Manager to investigate affected systems, execute approved commands, collect diagnostic information, apply patches, and automate remediation.

### Systems Manager Components

| Component | Purpose |
|---|---|
| Session Manager | Secure administrative access without inbound SSH |
| Run Command | Execute commands on managed nodes |
| Automation | Execute structured operational workflows |
| Fleet Manager | Manage and inspect supported managed nodes |
| Inventory | Collect software and system inventory |
| Patch Manager | Manage operating system patching |
| State Manager | Maintain desired system configurations |
| Parameter Store | Store configuration values and supported secrets |

### Incident Response Use Cases

- Collect operating system information.
- Review running processes.
- Investigate active network connections.
- Review system authentication logs.
- Collect software inventory.
- Identify suspicious services.
- Execute approved remediation workflows.
- Apply security patches.

---

### Lab 05 — Investigate an EC2 Instance Using Systems Manager

#### Step 1: Create an IAM Role

Create an EC2 IAM role and attach:

```text
AmazonSSMManagedInstanceCore
```

Role name:

```text
IncidentResponse-EC2-Role
```

#### Step 2: Associate the Role with EC2

Attach the IAM role to the lab EC2 instance.

Ensure that:

- SSM Agent is installed and running.
- The instance has the required outbound HTTPS connectivity.
- The instance appears as a Systems Manager managed node.

#### Step 3: Connect Using Session Manager

1. Open Amazon EC2.
2. Select the test instance.
3. Select Connect.
4. Select Session Manager.
5. Establish the session.

#### Step 4: Collect System Information

```bash
hostnamectl
```

```bash
uname -a
```

```bash
uptime
```

#### Step 5: Review Running Processes

```bash
ps aux
```

```bash
ps -eo pid,ppid,user,%cpu,%mem,cmd \
    --sort=-%cpu | head -20
```

#### Step 6: Review Network Connections

```bash
sudo ss -tulnp
```

```bash
sudo ss -tunap
```

#### Step 7: Review Authentication Information

```bash
last -a
```

```bash
sudo journalctl -u sshd --since "1 hour ago"
```

#### Step 8: Review System Users

```bash
getent passwd
```

```bash
getent group wheel
```

#### Step 9: Review Scheduled Tasks

```bash
sudo systemctl list-timers --all
```

```bash
sudo ls -la /etc/cron.d/
```

#### Step 10: Review Running Services

```bash
sudo systemctl list-units \
    --type=service \
    --state=running
```

#### Step 11: Review Installed Packages

```bash
rpm -qa
```

#### Expected Result

Systems Manager provides administrative access and supports the collection of system information required for incident investigation.

> Live investigation changes system state and may affect evidence. In real incidents, follow approved forensic procedures and use trusted investigation tools.

> A fully isolated security group may prevent Systems Manager connectivity. Collect required live evidence before isolation or establish a dedicated, tightly restricted management channel.

---

### Lab 06 — Collect Diagnostic Information Using Run Command

#### Step 1: Open Systems Manager

Navigate to:

```text
AWS Systems Manager → Run Command
```

#### Step 2: Select a Command Document

Select:

```text
AWS-RunShellScript
```

#### Step 3: Configure Diagnostic Commands

```bash
echo "===== SYSTEM INFORMATION ====="
hostnamectl

echo "===== RUNNING PROCESSES ====="
ps aux

echo "===== NETWORK CONNECTIONS ====="
ss -tulnp

echo "===== RECENT LOGIN ACTIVITY ====="
last -a

echo "===== RUNNING SERVICES ====="
systemctl list-units --type=service --state=running

echo "===== RECENT SYSTEM LOGS ====="
journalctl --since "30 minutes ago" --no-pager
```

#### Step 4: Select the Target

Select only the dedicated lab EC2 instance.

#### Step 5: Configure Output

Configure command output using an appropriate destination:

- Amazon S3
- Amazon CloudWatch Logs
- Systems Manager command output

If using S3, ensure the instance role has narrowly scoped write permissions to the intended evidence prefix.

#### Step 6: Execute the Command

Select Run and monitor the execution status.

#### Step 7: Review Results

Verify:

- Command execution status
- Standard output
- Standard error
- Execution timestamp
- Target instance ID

#### Expected Result

Systems Manager collects diagnostic information remotely without requiring direct SSH access.

---

## 7. Incident Investigation and Evidence Preservation

Digital forensic investigation involves collecting, preserving, analyzing, and documenting evidence related to a security incident.

### Evidence Sources

| Evidence Source | Purpose |
|---|---|
| AWS CloudTrail | AWS API activity and identity information |
| VPC Flow Logs | Network traffic metadata |
| CloudWatch Logs | Application and system logs |
| GuardDuty Findings | Threat detection information |
| EBS Snapshots | Disk-based forensic evidence |
| Operating System Logs | Authentication and system activities |
| Application Logs | Application-level security activities |
| IAM Configuration | Identity and permission information |
| AWS Config | Historical resource configurations |

### Volatile vs Non-Volatile Evidence

| Feature | Volatile Evidence | Non-Volatile Evidence |
|---|---|---|
| Persistence | May disappear when a system stops | Persists after shutdown |
| Examples | RAM, running processes, active connections | Disk files, snapshots, stored logs |
| Collection Priority | Generally higher | Depends on incident requirements |
| AWS Collection Method | Approved live forensic tools | EBS snapshots, S3 and log exports |

### Chain of Custody

Chain of custody documents the collection, handling, transfer, storage, and analysis of forensic evidence.

Important information includes:

- Incident ID
- Evidence ID
- Collection timestamp
- Source resource
- Identity responsible for collection
- Evidence description
- Storage location
- Cryptographic hash where applicable
- Evidence access history
- Transfer and analysis records

---

### Lab 07 — Preserve EC2 Disk Evidence Using EBS Snapshots

#### Step 1: Identify Attached EBS Volumes

```bash
aws ec2 describe-instances \
    --instance-ids YOUR_INSTANCE_ID \
    --query 'Reservations[].Instances[].BlockDeviceMappings'
```

Record the attached volume IDs.

#### Step 2: Create an EBS Snapshot

```bash
aws ec2 create-snapshot \
    --volume-id YOUR_VOLUME_ID \
    --description "Incident response forensic evidence"
```

Record the returned snapshot ID.

#### Step 3: Tag the Snapshot

```bash
aws ec2 create-tags \
    --resources YOUR_SNAPSHOT_ID \
    --tags \
    Key=Name,Value=incident-forensic-snapshot \
    Key=IncidentID,Value=INC-001 \
    Key=Purpose,Value=ForensicEvidence
```

#### Step 4: Wait for Snapshot Completion

```bash
aws ec2 wait snapshot-completed \
    --snapshot-ids YOUR_SNAPSHOT_ID
```

#### Step 5: Verify Snapshot Information

```bash
aws ec2 describe-snapshots \
    --snapshot-ids YOUR_SNAPSHOT_ID
```

Review:

- Snapshot ID
- Source volume ID
- Creation timestamp
- Snapshot state
- Encryption status
- Owner account

#### Step 6: Protect the Evidence

- Restrict snapshot access using IAM.
- Do not make the snapshot public.
- Preserve the original snapshot.
- Record the snapshot ID in the incident documentation.
- Use a separate copy or restored volume for analysis.

#### Expected Result

A point-in-time copy of the EC2 instance's EBS volume is preserved for forensic investigation.

> EBS snapshots capture disk data, not RAM or other volatile memory. Snapshots taken from running instances may not be application-consistent.

---

### Lab 08 — Analyze a Forensic EBS Volume

#### Step 1: Launch a Forensic Analysis Instance

Create a dedicated EC2 instance for forensic analysis.

```text
forensic-analysis-ec2
```

Use a trusted operating system image and restricted network access.

#### Step 2: Create a Volume from the Snapshot

```bash
aws ec2 create-volume \
    --snapshot-id YOUR_SNAPSHOT_ID \
    --availability-zone YOUR_ANALYSIS_INSTANCE_AZ \
    --volume-type gp3
```

The volume must be created in the same Availability Zone as the analysis instance.

#### Step 3: Wait for Volume Availability

```bash
aws ec2 wait volume-available \
    --volume-ids YOUR_FORENSIC_VOLUME_ID
```

#### Step 4: Attach the Forensic Volume

```bash
aws ec2 attach-volume \
    --volume-id YOUR_FORENSIC_VOLUME_ID \
    --instance-id YOUR_ANALYSIS_INSTANCE_ID \
    --device /dev/sdf
```

#### Step 5: Identify the Device

Connect to the forensic analysis instance.

```bash
lsblk -f
```

On Nitro-based instances, the attached volume may appear as an NVMe device.

Identify the correct device and filesystem before proceeding.

#### Step 6: Mount the Filesystem in Read-Only Mode

Create a mount directory:

```bash
sudo mkdir -p /mnt/forensic
```

For an XFS filesystem, use:

```bash
sudo mount -t xfs \
    -o ro,norecovery,nouuid \
    /dev/YOUR_PARTITION \
    /mnt/forensic
```

For an ext4 filesystem, use:

```bash
sudo mount -t ext4 \
    -o ro,noload \
    /dev/YOUR_PARTITION \
    /mnt/forensic
```

Select only the command appropriate for the detected filesystem.

#### Step 7: Review Available Evidence

```bash
sudo ls -la /mnt/forensic/
```

```bash
sudo ls -la /mnt/forensic/var/log/
```

```bash
sudo ls -la /mnt/forensic/etc/
```

Review the preserved user account configuration:

```bash
sudo cat /mnt/forensic/etc/passwd
```

#### Step 8: Calculate an Evidence File Hash

For an available evidence file:

```bash
sudo sha256sum /mnt/forensic/etc/passwd
```

Record the resulting SHA-256 hash.

#### Step 9: Unmount the Volume

```bash
sudo umount /mnt/forensic
```

#### Expected Result

A restored copy of the forensic snapshot is available for read-only disk investigation without modifying the original snapshot.

> [!IMPORTANT]
> Do not execute binaries or scripts recovered from potentially compromised storage. Production forensic investigations should use dedicated forensic tools and approved evidence-handling procedures.

---

### Lab 09 — Store Incident Evidence in Amazon S3

#### Step 1: Create an Incident Directory

```bash
mkdir -p incident-INC-001
```

#### Step 2: Export CloudTrail Events

```bash
aws cloudtrail lookup-events \
    --lookup-attributes \
    AttributeKey=Username,AttributeValue=incident-test-user \
    --output json \
    > incident-INC-001/cloudtrail-events.json
```

#### Step 3: Export EC2 Metadata

```bash
aws ec2 describe-instances \
    --instance-ids YOUR_INSTANCE_ID \
    --output json \
    > incident-INC-001/ec2-metadata.json
```

#### Step 4: Generate Evidence Hashes

```bash
sha256sum incident-INC-001/*.json \
    > incident-INC-001/SHA256SUMS.txt
```

#### Step 5: Upload Evidence

```bash
aws s3 cp incident-INC-001/ \
    s3://YOUR_EVIDENCE_BUCKET/INC-001/ \
    --recursive
```

#### Step 6: Verify Evidence Storage

```bash
aws s3 ls \
    s3://YOUR_EVIDENCE_BUCKET/INC-001/ \
    --recursive
```

#### Step 7: Verify Evidence Integrity

Download the evidence into a separate directory.

```bash
mkdir -p evidence-verification
```

```bash
aws s3 cp \
    s3://YOUR_EVIDENCE_BUCKET/INC-001/ \
    evidence-verification/ \
    --recursive
```

Compare the SHA-256 hashes of the downloaded JSON files with the original recorded hashes.

#### Expected Result

Incident-related evidence is stored in a private, encrypted S3 bucket with recorded cryptographic hashes.

> S3 Versioning alone does not make evidence immutable. S3 Object Lock and appropriately restricted permissions can provide stronger evidence retention controls.

---

## 8. Automated Security Response

Automated incident response uses AWS services to perform predefined security actions when specific events or findings are detected.

Automation reduces manual response time and enables consistent execution of approved security procedures.

### Automation Components

| Service | Purpose |
|---|---|
| Amazon GuardDuty | Detect suspicious activities |
| AWS Security Hub | Centralize security findings |
| Amazon EventBridge | Match and route security events |
| AWS Lambda | Execute custom response logic |
| AWS Systems Manager | Execute operational remediation workflows |
| AWS Step Functions | Coordinate multi-step response processes |
| Amazon SNS | Notify security personnel |

### Automated Incident Response Architecture

```mermaid
flowchart LR
    A[Security Finding] --> B[Amazon EventBridge]
    B --> C[Response Validation]
    C --> D[Security Notification]
    C --> E[Approved Automation]
    E --> F[Containment]
    F --> G[Evidence Collection]
    G --> H[Investigation]
    H --> I[Recovery]
```

### Common Automated Response Actions

- Notify the security response team.
- Tag suspicious resources.
- Collect resource metadata.
- Preserve EBS snapshots.
- Isolate approved test workloads.
- Disable explicitly identified compromised credentials.
- Trigger Systems Manager Automation.
- Create incident investigation records.

Automation should validate resource identity, account, Region, authorization, and business impact before executing disruptive actions.

---

### Lab 10 — Automate EC2 Isolation Using AWS Lambda

> [!WARNING]
> This automation must be tested only against a dedicated EC2 instance. Automatically isolating production workloads can cause application outages.

#### Architecture

```mermaid
flowchart LR
    A[Authorized Test Event] --> B[Amazon EventBridge]
    B --> C[AWS Lambda]
    C --> D[Validate Instance Tag]
    D --> E[Validate VPC]
    E --> F[Apply Isolation Security Group]
    F --> G[CloudWatch Logs]
```

#### Step 1: Tag the Test EC2 Instance

Add the following tag to the dedicated test instance:

| Key | Value |
|---|---|
| IncidentResponseLab | true |

#### Step 2: Create a Lambda IAM Role

Create an IAM role trusted by AWS Lambda.

Role name:

```text
Lambda-IncidentResponse-Role
```

Attach:

```text
AWSLambdaBasicExecutionRole
```

Create an additional inline policy.

Replace the Region, account ID, and instance ID with your actual lab values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DescribeLabResources",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    },
    {
      "Sid": "IsolateApprovedLabInstance",
      "Effect": "Allow",
      "Action": "ec2:ModifyInstanceAttribute",
      "Resource": "arn:aws:ec2:ap-south-1:ACCOUNT_ID:instance/INSTANCE_ID",
      "Condition": {
        "StringEquals": {
          "ec2:ResourceTag/IncidentResponseLab": "true"
        }
      }
    }
  ]
}
```

#### Step 3: Create a Lambda Function

Open AWS Lambda and create a function.

| Setting | Value |
|---|---|
| Function Name | automated-ec2-isolation |
| Runtime | Supported Python 3 runtime |
| Execution Role | Lambda-IncidentResponse-Role |
| Timeout | 30 seconds |

#### Step 4: Configure Environment Variables

| Variable | Value |
|---|---|
| ISOLATION_SG_ID | Isolation security group ID |
| LAB_INSTANCE_ID | Approved test EC2 instance ID |

#### Step 5: Add Lambda Code

```python
import boto3
import os
import logging

ec2 = boto3.client("ec2")

logger = logging.getLogger()
logger.setLevel(logging.INFO)

ISOLATION_SG_ID = os.environ["ISOLATION_SG_ID"]
LAB_INSTANCE_ID = os.environ["LAB_INSTANCE_ID"]


def lambda_handler(event, context):

    instance_id = event.get("detail", {}).get("instanceId")

    if instance_id != LAB_INSTANCE_ID:
        raise ValueError("Instance is not approved for this lab")

    response = ec2.describe_instances(
        InstanceIds=[instance_id]
    )

    instance = response["Reservations"][0]["Instances"][0]

    tags = {
        tag["Key"]: tag["Value"]
        for tag in instance.get("Tags", [])
    }

    if tags.get("IncidentResponseLab") != "true":
        raise ValueError("Required lab authorization tag is missing")

    if len(instance.get("NetworkInterfaces", [])) != 1:
        raise ValueError("Lab supports single-interface instances only")

    security_group = ec2.describe_security_groups(
        GroupIds=[ISOLATION_SG_ID]
    )["SecurityGroups"][0]

    if security_group["VpcId"] != instance["VpcId"]:
        raise ValueError("Isolation security group belongs to another VPC")

    if security_group["IpPermissions"] or security_group["IpPermissionsEgress"]:
        raise ValueError("Isolation security group contains traffic rules")

    original_groups = [
        group["GroupId"]
        for group in instance["SecurityGroups"]
    ]

    logger.info(
        "Instance %s original security groups: %s",
        instance_id,
        original_groups
    )

    ec2.modify_instance_attribute(
        InstanceId=instance_id,
        Groups=[ISOLATION_SG_ID]
    )

    logger.info("Successfully isolated instance %s", instance_id)

    return {
        "status": "isolated",
        "instance_id": instance_id,
        "original_security_groups": original_groups,
        "isolation_security_group": ISOLATION_SG_ID
    }
```

Deploy the function.

#### Step 6: Create a Lambda Test Event

```json
{
  "detail": {
    "instanceId": "YOUR_TEST_INSTANCE_ID"
  }
}
```

Execute the test event.

#### Step 7: Verify EC2 Isolation

Open the EC2 instance and review its associated security groups.

Alternatively:

```bash
aws ec2 describe-instances \
    --instance-ids YOUR_TEST_INSTANCE_ID \
    --query 'Reservations[].Instances[].SecurityGroups'
```

#### Step 8: Review Lambda Logs

Navigate to:

```text
CloudWatch → Log groups
```

Open:

```text
/aws/lambda/automated-ec2-isolation
```

Review:

- Execution status
- Original security groups
- Isolation confirmation
- Error messages, if applicable

#### Step 9: Restore the Instance

Use the original security group IDs recorded in CloudWatch Logs.

```bash
aws ec2 modify-instance-attribute \
    --instance-id YOUR_TEST_INSTANCE_ID \
    --groups YOUR_ORIGINAL_SG_ID
```

#### Expected Result

AWS Lambda validates the approved test instance and automatically applies the isolation security group.

---

### Lab 11 — Trigger Incident Response Using Amazon EventBridge

#### Step 1: Create an EventBridge Rule

Open Amazon EventBridge.

Configure:

| Setting | Value |
|---|---|
| Rule Name | automated-incident-response |
| Event Bus | default |
| Rule Type | Rule with an event pattern |

#### Step 2: Configure the Event Pattern

```json
{
  "source": ["security.incident.lab"],
  "detail-type": ["Approved EC2 Isolation Test"],
  "detail": {
    "instanceId": ["YOUR_TEST_INSTANCE_ID"]
  }
}
```

#### Step 3: Configure the Target

| Setting | Value |
|---|---|
| Target Type | AWS Service |
| Target | Lambda Function |
| Function | automated-ec2-isolation |

Ensure EventBridge has permission to invoke the Lambda function.

#### Step 4: Publish a Controlled Test Event

Create a file named `incident-event.json`.

```json
[
  {
    "Source": "security.incident.lab",
    "DetailType": "Approved EC2 Isolation Test",
    "Detail": "{\"instanceId\":\"YOUR_TEST_INSTANCE_ID\"}",
    "EventBusName": "default"
  }
]
```

Publish the event:

```bash
aws events put-events \
    --entries file://incident-event.json
```

Verify that `FailedEntryCount` is zero.

#### Step 5: Verify EventBridge Execution

Review:

- Matched events
- Target invocations
- Failed invocations

#### Step 6: Verify Lambda Execution

Review the Lambda function's CloudWatch Logs.

#### Step 7: Verify EC2 Security Groups

Confirm that the approved test instance is associated with the isolation security group.

#### Step 8: Restore the Original Configuration

Restore the original security groups after completing the test.

#### Expected Result

Amazon EventBridge receives a controlled security event and triggers an automated EC2 containment workflow using AWS Lambda.

---

### Lab 12 — Automate Security Notifications Using GuardDuty

#### Step 1: Verify GuardDuty

Ensure Amazon GuardDuty is enabled in the lab Region.

#### Step 2: Create an EventBridge Rule

Rule name:

```text
incident-response-guardduty-alert
```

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

#### Step 4: Configure the Target

Select the SNS topic created in Lab 01.

```text
incident-response-alerts
```

Ensure the SNS topic policy permits EventBridge to publish notifications.

#### Step 5: Generate GuardDuty Sample Findings

1. Open Amazon GuardDuty.
2. Navigate to Settings.
3. Generate sample findings.
4. Review findings matching the configured severity threshold.

#### Step 6: Verify Notifications

Review:

- GuardDuty findings
- EventBridge invocation metrics
- SNS notification delivery
- Security alert email

#### Expected Result

Matching high-severity GuardDuty findings generate automated incident response notifications.

> GuardDuty findings should not directly trigger unrestricted resource isolation. Validate findings, affected resources, and response authorization before executing disruptive actions.

---

## 9. Incident Recovery and Remediation

Recovery involves restoring affected systems to a secure operational state after the incident has been contained and investigated.

### Recovery Strategies

| Strategy | Description |
|---|---|
| Credential Rotation | Replace compromised credentials |
| Workload Replacement | Deploy clean infrastructure from trusted images |
| Security Patching | Apply required security updates |
| Configuration Remediation | Correct insecure resource configurations |
| Data Restoration | Recover data from trusted backups |
| Permission Review | Remove unnecessary or unauthorized access |
| Network Restoration | Restore approved network connectivity |
| Enhanced Monitoring | Monitor affected resources for recurring threats |

### AWS Recovery Services

| Service | Purpose |
|---|---|
| AWS Backup | Centralized backup and restoration |
| Amazon EBS | Restore storage from snapshots |
| Amazon EC2 | Deploy replacement instances |
| AWS Systems Manager | Apply patches and approved configurations |
| AWS Secrets Manager | Rotate supported secrets |
| AWS CloudFormation | Rebuild infrastructure using trusted templates |
| AWS Config | Verify resource configuration compliance |

### Recovery Validation

Before returning workloads to production:

- Verify that compromised credentials are no longer usable.
- Confirm that identified vulnerabilities have been addressed.
- Validate application functionality.
- Review network security configurations.
- Verify workload permissions.
- Confirm that security monitoring is operational.
- Ensure restored data is trustworthy.
- Obtain appropriate operational approval.

---

### Lab 13 — Recover an EC2 Workload Using a Trusted AMI

#### Step 1: Identify the Affected Instance

Record:

- Instance configuration
- Application requirements
- Network configuration
- IAM role
- Required data volumes

#### Step 2: Launch a Replacement Instance

Launch a new EC2 instance using a trusted AMI.

| Setting | Value |
|---|---|
| Name | recovered-application-ec2 |
| AMI | Trusted Amazon Linux 2023 image |
| IAM Role | Approved least-privilege role |
| Security Group | Approved application security group |

#### Step 3: Update the Operating System

```bash
sudo dnf update -y
```

#### Step 4: Restore Trusted Application Data

Restore application data from a verified clean backup.

Do not automatically restore executable files or operating system configurations from a compromised instance.

#### Step 5: Validate the Replacement

```bash
systemctl --failed
```

```bash
sudo ss -tulnp
```

```bash
sudo dnf updateinfo list security
```

Verify the required application functionality.

#### Step 6: Verify Security Monitoring

Confirm:

- Systems Manager connectivity
- CloudTrail activity logging
- GuardDuty coverage where applicable
- Inspector coverage where applicable
- Application monitoring

#### Step 7: Complete Recovery

After validation, return the replacement workload to the approved application environment.

Retain the original affected instance and evidence until investigation and retention requirements are satisfied.

#### Expected Result

The affected workload is replaced with a clean and validated EC2 instance.

---

## 10. Post-Incident Analysis and Reporting

Post-incident analysis identifies the root cause of a security incident, evaluates the effectiveness of response actions, and determines improvements required to prevent recurrence.

### Root Cause Analysis

Investigate:

- Initial security exposure
- Affected identities and resources
- Configuration weaknesses
- Vulnerabilities involved
- Detection effectiveness
- Containment effectiveness
- Recovery effectiveness
- Missing security controls

### Incident Response Metrics

| Metric | Description |
|---|---|
| MTTD | Mean Time to Detect |
| MTTA | Mean Time to Acknowledge |
| MTTC | Mean Time to Contain |
| MTTR | Mean Time to Respond or Recover, depending on organizational definition |
| False Positive Rate | Proportion of alerts incorrectly classified as threats |
| Incident Recurrence Rate | Frequency of repeated security incidents |

### Incident Report Template

```text
Incident ID:
Incident Title:
Incident Severity:
Incident Status:

Detection Date and Time:
Detection Source:
Affected AWS Account:
Affected AWS Region:

Affected Resources:
Affected IAM Identities:

Incident Description:

Root Cause:

Business Impact:

Evidence Collected:

Containment Actions:

Eradication Actions:

Recovery Actions:

Security Controls Implemented:

Lessons Learned:

Preventive Recommendations:

Incident Owner:
Review Date:
Closure Approval:
```

---

### Lab 14 — Conduct an End-to-End Incident Response Simulation

#### Scenario

A security team receives an alert involving suspicious activity associated with a dedicated AWS test environment.

The team must investigate the event, contain the affected resource, preserve evidence, and restore secure operations.

#### Step 1: Preparation

Verify:

- GuardDuty
- CloudTrail
- SNS notifications
- EventBridge
- Evidence storage
- Isolation security group
- Lambda response function

#### Step 2: Detection

Generate GuardDuty sample findings.

Review the finding type, severity, and available resource information.

Use the separately designated test EC2 instance for the containment simulation. Sample findings may contain synthetic resource identifiers.

#### Step 3: Investigation

Collect:

- CloudTrail events
- EC2 metadata
- IAM permissions
- Operating system information
- Available security logs

#### Step 4: Containment

Publish the approved custom EventBridge test event to trigger EC2 isolation.

Verify the resulting security group configuration.

#### Step 5: Evidence Preservation

- Create an EBS snapshot.
- Export relevant CloudTrail events.
- Record resource metadata.
- Generate evidence hashes.
- Upload evidence to the private S3 bucket.

#### Step 6: Recovery

Restore the original test configuration or deploy a clean replacement instance.

Verify workload functionality.

#### Step 7: Reporting

Complete the incident report template.

Document:

- Detection method
- Investigation results
- Containment actions
- Evidence collected
- Recovery actions
- Recommended security improvements

#### Expected Result

A complete AWS incident response lifecycle is demonstrated using controlled security findings, investigation tools, automated containment, evidence preservation, and recovery procedures.

---

## 11. Incident Response Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| CloudTrail events unavailable | Incorrect Region or event time range | Verify Region, event type and time range |
| IAM key deactivation fails | Insufficient IAM permissions | Review administrative permissions |
| EC2 isolation fails | Incorrect security group or VPC | Verify security group ID and VPC |
| Existing connections remain active | Security group connection tracking | Evaluate additional containment controls |
| Systems Manager connection fails | Missing IAM role or network connectivity | Verify SSM Agent, role and connectivity |
| Run Command fails | Unsupported node or insufficient permissions | Review managed node status and execution permissions |
| EBS snapshot unavailable | Snapshot creation still in progress | Wait for snapshot completion |
| EBS volume attachment fails | Availability Zone mismatch | Create the volume in the correct Availability Zone |
| Forensic volume mount fails | Incorrect device or filesystem | Verify device mapping and filesystem type |
| Lambda isolation fails | Missing permissions or validation failure | Review IAM policy and CloudWatch Logs |
| EventBridge rule not triggered | Incorrect event pattern | Verify event source and detail fields |
| SNS notification unavailable | Unconfirmed subscription or topic policy | Verify subscription and publishing permissions |
| Evidence upload fails | Insufficient S3 or KMS permissions | Review bucket, IAM and encryption policies |

---

## 12. AWS Incident Response Best Practices

- Establish incident response procedures before incidents occur.
- Enable centralized security monitoring and logging.
- Use dedicated incident response IAM roles.
- Enforce least-privilege access.
- Maintain secure forensic evidence storage.
- Preserve relevant evidence before destructive actions.
- Avoid terminating affected workloads prematurely.
- Investigate temporary credentials and active sessions.
- Use dedicated forensic analysis environments.
- Automate repetitive and approved response procedures.
- Implement authorization checks before disruptive automation.
- Maintain trusted backups and recovery procedures.
- Conduct regular incident response simulations.
- Document all investigation and remediation activities.
- Review incidents and continuously improve security controls.

---

## Resource Cleanup

After completing the labs, remove unnecessary resources.

| Resource | Cleanup Action |
|---|---|
| Amazon EC2 | Terminate dedicated test and forensic analysis instances |
| Amazon EBS | Delete unused restored forensic volumes |
| EBS Snapshots | Delete lab-only snapshots when retention is no longer required |
| AWS Lambda | Delete the incident response test function |
| Amazon EventBridge | Delete lab-specific event rules |
| Amazon SNS | Delete unused notification topics and subscriptions |
| AWS IAM | Delete test users, access keys, roles and inline policies |
| Amazon S3 | Delete lab evidence only when retention requirements permit |
| CloudWatch Logs | Delete unused lab log groups |
| Security Groups | Delete unused lab isolation and workload security groups |
| Amazon GuardDuty | Disable lab-only protection configurations if no longer required |

Remove the local AWS CLI profile containing the deleted test access key.

> [!WARNING]
> Never delete evidence associated with an active security investigation or disable production security monitoring services.

> [!IMPORTANT]
> EC2 instances, EBS volumes, snapshots, GuardDuty, CloudWatch, S3, Lambda, and related services may incur charges. Review AWS pricing and remove unnecessary lab resources.

---

## References

- [AWS Security Incident Response Guide](https://docs.aws.amazon.com/security-ir/latest/userguide/what-is-incident-response.html)
- [AWS Security Incident Response Technical Guide](https://docs.aws.amazon.com/whitepapers/latest/aws-security-incident-response-guide/welcome.html)
- [AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [Amazon GuardDuty Documentation](https://docs.aws.amazon.com/guardduty/)
- [AWS CloudTrail Documentation](https://docs.aws.amazon.com/cloudtrail/)
- [AWS Systems Manager Documentation](https://docs.aws.amazon.com/systems-manager/)
- [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [Amazon EventBridge Documentation](https://docs.aws.amazon.com/eventbridge/)
- [AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [AWS Pricing](https://aws.amazon.com/pricing/)

---

<div align="center">

[← Previous: Threat Detection and Continuous Monitoring](../Threat%20Detection%20and%20Continuous%20Monitoring/README.md) |
[Main Curriculum](../README.md) |
[Next: Infrastructure Security →](../Infrastructure%20Security/README.md)

</div>
