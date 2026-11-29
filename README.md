
<div align="center">

<img src="./assets/aws-security-banner.jpeg" alt="AWS Cloud Security Zero to Hero Banner" width="100%"/>

# AWS Cloud Security — Zero to Hero

**Protect. Detect. Respond. Govern.**

A structured, hands-on learning repository for mastering AWS Cloud Security, from foundational security concepts to enterprise-grade security architectures, threat detection, incident response, identity management, and data protection.

<br/>

![AWS](https://img.shields.io/badge/Amazon%20Web%20Services-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900)
![Certification](https://img.shields.io/badge/Certification-SCS--C03-FF9900?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-09-0ea5e9?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Fundamentals%20to%20Advanced-8b5cf6?style=for-the-badge)
![Approach](https://img.shields.io/badge/Approach-Hands--on%20Labs-22c55e?style=for-the-badge)

![IAM](https://img.shields.io/badge/AWS-IAM-DD344C?style=flat-square)
![GuardDuty](https://img.shields.io/badge/Amazon-GuardDuty-DD344C?style=flat-square)
![Security Hub](https://img.shields.io/badge/AWS-Security%20Hub-DD344C?style=flat-square)
![KMS](https://img.shields.io/badge/AWS-KMS-DD344C?style=flat-square)
![WAF](https://img.shields.io/badge/AWS-WAF-DD344C?style=flat-square)
![CloudTrail](https://img.shields.io/badge/AWS-CloudTrail-E7157B?style=flat-square)
![Inspector](https://img.shields.io/badge/Amazon-Inspector-DD344C?style=flat-square)
![Macie](https://img.shields.io/badge/Amazon-Macie-DD344C?style=flat-square)
![VPC](https://img.shields.io/badge/Amazon-VPC-8C4FFF?style=flat-square)
![Config](https://img.shields.io/badge/AWS-Config-E7157B?style=flat-square)

<br/>

[Curriculum](#-table-of-contents) •
[Module Overview](#-module-overview) •
[Certification](#-certification-alignment) •
[Resources](#-official-references)

</div>

---

> [!NOTE]
> This repository is designed for learners who already have foundational knowledge of AWS Cloud Computing, including EC2, S3, IAM, VPC, RDS, Load Balancing, and basic networking.
>
> The repository focuses on AWS security concepts, security service implementations, enterprise security architectures, and AWS Certified Security – Specialty (SCS-C03) preparation.

---

## 📚 Table of Contents


| # | Module | Key AWS Services |
| :---: | :--- | :--- |
| 01 | [Cloud Security Fundamentals](./Cloud%20Security%20Fundamentals/README.md) | Security Concepts, Cryptography, Access Control |
| 02 | [AWS Security Foundations](./AWS%20Security%20Foundations/README.md) | AWS Organizations, IAM, Account Security |
| 03 | [Threat Detection and Continuous Monitoring](./Threat%20Detection%20and%20Continuous%20Monitoring/README.md) | GuardDuty, Security Hub, Inspector, Detective, CloudTrail |
| 04 | [Incident Response](./Incident%20Response/README.md) | Systems Manager, EventBridge, Lambda, CloudTrail |
| 05 | [Infrastructure Security](./Infrastructure%20Security/README.md) | VPC, Network Firewall, WAF, Shield, Route 53 |
| 06 | [Identity and Access Management](./Identity%20and%20Access%20Management/README.md) | IAM, STS, Identity Center, Access Analyzer, SCPs |
| 07 | [Data Protection](./Data%20Protection/README.md) | KMS, CloudHSM, Macie, ACM, Secrets Manager |
| 08 | [Security Foundations and Governance](./Security%20Foundations%20and%20Governance/README.md) | Config, Control Tower, Artifact, Audit Manager |
| 09 | [Advanced AWS Security Architectures and Projects](./Advanced%20AWS%20Security%20Architectures%20and%20Projects/README.md) | Enterprise Security Architectures and Service Integrations |

---

## 🛡️ Module Overview

### 01. Cloud Security Fundamentals

- Cloud security and the shared responsibility model
- CIA triad, least privilege, defense in depth and Zero Trust
- Threats, vulnerabilities and risk management
- Encryption, hashing and digital signatures
- Authentication, authorization and MFA
- Network security and access control
- Security monitoring and incident response
- Security governance and compliance

### 02. AWS Security Foundations

🔧 **Services:** `AWS IAM` · `AWS Organizations` · `AWS Account Management`

- AWS security architecture
- AWS shared responsibility model
- AWS global infrastructure security
- AWS account and root user security
- AWS security services overview
- Multi-account security architecture
- AWS Organizations and organizational units
- Centralized security administration
- Security account separation

### 03. Threat Detection and Continuous Monitoring

🔧 **Services:** `Amazon GuardDuty` · `AWS Security Hub` · `Amazon Inspector` · `Amazon Detective` · `AWS CloudTrail` · `Amazon CloudWatch` · `Amazon EventBridge` · `AWS Config`

- AWS threat detection and security monitoring
- Amazon GuardDuty threat detection
- GuardDuty findings and threat intelligence
- GuardDuty malware protection
- AWS Security Hub and centralized security findings
- Security standards and security posture management
- Vulnerability management using Amazon Inspector
- Security investigations using Amazon Detective
- AWS CloudTrail management and data events
- Organization-wide CloudTrail logging
- Amazon CloudWatch logs, metrics and alarms
- CloudWatch Logs Insights and log analysis
- Security event routing using Amazon EventBridge
- AWS Config resource configuration monitoring
- Centralized security monitoring across AWS accounts
- Security findings analysis and troubleshooting

### 04. Incident Response

🔧 **Services:** `AWS Systems Manager` · `AWS CloudTrail` · `Amazon EventBridge` · `AWS Lambda` · `Amazon GuardDuty`

- AWS incident response lifecycle
- Incident response preparation and planning
- Security incident response runbooks and playbooks
- Investigating compromised AWS credentials
- Responding to compromised AWS accounts
- Investigating compromised EC2 instances
- EC2 instance isolation and containment
- Security incident investigation using CloudTrail
- AWS Systems Manager for incident response
- Forensic evidence collection and preservation
- EBS snapshot-based evidence collection
- Automated incident response using EventBridge and Lambda
- Security incident recovery and remediation
- Post-incident analysis and reporting

### 05. Infrastructure Security

🔧 **Services:** `Amazon VPC` · `AWS Network Firewall` · `AWS WAF` · `AWS Shield` · `Amazon EC2` · `Elastic Load Balancing` · `Amazon Route 53` · `AWS Systems Manager`

- AWS network security architecture
- Amazon VPC security and network segmentation
- Public and private subnet security
- Security groups and network ACLs
- VPC Flow Logs and network traffic analysis
- AWS Network Firewall architecture
- Stateful and stateless firewall rules
- AWS WAF and web application protection
- Managed rule groups and custom security rules
- AWS Shield Standard and Shield Advanced
- Distributed Denial-of-Service (DDoS) protection
- Amazon EC2 security and instance hardening
- EC2 Instance Metadata Service (IMDSv2)
- Elastic Load Balancing security
- TLS listeners and secure traffic distribution
- Amazon Route 53 security and DNSSEC
- Route 53 Resolver DNS Firewall
- VPC endpoints and AWS PrivateLink
- Secure remote access using AWS Systems Manager
- Patch management and vulnerability remediation
- Amazon ECS and Amazon EKS security
- AWS Lambda and serverless security

### 06. Identity and Access Management

🔧 **Services:** `AWS IAM` · `AWS STS` · `AWS IAM Identity Center` · `IAM Access Analyzer` · `AWS Organizations` · `AWS Secrets Manager`

- AWS IAM architecture and components
- IAM users, groups, roles and policies
- Identity-based and resource-based policies
- IAM policy structure and evaluation logic
- Explicit allow and explicit deny
- IAM permissions boundaries
- Role-Based Access Control (RBAC)
- Attribute-Based Access Control (ABAC)
- AWS Security Token Service (STS)
- IAM role assumption and trust policies
- Temporary security credentials
- Cross-account resource access
- IAM Identity Center and Single Sign-On
- Identity federation using SAML and OIDC
- Multi-Factor Authentication (MFA)
- AWS Organizations and Service Control Policies (SCPs)
- IAM Access Analyzer and policy validation
- Unused access and external access analysis
- Secrets and credential management
- IAM policy simulation
- IAM troubleshooting and access-denied analysis

### 07. Data Protection

🔧 **Services:** `AWS KMS` · `AWS CloudHSM` · `Amazon S3` · `Amazon Macie` · `AWS Certificate Manager` · `AWS Secrets Manager` · `AWS Backup`

- AWS data protection architecture
- AWS Key Management Service (KMS)
- AWS managed and customer managed keys
- KMS key policies and grants
- Envelope encryption
- KMS key rotation and lifecycle management
- Cross-account KMS key access
- AWS CloudHSM and hardware security modules
- Encryption at rest
- Encryption in transit
- Amazon S3 security and encryption
- S3 Block Public Access and bucket policies
- S3 Object Ownership and access points
- S3 versioning and Object Lock
- Amazon RDS and database security
- EBS volume and snapshot encryption
- AWS Certificate Manager and TLS certificates
- AWS Secrets Manager and automatic rotation
- Systems Manager Parameter Store
- Amazon Macie and sensitive data discovery
- Data classification and protection
- AWS Backup and retention policies
- Data recovery and ransomware protection

### 08. Security Foundations and Governance

🔧 **Services:** `AWS Organizations` · `AWS Control Tower` · `AWS Config` · `AWS Artifact` · `AWS Audit Manager` · `AWS Security Hub`

- AWS security governance and best practices
- AWS Well-Architected Framework — Security Pillar
- Security policies, standards and controls
- AWS compliance and regulatory requirements
- AWS Artifact and compliance reports
- AWS Audit Manager and evidence collection
- AWS Control Tower architecture
- AWS Landing Zones
- Multi-account security governance
- Preventive, detective and proactive controls
- AWS Config managed and custom rules
- Configuration compliance and remediation
- Centralized security operations
- Delegated security administration
- Security risk management
- Audit readiness and compliance reporting
- Security posture assessment

### 09. Advanced AWS Security Architectures and Projects

#### Project 01 — Secure Multi-Account AWS Architecture

- AWS Organizations and organizational units
- Dedicated security and logging accounts
- Service Control Policies
- Centralized security administration
- Cross-account IAM roles
- Organization-wide security monitoring

#### Project 02 — Centralized Logging and Threat Detection

- Organization-wide CloudTrail
- Centralized Amazon S3 log storage
- Amazon GuardDuty integration
- AWS Security Hub integration
- Amazon CloudWatch monitoring
- Security alerts using EventBridge and SNS

#### Project 03 — Secure Three-Tier Web Application

- Secure VPC architecture
- Public and private subnet isolation
- Application Load Balancer security
- AWS WAF integration
- Private application and database tiers
- IAM roles and encryption
- Infrastructure monitoring

#### Project 04 — Automated AWS Incident Response

- Simulated security incidents
- Amazon GuardDuty findings
- Amazon EventBridge rules
- AWS Lambda response automation
- EC2 instance isolation
- Evidence collection and preservation
- Incident recovery and reporting

#### Project 05 — S3 Data Protection Architecture

- S3 Block Public Access
- Secure bucket policies
- AWS KMS encryption
- S3 versioning and Object Lock
- Amazon Macie sensitive data discovery
- Data retention and recovery

#### Project 06 — Cross-Account IAM Security

- Multi-account IAM architecture
- Cross-account role assumption
- IAM trust policies
- Temporary security credentials
- Least-privilege permissions
- IAM Access Analyzer

#### Project 07 — AWS Security Posture Assessment

- AWS Security Hub findings
- Amazon Inspector vulnerability assessment
- AWS Config compliance evaluation
- IAM permission analysis
- Security misconfiguration identification
- Remediation and security reporting

---

## 🛠️ AWS Security Services Covered

| Security Area | AWS Services |
| :--- | :--- |
| Identity and Access Management | AWS IAM, IAM Identity Center, AWS STS |
| Permission Analysis | IAM Access Analyzer |
| Threat Detection | Amazon GuardDuty |
| Security Posture Management | AWS Security Hub |
| Vulnerability Management | Amazon Inspector |
| Security Investigation | Amazon Detective |
| API Activity Logging | AWS CloudTrail |
| Monitoring and Alerting | Amazon CloudWatch |
| Event-Driven Security | Amazon EventBridge, AWS Lambda |
| Network Security | Amazon VPC, AWS Network Firewall |
| Web Application Security | AWS WAF |
| DDoS Protection | AWS Shield |
| DNS Security | Amazon Route 53, Route 53 Resolver DNS Firewall |
| Private Connectivity | AWS PrivateLink, VPC Endpoints |
| Encryption and Key Management | AWS KMS, AWS CloudHSM |
| Secrets Management | AWS Secrets Manager, Systems Manager Parameter Store |
| Certificate Management | AWS Certificate Manager |
| Sensitive Data Discovery | Amazon Macie |
| Data Protection and Recovery | Amazon S3, AWS Backup |
| Configuration Compliance | AWS Config |
| Multi-Account Governance | AWS Organizations, AWS Control Tower |
| Compliance and Auditing | AWS Artifact, AWS Audit Manager |
| Secure Administration | AWS Systems Manager |

---

## 🎓 Certification Alignment

<div align="center">

![Certification](https://img.shields.io/badge/AWS%20Certified-Security%20Specialty-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

![Exam](https://img.shields.io/badge/Exam-SCS--C03-232F3E?style=for-the-badge)

</div>

This repository is aligned with the six domains of the AWS Certified Security – Specialty (SCS-C03) certification.

| Domain | Exam Domain | Weightage | Repository Module |
| :---: | :--- | :---: | :--- |
| 01 | Detection | 16% | Module 03 |
| 02 | Incident Response | 14% | Module 04 |
| 03 | Infrastructure Security | 18% | Module 05 |
| 04 | Identity and Access Management | 20% | Module 06 |
| 05 | Data Protection | 18% | Module 07 |
| 06 | Security Foundations and Governance | 14% | Module 08 |
| | **Total** | **100%** | |

**Official Exam Guide:** [AWS Certified Security – Specialty (SCS-C03)](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03.html)

---

## 🧪 Learning Approach

| | |
| :--- | :--- |
| 📖 Concept explanations | 🔧 AWS service configurations |
| 🏗️ Security architecture diagrams | 🧑‍🔬 Step-by-step hands-on labs |
| 🌍 Real-world security scenarios | 🐞 Troubleshooting exercises |
| 🛡️ AWS security best practices | 🚀 Advanced security projects |
| 🔍 Security investigations | 📋 Certification-oriented concepts |

> [!IMPORTANT]
> The Cloud Security Fundamentals module focuses only on essential theoretical concepts. Detailed AWS security implementations, hands-on labs, and practical scenarios are covered in the subsequent modules.

> [!WARNING]
> Some AWS security services may incur charges. Review AWS pricing before performing labs and delete unnecessary resources after completing practical exercises.

---

## 👨‍💻 Prerequisites

Learners should already have working knowledge of:

| | | | |
| :---: | :---: | :---: | :---: |
| AWS Cloud Computing | Linux Administration | Computer Networking | AWS IAM |
| Amazon EC2 | Amazon S3 | Amazon VPC | Amazon RDS |
| Load Balancing | AWS CLI | DNS and HTTP/HTTPS | Basic Security |

> [!TIP]
> This repository focuses on securing existing AWS infrastructure and workloads rather than teaching AWS Cloud Computing from scratch.

---

## 📖 Official References

| Resource | Documentation |
| :--- | :--- |
| AWS Certified Security – Specialty | [SCS-C03 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03.html) |
| AWS Security | [AWS Security Documentation](https://docs.aws.amazon.com/security/) |
| AWS Well-Architected Framework | [Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) |
| AWS Security Architecture | [AWS Architecture Center](https://aws.amazon.com/architecture/security-identity-compliance/) |
| AWS Shared Responsibility Model | [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) |
| AWS Security Blog | [AWS Security Blog](https://aws.amazon.com/blogs/security/) |
| AWS Training | [AWS Skill Builder](https://skillbuilder.aws/) |
| AWS Pricing | [AWS Pricing](https://aws.amazon.com/pricing/) |

---

<div align="center">

### Protect. Detect. Respond. Govern.

**Build Secure Cloud Infrastructure. Architect with Confidence.**

![AWS Security](https://img.shields.io/badge/AWS-Cloud%20Security-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Security Engineering](https://img.shields.io/badge/Security-Engineering-232F3E?style=for-the-badge)
![Continuous Learning](https://img.shields.io/badge/Continuous-Learning-8b5cf6?style=for-the-badge)

<br/>

⭐ If you find this repository useful, consider giving it a star!

[Back to Top](#aws-cloud-security--zero-to-hero)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:232F3E,50:37475A,100:FF9900&height=100&section=footer" width="100%" alt="Footer"/>

</div>
