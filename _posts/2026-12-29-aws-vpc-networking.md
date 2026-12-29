---
title: "AWS networking: designing KupoWatch's VPC"
description: "Provisioning a VPC and examining subnet routing, NAT gateways and network security before deploying monitoring workloads."
category: Infrastructure
---

Following the IAM exercise, I moved on to the network layer. KupoWatch needs to reach external services to perform synthetic checks, but its monitoring workers don't necessarily need to accept connections from the internet.

I completed the **Introduction to Amazon Virtual Private Cloud (VPC)** lab in AWS Skill Builder and passed the associated knowledge check.

## Lab architecture

I provisioned a VPC in a single Availability Zone and examined the components created by the VPC wizard.

| Component | Configuration |
| --- | --- |
| VPC address space | `10.0.0.0/16` |
| Public subnet | `10.0.25.0/24` |
| Private subnet | `10.0.50.0/24` |
| Internet gateway | Attached to the VPC |
| NAT gateway | Public subnet, one Availability Zone |

The important distinction between the two subnets was their routing. Both had a local route for traffic within the VPC. The public subnet's default IPv4 route pointed to the internet gateway, whereas the private subnet's default route pointed to the NAT gateway.

A resource in the private subnet can therefore initiate an outbound internet connection through the NAT gateway without accepting unsolicited inbound connections from the internet. Resources in the public subnet still need appropriate addressing and security rules to communicate directly with the internet.

## Network access controls

I also reviewed network ACLs and the default security group. Network ACLs apply to subnets and are stateless, so traffic must be permitted in both directions. Security groups are stateful and apply to network interfaces, allowing return traffic for permitted connections.

The default security group's inbound self-reference allows communication between resources associated with that group. For KupoWatch, I'd define dedicated security groups for the different workload components and expose only the ports required.

## Design implications for KupoWatch

A monitoring worker could run in a private subnet and use NAT for outbound HTTP and HTTPS checks. If the dashboard needs to be publicly accessible, an internet-facing load balancer could provide a controlled entry point while the application remains in private subnets.

The lab used a single Availability Zone, which is sufficient for examining routing behaviour but not a highly available production design. When provisioning the project with Terraform, I'll need to consider subnet address space, availability across zones, and the cost of NAT gateways. These are particularly relevant as the project moves towards an EKS deployment.

Both lab tasks were completed and the knowledge check passed. No EC2 instances were launched as part of this exercise, and KupoWatch itself has not yet been deployed. The next step is to build on this network and IAM foundation with AWS compute and storage.
