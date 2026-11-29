# Infrastructure Security

## Overview

Infrastructure security focuses on protecting AWS networking environments, compute resources, applications, containers, and serverless workloads from unauthorized access, malicious traffic, vulnerabilities, and security misconfigurations.

AWS provides multiple security services and mechanisms to implement network isolation, traffic inspection, application protection, secure connectivity, workload hardening, and infrastructure-level security controls.

---

## AWS Services Covered

| Service | Purpose |
|---|---|
| Amazon VPC | Network isolation and segmentation |
| Security Groups | Stateful resource-level traffic filtering |
| Network ACLs | Stateless subnet-level traffic filtering |
| VPC Flow Logs | Network traffic monitoring |
| AWS Network Firewall | Managed network traffic inspection |
| AWS WAF | Web application protection |
| AWS Shield | DDoS protection |
| Amazon EC2 | Secure compute infrastructure |
| Elastic Load Balancing | Secure application traffic distribution |
| Amazon Route 53 | DNS security and management |
| AWS PrivateLink | Private service connectivity |
| AWS Systems Manager | Secure administration and patch management |
| Amazon ECS | Container workload security |
| Amazon EKS | Kubernetes workload security |
| AWS Lambda | Serverless workload security |

---

## 1. AWS Infrastructure Security Architecture

AWS infrastructure security implements multiple layers of protection to reduce security exposure and protect cloud workloads.

```mermaid
flowchart TD
    A[Internet Users] --> B[Amazon Route 53]
    B --> C[CloudFront and AWS Shield]
    C --> D[AWS WAF]
    D --> E[Application Load Balancer]

    subgraph VPC
        E --> F[Private Application Subnet]
        F --> G[EC2 or Container Workloads]
        G --> H[Private Database Subnet]
        H --> I[Amazon RDS]

        G --> J[AWS Network Firewall]
        J --> K[NAT Gateway]
        K --> L[Internet Gateway]

        G --> M[VPC Endpoints]
    end

    M --> N[AWS Services]
    G --> O[AWS Systems Manager]
    G --> P[Amazon Inspector]
    VPC --> Q[VPC Flow Logs]
    Q --> R[Amazon CloudWatch]
```

### Infrastructure Security Layers

| Layer | Security Mechanism |
|---|---|
| Edge Security | CloudFront, AWS Shield, AWS WAF |
| Network Security | VPC, Network Firewall, Network ACLs |
| Resource Security | Security Groups |
| Compute Security | EC2 hardening, Inspector, Systems Manager |
| Application Security | WAF, HTTPS, secure load balancing |
| Connectivity Security | PrivateLink, VPC Endpoints, VPN |
| Container Security | ECS security, EKS security, image scanning |
| Monitoring | VPC Flow Logs, CloudTrail, CloudWatch |

---

## 2. Amazon VPC Security

### Overview

Amazon Virtual Private Cloud (VPC) enables organizations to deploy AWS resources within logically isolated virtual networks.

VPC security is implemented using network segmentation, routing controls, traffic filtering, private connectivity, and monitoring mechanisms.

### VPC Security Components

| Component | Purpose |
|---|---|
| VPC | Logically isolated virtual network |
| Public Subnet | Subnet with a route to an Internet Gateway |
| Private Subnet | Subnet without a direct route to an Internet Gateway |
| Isolated Subnet | Subnet without routes to external networks |
| Route Table | Determines network traffic routing |
| Internet Gateway | Enables supported internet connectivity |
| NAT Gateway | Provides outbound connectivity for private IPv4 workloads |
| Security Group | Resource-level traffic filtering |
| Network ACL | Subnet-level traffic filtering |
| VPC Endpoint | Private connectivity to supported services |
| VPC Flow Logs | Records network traffic metadata |

### Network Segmentation

Network segmentation divides infrastructure into separate security boundaries.

A secure application architecture commonly contains:

- Public subnet for internet-facing load balancers.
- Private subnet for application workloads.
- Isolated subnet for databases.
- Dedicated inspection subnet for network security appliances.

```mermaid
flowchart TD
    A[Internet] --> B[Internet Gateway]

    subgraph VPC
        B --> C[Public Subnet]
        C --> D[Application Load Balancer]
        D --> E[Private Application Subnet]
        E --> F[Application Server]
        F --> G[Isolated Database Subnet]
        G --> H[Database Server]
    end
```

### VPC Security Best Practices

- Deploy application workloads in private subnets.
- Avoid assigning public IP addresses to sensitive workloads.
- Restrict inbound and outbound network traffic.
- Separate application and database tiers.
- Use VPC endpoints for supported AWS services.
- Monitor network traffic using VPC Flow Logs.
- Apply least-privilege network access.

---

### Lab 01 — Create a Secure VPC Architecture

#### Step 1: Create a VPC

Open the Amazon VPC console and create a VPC.

| Setting | Value |
|---|---|
| Name | security-lab-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| Tenancy | Default |

Enable DNS resolution and DNS hostnames.

#### Step 2: Create Subnets

Create the following subnets:

| Subnet | CIDR | Availability Zone |
|---|---|---|
| public-subnet-1 | 10.0.1.0/24 | ap-south-1a |
| public-subnet-2 | 10.0.2.0/24 | ap-south-1b |
| private-app-subnet-1 | 10.0.3.0/24 | ap-south-1a |
| private-app-subnet-2 | 10.0.4.0/24 | ap-south-1b |
| private-db-subnet-1 | 10.0.5.0/24 | ap-south-1a |
| private-db-subnet-2 | 10.0.6.0/24 | ap-south-1b |

Use Availability Zones available in your AWS account.

#### Step 3: Create an Internet Gateway

Create:

```text
security-lab-igw
```

Attach it to `security-lab-vpc`.

#### Step 4: Create Route Tables

Create three route tables.

**Public Route Table**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

Associate both public subnets.

**Private Application Route Table**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |

Associate both application subnets.

A NAT Gateway can be added later if outbound internet access is required.

**Private Database Route Table**

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |

Associate both database subnets.

#### Step 5: Disable Public IP Assignment

Verify that automatic public IPv4 assignment is disabled for application and database subnets.

#### Step 6: Verify Using AWS CLI

```bash
aws ec2 describe-vpcs
```

```bash
aws ec2 describe-subnets
```

```bash
aws ec2 describe-route-tables
```

#### Expected Result

A segmented VPC architecture is established with public, private application, and isolated database subnets.

---

## 3. Security Groups

### Overview

Security groups act as stateful virtual firewalls that control inbound and outbound traffic associated with supported AWS resources and network interfaces.

### Security Group Characteristics

- Operate at the resource or network interface level.
- Support allow rules only.
- Are stateful.
- Automatically permit response traffic for allowed connections.
- Support references to other security groups.
- Multiple security groups can be associated with supported resources.
- Rules from associated security groups are combined.

### Stateful Traffic Filtering

When an inbound connection is permitted, its response traffic is automatically allowed regardless of outbound rules.

Similarly, response traffic for an allowed outbound connection is automatically permitted.

---

### Lab 02 — Configure Security Groups for a Three-Tier Architecture

#### Step 1: Create a Load Balancer Security Group

Name:

```text
alb-security-sg
```

Inbound rules:

| Protocol | Port | Source |
|---|---|---|
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

For production environments, HTTP should normally redirect to HTTPS.

#### Step 2: Create an Application Security Group

Name:

```text
application-security-sg
```

Inbound rules:

| Protocol | Port | Source |
|---|---|---|
| HTTP | 80 | alb-security-sg |

Do not allow direct public access to the application instances.

#### Step 3: Create a Database Security Group

Name:

```text
database-security-sg
```

Inbound rules:

| Protocol | Port | Source |
|---|---|---|
| MySQL | 3306 | application-security-sg |

#### Step 4: Configure Outbound Rules

For a restricted architecture:

| Security Group | Port | Destination |
|---|---|---|
| alb-security-sg | 80 | application-security-sg |
| application-security-sg | 3306 | database-security-sg |
| application-security-sg | 443 | Approved management or service endpoints |

