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

Route 53 -> CloudFront -> ALB -> EC2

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




























