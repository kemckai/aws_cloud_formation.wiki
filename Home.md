Welcome to the aws_cloud_formation wiki!

basic_start
Description of the Template Components:
VPC: Creates a Virtual Private Cloud with a specified CIDR block.
Subnets: Defines both a public and a private subnet.
Internet Gateway: Attaches an Internet Gateway to the VPC for Internet connectivity.
Route Table: Creates a route table for the public subnet and associates it with the subnet.
EC2 Instance: Launches an EC2 instance in the public subnet with a specified AMI and instance type.
Security Group: Configures a security group allowing SSH and HTTP access.
Note:
Make sure to replace my-key-pair with your actual key pair name and use a valid AMI ID for your region.
Adjust security settings according to your specific needs, especially when it