Remove unrestricted outbound rules only after identifying all required workload dependencies.

#### Step 5: Verify the Security Groups

```bash
aws ec2 describe-security-groups \
    --filters Name=vpc-id,Values=YOUR_VPC_ID
```

#### Expected Result

Only the load balancer can initiate application traffic, and only the application tier can initiate database connections.

---

## 4. Network Access Control Lists

### Overview

Network Access Control Lists (NACLs) provide stateless traffic filtering at the subnet level.

Unlike security groups, NACLs support both allow and deny rules.

### Network ACL Characteristics

- Operate at the subnet level.
- Support allow and deny rules.
- Evaluate rules in ascending numerical order.
- Apply the first matching rule.
- Require separate inbound and outbound rules.
- Include a final default deny rule.
- Each subnet is associated with one NACL at a time.

### Security Groups vs Network ACLs

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Resource or network interface | Subnet |
| Filtering | Stateful | Stateless |
| Allow Rules | Supported | Supported |
| Deny Rules | Not supported | Supported |
| Rule Evaluation | Combined allow rules | Numerical order |
| Return Traffic | Automatically allowed | Explicitly permitted |
| Security Group References | Supported in applicable configurations | Not supported |

### Ephemeral Ports

Ephemeral ports are temporary client-side ports used during network communication.

Because NACLs are stateless, return traffic must be explicitly permitted using appropriate ephemeral port ranges.

A commonly used broad range is:

```text
1024-65535
```

The required range depends on the operating system, application, and connection direction.

---

### Lab 03 — Configure Network ACL Traffic Filtering

#### Step 1: Create a Network ACL

Open the VPC console and create:

```text
security-lab-nacl
```

Select `security-lab-vpc`.

#### Step 2: Configure Inbound Rules

| Rule Number | Protocol | Port | Source | Action |
|---|---|---|---|---|
| 100 | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW |
| * | All | All | 0.0.0.0/0 | DENY |

#### Step 3: Configure Outbound Rules

| Rule Number | Protocol | Port | Destination | Action |
|---|---|---|---|---|
| 100 | TCP | 80 | 0.0.0.0/0 | ALLOW |
| 110 | TCP | 443 | 0.0.0.0/0 | ALLOW |
| 120 | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW |
| * | All | All | 0.0.0.0/0 | DENY |

These are demonstration rules for a test public subnet, not a complete production policy.

#### Step 4: Associate a Test Subnet

Associate the NACL with `public-subnet-1`.

#### Step 5: Deploy a Test Web Server

Launch an Amazon Linux 2023 EC2 instance in the test subnet.

Enable a public IPv4 address and associate a dedicated security group allowing HTTP.

Use the following user data:

```bash
#!/bin/bash
dnf install -y nginx
systemctl enable --now nginx
echo "AWS Infrastructure Security Lab" > /usr/share/nginx/html/index.html
```

#### Step 6: Verify HTTP Connectivity

```bash
curl http://YOUR_EC2_PUBLIC_IP
```

#### Step 7: Block HTTP Traffic

Add the following inbound NACL rule:

| Rule Number | Protocol | Port | Source | Action |
|---|---|---|---|---|
| 50 | TCP | 80 | YOUR_PUBLIC_IP/32 | DENY |

Because rule 50 is evaluated before rule 100, matching HTTP traffic is denied.

#### Step 8: Test Again

```bash
curl --connect-timeout 5 http://YOUR_EC2_PUBLIC_IP
```

The request should fail or time out from the blocked source IP.

#### Step 9: Restore Connectivity

Remove rule 50 and test again.

#### Expected Result

Network ACL rules demonstrate subnet-level traffic filtering, explicit deny rules, and numerical rule evaluation.

---

## 5. VPC Flow Logs

### Overview

VPC Flow Logs capture metadata about IP traffic associated with supported network interfaces within a VPC.

Flow Logs are useful for:

- Network security monitoring.
- Troubleshooting connectivity.
- Identifying rejected network traffic.
- Investigating suspicious communication.
- Reviewing network access patterns.

### Flow Log Destinations

| Destination | Purpose |
|---|---|
| Amazon CloudWatch Logs | Monitoring and interactive log analysis |
| Amazon S3 | Long-term storage and analysis |
| Amazon Data Firehose | Streaming logs to supported destinations |

### Flow Log Fields

| Field | Description |
|---|---|
| interface-id | Network interface identifier |
| srcaddr | Source IP address |
| dstaddr | Destination IP address |
| srcport | Source port |
| dstport | Destination port |
| protocol | IP protocol number |
| packets | Number of packets |
| bytes | Number of bytes |
| action | ACCEPT or REJECT |
| log-status | Flow log recording status |

VPC Flow Logs capture traffic metadata rather than packet contents.

---

### Lab 04 — Monitor Network Traffic Using VPC Flow Logs

#### Step 1: Create a CloudWatch Log Group

```text
/aws/vpc/security-lab-flowlogs
```

Set retention to 7 days.

#### Step 2: Create a Flow Logs IAM Role

Create an IAM role trusted by:

```text
vpc-flow-logs.amazonaws.com
```

Configure the required CloudWatch Logs publishing permissions, restricted to the intended log group where supported.

#### Step 3: Enable VPC Flow Logs

Open the VPC console.

Select `security-lab-vpc` and create a flow log.

| Setting | Value |
|---|---|
| Name | security-vpc-flowlogs |
| Filter | All |
| Maximum Aggregation Interval | 1 minute |
| Destination | CloudWatch Logs |
| Log Group | /aws/vpc/security-lab-flowlogs |
| Log Record Format | AWS default format |

Select the IAM role created previously.

#### Step 4: Generate Network Traffic

Send an HTTP request to the test web server:

```bash
curl http://YOUR_EC2_PUBLIC_IP
```

Generate rejected traffic by attempting to connect to a port that is not permitted by the test security group.

```bash
curl --connect-timeout 5 http://YOUR_EC2_PUBLIC_IP:8080
```

#### Step 5: Review Flow Logs

Open CloudWatch Logs and inspect the generated log streams.

#### Step 6: Analyze Rejected Traffic

Open CloudWatch Logs Insights and select the flow log group.

```sql
fields @timestamp, @message
| parse @message "* * * * * * * * * * * * * *"
  as version, accountId, interfaceId, srcAddr,
  dstAddr, srcPort, dstPort, protocol, packets,
  bytes, startTime, endTime, action, logStatus
| filter action = "REJECT"
| sort @timestamp desc
| limit 50
```

#### Step 7: Analyze Accepted Traffic

```sql
fields @timestamp, @message
| parse @message "* * * * * * * * * * * * * *"
  as version, accountId, interfaceId, srcAddr,
  dstAddr, srcPort, dstPort, protocol, packets,
  bytes, startTime, endTime, action, logStatus
| filter action = "ACCEPT"
| sort @timestamp desc
| limit 50
```

#### Expected Result

VPC Flow Logs provide visibility into accepted and rejected network traffic.

---

## 6. AWS Network Firewall

### Overview

AWS Network Firewall is a managed network security service that provides traffic filtering, stateful inspection, intrusion prevention, and network-level security controls for Amazon VPC.

### Network Firewall Components

| Component | Description |
|---|---|
| Firewall | Deploys network inspection endpoints |
| Firewall Policy | Defines firewall behavior and rule groups |
| Stateless Rule Group | Evaluates packets independently |
| Stateful Rule Group | Evaluates traffic using connection context |
| Firewall Endpoint | Network endpoint through which inspected traffic is routed |
| Firewall Logging | Records supported flow and alert information |

### Stateful vs Stateless Inspection

| Feature | Stateless | Stateful |
|---|---|---|
| Connection Tracking | No | Yes |
| Packet Evaluation | Individual packets | Connection-aware |
| Inspection Context | Limited | More detailed |
| Typical Use | Basic packet filtering | Advanced traffic inspection |

### Network Firewall Architecture

