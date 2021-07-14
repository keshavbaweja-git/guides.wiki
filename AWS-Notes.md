Build a fast, scalable, secure, well-monitored, DDoS protected application.
- Using Amazon CloudFront for fast, secure content delivery.
- Creating a firewall with AWS WAF to counter any exploits
- Using AWS Shield for comprehensive DDoS protection
- Security automation

Layered perimeter protection

CloudFront
Cloud Delivery Network - a network of data servers that is distributed globally and reduces latency for customers. Accelerates static (images, CSS, HTML), streaming media and dynamic content. Adds security layer. CloudFront is compliant with many industry standards - PCI DSS, HIPPA, GDPR.
 
Users -> Local Edge Locations -> Regional Edge Cache -> Application Origin

User -> Local ISP DNS Resolver -> Recursive DNS Name Servers -> Route 53 -> CloudFront DNS. CloudFront DNS then identifies and returns optimal edge location based on user location and network congestion.

Edge Locations have layered caches - L1, L2, L3. -> Regional Cache -> Application Origin

Dynamic content is not cached, CloudFront accelerates the request for dynamic content through AWS network backbone. 
CloudFront also terminates TLS handshakes, reducing roundtrip time for these handshakes.
Dynamic Content - HTTP/REST APIs, WebSocket protocol

CloudFront support for domain names 
- Default CloudFront domain name with CloudFront certificate shared across customers.
- Custom domain names with customer certificate
  - SNI (Server Name Extension)
  - Dedicated IP

Securing CloudFront
- Signed URLs
- Signed cookies
- Geo Restriction
- Restrict external access to origin
  - S3 Origin Access Identity
     - Prevent direct access to Amazon S3 bucket
  - Custom origin Security Groups
    - Whitelist only CloudFront IP range
   

Automatically update an ALB/EC2 security group for CloudFront using AWS Lambda - As new IP addresses are added to CloudFront network, an event is fired, triggering a Lambda which updates ALB/EC2 security groups.

Route 53 -> Shield -> WAF & Firewall Manager -> CloudFront -> ALB -> EC2

Volumetric attacks, application attacks
Short lived attacks are more frequent
Large DDoS attacks are increasing in size 1.8 Tbps
Application vulnerabilities, Malicious BOTs

Using WAF to filter out common and customer specific attacks
- Set up foundational security easily
- Customize security for applications
- Visualize and analyse security rules for feedback
- Automate for dynamic security

AWS WAF Foundational security
- CloudFormation Templates
- Managed Rules for AWS WAF 
  - Marketplace
  - Security experts
  - Pay as you go
  - Subscribed and deployed from Marketplace/WAF console
  - Choice of protection rules
    - OWASP Top 10 
    - Common Vulnerabilities and Exposures (CVE)
    - BOT protection
    - IP reputation lists
    - CMS rules (Wordpress, Joomla)
    - Apache & Nginx vulnerabilites
- AWS WAF is powerful rule language framework that allows creation and customization of security rules

- Analyse WAF security rules
 - CloudWatch Metrics on rules - Counted, Allowed|Blocked
 - Detailed logs of a sample of requests, available for every rule
 - Set alarms for notifications
 - Ingest full logs via Firehose, ability to redact sensitive fields

- Lambda based AWS WAF automations
 - Bad BOTs, known attacks - AWS WAF Security Automations
 - Guard Duty findings - Automate Threat Mitigation using AWS WAF and Amazon GuardDuty
- AWS Firewall Manager (Config based rule policies)
  - Manage WAF security rules across accounts by defining policies
  - Customize policy scope to resource type and accounts
  - Ensure compliance to mandatory rules across organization
  - Enable rapid response to attacks
  - AWS Firewall Manager plugs into AWS Config to retrieve security rule policies

- AWS Shield for comprehensive DDoS attack
 - friction less with minimum architectural changes
   - identifies and mitigates 1000s of DDoS attacks within 1 min 
 - Low operational overhead for known and edge cases
 - Global Threat Environment Dashboard 
 - AWS WAF and Firewall manager at no additional cost
 - Cost protection for scaling
 
Layer 3/4 protection for all
- Baseline and anomaly detection across all AWS accounts
- Mitigation with proprietary packet filtering stacks using suspicion based scoring
- Automatic defense against most common network and transport layer DDoS attacks


- Shield Standard
- Shield Advanced
  - Customer specific attack detection and mitigation
  - Layer 7 attacks
  - 24*7 access to DDoS Response Team

1.4 Tbps memcached reflection attack, - CloudFront and Shield Advanced
 
Other architectures
- Serverless API
  - AWS WAF -> API Gateway
- TCP traffic
  - AWS Shield Advanced -> AWS Global Accelerator + Network Load Balancer
  - Granular detection thresholds (based on backend infrastrcuture)
  - Pre configured, customized mitigation templates
  - Network ACLs on the perimeter/
- UDP traffic
  - AWS Shield Advanced -> AWS Global Accelerator + Network Load Balancer
  


### AWS Global Accelerator
Global Load Balancing across regions with anycast routing and fine grained controls

### VPC Ingress Routing 
- More granular access control in VPC
- deploy 3rd party appliances in VPC for access control
- Security groups provide access control
- Firewall between On Premises and AWS infra
- For compliance requirements, intrusion detection in VPC
- Centralize security appliance
- Middle box appliances in transparent mode - no address translation
- Route table associated with Internet Gateway, which also acts as NAT Gateway


Amazon Route 53 Resolver
- Private Hosted Zones on AWS and On Premises
- Managed DNS Resolver service from Route 53
- Enables hybrid DNS resolution over AWS Direct Connect and Managed VPN



























