
# Identity and Access Concepts

## Overview

Identity and Access Management (IAM) is a security discipline that ensures the right identities have appropriate access to the right resources under the right conditions.

It helps organizations prevent unauthorized access, manage permissions, protect sensitive resources, and enforce security policies across cloud environments.

## 1. Identity

An identity represents a user, application, service, or workload that interacts with a system or accesses resources.

### Types of Identities

| Identity Type | Description | Example |
|---|---|---|
| Human Identity | Represents an individual accessing a system | Administrator, developer, employee |
| Workload Identity | Represents an application or automated workload | Application accessing a database |
| Service Identity | Represents a service accessing another service | Cloud service accessing object storage |
| Federated Identity | Represents an identity authenticated through an external identity provider | Employee signing in using corporate credentials |

## 2. Authentication

Authentication is the process of verifying the identity of a user, application, or service before granting access to a system.

Authentication answers the question:

**"Who are you?"**

Common authentication methods include:

- Username and password
- One-Time Password (OTP)
- Multi-Factor Authentication (MFA)
- Digital certificates
- Biometric authentication
- Security tokens
- Passkeys and hardware security keys

## 3. Authorization

Authorization is the process of determining which resources an authenticated identity can access and what actions it can perform.

Authorization answers the question:

**"What are you allowed to do?"**

For example, an employee may successfully authenticate to a cloud environment but only have permission to view resources without modifying or deleting them.

### Authentication vs Authorization

| Feature | Authentication | Authorization |
|---|---|---|
| Purpose | Verifies identity | Determines access permissions |
| Question | Who are you? | What can you do? |
| Process | Identity verification | Permission evaluation |
| Mechanism | Passwords, MFA, certificates | Policies, roles, permissions |
| Example | Signing in to a cloud console | Creating or deleting a virtual machine |

### Authentication and Authorization Workflow

```mermaid
flowchart LR
    A[User or Application] --> B[Authentication]
    B --> C[Identity Verification]
    C --> D[Authorization]
    D --> E{Permission Evaluation}
    E -->|Allowed| F[Resource Access]
    E -->|Denied| G[Access Denied]
```

## 4. Multi-Factor Authentication (MFA)

Multi-Factor Authentication is a security mechanism that requires an identity to provide two or more independent authentication factors to verify its identity.

### Authentication Factors

| Factor | Description | Example |
|---|---|---|
| Something You Know | Information known by the user | Password, PIN |
| Something You Have | Physical or digital possession | Security key, authenticator application |
| Something You Are | Biological characteristics | Fingerprint, facial recognition |

MFA reduces the risk of unauthorized access even when a password has been compromised.

## 5. Users, Groups, Roles, and Policies

Identity and access management systems use different components to organize identities and control resource access.

| Component | Description |
|---|---|
| User | An individual identity that can authenticate and access resources |
| Group | A collection of users used to manage permissions collectively |
| Role | An assumable identity or defined set of access privileges |
| Policy | A set of rules that defines allowed or denied actions |
| Permission | Authorization to perform a specific action on a resource |
| Credential | Information used to authenticate an identity |

These components help organizations centrally manage access and enforce consistent security controls.

## 6. Access Control Models

Access control models define how permissions are assigned, evaluated, and enforced within a system.

### Role-Based Access Control (RBAC)

Role-Based Access Control assigns permissions based on an individual's role or responsibilities within an organization.

For example:

| Role | Permissions |
|---|---|
| Administrator | Manage infrastructure and security configurations |
| Developer | Deploy and manage applications |
| Security Analyst | Monitor logs and investigate security findings |
| Auditor | View resources and compliance reports |

RBAC simplifies permission management by assigning access based on job responsibilities.

### Attribute-Based Access Control (ABAC)

Attribute-Based Access Control determines access based on attributes associated with identities, resources, actions, and environmental conditions.

Common attributes include:

- Department
- Project
- Environment
- Resource tags
- Location
- Time of access

For example, a developer with the attribute `Project=Finance` may be allowed to access resources tagged with `Project=Finance`.