```mermaid
flowchart LR
    A[Private Workload] --> B[Application Route Table]
    B --> C[Network Firewall Endpoint]
    C --> D[Firewall Policy]
    D --> E[NAT Gateway]
    E --> F[Internet Gateway]
    F --> G[Internet]
```

Traffic must be routed through the firewall endpoint for inspection.

Simply creating a firewall does not automatically inspect VPC traffic.

---

### Lab 05 — Configure AWS Network Firewall

> [!WARNING]
> AWS Network Firewall and NAT Gateway have hourly and traffic-processing charges. This lab is optional for learners with limited AWS budgets.

#### Step 1: Create an Inspection Subnet

Create a dedicated subnet.

| Setting | Value |
|---|---|
| Name | firewall-inspection-subnet |
| CIDR | 10.0.7.0/24 |
| Availability Zone | Same AZ as test workload |

#### Step 2: Create a Stateful Rule Group

Open AWS Network Firewall.

Create a stateful domain-list rule group.

```text
security-domain-filter
```

Configure a deny list containing:

```text
example.com
.example.com
```

Select supported inspection protocols:

- HTTP_HOST
- TLS_SNI

Use the default rule ordering for this demonstration.

#### Step 3: Create a Firewall Policy

```text
security-firewall-policy
```

Configure stateless default actions to forward traffic to the stateful engine.

Associate the stateful domain-list rule group.

#### Step 4: Create the Firewall

| Setting | Value |
|---|---|
| Firewall Name | security-lab-firewall |
| VPC | security-lab-vpc |
| Firewall Subnet | firewall-inspection-subnet |
| Firewall Policy | security-firewall-policy |

Wait until the firewall endpoint becomes available.

#### Step 5: Create a NAT Gateway

Create a NAT Gateway in a public subnet within the same Availability Zone.

Allocate an Elastic IP address.

#### Step 6: Configure Routing

For a single-AZ outbound inspection architecture:

**Application Subnet Route Table**

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| 0.0.0.0/0 | Firewall Endpoint |

**Firewall Subnet Route Table**

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| 0.0.0.0/0 | NAT Gateway |

**NAT Gateway Subnet Route Table**

| Destination | Target |
|---|---|
| VPC CIDR | Local |
| Application Subnet CIDR | Firewall Endpoint |
| 0.0.0.0/0 | Internet Gateway |

The return route ensures that traffic follows the same inspection path.

#### Step 7: Enable Firewall Logging

Configure supported logging destinations for:

- Flow logs
- Alert logs

Use CloudWatch Logs with a short retention period.

#### Step 8: Test Traffic

From a test instance in the inspected application subnet:

```bash
curl -I --connect-timeout 10 https://example.com
```

The matching domain request should be blocked.

Test an allowed domain:

```bash
curl -I --connect-timeout 10 https://www.amazon.com
```

#### Step 9: Review Firewall Logs

Inspect the configured alert and flow logs.

#### Expected Result

Outbound workload traffic passes through AWS Network Firewall, and matching domain traffic is blocked.

> Domain-list filtering is based on supported HTTP Host and TLS SNI information. It is not equivalent to full encrypted payload inspection.

---

## 7. AWS Web Application Firewall (WAF)

### Overview

AWS WAF is a managed web application firewall that protects supported application resources against malicious HTTP and HTTPS requests.

### Common Threats Addressed

- SQL injection
- Cross-site scripting
- Malicious HTTP requests
- Automated bot traffic
- Excessive request rates
- Requests from blocked IP addresses
- Known malicious request patterns

### Supported Resources

- Amazon CloudFront
- Application Load Balancer
- Amazon API Gateway REST APIs
- AWS AppSync
- Amazon Cognito user pools
- Other supported AWS application resources

### AWS WAF Components

| Component | Description |
|---|---|
| Web ACL | Collection of application protection rules |
| Rule | Defines request matching conditions |
| Rule Group | Reusable collection of rules |
| Managed Rule Group | Preconfigured security rules |
| IP Set | Collection of IP addresses or CIDR ranges |
| Regex Pattern Set | Collection of regular expression patterns |
| Rate-Based Rule | Evaluates request rates |
| WAF Logging | Records inspected request information |

### WAF Rule Actions

| Action | Purpose |
|---|---|
| Allow | Permits matching requests |
| Block | Rejects matching requests |
| Count | Records matches without blocking |
| CAPTCHA | Requires CAPTCHA verification where applicable |
| Challenge | Requires supported client challenge verification |

### WAF Architecture

```mermaid
flowchart LR
    A[Client Request] --> B[AWS WAF Web ACL]
    B --> C{Rule Evaluation}
    C -->|Allowed| D[Application Load Balancer]
    C -->|Blocked| E[HTTP 403 Response]
    D --> F[Application Server]
```

---

### Lab 06 — Protect a Web Application Using AWS WAF

#### Step 1: Prepare an Application Load Balancer

Create an internet-facing Application Load Balancer.

Configure:

| Setting | Value |
|---|---|
| Name | security-lab-alb |
| VPC | security-lab-vpc |
| Subnets | Two public subnets |
| Listener | HTTP 80 |
| Security Group | alb-security-sg |

Create a target group and register the test web server.

Configure the instance security group to permit HTTP only from the ALB security group.

Verify that the target is healthy.

#### Step 2: Create a Web ACL

Open AWS WAF and create a regional Web ACL or the equivalent protection configuration.

| Setting | Value |
|---|---|
| Name | application-security-webacl |
| Region | Same Region as ALB |
| Associated Resource | security-lab-alb |
| Default Action | Allow |

#### Step 3: Add AWS Managed Rules

Add:

```text
AWSManagedRulesCommonRuleSet
```

```text
AWSManagedRulesKnownBadInputsRuleSet
```

Initially evaluate managed rules using Count mode where supported.

Review sampled requests before enabling blocking behavior.

#### Step 4: Verify Normal Application Access

```bash
curl -I http://YOUR_ALB_DNS_NAME
```

#### Step 5: Review WAF Metrics

Navigate to the WAF monitoring dashboard.

Review:

- Allowed requests
- Blocked requests
- Counted requests
- Sampled requests
- Matching rules

#### Expected Result

The application is protected by AWS WAF managed security rules.

---

### Lab 07 — Configure IP-Based Blocking Using AWS WAF

#### Step 1: Identify Your Public IP Address

```bash
curl https://checkip.amazonaws.com
```

#### Step 2: Create an IP Set

Open AWS WAF and create an IP set.

| Setting | Value |
|---|---|
| Name | security-blocked-ipset |
| IP Version | IPv4 |
| Scope | Regional |
| IP Address | YOUR_PUBLIC_IP/32 |

#### Step 3: Add a Custom WAF Rule

Open the existing Web ACL and add an IP set matching rule.

| Setting | Value |
|---|---|
| Rule Name | Block-Test-IP |
| Statement | IP Set Match |
| IP Set | security-blocked-ipset |
| Action | Block |
| Priority | Before applicable allow rules |

#### Step 4: Test Application Access

```bash
curl -I http://YOUR_ALB_DNS_NAME
```

Expected response:

```text
HTTP/1.1 403 Forbidden
```

#### Step 5: Review Sampled Requests

Verify that the request matched the IP blocking rule.

#### Step 6: Restore Access

Remove the test IP address from the IP set or delete the lab rule.

#### Expected Result

AWS WAF blocks requests originating from the configured IP address.

---

### Lab 08 — Configure Rate-Based Protection

#### Step 1: Open the Web ACL

Select `application-security-webacl`.

#### Step 2: Add a Rate-Based Rule

| Setting | Value |
|---|---|
| Rule Name | application-rate-limit |
| Rate Limit | 100 requests |
| Evaluation Window | 5 minutes |
| Aggregation | Source IP |
| Action | Block |

#### Step 3: Generate Controlled Test Requests

Run the following only against your own dedicated lab application.

```bash
for i in $(seq 1 150); do
    curl -s -o /dev/null \
        -w "%{http_code}\n" \
        http://YOUR_ALB_DNS_NAME
    sleep 1
done
```

