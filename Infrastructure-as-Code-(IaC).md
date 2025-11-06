# Infrastructure as Code (IaC) - Complete Wiki

## Table of Contents
1. [Introduction to Infrastructure as Code](#introduction-to-infrastructure-as-code)
2. [Terraform](#terraform)
3. [Ansible](#ansible)
4. [Pulumi](#pulumi)
5. [Comparison & Use Cases](#comparison--use-cases)
6. [Best Practices](#best-practices)
7. [Advanced Patterns](#advanced-patterns)

## Introduction to Infrastructure as Code

### What is Infrastructure as Code?
Infrastructure as Code (IaC) is the practice of managing and provisioning computing infrastructure through machine-readable definition files, rather than physical hardware configuration or interactive configuration tools.

### Why Use IaC?
- **Consistency**: Eliminate manual configuration errors
- **Version Control**: Track changes and maintain history
- **Reusability**: Share and reuse configurations
- **Automation**: Enable CI/CD for infrastructure
- **Documentation**: Code serves as documentation
- **Disaster Recovery**: Recreate infrastructure quickly

### Types of IaC
- **Declarative (Functional)**: Define the desired end state (Terraform, CloudFormation)
- **Imperative (Procedural)**: Define the steps to achieve the state (Ansible, Chef)

---

## Terraform

### What is Terraform?
Terraform is an open-source infrastructure as code software tool created by HashiCorp. It uses a declarative configuration language called HCL (HashiCorp Configuration Language).

### Core Concepts

#### 1. Providers
```hcl
# Configure the AWS Provider
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}
```

#### 2. Resources
```hcl
# Create a VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "main-vpc"
  }
}
```

#### 3. Variables
```hcl
# variables.tf
variable "region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "instance_count" {
  description = "Number of EC2 instances"
  type        = number
  default     = 2
}

# terraform.tfvars
region         = "us-west-2"
instance_count = 3
```

#### 4. Outputs
```hcl
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}

output "instance_public_ips" {
  description = "Public IP addresses of EC2 instances"
  value       = aws_instance.web.*.public_ip
}
```

#### 5. Data Sources
```hcl
data "aws_ami" "ubuntu" {
  most_recent = true

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-20.04-amd64-server-*"]
  }

  owners = ["099720109477"] # Canonical
}
```

### Complete Example: Web Server Infrastructure

#### File Structure
```
project/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── modules/
    └── ec2-instance/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

#### main.tf
```hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }

  backend "s3" {
    bucket = "my-terraform-state-bucket"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}

provider "aws" {
  region = var.region
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  tags = {
    Name = "main-vpc"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags = {
    Name = "main-igw"
  }
}

# Public Subnet
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone       = element(var.availability_zones, count.index)
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet-${count.index + 1}"
  }
}

# Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "public-rt"
  }
}

# Route Table Association
resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Security Group
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allow HTTP and SSH traffic"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTP"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "web-sg"
  }
}

# EC2 Instances using Module
module "web_server" {
  source = "./modules/ec2-instance"

  instance_count = var.instance_count
  instance_type  = var.instance_type
  ami_id         = data.aws_ami.ubuntu.id
  subnet_ids     = aws_subnet.public[*].id
  security_group_ids = [aws_security_group.web.id]

  tags = {
    Environment = "production"
    Project     = "web-app"
  }
}
```

#### modules/ec2-instance/main.tf
```hcl
resource "aws_instance" "this" {
  count = var.instance_count

  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = element(var.subnet_ids, count.index)
  vpc_security_group_ids = var.security_group_ids

  user_data = templatefile("${path.module}/user_data.sh", {
    server_name = "web-server-${count.index + 1}"
  })

  tags = merge(var.tags, {
    Name = "web-server-${count.index + 1}"
  })
}
```

### Terraform Commands

#### Basic Workflow
```bash
# Initialize Terraform
terraform init

# Validate configuration
terraform validate

# Plan changes
terraform plan -out=tfplan

# Apply changes
terraform apply tfplan

# Destroy infrastructure
terraform destroy

# Show current state
terraform show

# List resources
terraform state list
```

#### State Management
```bash
# Refresh state
terraform refresh

# Import existing resource
terraform import aws_instance.web i-1234567890abcdef0

# Move resource
terraform state mv aws_instance.old aws_instance.new

# Remove from state
terraform state rm aws_instance.web
```

### Advanced Terraform Features

#### 1. Workspaces
```bash
# Create and switch to workspace
terraform workspace new dev
terraform workspace select dev

# List workspaces
terraform workspace list
```

#### 2. Dynamic Blocks
```hcl
resource "aws_security_group" "dynamic_example" {
  name = "dynamic-sg"

  dynamic "ingress" {
    for_each = var.ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

#### 3. Conditional Expressions
```hcl
resource "aws_instance" "web" {
  count = var.create_instance ? 1 : 0
  
  ami           = var.ami_id
  instance_type = var.instance_type
  
  tags = {
    Name = var.instance_name
    Env  = var.environment == "prod" ? "production" : "development"
  }
}
```

---

## Ansible

### What is Ansible?
Ansible is an open-source automation tool for configuration management, application deployment, and task automation. It uses YAML for its playbooks and follows an imperative approach.

### Core Concepts

#### 1. Inventory
```ini
# inventory.ini
[web_servers]
web1.example.com ansible_user=ubuntu
web2.example.com ansible_user=ubuntu

[db_servers]
db1.example.com ansible_user=ubuntu

[all:vars]
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

#### 2. Playbooks
```yaml
# site.yml
---
- name: Configure web servers
  hosts: web_servers
  become: yes
  vars:
    http_port: 80
    max_clients: 200
  tasks:
    - name: Ensure Apache is installed
      apt:
        name: apache2
        state: present
        update_cache: yes

    - name: Ensure Apache is running
      service:
        name: apache2
        state: started
        enabled: yes

    - name: Copy index.html
      copy:
        content: "<h1>Welcome to {{ ansible_hostname }}</h1>"
        dest: /var/www/html/index.html
```

#### 3. Roles
```bash
# Create role structure
ansible-galaxy role init webserver
```

#### webserver/tasks/main.yml
```yaml
---
- name: Install Apache
  apt:
    name: apache2
    state: present
    update_cache: yes

- name: Configure Apache
  template:
    src: httpd.conf.j2
    dest: /etc/apache2/apache2.conf
  notify: restart apache

- name: Ensure Apache is running
  service:
    name: apache2
    state: started
    enabled: yes
```

#### webserver/handlers/main.yml
```yaml
---
- name: restart apache
  service:
    name: apache2
    state: restarted
```

### Complete Example: Multi-Tier Application

#### File Structure
```
ansible-project/
├── inventory.ini
├── site.yml
├── group_vars/
│   └── all.yml
├── host_vars/
│   └── web1.example.com.yml
└── roles/
    ├── common/
    ├── webserver/
    └── database/
```

#### site.yml
```yaml
---
- name: Apply common configuration to all servers
  hosts: all
  roles:
    - common

- name: Configure web servers
  hosts: web_servers
  roles:
    - webserver

- name: Configure database servers
  hosts: db_servers
  roles:
    - database

- name: Deploy application
  hosts: web_servers
  tasks:
    - name: Checkout application code
      git:
        repo: "https://github.com/example/app.git"
        dest: /var/www/app
        version: "{{ app_version }}"

    - name: Install dependencies
      pip:
        requirements: /var/www/app/requirements.txt
        virtualenv: /var/www/app/venv

    - name: Run database migrations
      command: /var/www/app/venv/bin/python manage.py migrate
      environment:
        DATABASE_URL: "postgresql://{{ db_user }}:{{ db_password }}@{{ db_host }}/{{ db_name }}"
```

#### roles/common/tasks/main.yml
```yaml
---
- name: Update apt cache
  apt:
    update_cache: yes
    cache_valid_time: 3600

- name: Install common packages
  apt:
    name: "{{ item }}"
    state: present
  loop:
    - curl
    - wget
    - vim
    - htop

- name: Configure timezone
  timezone:
    name: "{{ timezone }}"

- name: Create admin user
  user:
    name: "{{ admin_user }}"
    groups: sudo
    shell: /bin/bash
    state: present

- name: Add SSH key for admin user
  authorized_key:
    user: "{{ admin_user }}"
    state: present
    key: "{{ admin_ssh_key }}"
```

#### roles/webserver/tasks/main.yml
```yaml
---
- name: Install Nginx
  apt:
    name: nginx
    state: present

- name: Create Nginx configuration
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/sites-available/{{ app_name }}
  notify: restart nginx

- name: Enable site
  file:
    src: /etc/nginx/sites-available/{{ app_name }}
    dest: /etc/nginx/sites-enabled/{{ app_name }}
    state: link
  notify: restart nginx

- name: Remove default site
  file:
    path: /etc/nginx/sites-enabled/default
    state: absent
  notify: restart nginx
```

#### group_vars/all.yml
```yaml
---
timezone: UTC
admin_user: deploy
app_name: myapp
app_version: v1.0.0

db_host: "{{ groups['db_servers'][0] }}"
db_name: myapp_db
db_user: myapp_user
```

### Ansible Commands

#### Basic Usage
```bash
# Test connection to all hosts
ansible all -m ping -i inventory.ini

# Run ad-hoc command
ansible web_servers -m shell -a "uptime" -i inventory.ini

# Run playbook
ansible-playbook -i inventory.ini site.yml

# Run with specific tags
ansible-playbook -i inventory.ini site.yml --tags "deploy"

# Check syntax
ansible-playbook --syntax-check site.yml

# Dry run
ansible-playbook -i inventory.ini site.yml --check
```

### Advanced Ansible Features

#### 1. Variables and Facts
```yaml
- name: Gather system information
  hosts: all
  tasks:
    - name: Display all facts
      debug:
        var: ansible_facts

    - name: Display specific fact
      debug:
        msg: "This is {{ ansible_hostname }} with {{ ansible_memory_mb['real']['total'] }}MB RAM"
```

#### 2. Conditionals and Loops
```yaml
- name: Install packages conditionally
  apt:
    name: "{{ item }}"
    state: present
  loop: "{{ packages }}"
  when: ansible_os_family == "Debian"

- name: Create users from list
  user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
    state: present
  loop:
    - { name: 'alice', groups: 'sudo' }
    - { name: 'bob', groups: 'developers' }
```

#### 3. Error Handling
```yaml
- name: Attempt risky operation
  command: /bin/false
  ignore_errors: yes
  register: result
  failed_when: result.rc != 0 and "expected error" not in result.stderr

- name: Retry until successful
  shell: /usr/bin/foo
  register: result
  until: result.rc == 0
  retries: 5
  delay: 10
```

---

## Pulumi

### What is Pulumi?
Pulumi is an open-source infrastructure as code tool that allows you to use familiar programming languages to define and deploy cloud infrastructure.

### Supported Languages
- TypeScript/JavaScript
- Python
- Go
- C#
- Java
- YAML

### Core Concepts

#### 1. Projects and Stacks
```typescript
// Pulumi.yaml
name: aws-webapp
runtime: nodejs
description: A simple AWS web application

// Pulumi.dev.yaml
config:
  aws:region: us-west-2
  aws-webapp:instanceType: t3.micro
```

#### 2. Resources
```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";

// Create an S3 bucket
const bucket = new aws.s3.Bucket("my-bucket", {
    website: {
        indexDocument: "index.html"
    }
});

// Create a bucket object
const bucketObject = new aws.s3.BucketObject("index.html", {
    bucket: bucket.id,
    source: new pulumi.asset.FileAsset("index.html"),
    contentType: "text/html"
});
```

### Complete Example: Serverless Application

#### TypeScript Implementation
```typescript
import * as pulumi from "@pulumi/pulumi";
import * as aws from "@pulumi/aws";
import * as awsx from "@pulumi/awsx";

// Create a VPC
const vpc = new awsx.ec2.Vpc("main", {
    cidrBlock: "10.0.0.0/16",
    numberOfAvailabilityZones: 2,
    subnets: [
        { type: "public" },
        { type: "private" }
    ]
});

// Create an ECS cluster
const cluster = new awsx.ecs.Cluster("cluster", { vpc });

// Create a load balancer
const alb = new awsx.lb.ApplicationLoadBalancer("lb", {
    vpc: vpc,
    external: true,
    securityGroups: cluster.securityGroups
});

// Create an ECR repository
const repo = new awsx.ecr.Repository("app-repo");

// Build and push Docker image
const image = new awsx.ecr.Image("app-image", {
    repositoryUrl: repo.url,
    context: "./app",
    platform: "linux/amd64"
});

// Create Fargate service
const service = new awsx.ecs.FargateService("app-service", {
    cluster: cluster,
    assignPublicIp: true,
    taskDefinitionArgs: {
        containers: {
            app: {
                image: image.imageUri,
                memory: 512,
                portMappings: [alb.listener.endpoint.apply(ep => ({
                    containerPort: 80,
                    hostPort: 80,
                    protocol: "tcp"
                }))],
                environment: [
                    { name: "DATABASE_URL", value: config.databaseUrl }
                ]
            }
        }
    },
    desiredCount: 2
});

// Export values
export const url = alb.loadBalancer.dnsName;
export const vpcId = vpc.vpcId;
export const clusterName = cluster.cluster.name;
```

#### Python Implementation
```python
import pulumi
import pulumi_aws as aws

# Configuration
config = pulumi.Config()
instance_type = config.get("instanceType") or "t3.micro"

# Create security group
web_sg = aws.ec2.SecurityGroup(
    "web-sg",
    description="Allow HTTP and SSH traffic",
    ingress=[
        {
            "protocol": "tcp",
            "from_port": 80,
            "to_port": 80,
            "cidr_blocks": ["0.0.0.0/0"]
        },
        {
            "protocol": "tcp",
            "from_port": 22,
            "to_port": 22,
            "cidr_blocks": ["0.0.0.0/0"]
        }
    ],
    egress=[{
        "protocol": "-1",
        "from_port": 0,
        "to_port": 0,
        "cidr_blocks": ["0.0.0.0/0"]
    }]
)

# Get latest AMI
ami = aws.ec2.get_ami(
    most_recent=True,
    owners=["amazon"],
    filters=[{
        "name": "name",
        "values": ["amzn2-ami-hvm-*-x86_64-gp2"]
    }]
)

# Create EC2 instance
web_instance = aws.ec2.Instance(
    "web-instance",
    instance_type=instance_type,
    vpc_security_group_ids=[web_sg.id],
    ami=ami.id,
    user_data="""#!/bin/bash
        yum update -y
        yum install -y httpd
        systemctl start httpd
        systemctl enable httpd
        echo "<h1>Hello from Pulumi!</h1>" > /var/www/html/index.html
    """,
    tags={
        "Name": "web-server"
    }
)

# Export instance details
pulumi.export("public_ip", web_instance.public_ip)
pulumi.export("public_dns", web_instance.public_dns)
```

### Pulumi Commands

#### Basic Workflow
```bash
# Create new project
pulumi new aws-typescript

# Preview deployment
pulumi preview

# Deploy infrastructure
pulumi up

# Destroy infrastructure
pulumi destroy

# View stack outputs
pulumi stack output

# View stack resources
pulumi stack --show-urns

# Configure stack
pulumi config set aws:region us-west-2
pulumi config set instanceType t3.small
```

### Advanced Pulumi Features

#### 1. Component Resources
```typescript
class WebService extends pulumi.ComponentResource {
    public readonly url: pulumi.Output<string>;
    
    constructor(name: string, args: WebServiceArgs, opts?: pulumi.ComponentResourceOptions) {
        super("custom:app:WebService", name, args, opts);
        
        // Create load balancer
        const alb = new awsx.lb.ApplicationLoadBalancer(`${name}-alb`, {
            vpc: args.vpc,
            external: true
        }, { parent: this });
        
        // Create ECS service
        const service = new awsx.ecs.FargateService(`${name}-service`, {
            cluster: args.cluster,
            taskDefinitionArgs: {
                containers: {
                    app: {
                        image: args.image,
                        portMappings: [alb.listener]
                    }
                }
            }
        }, { parent: this });
        
        this.url = alb.loadBalancer.dnsName;
        
        this.registerOutputs({
            url: this.url
        });
    }
}

interface WebServiceArgs {
    vpc: awsx.ec2.Vpc;
    cluster: awsx.ecs.Cluster;
    image: pulumi.Input<string>;
}
```

#### 2. Dynamic Providers
```typescript
class RandomResourceProvider implements pulumi.dynamic.ResourceProvider {
    async create(inputs: any): Promise<pulumi.dynamic.CreateResult> {
        const id = Math.random().toString(36).substr(2, 9);
        return { id: id, outs: { randomString: id } };
    }
}

class RandomResource extends pulumi.dynamic.Resource {
    public readonly randomString: pulumi.Output<string>;
    
    constructor(name: string, opts?: pulumi.CustomResourceOptions) {
        super(new RandomResourceProvider(), name, { randomString: undefined }, opts);
    }
}
```

#### 3. Stack References
```typescript
// Reference another stack
const networkStack = new pulumi.StackReference("organization/network/dev");
const vpcId = networkStack.getOutput("vpcId");
const subnetIds = networkStack.getOutput("privateSubnetIds");
```

---

## Comparison & Use Cases

### When to Use Each Tool

| Tool | Primary Use Case | Approach | State Management | Learning Curve |
|------|------------------|----------|------------------|----------------|
| **Terraform** | Cloud infrastructure provisioning | Declarative | State file | Moderate |
| **Ansible** | Configuration management | Imperative | Agentless | Easy |
| **Pulumi** | Cloud infrastructure with code | Declarative | State file | Moderate-Hard |

### Typical Workflows

#### 1. Multi-Cloud Deployment
```hcl
# Terraform for infrastructure
# main.tf - AWS
resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t3.micro"
}

# main.tf - Azure
resource "azurerm_virtual_machine" "web" {
  name                  = "web-vm"
  location              = "East US"
  resource_group_name   = azurerm_resource_group.example.name
  network_interface_ids = [azurerm_network_interface.example.id]
  vm_size               = "Standard_DS1_v2"
}
```

#### 2. Combined Terraform + Ansible
```bash
#!/bin/bash
# deploy.sh

# Provision infrastructure with Terraform
terraform init
terraform apply -auto-approve

# Get instance IPs
INSTANCE_IPS=$(terraform output -json instance_ips | jq -r '.[]')

# Configure with Ansible
ansible-playbook -i "${INSTANCE_IPS}," configure.yml
```

#### 3. Pulumi for Complex Logic
```typescript
// Deploy based on environment
const environment = pulumi.getStack();
const config = {
    dev: { instanceCount: 1, instanceType: "t3.micro" },
    prod: { instanceCount: 3, instanceType: "t3.large" }
}[environment];

// Create auto-scaling group
const asg = new aws.autoscaling.Group("web-asg", {
    minSize: config.instanceCount,
    maxSize: config.instanceCount * 2,
    desiredCapacity: config.instanceCount,
    launchConfiguration: webLaunchConfig.name,
    vpcZoneIdentifiers: subnets.ids,
    tags: [{
        key: "Environment",
        value: environment,
        propagateAtLaunch: true
    }]
});
```

---

## Best Practices

### 1. Code Organization

#### Terraform Structure
```
infrastructure/
├── modules/
│   ├── network/
│   ├── compute/
│   └── database/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
└── scripts/
```

#### Ansible Structure
```
ansible/
├── inventory/
├── group_vars/
├── host_vars/
├── roles/
├── playbooks/
└── collections/
```

### 2. State Management

#### Terraform Backend
```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "global/s3/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

### 3. Security

#### Secrets Management
```hcl
# Use environment variables or secret stores
data "aws_secretsmanager_secret_version" "db_credentials" {
  secret_id = "database/credentials"
}

resource "aws_db_instance" "default" {
  username = jsondecode(data.aws_secretsmanager_secret_version.db_credentials.secret_string)["username"]
  password = jsondecode(data.aws_secretsmanager_secret_version.db_credentials.secret_string)["password"]
}
```

### 4. CI/CD Integration

#### GitHub Actions Example
```yaml
name: Deploy Infrastructure

on:
  push:
    branches: [ main ]

jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v1
        
      - name: Terraform Init
        run: terraform init
        
      - name: Terraform Validate
        run: terraform validate
        
      - name: Terraform Plan
        run: terraform plan -out=tfplan
        
      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
```

---

## Advanced Patterns

### 1. Multi-Environment Deployment

#### Terraform Workspaces
```hcl
locals {
  environment = terraform.workspace
  common_tags = {
    Environment = local.environment
    Project     = "my-app"
  }
  
  configs = {
    dev = {
      instance_count = 1
      instance_type  = "t3.micro"
    }
    prod = {
      instance_count = 3
      instance_type  = "t3.large"
    }
  }
  
  config = local.configs[local.environment]
}

resource "aws_instance" "web" {
  count         = local.config.instance_count
  instance_type = local.config.instance_type
  
  tags = merge(local.common_tags, {
    Name = "web-${count.index + 1}"
  })
}
```

### 2. Blue-Green Deployment

#### Pulumi Implementation
```typescript
// Create blue environment
const blue = new WebService("blue", {
    vpc: vpc,
    cluster: cluster,
    image: blueImage.imageUri,
    desiredCount: 2
});

// Create green environment
const green = new WebService("green", {
    vpc: vpc,
    cluster: cluster,
    image: greenImage.imageUri,
    desiredCount: 0  // Start with zero instances
});

// Switch traffic function
const switchTraffic = (target: "blue" | "green") => {
    if (target === "blue") {
        blue.service.update({ desiredCount: 2 });
        green.service.update({ desiredCount: 0 });
    } else {
        blue.service.update({ desiredCount: 0 });
        green.service.update({ desiredCount: 2 });
    }
};
```

### 3. Disaster Recovery

#### Cross-Region Deployment
```hcl
# primary_region/main.tf
provider "aws" {
  region = "us-east-1"
  alias  = "primary"
}

provider "aws" {
  region = "us-west-2"
  alias  = "secondary"
}

# Deploy to primary region
module "primary_app" {
  source = "./modules/app"
  providers = {
    aws = aws.primary
  }
  
  environment = "prod"
}

# Deploy to secondary region (standby)
module "secondary_app" {
  source = "./modules/app"
  providers = {
    aws = aws.secondary
  }
  
  environment    = "prod"
  desired_count  = 0  # Start with zero instances
  enable_traffic = false
}
```

### 4. Monitoring and Observability

#### Terraform with CloudWatch
```hcl
resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "web-server-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = "120"
  statistic           = "Average"
  threshold           = "80"
  alarm_description   = "This metric monitors EC2 CPU utilization"
  alarm_actions       = [aws_sns_topic.alerts.arn]

  dimensions = {
    InstanceId = aws_instance.web.id
  }
}
```

## Getting Started Checklist

### Phase 1: Beginner
- [ ] Install Terraform/Ansible/Pulumi
- [ ] Set up cloud provider credentials
- [ ] Create a simple resource (EC2 instance/S3 bucket)
- [ ] Learn basic commands
- [ ] Understand state management

### Phase 2: Intermediate
- [ ] Create modular code
- [ ] Implement multiple environments
- [ ] Set up remote state storage
- [ ] Add security best practices
- [ ] Integrate with CI/CD

### Phase 3: Advanced
- [ ] Implement complex multi-cloud architectures
- [ ] Create custom providers/modules
- [ ] Set up disaster recovery
- [ ] Implement policy as code
- [ ] Optimize for cost and performance

### Phase 4: Expert
- [ ] Design enterprise-scale patterns
- [ ] Implement GitOps workflows
- [ ] Create platform teams and self-service
- [ ] Advanced security and compliance
- [ ] Performance tuning and optimization

## Additional Resources

### Official Documentation
- [Terraform Docs](https://www.terraform.io/docs)
- [Ansible Docs](https://docs.ansible.com)
- [Pulumi Docs](https://www.pulumi.com/docs)

### Community
- [Terraform Registry](https://registry.terraform.io)
- [Ansible Galaxy](https://galaxy.ansible.com)
- [Pulumi Registry](https://www.pulumi.com/registry/)

### Learning Platforms
- [HashiCorp Learn](https://learn.hashicorp.com/terraform)
- [Ansible Workshops](https://ansible.github.io/workshops/)
- [Pulumi Learn](https://www.pulumi.com/learn/)

This wiki provides a comprehensive foundation for Infrastructure as Code. Start with the basics, practice with examples, and gradually move to more complex patterns as you gain experience. Remember that IaC is not just about writing code—it's about creating reliable, maintainable, and scalable infrastructure patterns.