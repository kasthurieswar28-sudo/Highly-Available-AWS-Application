# Highly Available AWS Application on AWS

## Project Overview

Designed and deployed a highly available web application on Amazon Web Services (AWS) using an Application Load Balancer and an Auto Scaling Group across multiple Availability Zones.

The architecture distributes incoming HTTP traffic across multiple EC2 instances and automatically replaces unhealthy or terminated instances to maintain application availability.

## Architecture

![Highly Available AWS Architecture](architecture/architecture-diagram.png)

**Architecture highlights:**
- Custom VPC with CIDR `10.1.0.0/16`.
- Multiple subnets across two Availability Zones.
- Internet-facing Application Load Balancer.
- Target Group with HTTP health checks.
- Auto Scaling Group managing EC2 instances.
- Apache web server installed using EC2 User Data.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Subnets | Network segmentation across Availability Zones |
| Internet Gateway | Internet connectivity |
| Security Groups | Control inbound and outbound traffic |
| EC2 | Hosts the web application |
| Launch Template | Defines EC2 launch configuration |
| Auto Scaling Group | Maintains desired instance capacity |
| Application Load Balancer | Distributes incoming HTTP traffic |
| Target Group | Registers instances and performs health checks |

## Architecture Design

1. Created a custom VPC with CIDR `10.1.0.0/16`.
2. Configured subnets across two Availability Zones.
3. Configured security groups to control application traffic.
4. Created an EC2 Launch Template with Amazon Linux 2023.
5. Used User Data to automatically install and configure Apache HTTP Server.
6. Created an Auto Scaling Group to maintain application instances.
7. Configured an Application Load Balancer to distribute incoming traffic.
8. Configured Target Group health checks to monitor instance availability.

## Application Deployment

Apache HTTP Server was installed automatically using EC2 User Data.

The application displays:
- Application name
- EC2 instance ID
- Availability Zone

This helps identify which EC2 instance responds to each request.

## High Availability Testing

Performed a failure-recovery test by manually terminating one EC2 instance.

**Test results:**
- Auto Scaling Group detected the terminated instance.
- A replacement EC2 instance was launched automatically.
- The Target Group registered the replacement instance.
- Health checks eventually reported both targets as healthy.
- The application remained accessible through the Application Load Balancer.

## Screenshots

Screenshots of the AWS implementation and testing are available in the [`screenshots/`](screenshots/) directory.

| Screenshot | Description |
|---|---|
| VPC | Custom network configuration |
| Subnets | Subnets across two Availability Zones |
| Launch Template | EC2 launch configuration |
| Auto Scaling Group | Instance scaling configuration |
| Target Group | Registered EC2 targets |
| Healthy Targets | Successful health checks |
| Load Balancer | ALB configuration |
| Application Browser | Deployed application |
| Failover Testing | Automatic instance replacement |

## Key Learnings

- Understanding AWS networking and VPC architecture.
- Deploying applications across multiple Availability Zones.
- Configuring Application Load Balancers and Target Groups.
- Automating EC2 configuration with User Data.
- Implementing Auto Scaling and automatic instance recovery.
- Monitoring application health through Target Group health checks.
- Testing high availability and fault recovery.

## Skills Demonstrated

`AWS` `EC2` `VPC` `Application Load Balancer` `Auto Scaling` `Launch Templates` `Linux` `Apache` `Networking` `High Availability` `Cloud Computing`

## Project Outcome

Successfully deployed and tested a highly available AWS web application with load balancing and automatic EC2 instance replacement.

This project demonstrates practical experience with AWS infrastructure deployment, application availability, traffic distribution, and fault recovery.

---

**Project Type:** AWS Cloud Computing  
**Environment:** Amazon Linux 2023  
**Application Server:** Apache HTTP Server  
**Deployment Method:** AWS Management Console