#### Step 4: Review Request Metrics

Inspect:

- Allowed requests
- Blocked requests
- Rate-based rule matches

Rate-based enforcement is approximate and may take time to activate.

#### Expected Result

AWS WAF limits excessive matching requests from the configured aggregation source.

---

## 8. AWS Shield

### Overview

AWS Shield provides managed Distributed Denial-of-Service (DDoS) protection for supported AWS resources.

### DDoS Attack Categories

| Category | Description |
|---|---|
| Volumetric | Attempts to consume network bandwidth |
| Protocol-Based | Attempts to exhaust network or protocol resources |
| Application-Layer | Attempts to exhaust application processing capacity |

### AWS Shield Standard vs Shield Advanced

| Feature | Shield Standard | Shield Advanced |
|---|---|---|
| Availability | Automatically provided | Subscription required |
| Additional Service Charge | No | Yes |
| Common Network and Transport Protection | Supported | Enhanced |
| Advanced Detection | Limited compared with Advanced | Supported |
| Detailed DDoS Visibility | Limited | Enhanced |
| Shield Response Team | Not included | Available subject to support requirements |
| DDoS Cost Protection | Not included | Available for eligible charges |
| Application-Layer Protection | Through separate application controls | Enhanced integration with AWS WAF |

### DDoS Protection Architecture

```mermaid
flowchart LR
    A[Internet Traffic] --> B[CloudFront and AWS Shield]
    B --> C[AWS WAF]
    C --> D[Application Load Balancer]
    D --> E[Application Workloads]
```

---

### Lab 09 — Review AWS Shield Protection

#### Step 1: Open AWS Shield

Navigate to the AWS WAF and Shield console.

#### Step 2: Review Shield Standard

Review the available Shield Standard protection information.

Shield Standard is automatically included for AWS customers and does not require a separate subscription.

#### Step 3: Review Supported Resources

Identify resources that can benefit from Shield protection:

- Amazon CloudFront
- Amazon Route 53
- Elastic Load Balancing
- Supported Elastic IP resources

#### Step 4: Review Shield Advanced Features

Review:

- Protected resources
- DDoS detection capabilities
- Response assistance
- Cost protection eligibility
- AWS WAF integration

Do not activate a Shield Advanced subscription for this learning lab.

#### Expected Result

Learners understand the differences between Shield Standard and Shield Advanced and how AWS edge security services contribute to DDoS resilience.

> [!WARNING]
> Shield Advanced is a paid subscription with significant financial commitments. Do not subscribe for demonstration purposes.

---

## 9. Amazon EC2 Security

### Overview

Amazon EC2 security involves protecting virtual machines, operating systems, application workloads, network interfaces, storage, and instance credentials.

### EC2 Security Controls

| Control | Purpose |
|---|---|
| Security Groups | Restrict network access |
| IAM Instance Roles | Provide temporary AWS credentials |
| IMDSv2 | Protect instance metadata access |
| EBS Encryption | Protect stored data |
| Systems Manager | Secure remote administration |
| Amazon Inspector | Detect software vulnerabilities |
| Patch Management | Remediate operating system vulnerabilities |
| Trusted AMIs | Establish secure workload baselines |

### Instance Metadata Service

The Instance Metadata Service (IMDS) provides information about an EC2 instance.

The metadata endpoint is:

```text
http://169.254.169.254
```

### IMDSv1 vs IMDSv2

| Feature | IMDSv1 | IMDSv2 |
|---|---|---|
| Request Method | Direct HTTP request | Token-based session |
| Session Token | Not required | Required |
| Security | Legacy mechanism | Enhanced protection |
| Recommended | No | Yes |

---

### Lab 10 — Configure EC2 Instance Metadata Service Version 2

#### Step 1: Select a Test EC2 Instance

Use a dedicated EC2 instance.

#### Step 2: Modify Metadata Options

```bash
aws ec2 modify-instance-metadata-options \
    --instance-id YOUR_INSTANCE_ID \
    --http-endpoint enabled \
    --http-tokens required \
    --http-put-response-hop-limit 1
```

#### Step 3: Test IMDSv1

From inside the EC2 instance:

```bash
curl -i \
http://169.254.169.254/latest/meta-data/instance-id
```

Expected response:

```text
HTTP/1.1 401 Unauthorized
```

#### Step 4: Generate an IMDSv2 Token

```bash
TOKEN=$(curl -s -X PUT \
"http://169.254.169.254/latest/api/token" \
-H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
```

#### Step 5: Retrieve Instance Metadata

```bash
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
http://169.254.169.254/latest/meta-data/instance-id
```

#### Step 6: Verify Metadata Configuration

```bash
aws ec2 describe-instances \
    --instance-ids YOUR_INSTANCE_ID \
    --query 'Reservations[].Instances[].MetadataOptions'
```

#### Expected Result

The EC2 instance requires IMDSv2 tokens for metadata access.

> Containerized applications may require a different metadata hop limit. Evaluate workload requirements before enforcing a specific value.

---

### Lab 11 — Secure EC2 Using AWS Systems Manager Session Manager

#### Step 1: Create an IAM Role

Create an EC2 IAM role.

```text
EC2-Secure-Management-Role
```

Attach:

```text
AmazonSSMManagedInstanceCore
```

#### Step 2: Associate the Role

Attach the IAM role to the test EC2 instance.

#### Step 3: Verify SSM Agent

From an existing authorized management session:

```bash
sudo systemctl status amazon-ssm-agent
```

If required:

```bash
sudo systemctl enable --now amazon-ssm-agent
```

#### Step 4: Verify Network Connectivity

The instance requires connectivity to supported Systems Manager endpoints over HTTPS.

Connectivity can be provided using:

- Public internet connectivity
- NAT Gateway
- Appropriate interface VPC endpoints

#### Step 5: Connect Using Session Manager

Navigate to:

```text
EC2 → Instances → Connect → Session Manager
```

Establish a session.

#### Step 6: Remove SSH Inbound Access

After verifying Session Manager connectivity, remove unnecessary inbound SSH rules from the instance security group.

#### Step 7: Verify Access

Reconnect using Session Manager.

Alternatively, using AWS CLI with the Session Manager plugin:

```bash
aws ssm start-session \
    --target YOUR_INSTANCE_ID
```

#### Expected Result

The EC2 instance can be securely administered without exposing SSH port 22 to the internet.

---

## 10. Elastic Load Balancing Security

### Overview

Elastic Load Balancing distributes incoming traffic across multiple application targets.

Load balancer security involves encrypted communication, controlled target access, application-layer protection, and traffic monitoring.

### Load Balancer Types

| Load Balancer | Layer | Security Use Case |
|---|---|---|
| Application Load Balancer | Layer 7 | HTTP/HTTPS protection and WAF integration |
| Network Load Balancer | Layer 4 | TCP, UDP and TLS traffic |
| Gateway Load Balancer | Layer 3 | Integration with virtual network security appliances |
| Classic Load Balancer | Layer 4 and 7 | Legacy workload support |

### Load Balancer Security Features

- HTTPS and TLS listeners.
- AWS Certificate Manager integration.
- Security group-based access controls where supported.
- AWS WAF integration for Application Load Balancers.
- Access logging.
- Private load balancer deployment.
- Secure target communication.

### TLS Termination

TLS termination decrypts encrypted client traffic at the load balancer.

```mermaid
flowchart LR
    A[Client] -->|HTTPS 443| B[Application Load Balancer]
    B -->|HTTP or HTTPS| C[Application Server]
```

For end-to-end encryption, configure HTTPS between the load balancer and application targets as well.

---

### Lab 12 — Configure HTTPS on an Application Load Balancer

#### Prerequisites

- Existing Application Load Balancer.
- Healthy application targets.
- A domain name that you own or control.
- Access to DNS records.

#### Step 1: Request an ACM Certificate

Open AWS Certificate Manager in the same Region as the ALB.

Request a public certificate for:

```text
app.yourdomain.com
```

Select DNS validation.

