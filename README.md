# ShopEase — AWS Cloud Infrastructure

A secure and scalable AWS cloud infrastructure designed and implemented for a sample e-commerce application, integrating **11 AWS services/features**.

## Technologies

Amazon VPC · IAM · EC2 · S3 · Application Load Balancer · Auto Scaling · RDS · EFS · EBS · CloudWatch · SNS

## Architecture

Users -> Application Load Balancer (public subnets) -> EC2 application servers (Auto Scaling) -> Amazon RDS (private subnets), EFS/EBS storage, S3 object storage. Monitoring: CloudWatch metrics and alarms -> SNS notifications. Access control: IAM roles and policies. Network: VPC with public and private subnet tiers.

## What I implemented

- Designed a VPC with **public and private subnet tiers** to separate internet-facing resources from the database layer.
- Configured **IAM access controls** for least-privilege access to AWS resources.
- Deployed application servers on **EC2** behind an **Application Load Balancer** with **Auto Scaling**.
- Connected the application to a managed **Amazon RDS** database.
- Used **EFS and EBS** for storage needs and **S3** for object storage.
- Set up **monitoring with automated alerts** using CloudWatch and SNS.

## Key concepts practised

Cloud network design and subnetting; identity and access management; load balancing and horizontal scaling; managed database connectivity; cloud storage options; monitoring, alerting and troubleshooting.

## Future improvements

Infrastructure as Code with Terraform; HTTPS with ACM and Route 53; CI/CD pipeline for application deployment; centralised logging and dashboards.

## Author

Nupur Patil — aspiring Cloud & DevOps Engineer
