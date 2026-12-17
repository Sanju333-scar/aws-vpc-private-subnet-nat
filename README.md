# AWS VPC – Private Subnet Architecture with NAT Gateway

## 1. Project Overview

This project is based on the AWS reference architecture: **VPC with servers in private subnets and NAT**.

The objective is to understand how to design and configure a secure AWS network environment using public and private subnets, NAT Gateways, EC2 instances, and load balancing.

The architecture demonstrates how backend servers can remain isolated from direct internet access while still communicating with external services through NAT Gateways.

The project also explores secure connectivity to private EC2 instances using a Bastion Host and hosting a web application inside a private subnet.

**Official AWS Reference:**

https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html

---

## 2. Architecture Diagram

![AWS VPC Architecture](architecture/aws-vpc-architecture.png)

The reference architecture consists of:

- One Amazon VPC.
- Two Availability Zones.
- Two public subnets.
- Two private subnets.
- Internet Gateway.
- NAT Gateway in each Availability Zone.
- Application Load Balancer.
- Auto Scaling Group.
- Private EC2 instances.
- Security Groups.
- S3 Gateway Endpoint.

The architecture separates internet-facing resources from backend application servers to improve security and availability.

---

## 3. AWS Services and Their Purpose

### 3.1 Amazon VPC

Amazon Virtual Private Cloud provides an isolated network environment where AWS resources can be deployed and managed.

The VPC contains public and private subnets across multiple Availability Zones.

### 3.2 Availability Zones

Availability Zones are separate locations within an AWS Region.

Deploying resources across two Availability Zones helps improve application availability and reduces dependency on a single zone.

### 3.3 Public Subnets

Public subnets contain resources that require internet-facing connectivity.

In this architecture, they contain:

- NAT Gateways.
- Application Load Balancer nodes.
- Bastion Host (for the practical implementation).

Their route tables contain a default route to the Internet Gateway.

### 3.4 Private Subnets

Private subnets contain backend application servers that should not be directly accessible from the public internet.

The EC2 instances deployed in these subnets receive application requests through the Application Load Balancer.

### 3.5 Internet Gateway

An Internet Gateway enables communication between resources in public subnets and the internet.

The public subnet route table uses:

`0.0.0.0/0 → Internet Gateway`

### 3.6 NAT Gateway

A NAT Gateway allows resources in private subnets to initiate outbound connections to the internet without allowing unsolicited inbound internet connections.

For example, private EC2 instances can download software updates and required packages.

The reference architecture uses one NAT Gateway in each Availability Zone to improve resilience.

### 3.7 Application Load Balancer

The Application Load Balancer distributes incoming HTTP/HTTPS requests across registered backend targets.

It uses listeners, target groups and health checks to route requests to healthy application instances.

### 3.8 EC2 Instances

Amazon EC2 provides virtual servers that host application workloads.

In this architecture, backend EC2 instances are deployed inside private subnets.

### 3.9 Auto Scaling Group

An Auto Scaling Group manages the number of EC2 instances based on configured minimum, maximum and desired capacity.

It can automatically launch or terminate instances based on scaling policies.

### 3.10 Security Groups

Security Groups act as virtual firewalls that control inbound and outbound traffic to AWS resources.

For example:

- ALB Security Group allows incoming application traffic.
- EC2 Security Group allows application traffic from the ALB Security Group.
- Bastion access is restricted to authorized SSH connections.

### 3.11 S3 Gateway Endpoint

An S3 Gateway Endpoint provides private connectivity between resources inside the VPC and Amazon S3 without requiring a NAT Gateway for S3 traffic.

---

## 4. Network Traffic Flow

### 4.1 Incoming Application Traffic

The incoming application traffic follows this flow:

1. A user sends an HTTP/HTTPS request.
2. The request enters the VPC through the Internet Gateway.
3. The Application Load Balancer receives the request.
4. The ALB forwards the request to a healthy target in its target group.
5. The private EC2 instance processes the request.
6. The response is returned through the Application Load Balancer.

### 4.2 Outgoing Traffic from Private Subnets

Private EC2 instances may require internet access for downloading software packages, updates and dependencies.

The traffic follows this path:

`Private EC2 → Private Route Table → NAT Gateway → Internet Gateway → Internet`

The NAT Gateway allows outbound connectivity while keeping private instances inaccessible to unsolicited inbound internet traffic.

### 4.3 S3 Connectivity

Private instances can communicate with Amazon S3 using an S3 Gateway Endpoint.

This traffic does not need to pass through the NAT Gateway.

---

## 5. Practical Implementation

The following hands-on activities were performed as part of this project:

### 5.1 Bastion Host Configuration

- Deployed an EC2 instance to act as a Bastion Host.
- Established SSH connectivity to the Bastion Host.
- Used the Bastion Host to access private EC2 instances.

### 5.2 Private EC2 Connectivity

- Connected to a private EC2 instance using SSH through the Bastion Host.
- Transferred a PEM key using SCP.
- Configured file permissions using `chmod 400`.

### 5.3 Security Group Configuration

Configured Security Group rules to control communication between the Bastion Host and private EC2 instance.

### 5.4 Private Web Application Hosting

Created a basic HTML webpage and hosted it on the private EC2 instance using Python's built-in HTTP server.

Command used:

`python3 -m http.server 8000 --bind 0.0.0.0`

The webpage was accessed through the Bastion Host using SSH port forwarding.

### 5.5 Load Balancer

Documented the Application Load Balancer configuration and its role in distributing incoming traffic to backend application targets.

---

## 6. Screenshots

### Application Load Balancer

![Load Balancer Configuration](screenshots/load-balancer.png)

### Public and Private Subnet / NAT Gateway Flow

![Subnet and NAT Flow](screenshots/subnet-nat-flow.png)

---

## 7. Key Learnings

Through this project, I gained practical exposure to:

- AWS VPC networking.
- Public and private subnet architecture.
- Availability Zones and high availability concepts.
- Internet Gateway and NAT Gateway.
- Route tables and network routing.
- Application Load Balancer concepts.
- EC2 deployment and connectivity.
- Bastion Host architecture.
- SSH and SCP.
- Security Group configuration.
- Hosting web applications inside private subnets.
- Private connectivity to AWS resources.

---

## 8. Conclusion

This project helped me understand how AWS networking infrastructure can be designed to separate public-facing resources from private backend servers.

It provided hands-on experience with private EC2 connectivity, Bastion Host access, NAT Gateway routing, Security Groups and private web application hosting.

It also helped me understand how services such as Application Load Balancer and Auto Scaling can be used to improve application availability and scalability in a multi-AZ architecture.

---

## References

- AWS Documentation – VPC with servers in private subnets and NAT:
  https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html

- Amazon VPC Documentation:
  https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html

- Amazon EC2 Documentation:
  https://docs.aws.amazon.com/ec2/

- Elastic Load Balancing Documentation:
  https://docs.aws.amazon.com/elasticloadbalancing/