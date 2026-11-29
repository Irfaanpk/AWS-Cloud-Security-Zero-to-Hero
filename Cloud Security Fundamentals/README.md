
# Cloud Security Fundamentals

## Overview

Cloud security is a combination of technologies, policies, processes, and security controls used to protect cloud infrastructure, applications, identities, and data from unauthorized access, cyber threats, and security breaches.

This module introduces the essential security concepts required before implementing AWS-specific security services and architectures.

---

## 1. Cloud Security and Shared Responsibility Model

Cloud security focuses on protecting resources hosted in cloud environments while maintaining confidentiality, integrity, and availability.

The shared responsibility model defines how security responsibilities are divided between the cloud service provider and the customer.

| Responsibility | Cloud Provider | Customer |
|---|---|---|
| Physical infrastructure | Yes | No |
| Data center security | Yes | No |
| Physical networking and hardware | Yes | No |
| Virtualization infrastructure | Yes | No |
| Guest operating system security (IaaS) | No | Yes |
| Identity and access management | Shared | Shared |
| Application security | Shared | Shared |
| Customer data protection | Shared | Shared |

In AWS, this model is divided into:

- **Security of the Cloud:** AWS is responsible for protecting the underlying cloud infrastructure.
- **Security in the Cloud:** Customers are responsible for securely configuring and managing their cloud resources, identities, applications, and data.

The division of responsibilities varies depending on the cloud service being used.

---

## 2. Core Security Principles

### CIA Triad

The CIA Triad represents the three fundamental objectives of information security.

| Principle | Description | Example |
|---|---|---|
| Confidentiality | Prevents unauthorized access to information | Encryption and access controls |
| Integrity | Protects information from unauthorized modification | Hashing and digital signatures |
| Availability | Ensures systems and information remain accessible | Redundancy, backups and disaster recovery |

### Additional Security Principles

| Principle | Description |
|---|---|
| Least Privilege | Grant only the permissions required to perform a task |
| Defense in Depth | Implement multiple layers of security controls |
| Zero Trust | Continuously verify identities and access requests without implicit trust |
| Separation of Duties | Distribute critical responsibilities among different identities |
| Security by Design | Integrate security into architecture from the beginning |
| Secure by Default | Ensure systems use secure configurations by default |

---

## 3. Threats, Vulnerabilities and Risk Management

Threats, vulnerabilities, and risks are fundamental concepts used to identify and manage security exposure.

| Concept | Description | Example |
|---|---|---|
| Threat | A potential cause of harm | Credential theft |
| Vulnerability | A weakness that can be exploited | Weak password |
| Risk | The possibility of harm resulting from a threat exploiting a vulnerability | Unauthorized account access |
| Attack Vector | A method used to exploit a vulnerability | Phishing |
| Attack Surface | All potential points through which a system can be attacked | Public endpoints, APIs and exposed ports |

### Common Cloud Security Threats

- Unauthorized access
- Credential theft and phishing
- Malware and ransomware
- Cloud resource misconfigurations
- Excessive IAM permissions
- Data breaches
- Distributed Denial-of-Service (DDoS) attacks
- Insider threats
- Insecure APIs

### Risk Management

Risk is commonly estimated using the following simplified formula:

**Risk = Likelihood × Impact**

Organizations manage security risks through:

- **Risk Identification:** Identify threats and vulnerabilities.
- **Risk Assessment:** Evaluate likelihood and potential impact.
- **Risk Mitigation:** Implement appropriate security controls.
- **Risk Monitoring:** Continuously evaluate security exposure.

---

## 4. Cryptography Fundamentals

Cryptography protects information through mathematical techniques that support confidentiality, integrity, and authenticity.

### Cryptographic Techniques

| Technique | Description | Example |
|---|---|---|
| Symmetric Encryption | Uses the same secret key for encryption and decryption | AES |
| Asymmetric Encryption | Uses a public and private key pair | RSA |
| Hashing | Generates a fixed-length, one-way representation of data | SHA-256 |
| Digital Signature | Verifies data integrity and authenticity using cryptographic keys | RSA-PSS, ECDSA |
| Digital Certificate | Associates a public key with an identity | X.509 certificate |

### Data Encryption

| Encryption Type | Description |
|---|---|
| Encryption at Rest | Protects data stored on disks, databases and storage systems |
| Encryption in Transit | Protects data transmitted between systems using protocols such as TLS |
| Encryption in Use | Protects data during processing using supported technologies such as confidential computing |

### Key Management

Key management involves securely creating, storing, distributing, rotating, revoking, and deleting cryptographic keys.

AWS provides services such as AWS Key Management Service (KMS), AWS CloudHSM, and AWS Certificate Manager to support cryptographic operations and certificate management.

---

## 5. Identity and Access Concepts

Identity and Access Management (IAM) ensures that authorized identities have appropriate access to protected resources.