#### Step 2: Validate the Certificate

Create the required DNS validation CNAME record with your DNS provider.

Wait until the certificate status becomes:

```text
Issued
```

#### Step 3: Configure an HTTPS Listener

Open the Application Load Balancer.

Create a listener:

| Setting | Value |
|---|---|
| Protocol | HTTPS |
| Port | 443 |
| Certificate | ACM-issued certificate |
| Security Policy | Supported modern TLS policy |
| Default Action | Forward to application target group |

#### Step 4: Configure HTTP Redirection

Modify the HTTP listener.

| Setting | Value |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Action | Redirect to HTTPS |
| Redirect Port | 443 |
| Status Code | HTTP 301 |

#### Step 5: Configure DNS

Create an appropriate DNS record pointing `app.yourdomain.com` to the ALB.

For Route 53, use an Alias record.

#### Step 6: Verify HTTPS

```bash
curl -I https://app.yourdomain.com
```

Verify HTTP redirection:

```bash
curl -I http://app.yourdomain.com
```

#### Step 7: Inspect the TLS Certificate

```bash
openssl s_client \
    -connect app.yourdomain.com:443 \
    -servername app.yourdomain.com
```

#### Expected Result

The application is accessible using HTTPS, and HTTP requests are redirected to the secure listener.

> This lab requires a domain you control for a publicly trusted ACM certificate. Learners without a domain can study the configuration or use an imported self-signed certificate for a controlled demonstration.

---

## 11. Amazon Route 53 Security

### Overview

Amazon Route 53 provides DNS resolution, domain registration, health checking, and DNS-related security capabilities.

### Route 53 Security Features

| Feature | Purpose |
|---|---|
| DNSSEC Signing | Protect authoritative DNS record authenticity and integrity |
| DNSSEC Validation | Validate signed DNS responses through supported resolvers |
| Resolver DNS Firewall | Filter DNS queries from VPC workloads |
| Resolver Query Logging | Record supported DNS queries |
| Private Hosted Zones | Provide private DNS resolution within associated VPCs |
| Health Checks | Monitor supported endpoint availability |

### DNSSEC

Domain Name System Security Extensions (DNSSEC) use cryptographic signatures to validate the authenticity and integrity of DNS responses.

DNSSEC helps protect against:

- DNS response manipulation.
- DNS cache poisoning.
- Forged DNS records.

DNSSEC does not encrypt DNS queries.

### DNSSEC Components

| Component | Description |
|---|---|
| KSK | Key Signing Key |
| ZSK | Zone Signing Key |
| DS Record | Establishes trust between parent and child zones |
| DNSKEY Record | Publishes DNSSEC public key information |
| RRSIG Record | Contains DNS record signatures |

---

### Lab 13 — Configure a Route 53 Private Hosted Zone

#### Step 1: Create a Hosted Zone

Open Amazon Route 53.

Create:

| Setting | Value |
|---|---|
| Domain Name | security-lab.internal |
| Type | Private Hosted Zone |
| VPC | security-lab-vpc |

A registered public domain is not required.

#### Step 2: Create a DNS Record

| Setting | Value |
|---|---|
| Record Name | app |
| Record Type | A |
| Value | Private IP of test EC2 instance |
| TTL | 300 |

#### Step 3: Verify VPC DNS Settings

Ensure that the VPC has:

- DNS resolution enabled.
- DNS hostnames enabled.

#### Step 4: Test Private DNS Resolution

From an EC2 instance inside the associated VPC:

```bash
nslookup app.security-lab.internal
```

Alternatively:

```bash
dig app.security-lab.internal
```

#### Step 5: Verify Application Connectivity

```bash
curl http://app.security-lab.internal
```

Ensure that the application security group permits the test client's traffic.

#### Expected Result

The application hostname resolves to a private IP address through the Route 53 private hosted zone.

---

### Lab 14 — Configure Route 53 Resolver DNS Firewall

#### Step 1: Open Route 53 Resolver

Navigate to:

```text
Route 53 → Resolver → DNS Firewall
```

#### Step 2: Create a Domain List

Name:

```text
security-blocked-domains
```

Add:

```text
example.com
*.example.com
```

#### Step 3: Create a Firewall Rule Group

```text
security-dns-firewall-rules
```

#### Step 4: Create a Blocking Rule

| Setting | Value |
|---|---|
| Rule Name | block-test-domains |
| Domain List | security-blocked-domains |
| Action | Block |
| Block Response | NXDOMAIN |
| Priority | 100 |

#### Step 5: Associate the Rule Group

Associate the DNS Firewall rule group with `security-lab-vpc`.

#### Step 6: Test DNS Resolution

From a test EC2 instance using the VPC resolver:

```bash
dig example.com
```

Expected DNS response:

```text
status: NXDOMAIN
```

Test an allowed domain:

```bash
dig amazon.com
```

#### Step 7: Review DNS Firewall Metrics

Inspect the available CloudWatch metrics and DNS Firewall monitoring information.

#### Expected Result

Route 53 Resolver DNS Firewall blocks DNS queries matching the configured domain list.

> DNS Firewall controls queries processed through the applicable Route 53 Resolver. Workloads using unauthorized external DNS or encrypted DNS resolvers may require additional network controls.

---

## 12. Private Connectivity and VPC Endpoints

### Overview

VPC endpoints enable private connectivity between VPC resources and supported AWS services without requiring public internet routing.

### VPC Endpoint Types

| Endpoint Type | Description | Examples |
|---|---|---|
| Gateway Endpoint | Uses route table entries for supported services | S3, DynamoDB |
| Interface Endpoint | Uses private network interfaces and AWS PrivateLink | Systems Manager, Secrets Manager, KMS |
| Gateway Load Balancer Endpoint | Routes traffic to supported virtual appliances | Network inspection appliances |
| Resource Endpoint | Private connectivity to supported shared resources | Supported databases and TCP resources |
| Service Network Endpoint | Private access to supported VPC Lattice service networks | VPC Lattice services |

### Gateway vs Interface Endpoint

| Feature | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Connectivity | Route table-based | Private network interface |
| Security Group | Not attached directly | Supported |
| Private DNS | Not required for standard gateway routing | Supported for applicable services |
| Endpoint Policy | Supported | Depends on service |
| Additional Endpoint Charge | No | Generally yes |

### AWS PrivateLink Architecture

```mermaid
flowchart LR
    subgraph Consumer VPC
        A[Private EC2 Instance] --> B[Interface VPC Endpoint]
    end

    B --> C[AWS PrivateLink]

    subgraph Service Provider
        C --> D[Supported AWS or Private Service]
    end
```

---

### Lab 15 — Access Amazon S3 Using a Gateway VPC Endpoint

#### Step 1: Prepare a Private EC2 Instance

Launch an EC2 instance in a private application subnet.

Configure:

- No public IP address.
- IAM role with restricted S3 access.
- Appropriate administrative access.
- No NAT Gateway route for this demonstration.

Ensure that AWS CLI is available on the instance.

#### Step 2: Create an S3 Bucket

Create a private bucket using a globally unique name.

Upload a test file.

```text
security-test.txt
```

#### Step 3: Create a VPC Endpoint

Open Amazon VPC and select Endpoints.

| Setting | Value |
|---|---|
| Name | s3-security-endpoint |
| Service Category | AWS Services |
| Service Name | com.amazonaws.ap-south-1.s3 |
| Endpoint Type | Gateway |
| VPC | security-lab-vpc |
| Route Table | Private Application Route Table |

Create the endpoint.

#### Step 4: Review Route Table

Verify that an S3 prefix list route has been added.

| Destination | Target |
|---|---|
| S3 Managed Prefix List | VPC Endpoint |

#### Step 5: Test S3 Access

From the private EC2 instance:

```bash
aws s3 ls s3://YOUR_TEST_BUCKET \
    --region ap-south-1
```

Download the test file:

```bash
aws s3 cp \
    s3://YOUR_TEST_BUCKET/security-test.txt \
    ./security-test.txt \
    --region ap-south-1
```

