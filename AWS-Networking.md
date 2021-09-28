### Virtual Private Gateway (VGW)
- Managed VPN gateway endpoint for VPC
- Only one VGW can be attached to a VPC
- VGW supports both static routing and dynamic routing using Border Gateway Protocol (BGP)
- For BGP, you can assign an ASN from private range, if not AWS automatically assigns one. The ASN number can't be changed once assigned.
- VGW supports AES-256 for encryption and SHA-2 for data integrity

