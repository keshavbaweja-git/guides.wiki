Build a fast, scalable, secure, well-monitored, DDoS protected application.
- Using Amazon CloudFront for fast, secure content delivery.
- Creating a firewall with AWS WAF to counter any exploits
- Using AWS Shield for comprehensive DDoS protection
- Security automation

Layered perimeter protection

CloudFront
Cloud Delivery Network - a network of data servers that is distributed globally and reduces latency for customers. Accelerates static and dynamic content. Adds security layer. CloudFront is compliant with many industry standards - PCI DSS, HIPPA, GDPR. 
Users -> Local Edge Locations -> Regional Edge Cache -> Application Origin
User -> Local ISP DNS Resolver -> Recursive DNS Name Servers -> Route 53 -> CloudFront DNS. CloudFront DNS then identifies and returns optimal edge location based on user location and network congestion.