#### Expected Result

The private EC2 instance accesses Amazon S3 through the gateway endpoint without requiring a NAT Gateway or public internet connection.

> Establish a management path before launching the private instance. The S3 gateway endpoint alone does not provide Systems Manager connectivity.

---

### Lab 16 — Restrict S3 Access to a Specific VPC Endpoint

#### Step 1: Identify the Gateway Endpoint ID

```bash
aws ec2 describe-vpc-endpoints \
    --filters Name=vpc-id,Values=YOUR_VPC_ID
```

#### Step 2: Configure a Bucket Policy

Use a dedicated test bucket only.

Replace the bucket name and endpoint ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAccessOutsideApprovedEndpoint",
      "Effect": "Deny",
      "Principal": "*",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR_TEST_BUCKET",
        "arn:aws:s3:::YOUR_TEST_BUCKET/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:SourceVpce": "vpce-YOUR_ENDPOINT_ID"
        }
      }
    }
  ]
}
```

This policy restricts the specified data access operations to requests passing through the approved endpoint.

It does not independently grant S3 permissions.

#### Step 3: Test from the Private Instance

```bash
aws s3 ls s3://YOUR_TEST_BUCKET
```

The request should succeed if the instance role and endpoint policy permit access.

#### Step 4: Test from Outside the VPC

Using an otherwise authorized AWS CLI identity on your local computer:

```bash
aws s3 ls s3://YOUR_TEST_BUCKET
```

Expected result:

```text
AccessDenied
```

#### Step 5: Restore the Bucket Policy

Remove the lab-specific deny statement after testing.

#### Expected Result

S3 data access is restricted to requests originating through the specified VPC endpoint.

> [!WARNING]
> Explicit deny policies can block console access and legitimate service integrations. Never apply this demonstration policy to production buckets without evaluating all access requirements.

---

### Lab 17 — Configure Interface VPC Endpoints for Systems Manager

#### Step 1: Prepare the Private Instance

Launch an EC2 instance with:

- No public IPv4 address.
- No NAT Gateway route.
- SSM Agent installed.
- AmazonSSMManagedInstanceCore permissions.

#### Step 2: Create an Endpoint Security Group

```text
ssm-endpoint-security-sg
```

Configure:

| Protocol | Port | Source |
|---|---|---|
| HTTPS | 443 | Private EC2 security group |

Ensure that the EC2 security group permits outbound HTTPS to the endpoint.

#### Step 3: Create Interface Endpoints

Create the required endpoints:

```text
com.amazonaws.ap-south-1.ssm
```

```text
com.amazonaws.ap-south-1.ssmmessages
```

For older agents or applicable regional configurations, the following endpoint may also be required:

```text
com.amazonaws.ap-south-1.ec2messages
```

Select the private subnet and endpoint security group.

Enable private DNS.

#### Step 4: Verify Endpoint Status

Wait until the endpoints become available.

#### Step 5: Verify Managed Node Registration

Open AWS Systems Manager and confirm that the EC2 instance appears as a managed node.

#### Step 6: Connect Using Session Manager

```bash
aws ssm start-session \
    --target YOUR_INSTANCE_ID
```

#### Expected Result

The private EC2 instance can communicate with Systems Manager without public internet access.

> Additional endpoints may be required for optional logging, encryption, agent updates, and other Systems Manager features.

---

## 13. AWS Systems Manager and Patch Management

### Overview

AWS Systems Manager Patch Manager automates the process of identifying and installing supported operating system and application patches.

Patch management reduces exposure to known software vulnerabilities.

### Patch Manager Components

| Component | Description |
|---|---|
| Patch Baseline | Defines approved and rejected patches |
| Patch Policy | Defines patching configuration across selected nodes |
| Scan Operation | Identifies missing approved patches |
| Install Operation | Installs approved patches |
| Maintenance Window | Schedules operational tasks |
| Compliance Reporting | Displays patch compliance status |

### Patch Management Workflow

```mermaid
flowchart LR
    A[Managed EC2 Instance] --> B[Patch Scan]
    B --> C[Patch Baseline]
    C --> D[Missing Patches]
    D --> E[Patch Installation]
    E --> F[Compliance Verification]
```

---

### Lab 18 — Configure Automated EC2 Patch Management

#### Step 1: Verify the Managed Node

Open Systems Manager and confirm that the test EC2 instance is registered.

Ensure connectivity to the required operating system package repositories.

#### Step 2: Open Patch Manager

Navigate to:

```text
AWS Systems Manager → Patch Manager
```

#### Step 3: Review Patch Baselines

Review the applicable baseline for Amazon Linux 2023.

Inspect:

- Approved patch classifications.
- Severity levels.
- Approval rules.
- Rejected patches.

#### Step 4: Execute a Patch Scan

Open Systems Manager Run Command.

Select:

```text
AWS-RunPatchBaseline
```

Configure:

| Setting | Value |
|---|---|
| Operation | Scan |
| Target | Dedicated test EC2 instance |

Execute the command.

#### Step 5: Review Compliance

Inspect the patch compliance results.

Identify:

- Installed patches
- Missing patches
- Failed patches
- Compliance status

#### Step 6: Install Approved Patches

Execute `AWS-RunPatchBaseline` again.

| Setting | Value |
|---|---|
| Operation | Install |
| Reboot Option | RebootIfNeeded |
| Target | Dedicated test EC2 instance |

#### Step 7: Verify Patch Compliance

Run another scan after patch installation.

#### Step 8: Review Using AWS CLI

```bash
aws ssm describe-instance-patch-states \
    --instance-ids YOUR_INSTANCE_ID
```

#### Expected Result

Systems Manager identifies missing approved patches, installs them, and reports the resulting compliance status.

> [!IMPORTANT]
> Patch installation may restart services or reboot instances. Production patching requires maintenance planning and application validation.

---

## 14. Container Security

### Overview

Container security involves protecting container images, registries, orchestration platforms, runtime environments, network communication, and workload identities.

### Container Security Layers

| Layer | Security Control |
|---|---|
| Container Image | Vulnerability scanning and trusted base images |
| Container Registry | Private repositories and access policies |
| Runtime | Least privilege and runtime monitoring |
| Network | Security groups and network policies |
| Identity | Workload-specific IAM roles |
| Secrets | Secrets Manager and Parameter Store |
| Logging | CloudWatch and supported audit logs |

### Amazon ECS Security

Amazon ECS provides managed container orchestration capabilities.

Important security components include:

- ECS task IAM roles.
- ECS task execution roles.
- Fargate workload isolation.
- Task-level security groups using awsvpc networking.
- Private subnet deployment.
- Container image scanning.
- Secrets Manager integration.
- Read-only container root filesystems where supported.

### ECS Task Role vs Task Execution Role

| Feature | Task Role | Task Execution Role |
|---|---|---|
| Used By | Application containers | ECS agent or Fargate infrastructure |
| Purpose | Application access to AWS services | Image retrieval, logging and startup operations |
| Example | Application reads S3 objects | Pull container image from ECR |
| Security Principle | Application least privilege | Execution least privilege |

### Amazon EKS Security

Amazon EKS provides managed Kubernetes control plane capabilities.

Important security components include:

- Kubernetes Role-Based Access Control.
- EKS access entries.
- EKS Pod Identity.
- IAM Roles for Service Accounts.
- Kubernetes Network Policies.
- Pod Security Standards.
- Private Kubernetes API endpoint access.
- Secrets encryption.
- Container image vulnerability scanning.
- Kubernetes audit logging.

### EKS Security Architecture

```mermaid
flowchart TD
    A[Authorized Administrator] --> B[EKS API Endpoint]
    B --> C[Kubernetes RBAC]
    C --> D[Workload Namespace]
    D --> E[Pod Security Controls]
    E --> F[Application Pods]

    F --> G[EKS Pod Identity or IRSA]
    G --> H[AWS Services]

    F --> I[Network Policies]
    F --> J[Runtime Monitoring]

    K[Amazon ECR] --> F
    K --> L[Amazon Inspector]
