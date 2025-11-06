# Virtualization & Containers: VMware, VirtualBox, Docker, Container Orchestration

## Table of Contents
- [Introduction to Virtualization](#introduction-to-virtualization)
- [VMware](#vmware)
- [VirtualBox](#virtualbox)
- [Docker](#docker)
- [Container Orchestration](#container-orchestration)
- [Advanced Concepts](#advanced-concepts)
- [Practical Labs](#practical-labs)

## Introduction to Virtualization

### What is Virtualization?
Virtualization is the process of creating a virtual (rather than physical) version of something, including virtual computer hardware platforms, storage devices, and computer network resources.

**Key Benefits:**
- **Server Consolidation**: Run multiple VMs on single physical hardware
- **Isolation**: Separate environments for different applications
- **Disaster Recovery**: Easy backup and migration
- **Testing & Development**: Safe sandbox environments

### Types of Virtualization

| Type | Description | Examples |
|------|-------------|----------|
| **Full Virtualization** | Complete simulation of hardware | VMware, VirtualBox |
| **Para-virtualization** | Modified OS for better performance | Xen |
| **OS-level Virtualization** | Kernel-level isolation | Docker, LXC |
| **Hardware-assisted** | CPU extensions for virtualization | Intel VT-x, AMD-V |

### Virtualization Architecture
```
Application
Guest OS
Hypervisor (VMM)
Host OS
Hardware
```

## VMware

### VMware Products Overview

| Product | Type | Use Case |
|---------|------|----------|
| VMware vSphere | Enterprise | Data center virtualization |
| VMware Workstation | Desktop | Development & Testing |
| VMware Fusion | Mac | macOS virtualization |
| VMware ESXi | Bare-metal | Enterprise hypervisor |

### VMware Workstation Pro

#### Installation & Setup

```bash
# Download from VMware website
# Install on Windows/Linux

# Check if virtualization is enabled
grep -E '(vmx|svm)' /proc/cpuinfo  # Linux
systeminfo | findstr "Virtualization"  # Windows
```

#### Creating a Virtual Machine

**Using VMware GUI:**
1. File → New Virtual Machine
2. Choose configuration type (Typical/Custom)
3. Select installation media (ISO/physical disk)
4. Configure guest OS type
5. Set VM name and location
6. Specify disk capacity
7. Customize hardware (memory, CPU, network)

**Using VMX Configuration File:**
```vmx
#!/usr/bin/vmware
.encoding = "UTF-8"
config.version = "8"
virtualHW.version = "19"
numvcpus = "2"
memsize = "4096"
displayName = "Ubuntu-Server"
guestOS = "ubuntu-64"
ethernet0.present = "TRUE"
ethernet0.connectionType = "nat"
ethernet0.virtualDev = "e1000"
ethernet0.wakeOnPcktRcv = "FALSE"
ethernet0.addressType = "generated"
ide0:0.present = "TRUE"
ide0:0.fileName = "Ubuntu-Server.vmdk"
ide0:0.deviceType = "cdrom-image"
sound.present = "FALSE"
usb.present = "TRUE"
```

#### VMware Command Line Tools

**VMware VIX API Examples (Python):**
```python
import subprocess
import os

class VMwareManager:
    def __init__(self, vmrun_path="C:\\Program Files (x86)\\VMware\\VMware Workstation\\vmrun.exe"):
        self.vmrun_path = vmrun_path
    
    def list_vms(self):
        """List all registered VMs"""
        try:
            result = subprocess.run([self.vmrun_path, "list"], 
                                  capture_output=True, text=True, check=True)
            return result.stdout.split('\n')[1:]  # Skip header
        except subprocess.CalledProcessError as e:
            print(f"Error listing VMs: {e}")
            return []
    
    def start_vm(self, vm_path):
        """Start a VM"""
        try:
            subprocess.run([self.vmrun_path, "start", vm_path, "nogui"], check=True)
            print(f"Started VM: {vm_path}")
            return True
        except subprocess.CalledProcessError as e:
            print(f"Error starting VM: {e}")
            return False
    
    def stop_vm(self, vm_path):
        """Stop a VM"""
        try:
            subprocess.run([self.vmrun_path, "stop", vm_path], check=True)
            print(f"Stopped VM: {vm_path}")
            return True
        except subprocess.CalledProcessError as e:
            print(f"Error stopping VM: {e}")
            return False
    
    def take_snapshot(self, vm_path, snapshot_name):
        """Create VM snapshot"""
        try:
            subprocess.run([self.vmrun_path, "snapshot", vm_path, snapshot_name], check=True)
            print(f"Created snapshot: {snapshot_name}")
            return True
        except subprocess.CalledProcessError as e:
            print(f"Error creating snapshot: {e}")
            return False
    
    def revert_snapshot(self, vm_path, snapshot_name):
        """Revert to snapshot"""
        try:
            subprocess.run([self.vmrun_path, "revertToSnapshot", vm_path, snapshot_name], check=True)
            print(f"Reverted to snapshot: {snapshot_name}")
            return True
        except subprocess.CalledProcessError as e:
            print(f"Error reverting snapshot: {e}")
            return False
    
    def run_program_in_guest(self, vm_path, username, password, program_path):
        """Run program inside guest OS"""
        try:
            subprocess.run([
                self.vmrun_path, "-gu", username, "-gp", password,
                "runProgramInGuest", vm_path, program_path
            ], check=True)
            return True
        except subprocess.CalledProcessError as e:
            print(f"Error running program: {e}")
            return False

# Usage Example
if __name__ == "__main__":
    vm_manager = VMwareManager()
    
    # List all VMs
    vms = vm_manager.list_vms()
    print("Registered VMs:")
    for vm in vms:
        print(f"  - {vm}")
    
    # Start a specific VM
    if vms:
        vm_manager.start_vm(vms[0].strip())
```

### Advanced VMware Features

#### VMware vSphere PowerCLI (PowerShell)
```powershell
# Connect to vCenter Server
Connect-VIServer -Server "vcenter.example.com" -User "administrator@vsphere.local" -Password "password"

# Get all VMs
Get-VM

# Create new VM
New-VM -Name "WebServer01" -VMHost "esxi01.example.com" -Datastore "datastore1" -DiskGB 40 -MemoryGB 4 -NumCpu 2 -GuestId "ubuntu64Guest"

# Start VM
Start-VM -VM "WebServer01"

# Take snapshot
New-Snapshot -VM "WebServer01" -Name "BeforeUpdate" -Description "Snapshot before software update"

# Configure VM resources
Get-VM "WebServer01" | Set-VM -MemoryGB 8 -NumCpu 4 -Confirm:$false

# Export VM configuration
Get-VM "WebServer01" | Export-VM -Destination "D:\VMBackups\"

# Disconnect from server
Disconnect-VIServer -Server * -Confirm:$false
```

#### VMware Automation with Python
```python
from pyVim import connect
from pyVmomi import vim
import ssl

class vSphereAutomator:
    def __init__(self, host, user, password):
        self.host = host
        self.user = user
        self.password = password
        self.service_instance = None
    
    def connect(self):
        """Connect to vCenter/ESXi host"""
        try:
            # Disable SSL certificate verification (for lab environments)
            context = ssl.SSLContext(ssl.PROTOCOL_TLSv1)
            context.verify_mode = ssl.CERT_NONE
            
            self.service_instance = connect.SmartConnect(
                host=self.host,
                user=self.user,
                pwd=self.password,
                sslContext=context
            )
            print("Successfully connected to vSphere")
            return True
        except Exception as e:
            print(f"Connection failed: {e}")
            return False
    
    def get_all_vms(self):
        """Get all VMs from inventory"""
        if not self.service_instance:
            print("Not connected to vSphere")
            return []
        
        content = self.service_instance.RetrieveContent()
        container = content.viewManager.CreateContainerView(
            content.rootFolder, [vim.VirtualMachine], True
        )
        vms = container.view
        container.Destroy()
        
        return vms
    
    def get_vm_info(self, vm_name):
        """Get detailed information about a VM"""
        vms = self.get_all_vms()
        for vm in vms:
            if vm.name == vm_name:
                print(f"VM Name: {vm.name}")
                print(f"Power State: {vm.runtime.powerState}")
                print(f"Guest OS: {vm.config.guestFullName}")
                print(f"CPU: {vm.config.hardware.numCPU}")
                print(f"Memory: {vm.config.hardware.memoryMB} MB")
                print(f"IP Address: {vm.guest.ipAddress}")
                return vm
        return None
    
    def create_vm_snapshot(self, vm_name, snapshot_name, description=""):
        """Create snapshot for VM"""
        vm = self.get_vm_info(vm_name)
        if vm:
            try:
                task = vm.CreateSnapshot_Task(
                    name=snapshot_name,
                    description=description,
                    memory=True,  # Include memory state
                    quiesce=False  # Don't quiesce filesystem
                )
                print(f"Creating snapshot: {snapshot_name}")
                return task
            except Exception as e:
                print(f"Error creating snapshot: {e}")
                return None
    
    def power_on_vm(self, vm_name):
        """Power on VM"""
        vm = self.get_vm_info(vm_name)
        if vm and vm.runtime.powerState != "poweredOn":
            try:
                task = vm.PowerOnVM_Task()
                print(f"Powering on VM: {vm_name}")
                return task
            except Exception as e:
                print(f"Error powering on VM: {e}")
                return None
    
    def disconnect(self):
        """Disconnect from vSphere"""
        if self.service_instance:
            connect.Disconnect(self.service_instance)
            print("Disconnected from vSphere")

# Usage Example
if __name__ == "__main__":
    # Replace with your vSphere details
    automator = vSphereAutomator(
        host="vcenter.example.com",
        user="administrator@vsphere.local",
        password="password"
    )
    
    if automator.connect():
        # Get all VMs
        vms = automator.get_all_vms()
        print(f"Found {len(vms)} VMs")
        
        for vm in vms[:3]:  # Show first 3 VMs
            print(f"- {vm.name} ({vm.runtime.powerState})")
        
        # Get detailed info for a specific VM
        automator.get_vm_info("TestVM")
        
        # Create snapshot
        automator.create_vm_snapshot("TestVM", "Automated_Snapshot", "Created via Python script")
        
        automator.disconnect()
```

## VirtualBox

### Installation & Basic Commands

#### Installation
```bash
# Ubuntu/Debian
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
echo "deb [arch=amd64] https://download.virtualbox.org/virtualbox/debian $(lsb_release -cs) contrib" | sudo tee /etc/apt/sources.list.d/virtualbox.list
sudo apt update
sudo apt install virtualbox-6.1

# Windows - Download from virtualbox.org
# macOS - Download from virtualbox.org
```

#### VirtualBox Command Line Interface (VBoxManage)

```bash
# List all VMs
VBoxManage list vms

# List running VMs
VBoxManage list runningvms

# Create a new VM
VBoxManage createvm --name "Ubuntu-Server" --ostype "Ubuntu_64" --register

# Configure VM
VBoxManage modifyvm "Ubuntu-Server" --memory 2048 --cpus 2 --acpi on --boot1 dvd --nic1 nat

# Create virtual disk
VBoxManage createhd --filename "Ubuntu-Server.vdi" --size 20480

# Add storage controller
VBoxManage storagectl "Ubuntu-Server" --name "SATA Controller" --add sata --controller IntelAHCI

# Attach disk
VBoxManage storageattach "Ubuntu-Server" --storagectl "SATA Controller" --port 0 --device 0 --type hdd --medium "Ubuntu-Server.vdi"

# Attach ISO
VBoxManage storageattach "Ubuntu-Server" --storagectl "SATA Controller" --port 1 --device 0 --type dvddrive --medium ubuntu-20.04.iso

# Start VM
VBoxManage startvm "Ubuntu-Server" --type headless

# Take snapshot
VBoxManage snapshot "Ubuntu-Server" take "Initial_Setup" --description "Fresh installation"

# Restore snapshot
VBoxManage snapshot "Ubuntu-Server" restore "Initial_Setup"

# Export VM
VBoxManage export "Ubuntu-Server" --output "Ubuntu-Server.ova"

# Import VM
VBoxManage import "Ubuntu-Server.ova"
```

### Python VirtualBox Automation

```python
import subprocess
import json
import os

class VirtualBoxManager:
    def __init__(self, vboxmanage_path="VBoxManage"):
        self.vboxmanage = vboxmanage_path
    
    def run_command(self, command):
        """Execute VBoxManage command"""
        try:
            result = subprocess.run(
                [self.vboxmanage] + command,
                capture_output=True,
                text=True,
                check=True
            )
            return result.stdout.strip()
        except subprocess.CalledProcessError as e:
            print(f"Command failed: {e}")
            return None
    
    def list_vms(self, detailed=False):
        """List all virtual machines"""
        if detailed:
            output = self.run_command(["list", "vms", "--long"])
        else:
            output = self.run_command(["list", "vms"])
        return output
    
    def create_vm(self, name, ostype="Ubuntu_64", memory=2048, cpus=2):
        """Create a new virtual machine"""
        commands = [
            ["createvm", "--name", name, "--ostype", ostype, "--register"],
            ["modifyvm", name, "--memory", str(memory)],
            ["modifyvm", name, "--cpus", str(cpus)],
            ["modifyvm", name, "--nic1", "nat"],
            ["modifyvm", name, "--audio", "none"],
        ]
        
        for cmd in commands:
            self.run_command(cmd)
        
        print(f"Created VM: {name}")
        return True
    
    def create_disk(self, vm_name, size_mb=20480, disk_format="VDI"):
        """Create and attach virtual disk"""
        disk_file = f"{vm_name}.{disk_format.lower()}"
        
        # Create disk
        self.run_command([
            "createhd", "--filename", disk_file,
            "--size", str(size_mb), "--format", disk_format
        ])
        
        # Add storage controller
        self.run_command([
            "storagectl", vm_name, "--name", "SATA Controller",
            "--add", "sata", "--controller", "IntelAHCI"
        ])
        
        # Attach disk
        self.run_command([
            "storageattach", vm_name, "--storagectl", "SATA Controller",
            "--port", "0", "--device", "0", "--type", "hdd",
            "--medium", disk_file
        ])
        
        print(f"Created and attached disk: {disk_file}")
        return disk_file
    
    def attach_iso(self, vm_name, iso_path, port=1):
        """Attach ISO to VM"""
        self.run_command([
            "storageattach", vm_name, "--storagectl", "SATA Controller",
            "--port", str(port), "--device", "0", "--type", "dvddrive",
            "--medium", iso_path
        ])
        print(f"Attached ISO: {iso_path}")
    
    def start_vm(self, vm_name, headless=True):
        """Start virtual machine"""
        mode = "--type" if headless else ""
        mode_type = "headless" if headless else "gui"
        
        self.run_command(["startvm", vm_name, mode, mode_type])
        print(f"Started VM: {vm_name} ({mode_type})")
    
    def stop_vm(self, vm_name, method="acpipowerbutton"):
        """Stop virtual machine"""
        methods = {
            "poweroff": "poweroff",
            "acpipowerbutton": "acpipowerbutton",
            "savestate": "savestate"
        }
        
        if method in methods:
            self.run_command(["controlvm", vm_name, methods[method]])
            print(f"Stopped VM: {vm_name} (method: {method})")
        else:
            print(f"Unknown stop method: {method}")
    
    def take_snapshot(self, vm_name, snapshot_name, description=""):
        """Take VM snapshot"""
        cmd = ["snapshot", vm_name, "take", snapshot_name]
        if description:
            cmd.extend(["--description", description])
        
        self.run_command(cmd)
        print(f"Created snapshot: {snapshot_name}")
    
    def get_vm_info(self, vm_name):
        """Get detailed VM information"""
        info = self.run_command(["showvminfo", vm_name, "--machinereadable"])
        if info:
            config = {}
            for line in info.split('\n'):
                if '=' in line:
                    key, value = line.split('=', 1)
                    config[key] = value.strip('"')
            return config
        return {}
    
    def set_network_adapter(self, vm_name, adapter_number=1, network_type="nat"):
        """Configure VM network adapter"""
        self.run_command([
            "modifyvm", vm_name,
            f"--nic{adapter_number}", network_type
        ])
        print(f"Set nic{adapter_number} to {network_type}")

# Usage Example
if __name__ == "__main__":
    vbox = VirtualBoxManager()
    
    # List all VMs
    print("Virtual Machines:")
    print(vbox.list_vms())
    
    # Create a new VM
    vm_name = "TestUbuntuVM"
    vbox.create_vm(vm_name, memory=4096, cpus=2)
    vbox.create_disk(vm_name, size_mb=25600)
    
    # Configure network
    vbox.set_network_adapter(vm_name, 1, "nat")
    vbox.set_network_adapter(vm_name, 2, "hostonly")
    
    # Take initial snapshot
    vbox.take_snapshot(vm_name, "Initial_State", "Fresh VM creation")
    
    # Get VM info
    info = vbox.get_vm_info(vm_name)
    print(f"VM Configuration: {info.get('memory', 'N/A')}MB RAM, {info.get('cpus', 'N/A')} CPUs")
```

### Advanced VirtualBox Configuration

#### VirtualBox XML Configuration
```xml
<!-- VirtualBox .vbox file example -->
<VirtualBox xmlns="http://www.virtualbox.org/">
  <Machine uuid="{12345678-1234-1234-1234-123456789abc}" name="Ubuntu-Server" OSType="Ubuntu_64">
    <Hardware>
      <CPU count="2">
        <PAE enabled="true"/>
        <LongMode enabled="true"/>
      </CPU>
      <Memory RAMSize="4096"/>
      <StorageControllers>
        <StorageController name="SATA Controller" type="AHCI" PortCount="2">
          <AttachedDevice type="HardDisk" port="0" device="0">
            <Image uuid="{abcdef12-3456-7890-abcd-ef1234567890}"/>
          </AttachedDevice>
          <AttachedDevice type="DVD" port="1" device="0">
            <Image uuid="{98765432-1234-5678-90ab-cdef12345678}"/>
          </AttachedDevice>
        </StorageController>
      </StorageControllers>
      <Network>
        <Adapter slot="0" enabled="true" type="82540EM">
          <NAT>
            <DNS pass-domain="true"/>
            <Alias logging="false" proxy-only="false" use-same-ports="false"/>
          </NAT>
        </Adapter>
      </Network>
    </Hardware>
  </Machine>
</VirtualBox>
```

#### VirtualBox Guest Additions Automation
```bash
# Install Guest Additions on Linux guest
sudo apt update
sudo apt install -y build-essential dkms linux-headers-$(uname -r)

# Mount Guest Additions ISO
sudo mount /dev/cdrom /mnt
sudo /mnt/VBoxLinuxAdditions.run
sudo reboot

# Verify installation
lsmod | grep vbox
```

## Docker

### Docker Architecture
```
Docker Client → Docker Daemon
              ↓
Containers ← Images ← Registry
```

### Installation & Setup

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install docker.io
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER

# Windows/macOS - Download Docker Desktop from docker.com

# Verify installation
docker --version
docker info
```

### Basic Docker Commands

```bash
# Image Management
docker pull ubuntu:20.04
docker images
docker rmi <image_id>
docker build -t myapp:latest .

# Container Management
docker run -it ubuntu:20.04 /bin/bash
docker ps
docker ps -a
docker stop <container_id>
docker rm <container_id>
docker start <container_id>
docker exec -it <container_id> /bin/bash

# System Management
docker system df
docker system prune
docker logs <container_id>
```

### Dockerfile Deep Dive

#### Basic Dockerfile Example
```dockerfile
# Multi-stage build example
FROM python:3.9-slim as builder

# Set working directory
WORKDIR /app

# Copy requirements and install dependencies
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Second stage: runtime
FROM python:3.9-slim

# Set environment variables
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PORT=8000

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

# Install runtime dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Copy from builder stage
COPY --from=builder /root/.local /home/appuser/.local
COPY . .

# Set proper permissions
RUN chown -R appuser:appuser /app
USER appuser

# Expose port
EXPOSE 8000

# Health check
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Run application
CMD ["python", "app.py"]
```

#### Advanced Dockerfile Examples

**Node.js Application:**
```dockerfile
FROM node:16-alpine as development

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production stage
FROM node:16-alpine as production

WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

# Copy built application
COPY --from=development --chown=nextjs:nodejs /app/.next ./.next
COPY --from=development /app/node_modules ./node_modules
COPY --from=development /app/package.json ./package.json
COPY --from=development /app/public ./public

USER nextjs

EXPOSE 3000

ENV NODE_ENV production

CMD ["npm", "start"]
```

**Multi-service Dockerfile:**
```dockerfile
# Frontend build
FROM node:16 as frontend-builder
WORKDIR /frontend
COPY frontend/package.json frontend/package-lock.json ./
RUN npm ci
COPY frontend/ .
RUN npm run build

# Backend build
FROM golang:1.17 as backend-builder
WORKDIR /backend
COPY backend/go.mod backend/go.sum ./
RUN go mod download
COPY backend/ .
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Final image
FROM alpine:latest
RUN apk --no-cache add ca-certificates

WORKDIR /root/

# Copy backend binary
COPY --from=backend-builder /backend/main .

# Copy frontend build
COPY --from=frontend-builder /frontend/dist ./static

EXPOSE 8080

CMD ["./main"]
```

### Docker Compose

#### docker-compose.yml Examples

**Basic Web Stack:**
```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    volumes:
      - ./app:/app
    networks:
      - app-network

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app-network

  redis:
    image: redis:6-alpine
    volumes:
      - redis_data:/data
    networks:
      - app-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - web
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

**Multi-environment Docker Compose:**

**docker-compose.base.yml:**
```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    environment:
      - APP_ENV=production
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  database:
    image: postgres:13
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=secret
```

**docker-compose.dev.yml:**
```yaml
version: '3.8'

services:
  app:
    extends:
      file: docker-compose.base.yml
      service: app
    environment:
      - APP_ENV=development
      - DEBUG=true
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    command: npm run dev

  database:
    extends:
      file: docker-compose.base.yml
      service: database
    ports:
      - "5432:5432"
    volumes:
      - dev_db_data:/var/lib/postgresql/data

volumes:
  dev_db_data:
```

**docker-compose.prod.yml:**
```yaml
version: '3.8'

services:
  app:
    extends:
      file: docker-compose.base.yml
      service: app
    environment:
      - APP_ENV=production
      - NODE_ENV=production
    ports:
      - "80:3000"
    deploy:
      replicas: 3
      restart_policy:
        condition: on-failure

  database:
    extends:
      file: docker-compose.base.yml
      service: database
    volumes:
      - prod_db_data:/var/lib/postgresql/data
    deploy:
      placement:
        constraints:
          - node.role == manager

volumes:
  prod_db_data:
```

### Docker Security Best Practices

#### Security Hardened Dockerfile
```dockerfile
FROM alpine:3.14

# Security settings
RUN apk add --no-cache \
    --repository http://dl-cdn.alpinelinux.org/alpine/edge/main \
    --repository http://dl-cdn.alpinelinux.org/alpine/edge/community \
    nodejs=16.13.1-r0 npm=8.1.3-r0

# Create non-root user with specific UID/GID
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup

# Set security context
RUN chown -R appuser:appgroup /app && \
    chmod -R 755 /app && \
    chmod -R 700 /app/config

# Remove unnecessary packages
RUN apk del curl wget && \
    rm -rf /var/cache/apk/*

# Use secure directory
WORKDIR /app

# Copy application as non-root user
COPY --chown=appuser:appgroup . .

# Security enhancements
RUN find /app -type f -name "*.sh" -exec chmod -x {} \; && \
    find /app -type d -name "__pycache__" -exec rm -rf {} + && \
    find /app -type f -name "*.pyc" -delete

USER appuser

# Health check with security considerations
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD node healthcheck.js

EXPOSE 3000

CMD ["node", "server.js"]
```

#### Docker Security Scanning
```bash
# Scan image for vulnerabilities
docker scan myapp:latest

# Use Docker Content Trust
export DOCKER_CONTENT_TRUST=1

# Security audit with Trivy
docker run --rm aquasec/trivy image myapp:latest

# Check container security
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
    goodwithtech/dockle myapp:latest
```

## Container Orchestration

### Kubernetes Fundamentals

#### Kubernetes Architecture
```
Control Plane:
- API Server
- etcd
- Scheduler
- Controller Manager

Worker Nodes:
- Kubelet
- Kube Proxy
- Container Runtime

Add-ons:
- DNS
- Dashboard
- Ingress
```

#### Basic Kubernetes Objects

**Pod:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
  labels:
    app: web
    tier: frontend
spec:
  containers:
  - name: web-container
    image: nginx:1.21
    ports:
    - containerPort: 80
    env:
    - name: ENVIRONMENT
      value: "production"
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
```

**Deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
```

### Advanced Kubernetes Configurations

#### StatefulSet for Stateful Applications
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql-statefulset
spec:
  serviceName: mysql-service
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: root-password
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-data
          mountPath: /var/lib/mysql
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1"
  volumeClaimTemplates:
  - metadata:
      name: mysql-data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "fast-ssd"
      resources:
        requests:
          storage: 20Gi
---
apiVersion: v1
kind: Service
metadata:
  name: mysql-service
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
  - port: 3306
```

#### Horizontal Pod Autoscaler
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
```

### Docker Swarm

#### Swarm Cluster Setup
```bash
# Initialize Swarm
docker swarm init --advertise-addr <MANAGER_IP>

# Join worker nodes
docker swarm join --token <WORKER_TOKEN> <MANAGER_IP>:2377

# Deploy stack
docker stack deploy -c docker-compose.yml myapp

# Service management
docker service ls
docker service scale myapp_web=5
docker service update --image myapp:2.0 myapp_web
```

#### Docker Swarm Compose File
```yaml
version: '3.8'

services:
  web:
    image: myapp:latest
    deploy:
      replicas: 6
      update_config:
        parallelism: 2
        delay: 10s
        order: start-first
      rollback_config:
        parallelism: 1
        delay: 5s
        order: stop-first
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
        window: 120s
      placement:
        constraints:
          - node.role == worker
        preferences:
          - spread: node.labels.zone
      resources:
        limits:
          cpus: '0.50'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
    networks:
      - webnet

  visualizer:
    image: dockersamples/visualizer:latest
    ports:
      - "8080:8080"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
    deploy:
      placement:
        constraints:
          - node.role == manager

  redis:
    image: redis:alpine
    volumes:
      - redis-data:/data
    deploy:
      placement:
        constraints:
          - node.labels.redis == true
    networks:
      - webnet

volumes:
  redis-data:

networks:
  webnet:
```

## Advanced Concepts

### Infrastructure as Code

#### Terraform for Docker
```hcl
# main.tf
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 2.0"
    }
  }
}

provider "docker" {
  host = "unix:///var/run/docker.sock"
}

# Create a network
resource "docker_network" "private_network" {
  name   = "my_network"
  driver = "bridge"
}

# Create a volume
resource "docker_volume" "app_volume" {
  name = "app_data"
}

# Create an image
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = false
}

# Create a container
resource "docker_container" "nginx" {
  name  = "webserver"
  image = docker_image.nginx.latest

  ports {
    internal = 80
    external = 8080
  }

  volumes {
    volume_name    = docker_volume.app_volume.name
    container_path = "/usr/share/nginx/html"
  }

  networks_advanced {
    name = docker_network.private_network.name
  }

  env = [
    "NGINX_HOST=foobar.com",
    "NGINX_PORT=80"
  ]
}

output "container_id" {
  value = docker_container.nginx.id
}

output "ip_address" {
  value = docker_container.nginx.ip_address
}
```

#### Ansible for Docker Management
```yaml
# docker-setup.yml
---
- name: Configure Docker host
  hosts: docker_servers
  become: yes
  vars:
    docker_users:
      - user1
      - user2
  
  tasks:
    - name: Install Docker dependencies
      apt:
        name:
          - apt-transport-https
          - ca-certificates
          - curl
          - gnupg
          - lsb-release
        state: present
        update_cache: yes

    - name: Add Docker GPG key
      apt_key:
        url: https://download.docker.com/linux/ubuntu/gpg
        state: present

    - name: Add Docker repository
      apt_repository:
        repo: "deb [arch=amd64] https://download.docker.com/linux/ubuntu {{ ansible_distribution_release }} stable"
        state: present

    - name: Install Docker
      apt:
        name:
          - docker-ce
          - docker-ce-cli
          - containerd.io
        state: present
        update_cache: yes

    - name: Add users to docker group
      user:
        name: "{{ item }}"
        groups: docker
        append: yes
      loop: "{{ docker_users }}"

    - name: Start and enable Docker service
      systemd:
        name: docker
        state: started
        enabled: yes

    - name: Deploy Docker Compose
      get_url:
        url: https://github.com/docker/compose/releases/download/1.29.2/docker-compose-Linux-x86_64
        dest: /usr/local/bin/docker-compose
        mode: '0755'

- name: Deploy application stack
  hosts: docker_servers
  tasks:
    - name: Create application directory
      file:
        path: /opt/myapp
        state: directory
        mode: '0755'

    - name: Copy Docker Compose file
      template:
        src: docker-compose.yml.j2
        dest: /opt/myapp/docker-compose.yml

    - name: Deploy stack
      community.docker.docker_compose:
        project_src: /opt/myapp
        state: present

    - name: Ensure containers are running
      community.docker.docker_container_info:
        name: "{{ item }}"
      loop:
        - myapp_web_1
        - myapp_db_1
      register: container_status
```

### Monitoring & Logging

#### Docker Monitoring Stack
```yaml
# monitoring-stack.yml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--storage.tsdb.retention.time=200h'
      - '--web.enable-lifecycle'
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    networks:
      - monitoring
    depends_on:
      - prometheus

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"
    networks:
      - monitoring
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    networks:
      - monitoring

  alertmanager:
    image: prom/alertmanager:latest
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml
      - alertmanager_data:/alertmanager
    networks:
      - monitoring

volumes:
  prometheus_data:
  grafana_data:
  alertmanager_data:

networks:
  monitoring:
    driver: bridge
```

#### Prometheus Configuration
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
          - alertmanager:9093

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'docker'
    static_configs:
      - targets: ['docker-engine:9323']
```

## Practical Labs

### Lab 1: Build a Multi-tier Application

**Project Structure:**
```
multi-tier-app/
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── app.py
├── database/
│   └── init.sql
├── nginx/
│   └── nginx.conf
└── docker-compose.yml
```

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:8000/api
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:password@db:5432/appdb
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - db
      - redis
    volumes:
      - ./backend:/app
    networks:
      - app-network

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./database/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network

  redis:
    image: redis:6-alpine
    volumes:
      - redis_data:/data
    networks:
      - app-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - frontend
      - backend
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

### Lab 2: Kubernetes Cluster on Local Machine

#### Using Minikube
```bash
# Install minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start cluster
minikube start --driver=docker --cpus=2 --memory=4096

# Enable addons
minikube addons enable ingress
minikube addons enable metrics-server

# Deploy application
kubectl apply -f k8s-manifests/

# Access dashboard
minikube dashboard
```

#### Kubernetes Manifests
**k8s-manifests/namespace.yml:**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    name: production
```

**k8s-manifests/configmap.yml:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  database.host: "postgres-service"
  database.port: "5432"
  redis.host: "redis-service"
  app.environment: "production"
```

**k8s-manifests/secrets.yml:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: production
type: Opaque
data:
  database.password: cGFzc3dvcmQxMjM=  # base64 encoded
  api.key: YXBpLWtleS1zZWNyZXQ=       # base64 encoded
```

### Lab 3: Disaster Recovery & Backup

#### Docker Volume Backup Script
```bash
#!/bin/bash
# backup-docker-volumes.sh

set -e

BACKUP_DIR="/backup/docker-volumes"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup directory
mkdir -p $BACKUP_DIR

# List of volumes to backup
VOLUMES=("postgres_data" "redis_data" "app_data")

echo "Starting Docker volume backup..."

for VOLUME in "${VOLUMES[@]}"; do
    echo "Backing up volume: $VOLUME"
    
    # Create backup
    docker run --rm \
        -v $VOLUME:/source:ro \
        -v $BACKUP_DIR:/backup \
        alpine tar czf /backup/${VOLUME}_${DATE}.tar.gz -C /source .
    
    # Verify backup
    if [ $? -eq 0 ]; then
        echo "✓ Successfully backed up $VOLUME"
    else
        echo "✗ Failed to backup $VOLUME"
        exit 1
    fi
done

# Cleanup old backups (keep last 7 days)
find $BACKUP_DIR -name "*.tar.gz" -mtime +7 -delete

echo "Backup completed successfully!"
```

#### Kubernetes Resource Backup
```bash
#!/bin/bash
# k8s-backup.sh

set -e

BACKUP_DIR="/backup/k8s"
DATE=$(date +%Y%m%d_%H%M%S)
NAMESPACES="production staging"

mkdir -p $BACKUP_DIR/$DATE

echo "Starting Kubernetes resource backup..."

for NS in $NAMESPACES; do
    echo "Backing up namespace: $NS"
    mkdir -p $BACKUP_DIR/$DATE/$NS
    
    # Backup all resources in namespace
    for RESOURCE in $(kubectl api-resources --namespaced=true -o name); do
        echo "  Backing up $RESOURCE..."
        kubectl get $RESOURCE -n $NS -o yaml > $BACKUP_DIR/$DATE/$NS/${RESOURCE}.yaml 2>/dev/null || true
    done
done

# Backup cluster-wide resources
echo "Backing up cluster-wide resources..."
mkdir -p $BACKUP_DIR/$DATE/cluster

for RESOURCE in $(kubectl api-resources --namespaced=false -o name); do
    echo "  Backing up $RESOURCE..."
    kubectl get $RESOURCE -o yaml > $BACKUP_DIR/$DATE/cluster/${RESOURCE}.yaml 2>/dev/null || true
done

# Create archive
tar czf $BACKUP_DIR/k8s_backup_${DATE}.tar.gz -C $BACKUP_DIR $DATE

# Cleanup
rm -rf $BACKUP_DIR/$DATE

echo "Kubernetes backup completed: $BACKUP_DIR/k8s_backup_${DATE}.tar.gz"
```

This comprehensive guide covers virtualization and container technologies from basic concepts to advanced implementations, providing practical examples and real-world scenarios for each technology stack.