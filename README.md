# Terraform-Ansible-Jenkins-Automation on AWS
# Project Overview

This project automates infrastructure provisioning and server configuration using Terraform, Ansible, Jenkins, and GitHub Webhooks.

The infrastructure is deployed on AWS, and application configuration is automated using Jenkins and Ansible.

# Technologies Used
AWS EC2

Terraform

Ansible

Jenkins

GitHub

GitHub Webhooks

Ubuntu Server

Apache2

Nginx

# Architecture

      
 <img width="431" height="1020" alt="Untitled Diagram drawio (2)" src="https://github.com/user-attachments/assets/c082ca9a-cc2b-4757-b836-c25738a7249e" />

      

# Infrastructure

## Terraform provisions:

VPC

Public Subnet

Internet Gateway

Route Table

Security Group

3 Ubuntu EC2 Instances

3 Elastic IP Addresses


# EC2 Instances

| Server          | Purpose       |
|-----------------|---------------|
| Jenkins Master  | CI/CD Server  |
| Apache Server   | Web Server    |
| Nginx Server    | Web Server    |

# Security Group

## Inbound

22

80

8080

## Outbound

All Traffic


# Automation Workflow


Developer

↓

Push Code

↓

GitHub

↓

Webhook

↓

Jenkins

↓

Ansible

↓

Apache Installed

↓

Nginx Installed

# Terraform

## Initialize

terraform init

## Plan

terraform plan

## Apply

terraform apply


# Configure Ansible

## Update inventory

[apache]
APACHE_IP(0.0.0.0)

[nginx]
NGINX_IP(0.0.0.0)

## Test

ansible all -m ping

## Run

ansible-playbook playbook.yml

# Jenkins

## Install Plugins

Git

GitHub

Pipeline

Ansible

## Configure:

GitHub Repository

SSH Credentials

GitHub Webhook

# Results

Infrastructure created using Terraform

Jenkins installed successfully

Ansible installed successfully

Apache installed automatically

Nginx installed automatically

GitHub Webhook triggers Jenkins build automatically