```

---

### Lab 19 — Configure Amazon ECR Repository Security

#### Step 1: Create a Private ECR Repository

```bash
aws ecr create-repository \
    --repository-name secure-container-repository \
    --image-tag-mutability IMMUTABLE \
    --encryption-configuration encryptionType=AES256
```

#### Step 2: Configure Environment Variables

```bash
AWS_REGION=ap-south-1

AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
    --query Account \
    --output text)

ECR_URI="$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/secure-container-repository"
```

Create the repository in the same Region used by these commands.

#### Step 3: Authenticate Docker

```bash
aws ecr get-login-password \
    --region "$AWS_REGION" | \
docker login \
    --username AWS \
    --password-stdin \
    "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"
```

#### Step 4: Pull and Tag an Image

```bash
docker pull nginx:alpine
```

```bash
docker tag nginx:alpine "$ECR_URI:v1"
```

#### Step 5: Push the Image

```bash
docker push "$ECR_URI:v1"
```

#### Step 6: Verify Tag Immutability

Create a different test image:

```bash
docker pull nginx:latest
```

Tag it using the existing immutable tag:

```bash
docker tag nginx:latest "$ECR_URI:v1"
```

Attempt to push:

```bash
docker push "$ECR_URI:v1"
```

If the image differs from the existing image, the overwrite should be rejected.

#### Step 7: Configure Image Scanning

Review the ECR private registry scanning configuration.

Enable basic scanning or enhanced scanning for the lab repository according to the required security coverage.

Enhanced scanning integrates with Amazon Inspector.

#### Step 8: Review Repository Configuration

```bash
aws ecr describe-repositories \
    --repository-names secure-container-repository
```

#### Expected Result

The private ECR repository uses encryption and immutable image tags, with configured vulnerability scanning.

---

### Lab 20 — Configure a Secure ECS Fargate Task

#### Step 1: Create an ECS Cluster

Open Amazon ECS and create:

```text
security-lab-ecs-cluster
```

Use AWS Fargate infrastructure.

#### Step 2: Configure the Task Execution Role

Create or select an ECS task execution role.

Attach:

```text
AmazonECSTaskExecutionRolePolicy
```

#### Step 3: Configure the Application Task Role

Create a separate IAM task role only if the application requires AWS API access.

Grant only the required permissions.

#### Step 4: Create a Task Definition

| Setting | Value |
|---|---|
| Task Family | secure-nginx-task |
| Launch Type | Fargate |
| Network Mode | awsvpc |
| CPU | 0.25 vCPU |
| Memory | 0.5 GB |
| Container Image | Private ECR image |
| Container Port | 80 |
| Privileged Mode | Disabled |
| Logging | awslogs |

Use a compatible container image.

#### Step 5: Configure Network Security

Create a dedicated ECS task security group.

Allow HTTP only from the Application Load Balancer security group.

#### Step 6: Run the Task

Deploy the task into a private application subnet.

Disable public IP assignment.

Ensure private connectivity to:

- ECR API endpoint.
- ECR Docker endpoint.
- S3 gateway endpoint.
- CloudWatch Logs endpoint.

Alternatively, provide outbound connectivity through a NAT Gateway.

#### Step 7: Verify Task Configuration

Review:

- Task network interface.
- Assigned security group.
- Task execution role.
- Application task role.
- Container logs.
- Container health.

#### Expected Result

An ECS Fargate workload runs with private networking, controlled access, private container images, and separated IAM roles.

---

### Lab 21 — Implement Kubernetes Pod Security Standards

> This lab can be performed using an existing Amazon EKS cluster or a local Kubernetes cluster such as kind to avoid additional EKS charges.

#### Step 1: Create a Namespace

```bash
kubectl create namespace secure-workloads
```

#### Step 2: Enforce the Restricted Pod Security Standard

```bash
kubectl label namespace secure-workloads \
    pod-security.kubernetes.io/enforce=restricted \
    pod-security.kubernetes.io/audit=restricted \
    pod-security.kubernetes.io/warn=restricted
```

#### Step 3: Create a Secure Pod Manifest

Create `secure-pod.yaml`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: secure-workloads
spec:
  automountServiceAccountToken: false

  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: application
      image: busybox:1.36
      command:
        - sleep
        - "3600"

      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL

      resources:
        requests:
          cpu: 50m
          memory: 32Mi
        limits:
          cpu: 100m
          memory: 64Mi
```

#### Step 4: Deploy the Pod

```bash
kubectl apply -f secure-pod.yaml
```

#### Step 5: Verify the Pod

```bash
kubectl get pods -n secure-workloads
```

Verify the container user:

```bash
kubectl exec -n secure-workloads \
    secure-pod -- id
```

#### Step 6: Test Pod Security Enforcement

Attempt to create a pod that explicitly requests root execution.

```bash
kubectl run restricted-test \
    --image=busybox:1.36 \
    --namespace=secure-workloads \
    --overrides='{"spec":{"securityContext":{"runAsUser":0}}}' \
    --command -- sleep 3600
```

The admission controller should reject the non-compliant pod.

#### Expected Result

Kubernetes enforces the restricted Pod Security Standard and prevents workloads that violate the configured security requirements.

---

### Lab 22 — Implement Kubernetes Network Policies

#### Prerequisites

A Kubernetes cluster with a network plugin that supports and enforces NetworkPolicy.

For Amazon EKS, configure a supported network policy implementation before performing this lab.

#### Step 1: Create a Namespace

```bash
kubectl create namespace network-security
```

#### Step 2: Deploy a Test Application

```bash
kubectl create deployment web \
    --image=nginx:alpine \
    -n network-security
```

```bash
kubectl expose deployment web \
    --port=80 \
    -n network-security
```

#### Step 3: Create Test Client Pods

```bash
kubectl run allowed-client \
    --image=busybox:1.36 \
    --labels=access=allowed \
    -n network-security \
    --command -- sleep 3600
```

```bash
kubectl run denied-client \
    --image=busybox:1.36 \
    --labels=access=denied \
    -n network-security \
    --command -- sleep 3600
```

#### Step 4: Create a Default Deny Ingress Policy

Create `default-deny.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: network-security
spec:
  podSelector: {}
  policyTypes:
    - Ingress
```

Apply the policy:

```bash
kubectl apply -f default-deny.yaml
```

#### Step 5: Create an Application Access Policy

Create `allow-web-access.yaml`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-authorized-web-clients
  namespace: network-security
spec:
  podSelector:
    matchLabels:
      app: web

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              access: allowed

      ports:
        - protocol: TCP
          port: 80
```

Apply:

```bash
kubectl apply -f allow-web-access.yaml
```

#### Step 6: Test Authorized Access

```bash
kubectl exec -n network-security \
    allowed-client -- \
    wget -T 5 -qO- http://web
```

#### Step 7: Test Unauthorized Access

```bash
kubectl exec -n network-security \
    denied-client -- \
    wget -T 5 -qO- http://web
```

The unauthorized request should fail or time out.

#### Expected Result

Kubernetes NetworkPolicy restricts application access to explicitly authorized pods.

---

## 15. AWS Lambda and Serverless Security

### Overview

Serverless security focuses on protecting function identities, application code, dependencies, environment variables, event sources, network connectivity, and execution permissions.

### Lambda Security Controls

| Control | Purpose |
|---|---|
| Execution Role | Defines permissions available to the function |
| Resource-Based Policy | Controls supported function invocation permissions |
| Environment Encryption | Protects environment variables at rest |
| Secrets Manager | Secure storage of application secrets |
| VPC Integration | Private resource connectivity |
| Code Signing | Validates supported deployment packages |
| Reserved Concurrency | Limits concurrent function executions |
| CloudWatch Logs | Function activity monitoring |
| Amazon Inspector | Supported dependency and code vulnerability scanning |

### Lambda Security Architecture

```mermaid
flowchart LR
    A[Authorized Event Source] --> B[AWS Lambda]
    B --> C[Execution Role]
    C --> D[Approved AWS Resources]
    B --> E[AWS Secrets Manager]
    B --> F[CloudWatch Logs]
    B --> G[Private VPC Resources]
