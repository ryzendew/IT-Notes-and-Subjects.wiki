# Linux Fundamentals

## Table of Contents
1. [Introduction to Linux](#introduction-to-linux)
2. [Linux File System Hierarchy](#linux-file-system-hierarchy)
3. [Shell Basics](#shell-basics)
4. [Essential Commands](#essential-commands)
5. [File Permissions and Ownership](#file-permissions-and-ownership)
6. [Process Management](#process-management)
7. [Systemd](#systemd)
8. [Package Management](#package-management)
9. [Text Processing](#text-processing)
10. [Shell Scripting](#shell-scripting)
11. [Networking](#networking)
12. [System Monitoring](#system-monitoring)
13. [User Management](#user-management)
14. [Disk Management](#disk-management)
15. [Introduction to Arch Linux](#introduction-to-arch-linux)
16. [Pacman Fundamentals](#pacman-fundamentals)
17. [Package Management](#package-management)
18. [Repository Management](#repository-management)
19. [Advanced Pacman Usage](#advanced-pacman-usage)
20. [AUR (Arch User Repository)](#aur-arch-user-repository)
21. [System Maintenance](#system-maintenance)
22. [Troubleshooting](#troubleshooting)
23. [Best Practices](#best-practices)

## Introduction to Linux

### What is Linux?
Linux is an open-source, Unix-like operating system kernel first released by Linus Torvalds in 1991. When combined with other software, it forms a complete operating system.

### Linux Distributions (Distros)
- **Ubuntu**: User-friendly, great for beginners
- **CentOS/RHEL**: Enterprise-focused, stable
- **Debian**: Stable, community-driven
- **Arch Linux**: Rolling release, DIY approach
- **Fedora**: Cutting-edge features

### Basic Linux Architecture
```
User Applications → Shell → Linux Kernel → Hardware
```

### Getting Started

#### Accessing Linux
```bash
# Local machine with GUI
# Or via terminal/command line

# Remote access via SSH
ssh username@server-ip-address

# Example
ssh john@192.168.1.100
```

#### First Commands
```bash
# Check current user
whoami

# Check system information
uname -a

# Check Linux distribution
cat /etc/os-release

# Check disk space
df -h

# Check memory
free -h
```

---

## Linux File System Hierarchy

### Standard Directory Structure
```
/
├── bin/     # Essential user binaries
├── boot/    # Boot loader files
├── dev/     # Device files
├── etc/     # System configuration files
├── home/    # User home directories
├── lib/     # Essential shared libraries
├── media/   # Removable media mount points
├── mnt/     # Temporary mount points
├── opt/     # Optional application software
├── proc/    # Process and system information
├── root/    # Root user's home
├── run/     # Runtime variable data
├── sbin/    # System administration binaries
├── srv/     # Service data
├── sys/     # System information
├── tmp/     # Temporary files
├── usr/     # User programs and data
└── var/     # Variable data (logs, spools, etc.)
```

### Important Directories Explained

#### /home - User Directories
```bash
# Each user gets a home directory
/home/john
/home/sarah
/home/administrator

# Current user's home can be referenced with ~
cd ~/Documents
ls /home/$(whoami)
```

#### /etc - Configuration Files
```bash
# System-wide configurations
/etc/passwd          # User accounts
/etc/group           # Group definitions
/etc/hosts           # Hostname resolution
/etc/ssh/sshd_config # SSH server configuration
/etc/fstab           # Filesystem mount points
```

#### /var - Variable Data
```bash
/var/log     # System and application logs
/var/www     # Web server files (on some systems)
/var/lib     # Application state information
/var/tmp     # Temporary files preserved between reboots
```

#### /proc - Process Information
```bash
/proc/cpuinfo    # CPU information
/proc/meminfo    # Memory information
/proc/version    # Kernel version
/proc/[pid]/     # Directory for each running process
```

---

## Shell Basics

### What is a Shell?
A shell is a command-line interface that allows you to interact with the operating system.

### Common Shells
- **Bash** (Bourne Again SHell) - Most common
- **Zsh** (Z Shell) - Enhanced Bash alternative
- **Fish** (Friendly Interactive SHell) - User-friendly

### Basic Shell Navigation

#### File System Navigation
```bash
# Print current working directory
pwd

# Change directory
cd /path/to/directory
cd ~                 # Home directory
cd ..                # Parent directory
cd -                 # Previous directory

# List directory contents
ls
ls -l                # Long format
ls -a                # Show hidden files
ls -lh               # Human readable sizes
ls -la               # Long format with hidden files

# Create directories
mkdir new_folder
mkdir -p parent/child/grandchild  # Create nested directories

# Remove directories
rmdir empty_folder
rm -r folder_with_content  # Recursive remove
```

#### File Operations
```bash
# Create files
touch file.txt
echo "Hello World" > file.txt

# View files
cat file.txt
less file.txt        # Scrollable view
head -n 10 file.txt  # First 10 lines
tail -n 10 file.txt  # Last 10 lines

# Copy files
cp source.txt destination.txt
cp -r source_dir/ destination_dir/  # Copy directory

# Move/rename files
mv old_name.txt new_name.txt
mv file.txt /path/to/destination/

# Remove files
rm file.txt
rm -i file.txt       # Confirm before removal
rm -f file.txt       # Force removal
```

### Shell Features

#### Tab Completion
- Press `Tab` to auto-complete commands and filenames
- Press `Tab` twice to show available options

#### Command History
```bash
history              # Show command history
!100                 # Execute command #100 from history
!!                   # Repeat last command
!ssh                 # Execute last ssh command
Ctrl + R             # Search history interactively
```

#### Input/Output Redirection
```bash
# Output redirection
ls > filelist.txt           # Overwrite file
ls >> filelist.txt          # Append to file

# Input redirection
sort < unsorted.txt

# Pipes (connect commands)
ls -la | grep ".txt"        # Find text files
cat file.txt | wc -l        # Count lines
ps aux | grep "nginx"       # Find nginx processes
```

#### Environment Variables
```bash
# View variables
env
echo $HOME
echo $PATH

# Set variables (temporary)
export MY_VAR="hello"
echo $MY_VAR

# Set variables (permanent - add to ~/.bashrc)
echo 'export MY_VAR="hello"' >> ~/.bashrc
source ~/.bashrc

# Common important variables
echo $USER           # Current user
echo $SHELL          # Current shell
echo $PWD            # Current directory
```

---

## Essential Commands

### File Management Commands

#### Basic File Operations
```bash
# Create and view files
touch newfile.txt
cat > newfile.txt    # Type content, Ctrl+D to save
cat file1.txt file2.txt > combined.txt

# File comparison
diff file1.txt file2.txt
cmp file1.txt file2.txt

# File information
file document.pdf    # Determine file type
stat file.txt        # Detailed file information
wc file.txt          # Word count (lines, words, characters)

# Find files
find /home -name "*.txt"           # Find by name
find /var/log -type f -size +1M    # Find files larger than 1MB
find . -mtime -7                   # Find files modified in last 7 days

# Search file contents
grep "search_term" file.txt
grep -r "error" /var/log/          # Recursive search
grep -i "warning" file.txt         # Case-insensitive
```

#### Archive and Compression
```bash
# Create tar archive
tar -czf archive.tar.gz folder/    # Create gzip compressed
tar -cjf archive.tar.bz2 folder/   # Create bzip2 compressed

# Extract tar archive
tar -xzf archive.tar.gz            # Extract gzip
tar -xjf archive.tar.bz2           # Extract bzip2

# Zip files
zip archive.zip file1.txt file2.txt
unzip archive.zip

# Gzip compression
gzip file.txt                      # Compress to file.txt.gz
gunzip file.txt.gz                 # Decompress
```

### System Information Commands

#### Hardware Information
```bash
# CPU information
lscpu
cat /proc/cpuinfo

# Memory information
free -h
cat /proc/meminfo

# Disk information
df -h                              # Disk free space
du -sh /path/to/directory          # Disk usage
lsblk                              # List block devices

# Hardware information
lshw                               # List hardware (requires sudo)
lspci                              # List PCI devices
lsusb                              # List USB devices
```

#### System Information
```bash
# System uptime and load
uptime
w

# Kernel information
uname -a
uname -r

# Hostname
hostname
hostnamectl

# Date and time
date
timedatectl

# System version
cat /etc/*release
lsb_release -a
```

### Network Commands

#### Basic Networking
```bash
# Network configuration
ip addr show
ifconfig                          # Older, use ip instead

# Network connectivity
ping google.com
traceroute google.com

# DNS lookup
nslookup google.com
dig google.com

# Network statistics
netstat -tuln                     # Listening ports
ss -tuln                          # Modern alternative to netstat

# Download files
wget https://example.com/file.zip
curl -O https://example.com/file.zip
```

---

## File Permissions and Ownership

### Understanding Linux Permissions

#### Permission Types
- **r** (read) - View file contents or list directory
- **w** (write) - Modify file or directory contents
- **x** (execute) - Run file as program or enter directory

#### Permission Classes
- **u** (user) - File owner
- **g** (group) - Group members
- **o** (others) - All other users
- **a** (all) - All of the above

### Viewing Permissions

#### Understanding `ls -l` Output
```bash
$ ls -l
-rwxr-xr-- 1 john developers 2048 Jan 15 10:30 script.sh
drwxr-xr-x 2 john developers 4096 Jan 15 10:25 documents/
lrwxrwxrwx 1 john developers   12 Jan 15 10:20 link -> target_file
```

**Breakdown:**
- **First character**: File type (`-` = file, `d` = directory, `l` = symlink)
- **Next 9 characters**: Permissions (rwxrwxrwx)
- **Next number**: Link count
- **Next**: Owner name
- **Next**: Group name
- **Next**: Size
- **Next**: Modification date/time
- **Last**: Filename

#### Numeric Permission Representation
```
r = 4
w = 2  
x = 1
```

**Examples:**
- `rwxr-xr--` = 754
- `rw-r--r--` = 644
- `rwx------` = 700

### Changing Permissions

#### Using `chmod`
```bash
# Symbolic mode
chmod u+x script.sh              # Add execute for user
chmod g-w file.txt               # Remove write for group
chmod o=r file.txt               # Set others to read-only
chmod a+r file.txt               # Add read for all
chmod u=rwx,g=rx,o= file.txt     # Set specific permissions

# Numeric mode
chmod 755 script.sh              # rwxr-xr-x
chmod 644 file.txt               # rw-r--r--
chmod 600 secret.txt             # rw-------
chmod 750 directory/             # rwxr-x---

# Recursive permission changes
chmod -R 755 /path/to/directory/
```

#### Using `chown` (Change Owner)
```bash
# Change file owner
chown john file.txt

# Change file group
chown :developers file.txt

# Change both owner and group
chown john:developers file.txt

# Recursive ownership change
chown -R john:developers /path/to/directory/
```

#### Using `chgrp` (Change Group)
```bash
# Change group only
chgrp developers file.txt
chgrp -R developers /path/to/directory/
```

### Special Permissions

#### SetUID, SetGID, and Sticky Bit
```bash
# SetUID (s) - Run as file owner
chmod u+s /usr/bin/passwd        # Example: passwd command

# SetGID (s) - Run as file group, or group inheritance for directories
chmod g+s /shared/directory/     # New files inherit directory's group

# Sticky Bit (t) - Only owner can delete files in directory
chmod +t /tmp/                   # Example: /tmp directory

# Numeric representation
chmod 4755 file                  # SetUID (4)
chmod 2755 file                  # SetGID (2)  
chmod 1755 directory             # Sticky bit (1)
```

### Practical Examples

#### Secure File Permissions
```bash
# Configuration files - readable by all, writable only by owner
chmod 644 /etc/config/file.conf

# Scripts - executable by owner, readable by others
chmod 755 /usr/local/bin/myscript

# Private files - accessible only by owner
chmod 600 ~/.ssh/id_rsa

# Shared directory - group writable
chmod 775 /shared/team-files/
chgrp team /shared/team-files/

# Web root - readable by web server
chmod 755 /var/www/html/
chown www-data:www-data /var/www/html/
```

#### Permission Troubleshooting
```bash
# Find files with specific permissions
find /home -perm 777             # World-writable files (security risk!)
find / -type f -perm /4000       # SetUID files
find / -type f -perm /2000       # SetGID files

# Check what user can do
sudo -l                          # List sudo privileges
groups                           # Show user's groups
id                               # Show user and group IDs
```

---

## Process Management

### What is a Process?
A process is an instance of a running program.

### Viewing Processes

#### Using `ps` (Process Status)
```bash
# Basic process list
ps

# Show all processes
ps aux
ps -ef

# Show processes for current user
ps ux

# Show process tree
ps auxf
ps -ejH

# Custom format
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head
```

#### Using `top` and `htop`
```bash
# Interactive process viewer
top

# Enhanced top (may need installation)
htop

# Key commands in top/htop:
#   P - Sort by CPU usage
#   M - Sort by memory usage  
#   k - Kill process
#   q - Quit
#   F9 - Send signal (kill) in htop
```

### Process Signals

#### Common Signals
```bash
# List all signals
kill -l

# Common signals:
# 1  (SIGHUP)  - Hangup, reload configuration
# 2  (SIGINT)  - Interrupt (Ctrl+C)
# 9  (SIGKILL) - Force terminate (cannot be caught)
# 15 (SIGTERM) - Graceful termination (default)
```

#### Sending Signals to Processes
```bash
# Graceful termination (default)
kill 1234
kill -15 1234

# Force kill
kill -9 1234

# Kill by process name
pkill firefox
killall chrome

# Send HUP signal to reload
kill -1 1234
```

### Process Control

#### Background and Foreground
```bash
# Run command in background
sleep 100 &
./long_script.sh &

# List background jobs
jobs

# Bring job to foreground
fg %1

# Send running process to background
# Press Ctrl+Z to suspend, then:
bg

# Disown process (keep running after shell exit)
./daemon.sh &
disown
```

#### Process Priority (Nice Values)
```bash
# Lower nice value = higher priority (-20 to 19)
nice -n 10 ./script.sh          # Start with nice value 10
renice 15 -p 1234               # Change nice value of running process

# View nice values
ps -eo pid,ni,comm
```

### System Monitoring

#### Real-time Monitoring
```bash
# System activity reporter
sar

# I/O statistics
iostat

# Virtual memory statistics
vmstat 1                        # Update every second

# Network statistics
netstat -i
ss -s
```

#### Log Files
```bash
# System logs
/var/log/syslog
/var/log/messages

# Authentication logs
/var/log/auth.log

# Application logs
/var/log/nginx/
/var/log/mysql/

# View logs in real-time
tail -f /var/log/syslog
journalctl -f                    # systemd journals
```

---

## Systemd

### What is Systemd?
Systemd is a system and service manager for Linux operating systems that replaces the traditional SysV init system.

### Core Concepts

#### Units
Systemd uses "units" to manage resources. Common unit types:
- **.service** - System services
- **.socket** - Inter-process communication sockets
- **.device** - Device files
- **.mount** - File system mount points
- **.timer** - Timer-based activation

### Basic Systemd Commands

#### Service Management
```bash
# Start a service
sudo systemctl start nginx
sudo systemctl start mysql.service

# Stop a service  
sudo systemctl stop nginx

# Restart a service
sudo systemctl restart nginx

# Reload a service (reload configuration)
sudo systemctl reload nginx

# Check service status
sudo systemctl status nginx
systemctl is-active nginx        # Check if active
systemctl is-enabled nginx       # Check if enabled on boot

# Enable/disable service at boot
sudo systemctl enable nginx
sudo systemctl disable nginx

# Mask/unmask service (prevent starting)
sudo systemctl mask nginx
sudo systemctl unmask nginx
```

#### System State Management
```bash
# View system status
systemctl status

# List all units
systemctl list-units

# List failed units
systemctl --failed

# List all services
systemctl list-units --type=service

# List all sockets
systemctl list-units --type=socket
```

### Working with Systemd Services

#### Creating a Custom Service
Create a service file in `/etc/systemd/system/`

**Example: `/etc/systemd/system/myapp.service`**
```ini
[Unit]
Description=My Custom Application
After=network.target

[Service]
Type=simple
User=myapp
Group=myapp
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/start.sh
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

#### Managing the Custom Service
```bash
# Reload systemd after creating/modifying service files
sudo systemctl daemon-reload

# Enable and start the service
sudo systemctl enable myapp.service
sudo systemctl start myapp.service

# Check status
sudo systemctl status myapp.service

# View logs
sudo journalctl -u myapp.service
sudo journalctl -u myapp.service -f  # Follow logs
```

### Systemd Timers (Alternative to Cron)

#### Creating a Timer
**Example: `/etc/systemd/system/backup.timer`**
```ini
[Unit]
Description=Run backup daily
Requires=backup.service

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

**Corresponding service: `/etc/systemd/system/backup.service`**
```ini
[Unit]
Description=Database backup

[Service]
Type=oneshot
User=backup
ExecStart=/usr/local/bin/backup.sh
```

#### Managing Timers
```bash
# Enable and start timer
sudo systemctl enable backup.timer
sudo systemctl start backup.timer

# List timers
systemctl list-timers

# Check timer status
systemctl status backup.timer
```

### Journal Management with journalctl

#### Viewing Logs
```bash
# View entire journal
journalctl

# View logs for specific service
journalctl -u nginx.service

# View logs since boot
journalctl -b

# Follow logs (like tail -f)
journalctl -f

# View logs with time range
journalctl --since "2023-01-15 10:00:00" --until "2023-01-15 11:00:00"

# View kernel messages
journalctl -k

# View logs by priority
journalctl -p err              # Errors only
journalctl -p warning          # Warnings and above
```

#### Journal Maintenance
```bash
# Check journal disk usage
journalctl --disk-usage

# Clean up journals older than specified time
sudo journalctl --vacuum-time=30d

# Limit journal size
sudo journalctl --vacuum-size=1G

# Set journal size limit permanently
# Edit /etc/systemd/journald.conf
# SystemMaxUse=1G
```

### Systemd Troubleshooting

#### Common Issues and Solutions
```bash
# Service won't start
sudo systemctl status service-name
sudo journalctl -u service-name

# Dependency issues
systemctl list-dependencies service-name

# Reset failed state
systemctl reset-failed service-name

# Check if systemd is running properly
systemctl --version
systemd-analyze blame           # Show boot time per service
systemd-analyze critical-chain  # Show critical boot chain
```

---

## Package Management

### What is Package Management?
Package managers handle software installation, updates, and removal.

### Debian/Ubuntu (APT)

#### Basic APT Commands
```bash
# Update package list
sudo apt update

# Upgrade installed packages
sudo apt upgrade
sudo apt full-upgrade

# Install package
sudo apt install nginx

# Remove package
sudo apt remove nginx
sudo apt purge nginx           # Remove with configuration files

# Search for packages
apt search "web server"
apt show nginx                 # Show package information

# List installed packages
apt list --installed

# Clean up
sudo apt autoremove           # Remove unused packages
sudo apt clean                # Clean package cache
```

#### Advanced APT Usage
```bash
# Install specific version
sudo apt install nginx=1.18.0-0ubuntu1

# Hold package at current version
sudo apt-mark hold nginx
sudo apt-mark unhold nginx

# Download package without installing
apt download nginx

# List available versions
apt-cache policy nginx

# Fix broken dependencies
sudo apt --fix-broken install
```

### Red Hat/CentOS (YUM/DNF)

#### YUM Commands (Older RHEL/CentOS)
```bash
# Install package
sudo yum install nginx

# Update package
sudo yum update nginx

# Remove package  
sudo yum remove nginx

# Search packages
yum search nginx
yum info nginx

# Clean cache
sudo yum clean all
```

#### DNF Commands (Newer RHEL/Fedora)
```bash
# Install package
sudo dnf install nginx

# Update system
sudo dnf update

# Remove package
sudo dnf remove nginx

# Search packages
dnf search nginx
dnf info nginx

# Group operations
dnf group list
sudo dnf group install "Development Tools"
```

### Arch Linux (Pacman)

#### Pacman Commands
```bash
# Install package
sudo pacman -S nginx

# Update system
sudo pacman -Syu

# Remove package
sudo pacman -R nginx
sudo pacman -Rns nginx        # Remove with dependencies

# Search packages
pacman -Ss nginx
pacman -Qi nginx              # Package information

# Clean cache
sudo pacman -Scc
```

### Snap and Flatpak (Universal Packages)

#### Snap Packages
```bash
# Install snapd first (on Ubuntu)
sudo apt install snapd

# Install snap package
sudo snap install code --classic

# List snaps
snap list

# Update snaps
sudo snap refresh

# Remove snap
sudo snap remove code
```

#### Flatpak
```bash
# Install flatpak
sudo apt install flatpak

# Add flathub repository
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Install application
flatpak install flathub org.gimp.GIMP

# Run application
flatpak run org.gimp.GIMP

# List installed applications
flatpak list

# Update applications
flatpak update
```

### Compiling from Source

#### Typical Build Process
```bash
# Download source code
wget https://example.com/software-1.0.tar.gz
tar -xzf software-1.0.tar.gz
cd software-1.0/

# Configure (check dependencies, set options)
./configure --prefix=/usr/local

# Compile
make

# Install
sudo make install

# Clean up
make clean
```

#### Using Checkinstall (Debian/Ubuntu)
```bash
# Instead of 'make install', use:
sudo checkinstall

# This creates a .deb package that can be managed with apt
```

---

## Text Processing

### Essential Text Tools

#### grep - Pattern Searching
```bash
# Basic search
grep "pattern" file.txt

# Case insensitive
grep -i "pattern" file.txt

# Recursive search
grep -r "pattern" /path/to/directory/

# Show line numbers
grep -n "pattern" file.txt

# Inverse match (lines NOT containing pattern)
grep -v "pattern" file.txt

# Count matches
grep -c "pattern" file.txt

# Extended regular expressions
grep -E "pattern1|pattern2" file.txt
```

#### sed - Stream Editor
```bash
# Replace first occurrence per line
sed 's/old/new/' file.txt

# Replace all occurrences
sed 's/old/new/g' file.txt

# Replace on specific line
sed '5s/old/new/' file.txt

# Delete lines
sed '5d' file.txt                    # Delete line 5
sed '/pattern/d' file.txt            # Delete lines matching pattern

# Print specific lines
sed -n '10,20p' file.txt             # Lines 10-20

# In-place editing (modify file)
sed -i 's/old/new/g' file.txt

# Multiple operations
sed -e 's/old/new/g' -e '/pattern/d' file.txt
```

#### awk - Pattern Scanning and Processing
```bash
# Print specific column
awk '{print $1}' file.txt            # First column
awk '{print $NF}' file.txt           # Last column

# Pattern matching
awk '/pattern/ {print $0}' file.txt

# Field separator
awk -F: '{print $1}' /etc/passwd     # Use colon as separator

# Built-in variables
awk '{print NR, $0}' file.txt        # Add line numbers
awk '{print NF, $0}' file.txt        # Show number of fields

# Calculations
awk '{sum += $1} END {print sum}' file.txt

# Conditional processing
awk '$1 > 100 {print $0}' file.txt
```

### Advanced Text Processing

#### sort - Sort Lines
```bash
# Sort alphabetically
sort file.txt

# Sort numerically
sort -n file.txt

# Reverse sort
sort -r file.txt

# Sort by specific column
sort -k2,2 file.txt                 # Sort by second column
sort -k3n file.txt                  # Sort third column numerically

# Remove duplicates
sort -u file.txt
```

#### uniq - Report or Omit Repeated Lines
```bash
# Remove consecutive duplicates
uniq file.txt

# Count occurrences
uniq -c file.txt

# Show only duplicates
uniq -d file.txt

# Show only unique lines
uniq -u file.txt
```

#### cut - Remove Sections from Lines
```bash
# Extract specific columns
cut -d: -f1,7 /etc/passwd           # Fields 1 and 7, colon delimiter
cut -c1-10 file.txt                 # Characters 1-10

# Using space delimiter
cut -d' ' -f2 file.txt
```

#### tr - Translate or Delete Characters
```bash
# Convert case
echo "Hello" | tr 'a-z' 'A-Z'

# Delete characters
echo "Hello123" | tr -d '0-9'

# Squeeze repeated characters
echo "Hellooo" | tr -s 'o'
```

### Practical Text Processing Examples

#### Log File Analysis
```bash
# Count unique IP addresses in web logs
awk '{print $1}' access.log | sort | uniq -c | sort -nr

# Find most common error messages
grep "ERROR" application.log | cut -d' ' -f4- | sort | uniq -c | sort -nr

# Extract timestamps and count by hour
awk '{print $2}' access.log | cut -d: -f1 | sort | uniq -c
```

#### Data Extraction and Transformation
```bash
# CSV processing
awk -F, '$3 > 1000 {print $1 "," $3}' data.csv

# Extract email addresses from text
grep -E -o "\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b" file.txt

# Format system information
ps aux --sort=-%cpu | head -10 | awk '{print $11, $3, $4}'
```

---

## Shell Scripting

### What is Shell Scripting?
Shell scripting allows you to automate tasks by writing sequences of shell commands in a file.

### Creating Your First Script

#### Basic Script Structure
```bash
#!/bin/bash
# This is a comment
echo "Hello, World!"
```

#### Making Script Executable
```bash
# Create script
nano hello.sh

# Make executable
chmod +x hello.sh

# Run script
./hello.sh
```

### Script Components

#### Shebang
```bash
#!/bin/bash           # Use bash shell
#!/bin/sh             # Use system shell
#!/usr/bin/env python # Use Python interpreter
```

#### Variables
```bash
#!/bin/bash

# Variable assignment
name="John"
age=30
files=$(ls)           # Command substitution

# Using variables
echo "Hello, $name"
echo "You are $age years old"
echo "Files: $files"

# Environment variables
echo "Home: $HOME"
echo "Path: $PATH"

# Read-only variables
readonly constant="cannot change"
```

#### User Input
```bash
#!/bin/bash

# Read input
echo "What's your name?"
read name
echo "Hello, $name"

# Read with prompt
read -p "Enter your age: " age
echo "You are $age years old"

# Read silently (for passwords)
read -s -p "Enter password: " password
echo
```

### Control Structures

#### Conditionals
```bash
#!/bin/bash

# Basic if statement
if [ "$1" == "hello" ]; then
    echo "You said hello!"
fi

# If-else
if [ -f "$file" ]; then
    echo "File exists"
else
    echo "File not found"
fi

# If-elif-else
if [ "$number" -gt 10 ]; then
    echo "Greater than 10"
elif [ "$number" -eq 10 ]; then
    echo "Equal to 10"
else
    echo "Less than 10"
fi

# Case statement
case "$1" in
    start)
        echo "Starting..."
        ;;
    stop)
        echo "Stopping..."
        ;;
    *)
        echo "Usage: $0 {start|stop}"
        ;;
esac
```

#### Loops
```bash
#!/bin/bash

# For loop
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

# For loop with range
for i in {1..5}; do
    echo "Number: $i"
done

# While loop
count=1
while [ $count -le 5 ]; do
    echo "Count: $count"
    ((count++))
done

# Until loop
count=1
until [ $count -gt 5 ]; do
    echo "Count: $count"
    ((count++))
done

# Loop through files
for file in *.txt; do
    echo "Processing $file"
done
```

### Functions
```bash
#!/bin/bash

# Define function
greet() {
    local name=$1
    echo "Hello, $name"
}

# Call function
greet "Alice"
greet "Bob"

# Function with return value
add() {
    local result=$(($1 + $2))
    return $result
}

add 5 3
echo "Sum: $?"
```

### Advanced Scripting Features

#### Error Handling
```bash
#!/bin/bash

# Exit on error
set -e

# Exit on undefined variables
set -u

# Trace execution (debugging)
set -x

# Check command success
if ! command -v git &> /dev/null; then
    echo "Git is not installed"
    exit 1
fi

# Trap signals
cleanup() {
    echo "Cleaning up..."
    rm -f tempfile.txt
}
trap cleanup EXIT
```

#### Script Arguments
```bash
#!/bin/bash

# Access arguments
echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "All arguments: $@"
echo "Number of arguments: $#"

# Shift arguments
echo "First: $1"
shift
echo "After shift: $1"

# Process all arguments
for arg in "$@"; do
    echo "Argument: $arg"
done
```

### Practical Script Examples

#### System Backup Script
```bash
#!/bin/bash

# Configuration
BACKUP_DIR="/backup"
SOURCE_DIRS="/home /etc /var/www"
BACKUP_NAME="backup-$(date +%Y%m%d-%H%M%S).tar.gz"

# Check if running as root
if [ "$(id -u)" -ne 0 ]; then
    echo "This script must be run as root" >&2
    exit 1
fi

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Create backup
echo "Starting backup..."
tar -czf "$BACKUP_DIR/$BACKUP_NAME" $SOURCE_DIRS

# Check if backup was successful
if [ $? -eq 0 ]; then
    echo "Backup completed: $BACKUP_DIR/$BACKUP_NAME"
else
    echo "Backup failed!" >&2
    exit 1
fi

# Clean up old backups (keep last 7 days)
find "$BACKUP_DIR" -name "backup-*.tar.gz" -mtime +7 -delete
```

#### Log Monitoring Script
```bash
#!/bin/bash

LOG_FILE="/var/log/syslog"
KEYWORDS=("ERROR" "CRITICAL" "FAILED")

# Check if log file exists
if [ ! -f "$LOG_FILE" ]; then
    echo "Log file not found: $LOG_FILE" >&2
    exit 1
fi

# Monitor log file for keywords
echo "Monitoring $LOG_FILE for errors..."
tail -F "$LOG_FILE" | while read line; do
    for keyword in "${KEYWORDS[@]}"; do
        if echo "$line" | grep -q "$keyword"; then
            echo "[$(date '+%Y-%m-%d %H:%M:%S')] Found: $line"
        fi
    done
done
```

---

## Networking

### Basic Network Configuration

#### Network Interfaces
```bash
# List network interfaces
ip link show
ip addr show

# Show specific interface
ip addr show eth0

# Bring interface up/down
sudo ip link set eth0 up
sudo ip link set eth0 down

# Assign IP address
sudo ip addr add 192.168.1.100/24 dev eth0

# Show routing table
ip route show
route -n

# Add default gateway
sudo ip route add default via 192.168.1.1
```

#### Network Configuration Files
**Ubuntu/Debian: `/etc/netplan/`**
```yaml
# /etc/netplan/01-netcfg.yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      # or static:
      # addresses: [192.168.1.100/24]
      # gateway4: 192.168.1.1
      # nameservers:
      #   addresses: [8.8.8.8, 1.1.1.1]
```

**Red Hat/CentOS: `/etc/sysconfig/network-scripts/`**
```bash
# /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE=eth0
BOOTPROTO=static
IPADDR=192.168.1.100
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS1=8.8.8.8
ONBOOT=yes
```

### Network Troubleshooting

#### Connectivity Testing
```bash
# Test connectivity
ping google.com
ping -c 4 google.com          # Send 4 packets

# Trace route
traceroute google.com
tracepath google.com

# Test specific port
telnet google.com 80
nc -zv google.com 80

# Check if port is listening locally
netstat -tuln | grep :80
ss -tuln | grep :80
```

#### DNS Troubleshooting
```bash
# DNS lookup
nslookup google.com
dig google.com
dig google.com A              # Specific record type
dig @8.8.8.8 google.com       # Use specific DNS server

# Check DNS configuration
cat /etc/resolv.conf
systemd-resolve --status      # On systemd systems
```

#### Network Statistics
```bash
# Interface statistics
ip -s link
netstat -i

# Show connections
netstat -tup                 # TCP connections with processes
ss -tup                      # Modern alternative

# Monitor network traffic
iftop
nethogs
```

### Firewall Management

#### UFW (Uncomplicated Firewall) - Ubuntu
```bash
# Enable firewall
sudo ufw enable

# Allow traffic
sudo ufw allow 22/tcp         # SSH
sudo ufw allow 80/tcp         # HTTP
sudo ufw allow from 192.168.1.0/24

# Deny traffic
sudo ufw deny 23/tcp          # Telnet

# Delete rule
sudo ufw delete allow 80/tcp

# Show status
sudo ufw status
sudo ufw status numbered
```

#### firewalld - Red Hat/CentOS/Fedora
```bash
# Start and enable
sudo systemctl start firewalld
sudo systemctl enable firewalld

# Add service
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-port=8080/tcp --permanent

# Reload firewall
sudo firewall-cmd --reload

# List rules
sudo firewall-cmd --list-all
```

#### iptables (Traditional)
```bash
# Allow SSH
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Allow established connections
sudo iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Set default policies
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# Save rules (varies by distribution)
sudo iptables-save > /etc/iptables/rules.v4
```

### SSH (Secure Shell)

#### Basic SSH Usage
```bash
# Connect to remote server
ssh username@server-ip

# Connect with specific port
ssh -p 2222 username@server-ip

# Execute command remotely
ssh username@server-ip "ls -la"

# Copy files with SCP
scp file.txt username@server-ip:/path/to/destination/
scp username@server-ip:/path/to/file.txt ./

# Copy directories
scp -r directory/ username@server-ip:/path/
```

#### SSH Key Authentication
```bash
# Generate SSH key pair
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Copy public key to server
ssh-copy-id username@server-ip

# Use specific key
ssh -i ~/.ssh/mykey username@server-ip
```

#### SSH Server Configuration
```bash
# Edit SSH server configuration
sudo nano /etc/ssh/sshd_config

# Common security settings:
# Port 2222                    # Change default port
# PermitRootLogin no           # Disable root login
# PasswordAuthentication no    # Disable password auth
# AllowUsers username          # Restrict users

# Restart SSH service
sudo systemctl restart ssh
# or
sudo systemctl restart sshd
```

---

## System Monitoring

### Resource Monitoring

#### CPU Monitoring
```bash
# Real-time CPU usage
top
htop

# CPU information
lscpu
cat /proc/cpuinfo

# Load average
uptime
cat /proc/loadavg

# Process CPU usage
ps aux --sort=-%cpu | head
```

#### Memory Monitoring
```bash
# Memory usage
free -h
cat /proc/meminfo

# Monitor memory in real-time
vmstat 1

# Find memory-hungry processes
ps aux --sort=-%mem | head

# Clear cache (if needed)
echo 3 > /proc/sys/vm/drop_caches
```

#### Disk Monitoring
```bash
# Disk space
df -h
df -i                    # Inode usage

# Disk usage by directory
du -sh /path/to/directory
du -h --max-depth=1 /home

# Disk I/O statistics
iostat -x 1
iotop
```

### Log Monitoring

#### System Logs
```bash
# System logs location
/var/log/syslog
/var/log/messages

# Authentication logs
/var/log/auth.log
/var/log/secure

# Application logs
/var/log/nginx/
/var/log/mysql/

# Kernel logs
dmesg
journalctl -k
```

#### Log Analysis Tools
```bash
# Real-time log monitoring
tail -f /var/log/syslog
less +F /var/log/syslog

# Search logs
grep "error" /var/log/syslog
journalctl -u nginx --since "1 hour ago"

# Log rotation
sudo logrotate -f /etc/logrotate.conf
```

### Performance Benchmarking

#### Disk Performance
```bash
# Test disk write speed
dd if=/dev/zero of=/tmp/test1.img bs=1G count=1 oflag=dsync

# Test disk read speed
hdparm -Tt /dev/sda

# I/O benchmarking
sudo ioping -c 10 /path/to/directory
```

#### Network Performance
```bash
# Network speed test
speedtest-cli

# Bandwidth monitoring
nload
iftop

# Network benchmarking
iperf3 -s                    # Server
iperf3 -c server-ip          # Client
```

### Alerting and Automation

#### Custom Monitoring Script
```bash
#!/bin/bash

# Thresholds
CPU_THRESHOLD=80
MEM_THRESHOLD=90
DISK_THRESHOLD=90

# Check CPU
cpu_usage=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
if (( $(echo "$cpu_usage > $CPU_THRESHOLD" | bc -l) )); then
    echo "High CPU usage: ${cpu_usage}%"
fi

# Check Memory
mem_usage=$(free | grep Mem | awk '{print $3/$2 * 100.0}')
if (( $(echo "$mem_usage > $MEM_THRESHOLD" | bc -l) )); then
    echo "High Memory usage: ${mem_usage}%"
fi

# Check Disk
disk_usage=$(df / | awk 'NR==2 {print $5}' | cut -d'%' -f1)
if [ "$disk_usage" -gt "$DISK_THRESHOLD" ]; then
    echo "High Disk usage: ${disk_usage}%"
fi
```

#### Cron Jobs for Regular Monitoring
```bash
# Edit cron jobs
crontab -e

# Examples:
# Monitor every 5 minutes
*/5 * * * * /path/to/monitoring-script.sh

# Daily report at 6 AM
0 6 * * * /path/to/daily-report.sh

# Weekly cleanup on Sunday
0 2 * * 0 /path/to/cleanup-script.sh
```

---

## User Management

### User Accounts

#### Creating and Managing Users
```bash
# Create new user
sudo useradd -m -s /bin/bash john
sudo adduser sarah              # Interactive version

# Set password
sudo passwd john

# Modify user
sudo usermod -aG sudo john     # Add to sudo group
sudo usermod -s /bin/zsh john  # Change shell
sudo usermod -L john           # Lock account
sudo usermod -U john           # Unlock account

# Delete user
sudo userdel john
sudo userdel -r john           # Remove home directory too
```

#### User Information
```bash
# View user information
id username
whoami
w
who

# View login history
last
last username

# Check sudo privileges
sudo -l
```

### Group Management

#### Creating and Managing Groups
```bash
# Create group
sudo groupadd developers

# Add user to group
sudo usermod -aG developers john

# Remove user from group
sudo gpasswd -d john developers

# Change file group
sudo chgrp developers /shared/folder/

# Delete group
sudo groupdel developers
```

#### Group Information
```bash
# View group information
groups username
getent group groupname
cat /etc/group
```

### Sudo Privileges

#### Sudo Configuration
```bash
# Edit sudoers file (always use visudo!)
sudo visudo

# Examples in sudoers file:
# username ALL=(ALL:ALL) ALL
# %groupname ALL=(ALL:ALL) ALL
# username ALL=(ALL) NOPASSWD: ALL

# Check sudo access
sudo -l
```

### Password Policies

#### Password Aging
```bash
# Set password expiration
sudo chage -M 90 john          # Max days 90
sudo chage -W 7 john           # Warn 7 days before expiration
sudo chage -l john             # Show password info

# Edit login.defs for default policies
sudo nano /etc/login.defs
```

#### Password Quality
```bash
# Install password quality checking
sudo apt install libpam-pwquality   # Ubuntu/Debian

# Configure in /etc/pam.d/common-password
# password requisite pam_pwquality.so retry=3 minlen=10 difok=3
```

---

## Disk Management

### Partition Management

#### Viewing Partitions
```bash
# List block devices
lsblk
fdisk -l
lsblk -f                    # With filesystem info

# Detailed disk information
sudo smartctl -a /dev/sda
```

#### Creating Partitions
```bash
# Using fdisk
sudo fdisk /dev/sdb

# Common fdisk commands:
# n - new partition
# p - print partition table
# w - write changes
# q - quit without saving

# Using parted (for larger disks)
sudo parted /dev/sdb
```

### Filesystem Operations

#### Creating Filesystems
```bash
# Create ext4 filesystem
sudo mkfs.ext4 /dev/sdb1

# Create XFS filesystem
sudo mkfs.xfs /dev/sdb1

# Create FAT32 filesystem
sudo mkfs.fat -F32 /dev/sdb1

# Create NTFS filesystem
sudo mkfs.ntfs /dev/sdb1
```

#### Mounting Filesystems
```bash
# Create mount point
sudo mkdir /mnt/mydrive

# Mount filesystem
sudo mount /dev/sdb1 /mnt/mydrive

# Mount with options
sudo mount -o rw,user /dev/sdb1 /mnt/mydrive

# Unmount
sudo umount /mnt/mydrive

# Mount all in fstab
sudo mount -a
```

#### Automatic Mounting (/etc/fstab)
```bash
# Edit fstab file
sudo nano /etc/fstab

# Example entries:
# /dev/sdb1  /mnt/mydrive  ext4  defaults  0  2
# UUID=1234-5678  /mnt/usb  vfat  defaults  0  2
```

### Disk Maintenance

#### Filesystem Checking
```bash
# Check filesystem
sudo fsck /dev/sdb1
sudo xfs_repair /dev/sdb1      # For XFS

# Check at boot
sudo tune2fs -c 100 /dev/sdb1  # Check every 100 mounts
```

#### Disk Space Management
```bash
# Find large files
find / -type f -size +100M 2>/dev/null
find /home -name "*.log" -size +10M

# Clean up package cache
sudo apt clean                 # Ubuntu/Debian
sudo yum clean all            # Red Hat/CentOS

# Clean up log files
sudo journalctl --vacuum-time=30d
sudo find /var/log -name "*.log" -type f -mtime +30 -delete
```

### LVM (Logical Volume Management)

#### LVM Basics
```bash
# Create physical volume
sudo pvcreate /dev/sdb1

# Create volume group
sudo vgcreate myvg /dev/sdb1

# Create logical volume
sudo lvcreate -L 10G -n mylv myvg

# Create filesystem on LV
sudo mkfs.ext4 /dev/myvg/mylv

# Extend logical volume
sudo lvextend -L +5G /dev/myvg/mylv
sudo resize2fs /dev/myvg/mylv   # Resize filesystem
```

#### LVM Information
```bash
# Display LVM information
sudo pvs
sudo vgs
sudo lvs

# Detailed information
sudo pvdisplay
sudo vgdisplay
sudo lvdisplay
```

## Introduction to Arch Linux

### What Makes Arch Linux Different?
- **Rolling Release**: Continuous updates, no version upgrades needed
- **DIY Philosophy**: You build your system from the ground up
- **Minimalist**: Install only what you need
- **Bleeding Edge**: Latest software versions
- **Arch User Repository (AUR)**: Vast collection of user-maintained packages

### Arch Philosophy
- **Keep It Simple**: Simple design and straightforward operation
- **User-Centric**: User decides what their system will be
- **Openness**: Transparency about system operations

## Pacman Fundamentals

### What is Pacman?
Pacman (Package Manager) is Arch Linux's package management tool that handles:
- Package installation
- Dependency resolution
- System upgrades
- Package querying

### Pacman Configuration

#### Main Configuration File
```bash
sudo nano /etc/pacman.conf
```

#### Key Configuration Sections
```ini
# /etc/pacman.conf

[options]
# Root directory
RootDir = /

# Package database path
DBPath = /var/lib/pacman/

# Cache directory
CacheDir = /var/cache/pacman/pkg/

# Log file
LogFile = /var/log/pacman.log

# Architecture (auto-detected)
# Architecture = auto

# Skip packages with broken dependencies
# IgnorePkg = 

# Skip package groups
# IgnoreGroup =

# Don't upgrade these packages
# NoUpgrade =

# NoExtract for files that should not be upgraded

# Repository directories
Include = /etc/pacman.d/mirrorlist

# Color output
Color

# Progress bars
ILoveCandy

# Parallel downloads
ParallelDownloads = 5

[core]
Include = /etc/pacman.d/mirrorlist

[extra]
Include = /etc/pacman.d/mirrorlist

[community]
Include = /etc/pacman.d/mirrorlist

# Add multilib for 32-bit support on 64-bit systems
[multilib]
Include = /etc/pacman.d/mirrorlist
```

### Mirror Management

#### Generate Mirrorlist
```bash
# Backup original mirrorlist
sudo cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.backup

# Generate sorted mirrorlist by speed
sudo pacman-mirrors --fasttrack

# Or manually update mirrors
sudo reflector --country 'United States' --age 12 --protocol https --sort rate --save /etc/pacman.d/mirrorlist

# Update package database with new mirrors
sudo pacman -Syy
```

#### Manual Mirror Editing
```bash
sudo nano /etc/pacman.d/mirrorlist

# Example entries:
# Server = https://mirror.example.com/archlinux/$repo/os/$arch
# Server = https://us.mirror.archlinux.org/$repo/os/$arch
```

## Package Management

### Basic Package Operations

#### Installing Packages
```bash
# Install a single package
sudo pacman -S package_name

# Install multiple packages
sudo pacman -S package1 package2 package3

# Install without confirming
sudo pacman -S --noconfirm package_name

# Install and skip dependency checks (not recommended)
sudo pacman -Sdd package_name

# Install a package group
sudo pacman -S gnome
sudo pacman -S kde-applications

# List available groups
pacman -Sg
pacman -Sg gnome
```

#### Removing Packages
```bash
# Remove package, keep dependencies
sudo pacman -R package_name

# Remove package with dependencies
sudo pacman -Rs package_name

# Remove package, dependencies, and configuration files
sudo pacman -Rns package_name

# Remove orphaned dependencies
sudo pacman -Rns $(pacman -Qdtq)

# Remove package and all packages that depend on it
sudo pacman -Rsc package_name

# Remove package but keep configuration files
sudo pacman -R package_name
```

#### Updating System
```bash
# Update package database
sudo pacman -Sy

# Upgrade all packages
sudo pacman -Su

# Sync database and upgrade (recommended)
sudo pacman -Syu

# Full system upgrade
sudo pacman -Syyu

# Download updates without installing
sudo pacman -Syw

# Upgrade specific package
sudo pacman -S package_name
```

### Querying Packages

#### Local Package Information
```bash
# List all installed packages
pacman -Q

# List explicitly installed packages
pacman -Qe

# List orphaned packages (dependencies no longer needed)
pacman -Qdt

# List packages not in repositories
pacman -Qm

# List packages from repositories
pacman -Qn

# Check if a package is installed
pacman -Q package_name

# Show detailed information about installed package
pacman -Qi package_name

# List files owned by a package
pacman -Ql package_name

# Find which package owns a file
pacman -Qo /path/to/file

# Show dependency tree
pacman -Qi package_name | grep "Depends On"
pactree package_name

# Show reverse dependencies
pactree -r package_name
```

#### Repository Package Information
```bash
# Search for packages in repositories
pacman -Ss search_term

# Show detailed information about available package
pacman -Si package_name

# List all available packages
pacman -Sl

# List files in a package (without installing)
pacman -Qpl package_name
```

### Package Groups

#### Working with Groups
```bash
# List all available groups
pacman -Sg

# Show packages in a group
pacman -Sg group_name

# Install a group
sudo pacman -S group_name

# Install specific packages from a group
sudo pacman -S group_name-package1 group_name-package2

# Common groups:
sudo pacman -S base-devel        # Essential development tools
sudo pacman -S gnome             # GNOME desktop
sudo pacman -S kde-applications  # KDE applications
sudo pacman -S xfce4             # XFCE desktop
sudo pacman -S networkmanager    # Network management
```

## Repository Management

### Official Repositories

#### Core Repositories
- **core**: Fundamental Arch Linux packages
- **extra**: Additional Arch Linux packages
- **community**: Packages voted in by community
- **multilib**: 32-bit libraries on 64-bit systems

#### Enabling Multilib (64-bit systems)
```bash
# Edit pacman.conf
sudo nano /etc/pacman.conf

# Uncomment or add:
[multilib]
Include = /etc/pacman.d/mirrorlist

# Update database
sudo pacman -Syy
```

### Custom Repositories

#### Adding Custom Repositories
```ini
# Add to /etc/pacman.conf

# Example: Arch Linux CN repository
[archlinuxcn]
Server = https://repo.archlinuxcn.org/$arch

# Example: Chaotic AUR
[chaotic-aur]
Server = https://cdn-mirror.chaotic.cx/chaotic-aur/$arch
```

#### Repository Signing Keys
```bash
# Import repository signing keys
sudo pacman -S archlinuxcn-keyring
sudo pacman -S chaotic-aur-keyring

# Or manually import
sudo pacman-key --recv-keys KEY_ID
sudo pacman-key --lsign-key KEY_ID
```

## Advanced Pacman Usage

### Package Cache Management

#### Cache Operations
```bash
# Clean all cached packages
sudo pacman -Scc

# Clean older versions from cache (keep latest)
sudo pacman -Sc

# List cached packages
ls /var/cache/pacman/pkg/

# Install from local cache
sudo pacman -U /var/cache/pacman/pkg/package-name.pkg.tar.zst

# Download package without installing
pacman -Sw package_name

# Show cache statistics
du -sh /var/cache/pacman/pkg/
pacman -Q --cached
```

#### Automatic Cache Cleaning
```bash
# Install pacman-contrib for additional tools
sudo pacman -S pacman-contrib

# Clean cache keeping only recent versions
paccache -r

# Remove all but 3 recent versions of each package
paccache -rk3

# Remove all cached versions of uninstalled packages
paccache -ruk0

# Set up automatic cleanup with systemd timer
sudo systemctl enable paccache.timer
sudo systemctl start paccache.timer
```

### Package Building and Extraction

#### Download and Extract Packages
```bash
# Download package source
asp checkout package_name

# Or using git
git clone https://git.archlinux.org/svntogit/packages/package_name.git

# Extract installed package
pacman -Ql package_name > package_files.txt

# Extract package without installing
tar -tf package_name.pkg.tar.zst
```

#### Manual Package Installation
```bash
# Install local package file
sudo pacman -U package_name.pkg.tar.zst

# Install package without dependencies
sudo pacman -U --nodeps package_name.pkg.tar.zst

# Force package installation (overwrite conflicts)
sudo pacman -U --force package_name.pkg.tar.zst

# Test installation (dry run)
sudo pacman -U --print package_name.pkg.tar.zst
```

### Dependency Management

#### Dependency Queries
```bash
# Show package dependencies
pacman -Si package_name | grep "Depends On"
pactree package_name

# Show reverse dependencies
pactree -r package_name

# List explicitly installed packages
pacman -Qe

# List dependencies installed automatically
pacman -Qd

# Find orphaned packages
pacman -Qdt

# Find packages that could be orphaned
pacman -Qdtt
```

#### Dependency Resolution
```bash
# Mark package as explicitly installed
sudo pacman -D --asexplicit package_name

# Mark package as dependency
sudo pacman -D --asdeps package_name

# Check why a package was installed
pacman -Qi package_name | grep "Install Reason"
```

## AUR (Arch User Repository)

### What is AUR?
The AUR is a community-driven repository for Arch users. It contains package descriptions (PKGBUILDs) that allow you to compile packages from source.

### AUR Helpers

#### yay (Recommended)
```bash
# Install yay
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si

# Using yay
yay -S package_name              # Install from AUR
yay -Syu                         # Update system and AUR packages
yay -Ss search_term              # Search AUR and official repos
yay -Qu                          # List available updates
yay -Yc                          # Clean unneeded dependencies
yay -Ps                          # Print statistics
```

#### paru (Alternative)
```bash
# Install paru
git clone https://aur.archlinux.org/paru.git
cd paru
makepkg -si

# Using paru
paru -S package_name
paru -Syu
paru -Ss search_term
```

#### Other AUR Helpers
```bash
# trizen
trizen -S package_name

# pikaur  
pikaur -S package_name

# aura
aura -A package_name
```

### Manual AUR Package Installation

#### Using makepkg
```bash
# Install base-devel (required for building)
sudo pacman -S base-devel git

# Clone AUR package
git clone https://aur.archlinux.org/package_name.git
cd package_name

# Build and install
makepkg -si

# Build without installing
makepkg

# Build with specific options
makepkg -s --noconfirm --needed

# Clean build files
makepkg -c
```

#### PKGBUILD Structure
```bash
# Example PKGBUILD
pkgname=package-name
pkgver=1.0.0
pkgrel=1
pkgdesc="Package description"
arch=('x86_64')
url="https://example.com"
license=('GPL')
depends=('dependency1' 'dependency2')
makedepends=('build-tool')
source=("https://example.com/$pkgname-$pkgver.tar.gz")
sha256sums=('checksum-here')

build() {
  cd "$pkgname-$pkgver"
  ./configure --prefix=/usr
  make
}

package() {
  cd "$pkgname-$pkgver"
  make DESTDIR="$pkgdir" install
}
```

### AUR Best Practices

#### Security Considerations
```bash
# Always check PKGBUILDs before installation
cat PKGBUILD

# Look for suspicious commands
grep -E "(curl|wget|chmod|chown)" PKGBUILD

# Verify PGP signatures
gpg --recv-keys KEY_ID

# Use trusted AUR helpers
```

#### Maintaining AUR Packages
```bash
# Check for updates
yay -Pu

# Update specific AUR package
yay -S package_name

# Remove AUR package
yay -Rns package_name

# View AUR package info
yay -Si package_name
```

## System Maintenance

### Regular Maintenance Tasks

#### Update System
```bash
# Standard update process
sudo pacman -Syu

# If kernel updates, reboot recommended
sudo reboot

# Check for failed services after update
sudo systemctl --failed

# Check journal for errors
sudo journalctl -p 3 -xb
```

#### Cleanup Tasks
```bash
# Remove orphaned packages
sudo pacman -Rns $(pacman -Qdtq)

# Clean package cache
sudo pacman -Sc

# Clean AUR build files
rm -rf ~/.cache/yay/*
# or for paru
rm -rf ~/.cache/paru/clone/*

# Clean system logs
sudo journalctl --vacuum-time=2weeks

# Check disk space
df -h
du -sh ~/.cache/
```

### System Health Checks

#### Package Integrity
```bash
# Check for missing files
sudo pacman -Qk

# Check all packages for problems
sudo pacman -Qkk

# Verify package signatures
sudo pacman -Q --check

# Reinstall all packages (extreme measure)
sudo pacman -Qnq | sudo pacman -S -
```

#### Database Maintenance
```bash
# Check database consistency
sudo pacman -D --asdeps $(pacman -Qq)
sudo pacman -D --asexplicit $(pacman -Qqe)

# Recreate package database (if corrupted)
sudo pacman -S --force pacman
```

### Backup and Restore

#### Package List Backup
```bash
# Backup explicitly installed packages
pacman -Qqe > pkglist.txt

# Backup all packages with versions
pacman -Qq > full_pkglist.txt

# Restore packages from list
sudo pacman -S - < pkglist.txt

# Backup AUR packages
pacman -Qqm > aur_pkglist.txt
```

#### System Configuration Backup
```bash
# Important directories to backup
/etc/
/var/
/home/
/boot/

# Using rsync for backup
sudo rsync -aAXv / --exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found"} /path/to/backup/
```

## Troubleshooting

### Common Issues and Solutions

#### Package Conflicts
```bash
# Check for file conflicts
sudo pacman -Syu --print

# Force package installation (use with caution)
sudo pacman -S --force package_name

# Remove conflicting package first
sudo pacman -Rns conflicting_package
sudo pacman -S desired_package
```

#### Broken Dependencies
```bash
# Fix broken dependencies
sudo pacman -Syyu
sudo pacman -S --needed $(pacman -Qq)

# Clear pacman cache and retry
sudo pacman -Scc
sudo pacman -Syu

# Manual dependency resolution
pacman -Qs missing_dependency
```

#### Signature Issues
```bash
# Refresh all keys
sudo pacman-key --refresh-keys

# Update archlinux-keyring
sudo pacman -S archlinux-keyring

# Manually import key
sudo pacman-key --recv-keys KEY_ID
sudo pacman-key --lsign-key KEY_ID

# Initialize keyring (if completely broken)
sudo pacman-key --init
sudo pacman-key --populate archlinux
```

#### Database Lock Issues
```bash
# Remove pacman lock file
sudo rm /var/lib/pacman/db.lck

# Check for running pacman processes
ps aux | grep pacman

# Kill stuck pacman processes
sudo killall pacman
```

### Recovery Scenarios

#### Pacman Database Corruption
```bash
# Reinitialize pacman database
sudo pacman -S --force pacman
sudo pacman-key --init
sudo pacman-key --populate archlinux

# Or restore from backup if available
sudo cp /var/lib/pacman/local.bak/* /var/lib/pacman/local/
```

#### Broken System After Update
```bash
# Boot from Arch ISO
# Mount system
mount /dev/sdXY /mnt
mount /dev/sdXZ /mnt/boot  # if separate boot partition
arch-chroot /mnt

# Reinstall core packages
pacman -S --force base linux linux-firmware

# Update system
pacman -Syu
```

### Performance Optimization

#### Pacman Configuration Tweaks
```ini
# In /etc/pacman.conf

# Enable parallel downloads
ParallelDownloads = 5

# Use specific download manager
# XferCommand = /usr/bin/aria2c --allow-overwrite=true --continue=true --file-allocation=none --log-level=error --max-tries=2 --max-connection-per-server=2 --max-file-not-found=5 --min-split-size=5M --no-conf --remote-time=true --summary-interval=0 --timeout=50 --out=%o %u

# Color and visuals
Color
ILoveCandy
```

#### Mirror Optimization
```bash
# Use reflector to get fastest mirrors
sudo pacman -S reflector
sudo reflector --country 'United States' --age 12 --protocol https --sort rate --save /etc/pacman.d/mirrorlist

# Or use specific countries
sudo reflector --country France,Germany --age 12 --protocol https --sort rate --save /etc/pacman.d/mirrorlist
```

## Best Practices

### Update Strategy

#### Regular Updates
```bash
# Weekly updates (recommended)
sudo pacman -Syu

# Check news before major updates
checkupdates
cat /var/log/pacman.log | grep -i upgrade

# Subscribe to arch-announce mailing list
# Or check https://archlinux.org/news/
```

#### Staged Updates
```bash
# Update package database only
sudo pacman -Sy

# List available updates
pacman -Qu

# Update specific packages first
sudo pacman -S package1 package2

# Full system update when ready
sudo pacman -Su
```

### Security Practices

#### Package Verification
```bash
# Always verify PGP signatures
sudo pacman -S archlinux-keyring
sudo pacman-key --populate archlinux

# Check package signatures during installation
sudo pacman -S --needed package_name

# Verify installed packages
pacman -Qkk package_name
```

#### Minimal Installation
```bash
# Install only what you need
sudo pacman -S --needed package_name

# Regularly review installed packages
pacman -Qe

# Remove unused packages
sudo pacman -Rns $(pacman -Qdtq)
```

### Documentation and Help

#### Getting Help
```bash
# Read man pages
man pacman
man makepkg
man PKGBUILD

# Arch Wiki (invaluable resource)
pacman -S arch-wiki-docs
# Or visit https://wiki.archlinux.org/

# Forums and community
# https://bbs.archlinux.org/
```

#### Useful Information Commands
```bash
# System information
neofetch
inxi -Fxz

# Package information
pacman -Qi package_name
pacman -Ql package_name

# Service status
systemctl status service_name
journalctl -u service_name
```

### Automation Scripts

#### System Update Script
```bash
#!/bin/bash
# update-system.sh

echo "Starting system update..."

# Update package database
sudo pacman -Sy

# Check for updates
if updates=$(checkupdates); then
    echo "Available updates:"
    echo "$updates"
    echo ""
    read -p "Proceed with update? (y/N) " -n 1 -r
    echo
    if [[ $REPLY =~ ^[Yy]$ ]]; then
        # Update system
        sudo pacman -Syu
        
        # Clean up
        sudo pacman -Sc --noconfirm
        
        # Remove orphans
        sudo pacman -Rns $(pacman -Qdtq) --noconfirm 2>/dev/null
        
        echo "Update completed!"
    fi
else
    echo "System is up to date!"
fi
```

#### Package Backup Script
```bash
#!/bin/bash
# backup-packages.sh

BACKUP_DIR="$HOME/arch-backups"
DATE=$(date +%Y%m%d)

mkdir -p "$BACKUP_DIR"

# Backup explicitly installed packages
pacman -Qqe > "$BACKUP_DIR/pkglist-explicit-$DATE.txt"

# Backup AUR packages
pacman -Qqm > "$BACKUP_DIR/pkglist-aur-$DATE.txt"

# Backup full package list
pacman -Qq > "$BACKUP_DIR/pkglist-full-$DATE.txt"

echo "Package lists backed up to $BACKUP_DIR"
```

### Pro Tips

#### Shortcuts and Aliases
```bash
# Add to ~/.bashrc or ~/.zshrc

# Pacman aliases
alias pacup='sudo pacman -Syu'
alias pacin='sudo pacman -S'
alias pacrm='sudo pacman -Rns'
alias pacsearch='pacman -Ss'
alias pacinfo='pacman -Si'
alias paclist='pacman -Q'
alias pacorphans='pacman -Qdt'
alias pacclean='sudo pacman -Scc'

# AUR helper aliases (if using yay)
alias yayup='yay -Syu'
alias yayin='yay -S'
alias yayrm='yay -Rns'

# System maintenance
alias update-system='sudo pacman -Syu && yay -Syu && sudo pacman -Sc && yay -Yc'
```

#### Performance Monitoring
```bash
# Monitor pacman downloads
sudo pacman -Syu --noconfirm 2>&1 | grep -E "(Downloading|%)"

# Check download speeds
sudo pacman -S speedtest-cli
speedtest

# Monitor system resources during updates
htop
```