| Concept | Description |
|---|---|
| Identity | Represents a user, application, service or workload |
| Authentication | Verifies the identity requesting access |
| Authorization | Determines which resources and actions an identity can access |
| Permission | Defines an allowed action on a resource |
| Role | Represents an assumable identity or collection of permissions |
| Policy | Defines rules governing access |
| MFA | Requires two or more independent authentication factors |
| Federation | Enables access using an external identity provider |
| SSO | Allows users to authenticate once and access multiple authorized applications |

### Access Control Models

| Model | Description |
|---|---|
| RBAC | Role-Based Access Control assigns permissions based on roles |
| ABAC | Attribute-Based Access Control evaluates attributes such as resource tags, departments and environmental conditions |
| PAM | Privileged Access Management protects and monitors elevated administrative access |

### Identity Security Best Practices

- Enforce least-privilege permissions.
- Enable Multi-Factor Authentication.
- Prefer temporary credentials.
- Avoid shared accounts and hardcoded credentials.
- Regularly review and revoke unnecessary permissions.

---

## 6. Network Security Fundamentals

Network security protects infrastructure, applications, and communication channels from unauthorized access and malicious network traffic.

| Concept | Description |
|---|---|
| Firewall | Filters network traffic based on security rules |
| Network Segmentation | Divides networks into isolated security boundaries |
| Ingress Traffic | Traffic entering a network or resource |
| Egress Traffic | Traffic leaving a network or resource |
| Stateful Filtering | Tracks connection states and allows permitted response traffic |
| Stateless Filtering | Evaluates each packet independently |
| VPN | Provides encrypted communication between networks or systems |
| IDS | Intrusion Detection System identifies suspicious network activity |
| IPS | Intrusion Prevention System detects and blocks malicious activity |
| WAF | Web Application Firewall protects web applications from application-layer attacks |
| DDoS Protection | Protects services against distributed traffic-based attacks |

### Network Security Best Practices

- Isolate public and private workloads.
- Restrict unnecessary ports and protocols.
- Implement network segmentation.
- Encrypt network communication.
- Monitor inbound and outbound traffic.
- Avoid exposing sensitive resources directly to the internet.

---

## 7. Security Monitoring and Incident Response

Security monitoring involves continuously collecting and analyzing system activity to identify suspicious behavior, security violations, and potential threats.

### Security Monitoring Concepts

| Concept | Description |
|---|---|
| Logging | Records system, application and security activities |
| Monitoring | Continuously observes system behavior and security events |
| Alerting | Generates notifications when defined security conditions are detected |
| Auditing | Reviews recorded activities for security and compliance purposes |
| SIEM | Collects and correlates security events for centralized analysis |
| SOAR | Supports security orchestration, automation and response |
| Threat Intelligence | Provides information about known and emerging security threats |

### Incident Response Lifecycle

| Phase | Description |
|---|---|
| Preparation | Establish incident response plans, tools and procedures |
| Identification | Detect and investigate potential security incidents |
| Containment | Limit the impact and prevent further compromise |
| Eradication | Remove the root cause of the incident |
| Recovery | Restore affected systems to secure operational conditions |
| Lessons Learned | Review the incident and improve security controls |

AWS services such as Amazon GuardDuty, AWS CloudTrail, AWS Security Hub, Amazon Detective, and Amazon CloudWatch support security monitoring and incident investigations.

---

## 8. Security Governance and Compliance

Security governance establishes policies, responsibilities, standards, and processes to ensure that security practices align with organizational objectives.

Compliance ensures that organizations meet applicable regulatory, legal, contractual, and industry requirements.

| Concept | Description |
|---|---|
| Governance | Defines security direction, responsibilities and oversight |
| Security Policy | Establishes organizational security requirements |
| Security Standard | Defines specific mandatory security requirements |
| Security Control | A safeguard used to reduce security risks |
| Compliance | Adherence to applicable requirements and regulations |
| Audit | Evaluates security controls and compliance evidence |
| Risk Management | Identifies, assesses and manages security risks |

### Types of Security Controls

| Control Type | Purpose | Example |
|---|---|---|
| Preventive | Prevents security incidents | MFA and firewall rules |
| Detective | Identifies security incidents | Security monitoring and audit logs |
| Corrective | Corrects identified security issues | Vulnerability remediation |
| Recovery | Restores affected systems and data | Backup and disaster recovery |

### Common Security Frameworks and Compliance Requirements

| Framework or Requirement | Purpose |
|---|---|
| ISO/IEC 27001 | Information security management systems |
| NIST CSF | Cybersecurity risk management |
| CIS Benchmarks | Secure system and cloud configuration recommendations |
| PCI DSS | Payment card data protection |
| GDPR | Personal data protection and privacy |
| SOC 2 | Assessment of controls relevant to security and other trust services criteria |
| HIPAA | Protection of applicable healthcare information in the United States |

---

## References

- [AWS Cloud Security](https://aws.amazon.com/security/)
- [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [AWS Security Documentation](https://docs.aws.amazon.com/security/)
- [AWS Well-Architected Framework — Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)

---

<div align="right">

[Next → AWS Security Foundations](../02-aws-security-foundations/README.md)

</div>