```

### Lambda Security Best Practices

- Use dedicated execution roles.
- Avoid unrestricted IAM permissions.
- Restrict invocation permissions.
- Do not hardcode credentials.
- Store sensitive values in Secrets Manager.
- Scan function dependencies.
- Enable appropriate logging.
- Use trusted deployment packages.
- Configure concurrency limits where required.
- Deploy functions into a VPC only when private connectivity is needed.

---

### Lab 23 — Configure Lambda Least-Privilege Security

#### Step 1: Create a Private S3 Bucket

Create a globally unique test bucket.

Upload:

```text
security-test.txt
```

#### Step 2: Create a Lambda Execution Role

Create:

```text
SecureLambdaExecutionRole
```

Configure Lambda as the trusted service.

Attach:

```text
AWSLambdaBasicExecutionRole
```

#### Step 3: Create a Restricted IAM Policy

Replace `YOUR_TEST_BUCKET`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadApprovedObject",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR_TEST_BUCKET/security-test.txt"
    }
  ]
}
```

Attach the policy to the execution role.

#### Step 4: Create a Lambda Function

| Setting | Value |
|---|---|
| Function Name | secure-s3-reader |
| Runtime | Supported Python 3 runtime |
| Execution Role | SecureLambdaExecutionRole |

#### Step 5: Configure an Environment Variable

| Key | Value |
|---|---|
| BUCKET_NAME | Your test bucket name |

#### Step 6: Add Function Code

```python
import boto3
import os

s3 = boto3.client("s3")

BUCKET_NAME = os.environ["BUCKET_NAME"]


def lambda_handler(event, context):

    response = s3.get_object(
        Bucket=BUCKET_NAME,
        Key="security-test.txt"
    )

    content = response["Body"].read().decode("utf-8")

    return {
        "statusCode": 200,
        "body": content
    }
```

Deploy and test the function.

#### Step 7: Test Unauthorized Access

Upload another object named:

```text
restricted-test.txt
```

Temporarily modify the function to request that object.

Execute the function again.

Expected result:

```text
AccessDenied
```

Restore the original function code.

#### Step 8: Review CloudWatch Logs

Inspect:

- Function execution logs.
- Successful execution.
- Access denied error.
- Execution duration.

#### Expected Result

The Lambda function can access only the explicitly authorized S3 object.

---

## 16. Infrastructure Security Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| Public EC2 instance unreachable | Missing public IP or internet route | Verify IP, route table and Internet Gateway |
| Application connection blocked | Security group configuration | Review source, protocol and port |
| Return traffic blocked | Missing NACL ephemeral port rule | Configure appropriate return traffic rules |
| VPC Flow Logs unavailable | IAM or destination issue | Verify flow log status and permissions |
| Network Firewall traffic bypass | Incorrect route configuration | Verify forward and return traffic routes |
| Network Firewall blocks all traffic | Incorrect firewall policy | Review stateful and stateless actions |
| WAF blocks legitimate requests | False-positive rule match | Review sampled requests and use scoped exclusions |
| WAF rule not triggered | Incorrect priority or statement | Review rule order and matching conditions |
| ALB target unhealthy | Incorrect health check or security group | Verify target port, path and network access |
| HTTPS certificate unavailable | Certificate not issued or Region mismatch | Verify DNS validation and certificate Region |
| Private DNS resolution fails | VPC association or DNS settings | Verify hosted zone and VPC DNS configuration |
| DNS Firewall rule not working | Resolver bypass or incorrect association | Verify DNS resolver and rule group association |
| VPC endpoint access denied | Endpoint, IAM or resource policy | Evaluate all applicable access policies |
| SSM managed node unavailable | Agent, IAM role or endpoint connectivity | Verify SSM prerequisites |
| Patch installation fails | Repository access or package dependency issue | Review command output and connectivity |
| ECS task fails to start | ECR access or execution role issue | Verify execution role and network endpoints |
| Kubernetes NetworkPolicy not enforced | Unsupported network plugin | Configure a compatible network policy implementation |
| Lambda access denied | Insufficient execution role permissions | Review applicable IAM and resource policies |

---

## 17. Infrastructure Security Best Practices

- Implement defense-in-depth security architecture.
- Deploy sensitive workloads in private subnets.
- Restrict unnecessary public IP addresses.
- Apply least-privilege security group rules.
- Use Network ACLs for appropriate subnet-level controls.
- Enable VPC Flow Logs for security monitoring.
- Implement network inspection where required.
- Protect public web applications using AWS WAF.
- Use CloudFront and AWS Shield for appropriate edge protection.
- Enforce IMDSv2 on supported EC2 workloads.
- Prefer Systems Manager over public SSH access.
- Encrypt application communication using TLS.
- Implement private DNS and DNS filtering.
- Use VPC endpoints for supported AWS services.
- Maintain operating system patch compliance.
- Scan container images and application dependencies.
- Implement workload-specific IAM roles.
- Enforce Kubernetes Pod Security Standards.
- Restrict Kubernetes network communication.
- Secure serverless execution permissions.
- Regularly review infrastructure security configurations.
- Monitor security service usage and costs.

---

## Resource Cleanup

After completing the hands-on labs, remove unnecessary resources.

| Resource | Cleanup Action |
|---|---|
| Amazon EC2 | Terminate test instances |
| Amazon EBS | Delete unused volumes and snapshots |
| Application Load Balancer | Delete listeners and load balancers |
| Target Groups | Delete unused target groups |
| AWS WAF | Disassociate and delete lab Web ACLs, rules and IP sets |
| AWS Network Firewall | Remove inspection routes and delete lab firewalls |
| NAT Gateway | Delete unused NAT Gateways |
| Elastic IP | Release unused Elastic IP addresses |
| VPC Flow Logs | Delete lab flow log configurations |
| CloudWatch Logs | Delete unnecessary log groups |
| Route 53 | Delete lab-only hosted zones |
| DNS Firewall | Disassociate and delete lab rule groups |
| VPC Endpoints | Delete unused interface and gateway endpoints |
| AWS Certificate Manager | Delete unused lab certificates |
| Amazon ECS | Stop tasks and delete unused services and clusters |
| Amazon ECR | Delete test images and repositories |
| Amazon EKS | Delete lab workloads and dedicated clusters |
| AWS Lambda | Delete lab functions |
| Amazon S3 | Empty and delete test buckets |
| AWS IAM | Delete unused lab roles and policies |
| Security Groups | Delete unused lab security groups |
| Network ACLs | Remove unused custom NACLs |
| Amazon VPC | Delete lab subnets, route tables, gateways and VPC |

Remove dependent resources before deleting the VPC.

> [!WARNING]
> AWS Network Firewall, NAT Gateway, Application Load Balancer, interface VPC endpoints, AWS WAF, Route 53, ECS Fargate, and Amazon EKS can incur charges even during periods of low activity.

> [!IMPORTANT]
> Never delete production infrastructure or shared security configurations while performing lab cleanup.

---

## References

- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [VPC Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
- [AWS Network Firewall Documentation](https://docs.aws.amazon.com/network-firewall/)
- [AWS WAF Documentation](https://docs.aws.amazon.com/waf/)
- [AWS Shield Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Elastic Load Balancing Documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
- [Amazon Route 53 Documentation](https://docs.aws.amazon.com/route53/)
- [AWS PrivateLink Documentation](https://docs.aws.amazon.com/vpc/latest/privatelink/)
- [AWS Systems Manager Documentation](https://docs.aws.amazon.com/systems-manager/)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [Amazon ECS Documentation](https://docs.aws.amazon.com/ecs/)
- [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [AWS Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [AWS Pricing](https://aws.amazon.com/pricing/)

---

<div align="center">

[← Previous: Incident Response](../Incident%20Response/README.md) |
[Main Curriculum](../README.md) |
[Next: Identity and Access Management →](../Identity%20and%20Access%20Management/README.md)

</div>
