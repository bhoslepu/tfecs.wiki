Welcome to the tfecs wiki!

This terraform provisions ECS cluster with RDS MySQL on AWS for WordPress application.

### Current state
* Code is in the initial stage
* Creates VPC, IGW, NGW, Public & Private Subnets, ELB, SG groups, Bastion host, ECS cluster, Service, EC2 instance with ASG and RDS MySQL instance

### Improvements
* Receiving ELB traffic on HTTPS
* Encryption of disks