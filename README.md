
# Custom VPC Project

## Overview
This project demonstrates creating a custom VPC with:
- Public Subnet (for EC2 web server)
- Private Subnets (for RDS database)
- Internet Gateway and NAT Gateway setup
- Proper route tables for public and private subnets

## Architecture Diagram

![Architecture Diagram](architecture.png)

## Steps Followed
1. Created VPC: custom-vpc-project
2. Created public-subnet-a and private-subnet-a/b
3. Created Internet Gateway: custom-igw
4. Created route tables: public-rt and private-rt
5. Created NAT Gateway: custom-nat-gw
6. Launched EC2 in public subnet and installed Nginx
7. Launched RDS in private subnets and tested connection

## Testing
- EC2 Public IP shows Nginx welcome page
- EC2 can connect to private RDS database

## Learning Outcomes
- Understanding VPC, Subnets, IGW, NAT, Route Tables
- Launching EC2 and RDS instances
- Connecting EC2 with RDS in private subnet
