# aws-secure-cloud-infrastructure
Secure AWS cloud infrastructure demonstrating network segmentation, identity management, Linux amdinistration, and cloud security
Project overview
This project was built as an introductory demonstration into the design and deployment of a segmented cloud infrastructure within AWS. The environment focuses on cloud networking, infrastructure security, IAM, and Linux systems administration (specifically RHEL).

Project Objectives:
- Design secure and scalable virtual network
- Implement public and private network segmentations (subnets)
- configure the routing table and internet connectivity
- Implement least privilege access controls
- Deploy and administer the RHEL EC2 instance
- Document architectural decisions and technical challenges
- Transition manually deployed infrastructres into IaC

AWS Services in Infrastructure:
- Amazon VPC: Isolated virtual network
- Amazon EC2: RHEL compute infrastructure
- AWS IAM: Identity and access management
- Internet Gateway: Internet connectivity for eligible resources
- Route Tables: Network Traffic Routing
- Security Groups: Resource-level traffic filtering