### RBAC vs ABAC

| Feature | RBAC | ABAC |
|---|---|---|
| Access Decision | Based on roles | Based on attributes |
| Permission Assignment | Role-based | Attribute-based |
| Flexibility | Relatively static | Dynamic and context-aware |
| Scalability | May require additional roles as requirements grow | Supports flexible access at scale |
| Example | Developer role | Project and environment attributes |

## 7. Identity Federation

Identity federation allows users to access applications or cloud environments using identities managed by an external identity provider.

Instead of creating separate credentials for every platform, organizations can use an existing centralized identity system.

Common federation protocols and standards include:

- **SAML 2.0:** Used for enterprise identity federation and single sign-on.
- **OpenID Connect (OIDC):** An authentication layer built on OAuth 2.0.
- **OAuth 2.0:** An authorization framework that enables delegated access to protected resources.

### Identity Federation Workflow

```mermaid
flowchart LR
    A[User] --> B[Identity Provider]
    B --> C[Authentication]
    C --> D[Token or Assertion]
    D --> E[Cloud Service]
    E --> F[Authorization]
    F --> G[Resource Access]
```

## 8. Single Sign-On (SSO)

Single Sign-On allows users to authenticate once and access multiple authorized applications or services without repeatedly entering their credentials.

Benefits of SSO include:

- Centralized identity management
- Reduced password management complexity
- Improved user experience
- Consistent authentication policies
- Simplified access provisioning and revocation

SSO is commonly used in enterprise environments to manage access across cloud platforms, internal applications, and third-party services.

## 9. Privileged Access Management (PAM)

Privileged Access Management focuses on securing, controlling, and monitoring identities with elevated administrative permissions.

Privileged identities may have access to critical infrastructure, sensitive data, security configurations, and administrative operations.

Common privileged access controls include:

- Just-in-Time (JIT) access
- Temporary administrative permissions
- Multi-Factor Authentication
- Privileged session monitoring
- Credential rotation
- Access approval workflows
- Regular privileged access reviews

PAM reduces the risks associated with excessive permissions, compromised administrative accounts, and unauthorized privileged activities.

## 10. Long-Term and Temporary Credentials

Credentials are used by identities to authenticate and access protected resources.

| Feature | Long-Term Credentials | Temporary Credentials |
|---|---|---|
| Validity | Remain valid until expiration, rotation, or revocation | Valid for a limited duration |
| Management | Require lifecycle management and rotation | Automatically expire |
| Security Risk | Greater exposure if compromised | Limits the duration of credential exposure |
| Example | Static access keys | Temporary session tokens |
| Common Usage | Legacy systems and integrations | Applications, workloads, and federated access |

Temporary credentials are generally preferred in cloud environments because they reduce reliance on persistent credentials.

## 11. Identity Lifecycle Management

Identity lifecycle management is the process of managing identities and their access permissions throughout their existence within an organization.

The identity lifecycle includes:

| Stage | Description |
|---|---|
| Provisioning | Creating identities and assigning initial permissions |
| Authentication | Verifying identities before granting access |
| Authorization | Evaluating permissions and access requests |
| Access Review | Reviewing existing permissions and identifying unnecessary access |
| Modification | Updating permissions when responsibilities change |
| Deprovisioning | Removing identities or revoking access when no longer required |

Effective identity lifecycle management helps prevent orphaned accounts, excessive permissions, and unauthorized access.

## 12. Identity and Access Security Best Practices

- Enforce the principle of least privilege.
- Enable Multi-Factor Authentication.
- Prefer temporary credentials over long-term credentials.
- Avoid sharing accounts and credentials.
- Use centralized identity management and federation.
- Regularly review and remove unused permissions.
- Separate administrative access from standard user access.
- Secure and rotate long-term credentials where required.
- Monitor authentication and authorization activities.
- Revoke access when identities are no longer required.

## References

- [AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [AWS IAM Security Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AWS IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [AWS Well-Architected Framework — Identity and Access Management](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/identity-and-access-management.html)
