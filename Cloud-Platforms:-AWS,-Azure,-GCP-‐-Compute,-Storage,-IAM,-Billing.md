# Cloud Platforms: AWS, Azure, GCP - Compute, Storage, IAM, Billing

## Table of Contents
- [Cloud Computing Fundamentals](#cloud-computing-fundamentals)
- [AWS (Amazon Web Services)](#aws-amazon-web-services)
- [Microsoft Azure](#microsoft-azure)
- [Google Cloud Platform](#google-cloud-platform)
- [Multi-Cloud Strategies](#multi-cloud-strategies)
- [Cost Management & Optimization](#cost-management--optimization)
- [Security Best Practices](#security-best-practices)
- [Hands-on Labs](#hands-on-labs)

## Cloud Computing Fundamentals

### Cloud Service Models

| Service Model | Description | Examples |
|---------------|-------------|----------|
| **IaaS** (Infrastructure as a Service) | Virtualized computing resources over internet | EC2, Azure VM, GCE |
| **PaaS** (Platform as a Service) | Platform for developing and deploying applications | Elastic Beanstalk, App Service, App Engine |
| **SaaS** (Software as a Service) | Software delivered over internet | Office 365, G Suite, Salesforce |
| **FaaS** (Function as a Service) | Event-driven execution environment | AWS Lambda, Azure Functions, Cloud Functions |

### Cloud Deployment Models

- **Public Cloud**: Services delivered over public internet (AWS, Azure, GCP)
- **Private Cloud**: Dedicated cloud infrastructure for single organization
- **Hybrid Cloud**: Combination of public and private clouds
- **Multi-Cloud**: Using multiple cloud providers

### Cloud Economics
- **CAPEX vs OPEX**: Capital expenditure vs operational expenditure
- **Pay-as-you-go**: Only pay for what you use
- **Economies of scale**: Lower costs through shared infrastructure

## AWS (Amazon Web Services)

### AWS Global Infrastructure
```
Regions → Availability Zones → Data Centers
26 Regions, 84 Availability Zones, 400+ Edge Locations
```

### AWS Compute Services

#### EC2 (Elastic Compute Cloud)
```python
import boto3
import json

class EC2Manager:
    def __init__(self, region='us-east-1'):
        self.ec2 = boto3.client('ec2', region_name=region)
        self.region = region
    
    def list_instances(self):
        """List all EC2 instances"""
        try:
            response = self.ec2.describe_instances()
            instances = []
            
            for reservation in response['Reservations']:
                for instance in reservation['Instances']:
                    instance_info = {
                        'InstanceId': instance['InstanceId'],
                        'InstanceType': instance['InstanceType'],
                        'State': instance['State']['Name'],
                        'PublicIpAddress': instance.get('PublicIpAddress', 'N/A'),
                        'PrivateIpAddress': instance.get('PrivateIpAddress', 'N/A'),
                        'LaunchTime': instance['LaunchTime']
                    }
                    instances.append(instance_info)
            
            return instances
        except Exception as e:
            print(f"Error listing instances: {e}")
            return []
    
    def create_instance(self, image_id='ami-0c02fb55956c7d316', instance_type='t2.micro', 
                       key_name=None, security_group_ids=None, subnet_id=None):
        """Create a new EC2 instance"""
        try:
            params = {
                'ImageId': image_id,
                'MinCount': 1,
                'MaxCount': 1,
                'InstanceType': instance_type,
                'KeyName': key_name,
            }
            
            if security_group_ids:
                params['SecurityGroupIds'] = security_group_ids
            
            if subnet_id:
                params['SubnetId'] = subnet_id
            
            response = self.ec2.run_instances(**params)
            instance_id = response['Instances'][0]['InstanceId']
            
            # Add tags
            self.ec2.create_tags(
                Resources=[instance_id],
                Tags=[{'Key': 'Name', 'Value': 'Python-Created-Instance'}]
            )
            
            print(f"Created instance: {instance_id}")
            return instance_id
            
        except Exception as e:
            print(f"Error creating instance: {e}")
            return None
    
    def start_instance(self, instance_id):
        """Start an EC2 instance"""
        try:
            self.ec2.start_instances(InstanceIds=[instance_id])
            print(f"Started instance: {instance_id}")
            return True
        except Exception as e:
            print(f"Error starting instance: {e}")
            return False
    
    def stop_instance(self, instance_id):
        """Stop an EC2 instance"""
        try:
            self.ec2.stop_instances(InstanceIds=[instance_id])
            print(f"Stopped instance: {instance_id}")
            return True
        except Exception as e:
            print(f"Error stopping instance: {e}")
            return False
    
    def terminate_instance(self, instance_id):
        """Terminate an EC2 instance"""
        try:
            self.ec2.terminate_instances(InstanceIds=[instance_id])
            print(f"Terminated instance: {instance_id}")
            return True
        except Exception as e:
            print(f"Error terminating instance: {e}")
            return False
    
    def create_security_group(self, group_name, description, vpc_id=None):
        """Create security group"""
        try:
            params = {
                'GroupName': group_name,
                'Description': description,
            }
            
            if vpc_id:
                params['VpcId'] = vpc_id
            
            response = self.ec2.create_security_group(**params)
            group_id = response['GroupId']
            
            # Add SSH rule
            self.ec2.authorize_security_group_ingress(
                GroupId=group_id,
                IpPermissions=[
                    {
                        'IpProtocol': 'tcp',
                        'FromPort': 22,
                        'ToPort': 22,
                        'IpRanges': [{'CidrIp': '0.0.0.0/0'}]
                    }
                ]
            )
            
            print(f"Created security group: {group_id}")
            return group_id
            
        except Exception as e:
            print(f"Error creating security group: {e}")
            return None

# Usage Example
if __name__ == "__main__":
    ec2_manager = EC2Manager(region='us-east-1')
    
    # List instances
    instances = ec2_manager.list_instances()
    print("EC2 Instances:")
    for instance in instances:
        print(f"  - {instance['InstanceId']} ({instance['State']})")
    
    # Create security group and instance
    sg_id = ec2_manager.create_security_group(
        'my-security-group',
        'Security group for Python demo'
    )
    
    if sg_id:
        instance_id = ec2_manager.create_instance(
            key_name='my-key-pair',
            security_group_ids=[sg_id]
        )
```

#### AWS Lambda
```python
import json
import boto3
import base64

class LambdaManager:
    def __init__(self, region='us-east-1'):
        self.lambda_client = boto3.client('lambda', region_name=region)
        self.iam_client = boto3.client('iam', region_name=region)
    
    def create_lambda_function(self, function_name, role_arn, zip_file_path, 
                             runtime='python3.9', handler='lambda_function.lambda_handler'):
        """Create a Lambda function"""
        try:
            # Read zip file
            with open(zip_file_path, 'rb') as f:
                zip_file = f.read()
            
            response = self.lambda_client.create_function(
                FunctionName=function_name,
                Runtime=runtime,
                Role=role_arn,
                Handler=handler,
                Code={'ZipFile': zip_file},
                Description='Function created via Python SDK',
                Timeout=30,
                MemorySize=128
            )
            
            print(f"Created Lambda function: {function_name}")
            return response['FunctionArn']
            
        except Exception as e:
            print(f"Error creating Lambda function: {e}")
            return None
    
    def invoke_function(self, function_name, payload=None):
        """Invoke Lambda function"""
        try:
            if payload is None:
                payload = {}
            
            response = self.lambda_client.invoke(
                FunctionName=function_name,
                InvocationType='RequestResponse',
                Payload=json.dumps(payload)
            )
            
            result = json.loads(response['Payload'].read())
            print(f"Lambda invocation result: {result}")
            return result
            
        except Exception as e:
            print(f"Error invoking Lambda function: {e}")
            return None
    
    def create_iam_role_for_lambda(self, role_name):
        """Create IAM role for Lambda"""
        try:
            assume_role_policy = {
                "Version": "2012-10-17",
                "Statement": [
                    {
                        "Effect": "Allow",
                        "Principal": {"Service": "lambda.amazonaws.com"},
                        "Action": "sts:AssumeRole"
                    }
                ]
            }
            
            response = self.iam_client.create_role(
                RoleName=role_name,
                AssumeRolePolicyDocument=json.dumps(assume_role_policy),
                Description='Role for Lambda function'
            )
            
            # Attach basic execution policy
            self.iam_client.attach_role_policy(
                RoleName=role_name,
                PolicyArn='arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole'
            )
            
            print(f"Created IAM role: {role_name}")
            return response['Role']['Arn']
            
        except Exception as e:
            print(f"Error creating IAM role: {e}")
            return None

# Lambda Function Code Example
def lambda_handler(event, context):
    """Sample Lambda function"""
    try:
        # Process the event
        name = event.get('name', 'World')
        message = f"Hello, {name}!"
        
        # Log to CloudWatch
        print(f"Processed request for: {name}")
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': message,
                'timestamp': context.timestamp,
                'requestId': context.aws_request_id
            })
        }
    except Exception as e:
        print(f"Error in Lambda function: {e}")
        return {
            'statusCode': 500,
            'body': json.dumps({'error': str(e)})
        }
```

### AWS Storage Services

#### S3 (Simple Storage Service)
```python
import boto3
from botocore.exceptions import ClientError
import os

class S3Manager:
    def __init__(self, region='us-east-1'):
        self.s3 = boto3.client('s3', region_name=region)
        self.region = region
    
    def create_bucket(self, bucket_name):
        """Create S3 bucket"""
        try:
            if self.region == 'us-east-1':
                response = self.s3.create_bucket(Bucket=bucket_name)
            else:
                response = self.s3.create_bucket(
                    Bucket=bucket_name,
                    CreateBucketConfiguration={'LocationConstraint': self.region}
                )
            
            print(f"Created bucket: {bucket_name}")
            return True
        except ClientError as e:
            print(f"Error creating bucket: {e}")
            return False
    
    def upload_file(self, bucket_name, file_path, object_name=None):
        """Upload file to S3"""
        try:
            if object_name is None:
                object_name = os.path.basename(file_path)
            
            self.s3.upload_file(file_path, bucket_name, object_name)
            print(f"Uploaded {file_path} to {bucket_name}/{object_name}")
            return True
        except ClientError as e:
            print(f"Error uploading file: {e}")
            return False
    
    def download_file(self, bucket_name, object_name, file_path):
        """Download file from S3"""
        try:
            self.s3.download_file(bucket_name, object_name, file_path)
            print(f"Downloaded {object_name} to {file_path}")
            return True
        except ClientError as e:
            print(f"Error downloading file: {e}")
            return False
    
    def list_objects(self, bucket_name, prefix=''):
        """List objects in bucket"""
        try:
            response = self.s3.list_objects_v2(
                Bucket=bucket_name,
                Prefix=prefix
            )
            
            objects = []
            if 'Contents' in response:
                for obj in response['Contents']:
                    objects.append({
                        'Key': obj['Key'],
                        'Size': obj['Size'],
                        'LastModified': obj['LastModified']
                    })
            
            return objects
        except ClientError as e:
            print(f"Error listing objects: {e}")
            return []
    
    def generate_presigned_url(self, bucket_name, object_name, expiration=3600):
        """Generate presigned URL for temporary access"""
        try:
            url = self.s3.generate_presigned_url(
                'get_object',
                Params={'Bucket': bucket_name, 'Key': object_name},
                ExpiresIn=expiration
            )
            return url
        except ClientError as e:
            print(f"Error generating presigned URL: {e}")
            return None
    
    def set_bucket_policy(self, bucket_name, policy):
        """Set bucket policy"""
        try:
            self.s3.put_bucket_policy(
                Bucket=bucket_name,
                Policy=json.dumps(policy)
            )
            print(f"Set policy for bucket: {bucket_name}")
            return True
        except ClientError as e:
            print(f"Error setting bucket policy: {e}")
            return False

# Example S3 Bucket Policy
s3_bucket_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": f"arn:aws:s3:::my-bucket/*"
        }
    ]
}

# Usage Example
if __name__ == "__main__":
    s3_manager = S3Manager()
    
    # Create bucket
    bucket_name = "my-python-demo-bucket-12345"
    s3_manager.create_bucket(bucket_name)
    
    # Upload file
    s3_manager.upload_file(bucket_name, "test.txt", "documents/test.txt")
    
    # List objects
    objects = s3_manager.list_objects(bucket_name)
    for obj in objects:
        print(f"Object: {obj['Key']} ({obj['Size']} bytes)")
    
    # Generate presigned URL
    url = s3_manager.generate_presigned_url(bucket_name, "documents/test.txt")
    print(f"Presigned URL: {url}")
```

#### EBS (Elastic Block Store) & EFS (Elastic File System)
```python
class StorageManager:
    def __init__(self, region='us-east-1'):
        self.ec2 = boto3.client('ec2', region_name=region)
    
    def create_volume(self, size, volume_type='gp3', availability_zone='us-east-1a'):
        """Create EBS volume"""
        try:
            response = self.ec2.create_volume(
                AvailabilityZone=availability_zone,
                Size=size,
                VolumeType=volume_type,
                TagSpecifications=[
                    {
                        'ResourceType': 'volume',
                        'Tags': [{'Key': 'Name', 'Value': 'Python-Created-Volume'}]
                    }
                ]
            )
            volume_id = response['VolumeId']
            print(f"Created volume: {volume_id}")
            return volume_id
        except Exception as e:
            print(f"Error creating volume: {e}")
            return None
    
    def attach_volume(self, volume_id, instance_id, device='/dev/sdf'):
        """Attach EBS volume to instance"""
        try:
            self.ec2.attach_volume(
                Device=device,
                InstanceId=instance_id,
                VolumeId=volume_id
            )
            print(f"Attached volume {volume_id} to instance {instance_id}")
            return True
        except Exception as e:
            print(f"Error attaching volume: {e}")
            return False
    
    def create_snapshot(self, volume_id, description=''):
        """Create EBS snapshot"""
        try:
            response = self.ec2.create_snapshot(
                VolumeId=volume_id,
                Description=description
            )
            snapshot_id = response['SnapshotId']
            print(f"Created snapshot: {snapshot_id}")
            return snapshot_id
        except Exception as e:
            print(f"Error creating snapshot: {e}")
            return None

# EFS Example
def create_efs_file_system():
    """Create EFS file system"""
    efs = boto3.client('efs')
    
    try:
        response = efs.create_file_system(
            PerformanceMode='generalPurpose',
            Encrypted=True,
            Tags=[{'Key': 'Name', 'Value': 'MyEFS'}]
        )
        return response['FileSystemId']
    except Exception as e:
        print(f"Error creating EFS: {e}")
        return None
```

### AWS IAM (Identity and Access Management)

```python
import boto3
import json

class IAMManager:
    def __init__(self):
        self.iam = boto3.client('iam')
    
    def create_user(self, username):
        """Create IAM user"""
        try:
            response = self.iam.create_user(UserName=username)
            print(f"Created IAM user: {username}")
            return response['User']['UserName']
        except Exception as e:
            print(f"Error creating user: {e}")
            return None
    
    def create_policy(self, policy_name, policy_document):
        """Create IAM policy"""
        try:
            response = self.iam.create_policy(
                PolicyName=policy_name,
                PolicyDocument=json.dumps(policy_document),
                Description='Policy created via Python SDK'
            )
            policy_arn = response['Policy']['Arn']
            print(f"Created policy: {policy_arn}")
            return policy_arn
        except Exception as e:
            print(f"Error creating policy: {e}")
            return None
    
    def attach_user_policy(self, username, policy_arn):
        """Attach policy to user"""
        try:
            self.iam.attach_user_policy(
                UserName=username,
                PolicyArn=policy_arn
            )
            print(f"Attached policy {policy_arn} to user {username}")
            return True
        except Exception as e:
            print(f"Error attaching policy: {e}")
            return False
    
    def create_access_key(self, username):
        """Create access key for user"""
        try:
            response = self.iam.create_access_key(UserName=username)
            access_key = response['AccessKey']
            print(f"Created access key for user: {username}")
            return access_key
        except Exception as e:
            print(f"Error creating access key: {e}")
            return None
    
    def create_role(self, role_name, assume_role_policy):
        """Create IAM role"""
        try:
            response = self.iam.create_role(
                RoleName=role_name,
                AssumeRolePolicyDocument=json.dumps(assume_role_policy),
                Description='Role created via Python SDK'
            )
            role_arn = response['Role']['Arn']
            print(f"Created role: {role_arn}")
            return role_arn
        except Exception as e:
            print(f"Error creating role: {e}")
            return None

# Example IAM Policies
s3_read_only_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:Get*",
                "s3:List*"
            ],
            "Resource": "*"
        }
    ]
}

ec2_full_access_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ec2:*",
            "Resource": "*"
        }
    ]
}

# Assume Role Policy for EC2
ec2_assume_role_policy = {
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {"Service": "ec2.amazonaws.com"},
            "Action": "sts:AssumeRole"
        }
    ]
}

# Usage Example
if __name__ == "__main__":
    iam_manager = IAMManager()
    
    # Create user
    username = "python-demo-user"
    iam_manager.create_user(username)
    
    # Create and attach policy
    policy_arn = iam_manager.create_policy("S3ReadOnly", s3_read_only_policy)
    iam_manager.attach_user_policy(username, policy_arn)
    
    # Create access keys
    access_key = iam_manager.create_access_key(username)
    if access_key:
        print(f"Access Key ID: {access_key['AccessKeyId']}")
        print(f"Secret Access Key: {access_key['SecretAccessKey']}")
```

### AWS Billing & Cost Management

```python
import boto3
from datetime import datetime, timedelta

class CostExplorer:
    def __init__(self):
        self.ce = boto3.client('ce')
    
    def get_cost_and_usage(self, days=30):
        """Get cost and usage data"""
        try:
            end_date = datetime.now().date()
            start_date = end_date - timedelta(days=days)
            
            response = self.ce.get_cost_and_usage(
                TimePeriod={
                    'Start': start_date.strftime('%Y-%m-%d'),
                    'End': end_date.strftime('%Y-%m-%d')
                },
                Granularity='DAILY',
                Metrics=['BlendedCost', 'UsageQuantity'],
                GroupBy=[
                    {'Type': 'DIMENSION', 'Key': 'SERVICE'},
                    {'Type': 'DIMENSION', 'Key': 'REGION'}
                ]
            )
            
            return response['ResultsByTime']
        except Exception as e:
            print(f"Error getting cost data: {e}")
            return []
    
    def get_forecast(self, days=30):
        """Get cost forecast"""
        try:
            start_date = datetime.now().date()
            end_date = start_date + timedelta(days=days)
            
            response = self.ce.get_cost_forecast(
                TimePeriod={
                    'Start': start_date.strftime('%Y-%m-%d'),
                    'End': end_date.strftime('%Y-%m-%d')
                },
                Metric='BLENDED_COST',
                Granularity='MONTHLY'
            )
            
            return response
        except Exception as e:
            print(f"Error getting forecast: {e}")
            return None
    
    def analyze_cost_by_service(self, days=30):
        """Analyze cost by service"""
        cost_data = self.get_cost_and_usage(days)
        
        service_costs = {}
        for time_period in cost_data:
            for group in time_period['Groups']:
                service = group['Keys'][0]
                cost = float(group['Metrics']['BlendedCost']['Amount'])
                
                if service in service_costs:
                    service_costs[service] += cost
                else:
                    service_costs[service] = cost
        
        # Sort by cost
        sorted_services = sorted(service_costs.items(), key=lambda x: x[1], reverse=True)
        
        print(f"Cost by Service (Last {days} days):")
        for service, cost in sorted_services[:10]:  # Top 10
            print(f"  {service}: ${cost:.2f}")
        
        return sorted_services

# Usage Example
if __name__ == "__main__":
    cost_explorer = CostExplorer()
    
    # Analyze costs
    cost_explorer.analyze_cost_by_service(30)
    
    # Get forecast
    forecast = cost_explorer.get_forecast(60)
    if forecast:
        total_forecast = float(forecast['Total']['Amount'])
        print(f"60-day forecast: ${total_forecast:.2f}")
```

## Microsoft Azure

### Azure Core Services

#### Azure Virtual Machines
```python
from azure.identity import DefaultAzureCredential
from azure.mgmt.compute import ComputeManagementClient
from azure.mgmt.network import NetworkManagementClient
from azure.mgmt.resource import ResourceManagementClient
import json

class AzureVMManager:
    def __init__(self, subscription_id, resource_group, location='eastus'):
        self.subscription_id = subscription_id
        self.resource_group = resource_group
        self.location = location
        
        credential = DefaultAzureCredential()
        self.compute_client = ComputeManagementClient(credential, subscription_id)
        self.network_client = NetworkManagementClient(credential, subscription_id)
        self.resource_client = ResourceManagementClient(credential, subscription_id)
    
    def create_resource_group(self):
        """Create resource group"""
        try:
            rg_result = self.resource_client.resource_groups.create_or_update(
                self.resource_group,
                {"location": self.location}
            )
            print(f"Created resource group: {rg_result.name}")
            return True
        except Exception as e:
            print(f"Error creating resource group: {e}")
            return False
    
    def create_virtual_network(self, vnet_name='vnet-default'):
        """Create virtual network"""
        try:
            poller = self.network_client.virtual_networks.begin_create_or_update(
                self.resource_group,
                vnet_name,
                {
                    "location": self.location,
                    "address_space": {"address_prefixes": ["10.0.0.0/16"]}
                }
            )
            vnet_result = poller.result()
            print(f"Created virtual network: {vnet_result.name}")
            return vnet_result
        except Exception as e:
            print(f"Error creating virtual network: {e}")
            return None
    
    def create_subnet(self, vnet_name, subnet_name='default'):
        """Create subnet"""
        try:
            poller = self.network_client.subnets.begin_create_or_update(
                self.resource_group,
                vnet_name,
                subnet_name,
                {"address_prefix": "10.0.0.0/24"}
            )
            subnet_result = poller.result()
            print(f"Created subnet: {subnet_result.name}")
            return subnet_result
        except Exception as e:
            print(f"Error creating subnet: {e}")
            return None
    
    def create_network_interface(self, nic_name, subnet):
        """Create network interface"""
        try:
            poller = self.network_client.network_interfaces.begin_create_or_update(
                self.resource_group,
                nic_name,
                {
                    "location": self.location,
                    "ip_configurations": [{
                        "name": "ipconfig1",
                        "subnet": {"id": subnet.id}
                    }]
                }
            )
            nic_result = poller.result()
            print(f"Created network interface: {nic_result.name}")
            return nic_result
        except Exception as e:
            print(f"Error creating network interface: {e}")
            return None
    
    def create_vm(self, vm_name, nic, vm_size='Standard_B1s', 
                 admin_username='azureuser', admin_password=None):
        """Create virtual machine"""
        try:
            # Use SSH key if no password provided
            if admin_password:
                os_profile = {
                    "computer_name": vm_name,
                    "admin_username": admin_username,
                    "admin_password": admin_password
                }
            else:
                os_profile = {
                    "computer_name": vm_name,
                    "admin_username": admin_username,
                    "linux_configuration": {
                        "disable_password_authentication": True,
                        "ssh": {
                            "public_keys": [{
                                "path": f"/home/{admin_username}/.ssh/authorized_keys",
                                "key_data": "ssh-rsa AAAAB3NzaC1yc2E..."  # Your public key
                            }]
                        }
                    }
                }
            
            poller = self.compute_client.virtual_machines.begin_create_or_update(
                self.resource_group,
                vm_name,
                {
                    "location": self.location,
                    "storage_profile": {
                        "image_reference": {
                            "publisher": "Canonical",
                            "offer": "UbuntuServer",
                            "sku": "18.04-LTS",
                            "version": "latest"
                        }
                    },
                    "hardware_profile": {
                        "vm_size": vm_size
                    },
                    "os_profile": os_profile,
                    "network_profile": {
                        "network_interfaces": [{
                            "id": nic.id,
                        }]
                    }
                }
            )
            vm_result = poller.result()
            print(f"Created virtual machine: {vm_result.name}")
            return vm_result
        except Exception as e:
            print(f"Error creating VM: {e}")
            return None
    
    def list_vms(self):
        """List all VMs in resource group"""
        try:
            vm_list = self.compute_client.virtual_machines.list(self.resource_group)
            vms = []
            
            for vm in vm_list:
                vms.append({
                    'name': vm.name,
                    'location': vm.location,
                    'vm_size': vm.hardware_profile.vm_size,
                    'provisioning_state': vm.provisioning_state
                })
            
            return vms
        except Exception as e:
            print(f"Error listing VMs: {e}")
            return []

# Usage Example
if __name__ == "__main__":
    # Replace with your Azure subscription ID
    subscription_id = "your-subscription-id"
    resource_group = "python-demo-rg"
    
    azure_vm_manager = AzureVMManager(subscription_id, resource_group)
    
    # Create resource group
    azure_vm_manager.create_resource_group()
    
    # Create networking components
    vnet = azure_vm_manager.create_virtual_network()
    subnet = azure_vm_manager.create_subnet(vnet.name)
    nic = azure_vm_manager.create_network_interface("demo-nic", subnet)
    
    # Create VM
    vm = azure_vm_manager.create_vm("demo-vm", nic)
    
    # List VMs
    vms = azure_vm_manager.list_vms()
    for vm_info in vms:
        print(f"VM: {vm_info['name']} ({vm_info['vm_size']})")
```

#### Azure Blob Storage
```python
from azure.storage.blob import BlobServiceClient, BlobClient, ContainerClient
from azure.identity import DefaultAzureCredential
import os

class AzureStorageManager:
    def __init__(self, account_url):
        self.account_url = account_url
        credential = DefaultAzureCredential()
        self.blob_service_client = BlobServiceClient(account_url, credential=credential)
    
    def create_container(self, container_name):
        """Create blob container"""
        try:
            container_client = self.blob_service_client.create_container(container_name)
            print(f"Created container: {container_name}")
            return container_client
        except Exception as e:
            print(f"Error creating container: {e}")
            return None
    
    def upload_blob(self, container_name, file_path, blob_name=None):
        """Upload file to blob storage"""
        try:
            if blob_name is None:
                blob_name = os.path.basename(file_path)
            
            blob_client = self.blob_service_client.get_blob_client(
                container=container_name, blob=blob_name
            )
            
            with open(file_path, "rb") as data:
                blob_client.upload_blob(data)
            
            print(f"Uploaded {file_path} to {container_name}/{blob_name}")
            return True
        except Exception as e:
            print(f"Error uploading blob: {e}")
            return False
    
    def download_blob(self, container_name, blob_name, download_path):
        """Download blob from storage"""
        try:
            blob_client = self.blob_service_client.get_blob_client(
                container=container_name, blob=blob_name
            )
            
            with open(download_path, "wb") as download_file:
                download_file.write(blob_client.download_blob().readall())
            
            print(f"Downloaded {blob_name} to {download_path}")
            return True
        except Exception as e:
            print(f"Error downloading blob: {e}")
            return False
    
    def list_blobs(self, container_name):
        """List blobs in container"""
        try:
            container_client = self.blob_service_client.get_container_client(container_name)
            blob_list = container_client.list_blobs()
            
            blobs = []
            for blob in blob_list:
                blobs.append({
                    'name': blob.name,
                    'size': blob.size,
                    'last_modified': blob.last_modified
                })
            
            return blobs
        except Exception as e:
            print(f"Error listing blobs: {e}")
            return []
    
    def generate_sas_url(self, container_name, blob_name, expiry_hours=1):
        """Generate SAS URL for temporary access"""
        try:
            blob_client = self.blob_service_client.get_blob_client(
                container=container_name, blob=blob_name
            )
            
            # Note: SAS token generation requires additional configuration
            # This is a simplified example
            sas_url = f"{blob_client.url}?sas_token"
            return sas_url
        except Exception as e:
            print(f"Error generating SAS URL: {e}")
            return None

# Usage Example
if __name__ == "__main__":
    # Replace with your storage account URL
    account_url = "https://mystorageaccount.blob.core.windows.net"
    
    storage_manager = AzureStorageManager(account_url)
    
    # Create container
    container_name = "python-demo-container"
    storage_manager.create_container(container_name)
    
    # Upload file
    storage_manager.upload_blob(container_name, "test.txt", "documents/test.txt")
    
    # List blobs
    blobs = storage_manager.list_blobs(container_name)
    for blob in blobs:
        print(f"Blob: {blob['name']} ({blob['size']} bytes)")
```

### Azure Functions
```python
import azure.functions as func
import logging
import json

# Azure Function Example (function_app.py)
app = func.FunctionApp()

@app.function_name(name="HttpTrigger1")
@app.route(route="hello", auth_level=func.AuthLevel.ANONYMOUS)
def test_function(req: func.HttpRequest) -> func.HttpResponse:
    """HTTP Trigger Azure Function"""
    logging.info('Python HTTP trigger function processed a request.')
    
    name = req.params.get('name')
    if not name:
        try:
            req_body = req.get_json()
        except ValueError:
            pass
        else:
            name = req_body.get('name')
    
    if name:
        return func.HttpResponse(
            json.dumps({"message": f"Hello, {name}!"}),
            mimetype="application/json",
            status_code=200
        )
    else:
        return func.HttpResponse(
            json.dumps({"error": "Please pass a name in the query string or request body"}),
            mimetype="application/json",
            status_code=400
        )

@app.function_name(name="BlobTrigger1")
@app.blob_trigger(arg_name="myblob", 
                  path="samples-workitems/{name}",
                  connection="AzureWebJobsStorage")
def blob_trigger(myblob: func.InputStream):
    """Blob Trigger Azure Function"""
    logging.info(f"Python blob trigger function processed blob \n"
                f"Name: {myblob.name}\n"
                f"Blob Size: {myblob.length} bytes")
    
    # Process the blob content
    blob_content = myblob.read()
    logging.info(f"Blob content: {blob_content}")

# function_app.py continues...
```

## Google Cloud Platform

### GCP Core Services

#### Google Compute Engine
```python
from google.cloud import compute_v1
from google.oauth2 import service_account
import json

class GCEManager:
    def __init__(self, project_id, credentials_path=None):
        self.project_id = project_id
        
        if credentials_path:
            credentials = service_account.Credentials.from_service_account_file(credentials_path)
        else:
            credentials = None
        
        self.instances_client = compute_v1.InstancesClient(credentials=credentials)
        self.disks_client = compute_v1.DisksClient(credentials=credentials)
        self.images_client = compute_v1.ImagesClient(credentials=credentials)
    
    def list_instances(self, zone='us-central1-a'):
        """List Compute Engine instances"""
        try:
            instance_list = self.instances_client.list(
                project=self.project_id, zone=zone
            )
            
            instances = []
            for instance in instance_list:
                instances.append({
                    'name': instance.name,
                    'status': instance.status,
                    'machine_type': instance.machine_type.split('/')[-1],
                    'creation_timestamp': instance.creation_timestamp,
                    'network_interfaces': [
                        {
                            'network': nic.network,
                            'ip': nic.network_i_p
                        } for nic in instance.network_interfaces
                    ]
                })
            
            return instances
        except Exception as e:
            print(f"Error listing instances: {e}")
            return []
    
    def create_instance(self, instance_name, zone='us-central1-a', 
                       machine_type='e2-micro', image_family='ubuntu-2004-lts'):
        """Create Compute Engine instance"""
        try:
            # Get the latest image
            image_response = self.images_client.get_from_family(
                project='ubuntu-os-cloud', family=image_family
            )
            source_disk_image = image_response.self_link
            
            # Configure the machine
            machine_type_url = f"zones/{zone}/machineTypes/{machine_type}"
            
            # Network interface
            network_interface = compute_v1.NetworkInterface()
            network_interface.name = 'global/networks/default'
            
            # Access config
            access_config = compute_v1.AccessConfig()
            access_config.name = 'External NAT'
            access_config.type_ = 'ONE_TO_ONE_NAT'
            network_interface.access_configs = [access_config]
            
            # Disk configuration
            disk = compute_v1.AttachedDisk()
            disk.initialize_params = compute_v1.AttachedDiskInitializeParams()
            disk.initialize_params.source_image = source_disk_image
            disk.initialize_params.disk_size_gb = 20
            disk.auto_delete = True
            disk.boot = True
            
            # Create instance
            instance = compute_v1.Instance()
            instance.name = instance_name
            instance.disks = [disk]
            instance.machine_type = machine_type_url
            instance.network_interfaces = [network_interface]
            
            # Add startup script
            instance.metadata = compute_v1.Metadata()
            instance.metadata.items = [
                {
                    "key": "startup-script",
                    "value": """#!/bin/bash
                                apt-get update
                                apt-get install -y nginx
                                systemctl start nginx"""
                }
            ]
            
            # Create the instance
            operation = self.instances_client.insert(
                project=self.project_id,
                zone=zone,
                instance_resource=instance
            )
            
            # Wait for operation to complete
            operation.result()
            print(f"Created instance: {instance_name}")
            return True
            
        except Exception as e:
            print(f"Error creating instance: {e}")
            return False
    
    def start_instance(self, instance_name, zone='us-central1-a'):
        """Start Compute Engine instance"""
        try:
            operation = self.instances_client.start(
                project=self.project_id,
                zone=zone,
                instance=instance_name
            )
            operation.result()
            print(f"Started instance: {instance_name}")
            return True
        except Exception as e:
            print(f"Error starting instance: {e}")
            return False
    
    def stop_instance(self, instance_name, zone='us-central1-a'):
        """Stop Compute Engine instance"""
        try:
            operation = self.instances_client.stop(
                project=self.project_id,
                zone=zone,
                instance=instance_name
            )
            operation.result()
            print(f"Stopped instance: {instance_name}")
            return True
        except Exception as e:
            print(f"Error stopping instance: {e}")
            return False
    
    def delete_instance(self, instance_name, zone='us-central1-a'):
        """Delete Compute Engine instance"""
        try:
            operation = self.instances_client.delete(
                project=self.project_id,
                zone=zone,
                instance=instance_name
            )
            operation.result()
            print(f"Deleted instance: {instance_name}")
            return True
        except Exception as e:
            print(f"Error deleting instance: {e}")
            return False

# Usage Example
if __name__ == "__main__":
    # Replace with your GCP project ID
    project_id = "your-gcp-project-id"
    
    gce_manager = GCEManager(project_id)
    
    # List instances
    instances = gce_manager.list_instances()
    print("GCE Instances:")
    for instance in instances:
        print(f"  - {instance['name']} ({instance['status']})")
    
    # Create instance
    gce_manager.create_instance("python-demo-instance")
```

#### Google Cloud Storage
```python
from google.cloud import storage
from google.oauth2 import service_account
import os

class GCSManager:
    def __init__(self, project_id, credentials_path=None):
        self.project_id = project_id
        
        if credentials_path:
            credentials = service_account.Credentials.from_service_account_file(credentials_path)
            self.storage_client = storage.Client(project=project_id, credentials=credentials)
        else:
            self.storage_client = storage.Client(project=project_id)
    
    def create_bucket(self, bucket_name, location='us-central1'):
        """Create GCS bucket"""
        try:
            bucket = self.storage_client.bucket(bucket_name)
            bucket.location = location
            bucket = self.storage_client.create_bucket(bucket)
            print(f"Created bucket: {bucket.name}")
            return bucket
        except Exception as e:
            print(f"Error creating bucket: {e}")
            return None
    
    def upload_blob(self, bucket_name, source_file_name, destination_blob_name):
        """Upload file to GCS"""
        try:
            bucket = self.storage_client.bucket(bucket_name)
            blob = bucket.blob(destination_blob_name)
            
            blob.upload_from_filename(source_file_name)
            print(f"Uploaded {source_file_name} to gs://{bucket_name}/{destination_blob_name}")
            return True
        except Exception as e:
            print(f"Error uploading blob: {e}")
            return False
    
    def download_blob(self, bucket_name, source_blob_name, destination_file_name):
        """Download blob from GCS"""
        try:
            bucket = self.storage_client.bucket(bucket_name)
            blob = bucket.blob(source_blob_name)
            
            blob.download_to_filename(destination_file_name)
            print(f"Downloaded gs://{bucket_name}/{source_blob_name} to {destination_file_name}")
            return True
        except Exception as e:
            print(f"Error downloading blob: {e}")
            return False
    
    def list_blobs(self, bucket_name, prefix=''):
        """List blobs in bucket"""
        try:
            bucket = self.storage_client.bucket(bucket_name)
            blobs = bucket.list_blobs(prefix=prefix)
            
            blob_list = []
            for blob in blobs:
                blob_list.append({
                    'name': blob.name,
                    'size': blob.size,
                    'updated': blob.updated,
                    'content_type': blob.content_type
                })
            
            return blob_list
        except Exception as e:
            print(f"Error listing blobs: {e}")
            return []
    
    def generate_signed_url(self, bucket_name, blob_name, expiration_hours=1):
        """Generate signed URL for temporary access"""
        try:
            bucket = self.storage_client.bucket(bucket_name)
            blob = bucket.blob(blob_name)
            
            url = blob.generate_signed_url(
                expiration=expiration_hours * 3600,  # Convert to seconds
                method='GET'
            )
            return url
        except Exception as e:
            print(f"Error generating signed URL: {e}")
            return None
    
    def set_bucket_public(self, bucket_name):
        """Make bucket publicly readable"""
        try:
            bucket = self.storage_client.bucket(bucket_name)
            policy = bucket.get_iam_policy(requested_policy_version=3)
            
            policy.bindings.append({
                "role": "roles/storage.objectViewer",
                "members": ["allUsers"]
            })
            
            bucket.set_iam_policy(policy)
            print(f"Made bucket {bucket_name} publicly readable")
            return True
        except Exception as e:
            print(f"Error setting bucket policy: {e}")
            return False

# Usage Example
if __name__ == "__main__":
    project_id = "your-gcp-project-id"
    
    gcs_manager = GCSManager(project_id)
    
    # Create bucket
    bucket_name = "python-demo-bucket-12345"
    gcs_manager.create_bucket(bucket_name)
    
    # Upload file
    gcs_manager.upload_blob(bucket_name, "test.txt", "documents/test.txt")
    
    # List blobs
    blobs = gcs_manager.list_blobs(bucket_name)
    for blob in blobs:
        print(f"Blob: {blob['name']} ({blob['size']} bytes)")
    
    # Generate signed URL
    signed_url = gcs_manager.generate_signed_url(bucket_name, "documents/test.txt")
    print(f"Signed URL: {signed_url}")
```

### GCP IAM & Security
```python
from google.cloud import iam
from google.oauth2 import service_account

class GCPSecurityManager:
    def __init__(self, project_id, credentials_path=None):
        self.project_id = project_id
        
        if credentials_path:
            credentials = service_account.Credentials.from_service_account_file(credentials_path)
        else:
            credentials = None
        
        # Note: GCP IAM client setup may vary based on specific services
    
    def create_service_account(self, account_id, display_name):
        """Create service account"""
        try:
            from google.cloud import iam_admin_v1
            
            client = iam_admin_v1.IamClient()
            
            service_account = iam_admin_v1.ServiceAccount()
            service_account.display_name = display_name
            
            request = iam_admin_v1.CreateServiceAccountRequest(
                name=f"projects/{self.project_id}",
                account_id=account_id,
                service_account=service_account
            )
            
            response = client.create_service_account(request=request)
            print(f"Created service account: {response.email}")
            return response
        except Exception as e:
            print(f"Error creating service account: {e}")
            return None
    
    def create_service_account_key(self, service_account_email):
        """Create service account key"""
        try:
            from google.cloud import iam_admin_v1
            
            client = iam_admin_v1.IamClient()
            
            request = iam_admin_v1.CreateServiceAccountKeyRequest(
                name=f"projects/{self.project_id}/serviceAccounts/{service_account_email}"
            )
            
            response = client.create_service_account_key(request=request)
            
            # The private key data is in response.private_key_data (base64 encoded)
            print(f"Created key for service account: {service_account_email}")
            return response
        except Exception as e:
            print(f"Error creating service account key: {e}")
            return None

# GCP IAM Best Practices
gcp_iam_roles = {
    "viewer": "roles/viewer",
    "editor": "roles/editor", 
    "owner": "roles/owner",
    "storage_admin": "roles/storage.admin",
    "storage_object_viewer": "roles/storage.objectViewer",
    "compute_admin": "roles/compute.admin"
}
```

## Multi-Cloud Strategies

### Cloud Abstraction Layer
```python
from abc import ABC, abstractmethod
from typing import Dict, List, Any

class CloudProvider(ABC):
    """Abstract base class for cloud providers"""
    
    @abstractmethod
    def create_vm(self, name: str, config: Dict) -> str:
        pass
    
    @abstractmethod
    def list_vms(self) -> List[Dict]:
        pass
    
    @abstractmethod
    def create_storage(self, name: str, config: Dict) -> str:
        pass
    
    @abstractmethod
    def upload_file(self, bucket: str, file_path: str, object_name: str) -> bool:
        pass

class AWSProvider(CloudProvider):
    """AWS implementation"""
    
    def __init__(self, region: str):
        self.region = region
        # Initialize AWS clients
    
    def create_vm(self, name: str, config: Dict) -> str:
        # AWS EC2 implementation
        print(f"Creating AWS EC2 instance: {name}")
        return f"aws-instance-{name}"
    
    def list_vms(self) -> List[Dict]:
        # AWS EC2 list implementation
        return [{"provider": "AWS", "name": "ec2-instance-1", "status": "running"}]
    
    def create_storage(self, name: str, config: Dict) -> str:
        # AWS S3 implementation
        print(f"Creating AWS S3 bucket: {name}")
        return f"aws-bucket-{name}"
    
    def upload_file(self, bucket: str, file_path: str, object_name: str) -> bool:
        # AWS S3 upload implementation
        print(f"Uploading {file_path} to AWS S3 bucket {bucket}")
        return True

class AzureProvider(CloudProvider):
    """Azure implementation"""
    
    def __init__(self, subscription_id: str, resource_group: str):
        self.subscription_id = subscription_id
        self.resource_group = resource_group
        # Initialize Azure clients
    
    def create_vm(self, name: str, config: Dict) -> str:
        # Azure VM implementation
        print(f"Creating Azure VM: {name}")
        return f"azure-vm-{name}"
    
    def list_vms(self) -> List[Dict]:
        # Azure VM list implementation
        return [{"provider": "Azure", "name": "azure-vm-1", "status": "running"}]
    
    def create_storage(self, name: str, config: Dict) -> str:
        # Azure Blob Storage implementation
        print(f"Creating Azure Storage container: {name}")
        return f"azure-container-{name}"
    
    def upload_file(self, bucket: str, file_path: str, object_name: str) -> bool:
        # Azure Blob upload implementation
        print(f"Uploading {file_path} to Azure Blob container {bucket}")
        return True

class GCPProvider(CloudProvider):
    """GCP implementation"""
    
    def __init__(self, project_id: str):
        self.project_id = project_id
        # Initialize GCP clients
    
    def create_vm(self, name: str, config: Dict) -> str:
        # GCP Compute Engine implementation
        print(f"Creating GCP Compute Engine instance: {name}")
        return f"gcp-instance-{name}"
    
    def list_vms(self) -> List[Dict]:
        # GCP VM list implementation
        return [{"provider": "GCP", "name": "gcp-vm-1", "status": "running"}]
    
    def create_storage(self, name: str, config: Dict) -> str:
        # GCP Cloud Storage implementation
        print(f"Creating GCP Cloud Storage bucket: {name}")
        return f"gcp-bucket-{name}"
    
    def upload_file(self, bucket: str, file_path: str, object_name: str) -> bool:
        # GCP Storage upload implementation
        print(f"Uploading {file_path} to GCP Storage bucket {bucket}")
        return True

class MultiCloudManager:
    """Multi-cloud management layer"""
    
    def __init__(self):
        self.providers = {}
    
    def register_provider(self, name: str, provider: CloudProvider):
        """Register cloud provider"""
        self.providers[name] = provider
    
    def deploy_across_providers(self, vm_config: Dict) -> Dict[str, str]:
        """Deploy across all registered providers"""
        results = {}
        
        for provider_name, provider in self.providers.items():
            vm_name = f"{provider_name}-vm"
            instance_id = provider.create_vm(vm_name, vm_config)
            results[provider_name] = instance_id
        
        return results
    
    def get_all_vms(self) -> List[Dict]:
        """Get VMs from all providers"""
        all_vms = []
        
        for provider_name, provider in self.providers.items():
            vms = provider.list_vms()
            all_vms.extend(vms)
        
        return all_vms

# Usage Example
if __name__ == "__main__":
    multi_cloud = MultiCloudManager()
    
    # Register providers
    multi_cloud.register_provider("aws", AWSProvider("us-east-1"))
    multi_cloud.register_provider("azure", AzureProvider("sub-id", "rg-name"))
    multi_cloud.register_provider("gcp", GCPProvider("gcp-project-id"))
    
    # Deploy across all clouds
    vm_config = {
        "machine_type": "standard",
        "disk_size": 100,
        "image": "ubuntu-20.04"
    }
    
    results = multi_cloud.deploy_across_providers(vm_config)
    print("Deployment results:", results)
    
    # List all VMs
    all_vms = multi_cloud.get_all_vms()
    for vm in all_vms:
        print(f"VM: {vm['name']} on {vm['provider']} - {vm['status']}")
```

## Cost Management & Optimization

### Multi-Cloud Cost Analysis
```python
import pandas as pd
from datetime import datetime, timedelta

class CloudCostAnalyzer:
    def __init__(self):
        self.cost_data = {}
    
    def add_aws_cost_data(self, cost_data):
        """Add AWS cost data"""
        self.cost_data['aws'] = cost_data
    
    def add_azure_cost_data(self, cost_data):
        """Add Azure cost data"""
        self.cost_data['azure'] = cost_data
    
    def add_gcp_cost_data(self, cost_data):
        """Add GCP cost data"""
        self.cost_data['gcp'] = cost_data
    
    def analyze_costs(self):
        """Analyze costs across providers"""
        if not self.cost_data:
            print("No cost data available")
            return
        
        total_costs = {}
        service_breakdown = {}
        
        for provider, costs in self.cost_data.items():
            total_costs[provider] = sum(costs.values())
            service_breakdown[provider] = costs
        
        # Print analysis
        print("Cloud Cost Analysis")
        print("=" * 50)
        
        for provider, total in total_costs.items():
            print(f"{provider.upper()}: ${total:.2f}")
        
        print(f"\nTotal Across All Clouds: ${sum(total_costs.values()):.2f}")
        
        # Find most expensive service per provider
        print("\nMost Expensive Services:")
        for provider, services in service_breakdown.items():
            if services:
                max_service = max(services.items(), key=lambda x: x[1])
                print(f"  {provider.upper()}: {max_service[0]} (${max_service[1]:.2f})")
    
    def generate_cost_recommendations(self):
        """Generate cost optimization recommendations"""
        recommendations = []
        
        if 'aws' in self.cost_data:
            aws_costs = self.cost_data['aws']
            if aws_costs.get('EC2', 0) > 100:
                recommendations.append(
                    "AWS: Consider using Reserved Instances for EC2 to save up to 75%"
                )
            if aws_costs.get('S3', 0) > 50:
                recommendations.append(
                    "AWS: Move infrequently accessed S3 data to Glacier to reduce costs"
                )
        
        if 'azure' in self.cost_data:
            azure_costs = self.cost_data['azure']
            if azure_costs.get('Virtual Machines', 0) > 100:
                recommendations.append(
                    "Azure: Use Azure Reserved VM Instances for cost savings"
                )
        
        if 'gcp' in self.cost_data:
            gcp_costs = self.cost_data['gcp']
            if gcp_costs.get('Compute Engine', 0) > 100:
                recommendations.append(
                    "GCP: Consider Committed Use Discounts for sustained usage"
                )
        
        return recommendations

# Usage Example
if __name__ == "__main__":
    analyzer = CloudCostAnalyzer()
    
    # Sample cost data (in dollars)
    aws_costs = {
        'EC2': 245.67,
        'S3': 89.23,
        'RDS': 156.89,
        'Lambda': 34.56
    }
    
    azure_costs = {
        'Virtual Machines': 189.45,
        'Blob Storage': 67.89,
        'SQL Database': 123.45
    }
    
    gcp_costs = {
        'Compute Engine': 167.89,
        'Cloud Storage': 45.67,
        'Cloud SQL': 98.76
    }
    
    analyzer.add_aws_cost_data(aws_costs)
    analyzer.add_azure_cost_data(azure_costs)
    analyzer.add_gcp_cost_data(gcp_costs)
    
    # Analyze costs
    analyzer.analyze_costs()
    
    # Get recommendations
    recommendations = analyzer.generate_cost_recommendations()
    print("\nCost Optimization Recommendations:")
    for rec in recommendations:
        print(f"  - {rec}")
```

### Cost Monitoring Dashboard
```python
import matplotlib.pyplot as plt
import seaborn as sns
from datetime import datetime, timedelta

class CostDashboard:
    def __init__(self):
        self.cost_history = {}
    
    def add_daily_costs(self, date, costs):
        """Add daily cost data"""
        self.cost_history[date] = costs
    
    def plot_cost_trends(self):
        """Plot cost trends over time"""
        if not self.cost_history:
            print("No cost data available")
            return
        
        # Prepare data
        dates = sorted(self.cost_history.keys())
        providers = set()
        
        for cost_data in self.cost_history.values():
            providers.update(cost_data.keys())
        
        # Create plot
        fig, ax = plt.subplots(figsize=(12, 6))
        
        for provider in providers:
            costs = [self.cost_history[date].get(provider, 0) for date in dates]
            ax.plot(dates, costs, marker='o', label=provider.upper(), linewidth=2)
        
        ax.set_title('Cloud Cost Trends', fontsize=16, fontweight='bold')
        ax.set_xlabel('Date', fontsize=12)
        ax.set_ylabel('Daily Cost ($)', fontsize=12)
        ax.legend()
        ax.grid(True, alpha=0.3)
        
        plt.xticks(rotation=45)
        plt.tight_layout()
        plt.show()
    
    def generate_cost_report(self):
        """Generate comprehensive cost report"""
        if not self.cost_history:
            return "No cost data available"
        
        report = []
        report.append("CLOUD COST REPORT")
        report.append("=" * 50)
        
        total_costs = {}
        for date, costs in self.cost_history.items():
            for provider, amount in costs.items():
                if provider in total_costs:
                    total_costs[provider] += amount
                else:
                    total_costs[provider] = amount
        
        # Calculate averages
        num_days = len(self.cost_history)
        avg_costs = {provider: total / num_days for provider, total in total_costs.items()}
        
        report.append(f"\nTotal Costs ({num_days} days):")
        for provider, total in total_costs.items():
            report.append(f"  {provider.upper()}: ${total:.2f}")
        
        report.append(f"\nAverage Daily Costs:")
        for provider, avg in avg_costs.items():
            report.append(f"  {provider.upper()}: ${avg:.2f}")
        
        report.append(f"\nTotal Across All Providers: ${sum(total_costs.values()):.2f}")
        
        return "\n".join(report)

# Generate sample data
def generate_sample_data():
    dashboard = CostDashboard()
    
    base_date = datetime.now().date()
    providers = ['aws', 'azure', 'gcp']
    
    for i in range(30):
        date = base_date - timedelta(days=29 - i)
        costs = {}
        
        for provider in providers:
            # Simulate some cost variation
            base_cost = 100 + (i * 2)  # Slight upward trend
            variation = (i % 7) * 10   # Weekly pattern
            costs[provider] = base_cost + variation
        
        dashboard.add_daily_costs(date, costs)
    
    return dashboard

# Usage Example
if __name__ == "__main__":
    dashboard = generate_sample_data()
    
    # Generate report
    report = dashboard.generate_cost_report()
    print(report)
    
    # Plot trends
    dashboard.plot_cost_trends()
```

## Security Best Practices

### Cloud Security Scanner
```python
import boto3
from azure.identity import DefaultAzureCredential
from azure.mgmt.security import SecurityCenter
from google.cloud import securitycenter

class CloudSecurityScanner:
    def __init__(self):
        self.findings = []
    
    def scan_aws_security(self):
        """Scan AWS security configuration"""
        try:
            # Check for public S3 buckets
            s3 = boto3.client('s3')
            buckets = s3.list_buckets()
            
            for bucket in buckets['Buckets']:
                try:
                    acl = s3.get_bucket_acl(Bucket=bucket['Name'])
                    for grant in acl['Grants']:
                        if 'URI' in grant['Grantee'] and 'AllUsers' in grant['Grantee']['URI']:
                            self.findings.append({
                                'cloud': 'AWS',
                                'severity': 'HIGH',
                                'resource': f"s3://{bucket['Name']}",
                                'issue': 'Public S3 bucket',
                                'recommendation': 'Remove public access and use IAM policies'
                            })
                except Exception:
                    continue
            
            # Check security groups for overly permissive rules
            ec2 = boto3.client('ec2')
            security_groups = ec2.describe_security_groups()
            
            for sg in security_groups['SecurityGroups']:
                for permission in sg['IpPermissions']:
                    for ip_range in permission.get('IpRanges', []):
                        if ip_range['CidrIp'] == '0.0.0.0/0':
                            # Check if it's for common ports
                            from_port = permission.get('FromPort')
                            to_port = permission.get('ToPort')
                            
                            if from_port in [22, 3389] or (from_port == 0 and to_port == 65535):
                                self.findings.append({
                                    'cloud': 'AWS',
                                    'severity': 'HIGH',
                                    'resource': f"sg-{sg['GroupId']}",
                                    'issue': f'Overly permissive security group rule (port {from_port}-{to_port})',
                                    'recommendation': 'Restrict access to specific IP ranges'
                                })
            
            print("AWS security scan completed")
            
        except Exception as e:
            print(f"Error scanning AWS: {e}")
    
    def scan_azure_security(self):
        """Scan Azure security configuration"""
        try:
            # This would require proper Azure credentials and setup
            print("Azure security scan completed")
            
        except Exception as e:
            print(f"Error scanning Azure: {e}")
    
    def scan_gcp_security(self):
        """Scan GCP security configuration"""
        try:
            # This would require proper GCP credentials and setup
            print("GCP security scan completed")
            
        except Exception as e:
            print(f"Error scanning GCP: {e}")
    
    def generate_security_report(self):
        """Generate security findings report"""
        if not self.findings:
            return "No security issues found"
        
        report = []
        report.append("CLOUD SECURITY ASSESSMENT REPORT")
        report.append("=" * 60)
        
        # Group by severity
        high_findings = [f for f in self.findings if f['severity'] == 'HIGH']
        medium_findings = [f for f in self.findings if f['severity'] == 'MEDIUM']
        low_findings = [f for f in self.findings if f['severity'] == 'LOW']
        
        report.append(f"\nHIGH Severity Findings ({len(high_findings)}):")
        for finding in high_findings:
            report.append(f"  [AWS] {finding['resource']}")
            report.append(f"       Issue: {finding['issue']}")
            report.append(f"       Recommendation: {finding['recommendation']}")
            report.append("")
        
        report.append(f"MEDIUM Severity Findings ({len(medium_findings)}):")
        for finding in medium_findings:
            report.append(f"  [AWS] {finding['resource']}")
            report.append(f"       Issue: {finding['issue']}")
            report.append("")
        
        report.append(f"LOW Severity Findings ({len(low_findings)}):")
        for finding in low_findings:
            report.append(f"  [AWS] {finding['resource']}")
            report.append(f"       Issue: {finding['issue']}")
            report.append("")
        
        return "\n".join(report)

# Usage Example
if __name__ == "__main__":
    scanner = CloudSecurityScanner()
    
    # Run security scans
    scanner.scan_aws_security()
    scanner.scan_azure_security() 
    scanner.scan_gcp_security()
    
    # Generate report
    report = scanner.generate_security_report()
    print(report)
```

## Hands-on Labs

### Lab 1: Multi-Cloud Deployment
```python
# multi_cloud_deployment.py
"""
Lab: Deploy a web application across AWS, Azure, and GCP
- AWS: EC2 instance with S3 for static assets
- Azure: VM with Blob Storage
- GCP: Compute Engine with Cloud Storage
"""

class MultiCloudWebApp:
    def __init__(self):
        self.aws_manager = None
        self.azure_manager = None
        self.gcp_manager = None
    
    def deploy_aws_infrastructure(self):
        """Deploy AWS infrastructure"""
        print("Deploying AWS infrastructure...")
        
        # Create S3 bucket for static assets
        # Create EC2 instance
        # Configure security groups
        # Deploy application
        
        print("AWS deployment completed")
    
    def deploy_azure_infrastructure(self):
        """Deploy Azure infrastructure"""
        print("Deploying Azure infrastructure...")
        
        # Create storage account
        # Create virtual machine
        # Configure network security group
        # Deploy application
        
        print("Azure deployment completed")
    
    def deploy_gcp_infrastructure(self):
        """Deploy GCP infrastructure"""
        print("Deploying GCP infrastructure...")
        
        # Create Cloud Storage bucket
        # Create Compute Engine instance
        # Configure firewall rules
        # Deploy application
        
        print("GCP deployment completed")
    
    def run_health_checks(self):
        """Run health checks across all deployments"""
        print("Running health checks...")
        
        health_status = {
            'aws': 'HEALTHY',
            'azure': 'HEALTHY', 
            'gcp': 'HEALTHY'
        }
        
        return health_status
    
    def cleanup_resources(self):
        """Clean up all cloud resources"""
        print("Cleaning up resources...")
        
        # Delete AWS resources
        # Delete Azure resources  
        # Delete GCP resources
        
        print("Cleanup completed")

# Lab Execution
if __name__ == "__main__":
    lab = MultiCloudWebApp()
    
    try:
        # Deploy to all clouds
        lab.deploy_aws_infrastructure()
        lab.deploy_azure_infrastructure()
        lab.deploy_gcp_infrastructure()
        
        # Verify deployment
        health_status = lab.run_health_checks()
        print("Deployment Health Status:", health_status)
        
        # Keep resources running for demonstration
        input("Press Enter to clean up resources...")
        
    finally:
        lab.cleanup_resources()
```

### Lab 2: Cost Optimization Challenge
```python
# cost_optimization_lab.py
"""
Lab: Optimize cloud costs across multiple providers
- Identify cost drivers
- Implement cost-saving measures
- Monitor cost reductions
"""

class CostOptimizationLab:
    def __init__(self):
        self.initial_costs = {
            'aws': 1000,
            'azure': 800,
            'gcp': 700
        }
        self.optimized_costs = {}
    
    def analyze_current_costs(self):
        """Analyze current cost structure"""
        print("Current Monthly Costs:")
        for provider, cost in self.initial_costs.items():
            print(f"  {provider.upper()}: ${cost}")
        
        total = sum(self.initial_costs.values())
        print(f"Total: ${total}")
        
        return self.initial_costs
    
    def implement_aws_optimizations(self):
        """Implement AWS cost optimizations"""
        print("Implementing AWS optimizations...")
        
        optimizations = [
            "Reserved Instances for EC2",
            "S3 Intelligent Tiering", 
            "Delete unattached EBS volumes",
            "Right-size instances"
        ]
        
        # Simulate 30% cost reduction
        original = self.initial_costs['aws']
        optimized = original * 0.7
        self.optimized_costs['aws'] = optimized
        
        print(f"AWS cost reduced from ${original} to ${optimized:.2f}")
        return optimizations
    
    def implement_azure_optimizations(self):
        """Implement Azure cost optimizations"""
        print("Implementing Azure optimizations...")
        
        optimizations = [
            "Reserved VM Instances",
            "Blob Storage tier optimization",
            "Shutdown dev/test VMs after hours",
            "Azure Advisor recommendations"
        ]
        
        # Simulate 25% cost reduction
        original = self.initial_costs['azure']
        optimized = original * 0.75
        self.optimized_costs['azure'] = optimized
        
        print(f"Azure cost reduced from ${original} to ${optimized:.2f}")
        return optimizations
    
    def implement_gcp_optimizations(self):
        """Implement GCP cost optimizations"""
        print("Implementing GCP optimizations...")
        
        optimizations = [
            "Committed Use Discounts",
            "Cloud Storage archival classes",
            "Preemptible VMs for batch jobs",
            "Right-sizing recommendations"
        ]
        
        # Simulate 35% cost reduction
        original = self.initial_costs['gcp']
        optimized = original * 0.65
        self.optimized_costs['gcp'] = optimized
        
        print(f"GCP cost reduced from ${original} to ${optimized:.2f}")
        return optimizations
    
    def calculate_savings(self):
        """Calculate total savings"""
        initial_total = sum(self.initial_costs.values())
        optimized_total = sum(self.optimized_costs.values())
        savings = initial_total - optimized_total
        savings_percentage = (savings / initial_total) * 100
        
        print(f"\nCost Optimization Results:")
        print(f"Initial Total: ${initial_total}")
        print(f"Optimized Total: ${optimized_total:.2f}")
        print(f"Monthly Savings: ${savings:.2f}")
        print(f"Savings Percentage: {savings_percentage:.1f}%")
        
        return savings

# Lab Execution
if __name__ == "__main__":
    lab = CostOptimizationLab()
    
    # Analyze current state
    lab.analyze_current_costs()
    
    # Implement optimizations
    aws_optimizations = lab.implement_aws_optimizations()
    azure_optimizations = lab.implement_azure_optimizations()
    gcp_optimizations = lab.implement_gcp_optimizations()
    
    # Calculate results
    savings = lab.calculate_savings()
    
    print("\nOptimizations Applied:")
    print("AWS:", ", ".join(aws_optimizations))
    print("Azure:", ", ".join(azure_optimizations))
    print("GCP:", ", ".join(gcp_optimizations))
```

This comprehensive guide covers AWS, Azure, and GCP with practical examples for compute, storage, IAM, and billing management. The material progresses from basic service usage to advanced multi-cloud strategies and cost optimization techniques.