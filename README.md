# AWS-VPC-complete-usage-basic-project
Production-Grade AWS VPC Architecture
This project demonstrates the setup of a secure and highly available AWS environment using a Virtual Private Cloud (VPC). The architecture is designed to host applications in private subnets, ensuring they are not directly exposed to the internet, while still being accessible via a public-facing Application Load Balancer.

Architecture Overview
The core of this project is a custom VPC configured with both public and private subnets distributed across two Availability Zones for high availability and fault tolerance.

The primary components of this architecture are:

VPC: A logically isolated section of the AWS Cloud where you can launch AWS resources.

Public Subnets: These subnets have a direct route to the internet via an Internet Gateway. They are used for resources that need to be publicly accessible, such as the Application Load Balancer and a Bastion Host.

Private Subnets: These subnets do not have a direct route to the internet. EC2 instances hosting the application are placed here for security.

Application Load Balancer (ALB): The ALB sits in the public subnets and distributes incoming application traffic across the EC2 instances in the private subnets. This is the single point of contact for users.

NAT Gateway: Deployed in the public subnets, the NAT Gateway allows instances in the private subnets to initiate outbound traffic to the internet (e.g., for software updates) without allowing inbound traffic from the internet.

Auto Scaling Group: This manages the EC2 instances in the private subnets, automatically scaling the number of instances up or down based on demand to ensure performance and availability.

Bastion Host (Jump Server): A dedicated EC2 instance in a public subnet that is used to securely connect to and manage the EC2 instances in the private subnets via SSH.

Traffic Flow
User requests come from the internet and are directed to the Application Load Balancer.

The Load Balancer forwards the requests to the EC2 instances running the application in the private subnets.

If an application instance needs to access the internet, its outbound traffic is routed through the NAT Gateway in the public subnet.

Features
High Availability: By deploying resources across two Availability Zones, the application can withstand the failure of a single zone.

Security: Applications are protected from direct internet access by being placed in private subnets. Access is controlled through the Application Load Balancer and a Bastion Host.

Scalability: The Auto Scaling Group automatically adjusts the number of application instances to meet traffic demands.

Resilience: The architecture is designed based on AWS best practices for a production environment.

Setup and Deployment
Prerequisites
An AWS account.

AWS CLI configured on your local machine.

A key pair for SSH access.

Deployment Steps
Create the VPC: 
Use the "VPC and more" option in the AWS Management Console to create a VPC with two public and two private subnets across two Availability Zones. A NAT Gateway will be created in each public subnet.
Launch the Bastion Host: Create an EC2 instance in one of the public subnets to serve as the Bastion Host. Ensure its security group allows SSH access from your IP address.

Configure the Application Instances:

Create a launch template that defines the configuration for the application instances, including the AMI, instance type, and a security group that allows traffic from the Application Load Balancer on the application port (e.g., port 8000).
Create an Auto Scaling Group using the launch template, configuring it to launch instances into the private subnets.

Deploy the Application:
Securely copy the application deployment files to the Bastion Host using scp.
From the Bastion Host, SSH into the private EC2 instances to deploy and run the application.

Set up the Application Load Balancer:
Create an Application Load Balancer with listeners for HTTP traffic (port 80).
Configure a target group that points to the instances managed by the Auto Scaling Group on the application's port.
Ensure the Load Balancer's security group allows inbound traffic on port 80 from the internet.

How to Access the Application
Once deployed, the application can be accessed through the DNS name of the Application Load Balancer. The load balancer will route the request to one of the healthy instances in the private subnets, and you should see the application's main page.
