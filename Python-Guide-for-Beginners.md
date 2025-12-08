# The Complete Python Guide for IT Professionals - ADHD-Friendly Edition

> **Note for ADHD Learners**: This guide is designed with you in mind. Each section is 2-3 hours long with extensive examples, clear explanations, and practical IT applications. Take breaks between sections, practice as you go, and don't worry about memorizing everything at once. Understanding comes through practice!

---

## 📚 Table of Contents

### **Part 1: Foundations (Beginner Level - 6-9 hours)**
1. [Introduction to Python and IT](#section-1-introduction-to-python-and-it)
2. [Setting Up Your Python Environment](#section-2-setting-up-your-python-environment)
3. [Variables, Data Types, and Basic Operations](#section-3-variables-data-types-and-basic-operations)
4. [Algebra Basics in Python - Beginner Level](#section-4-algebra-basics-in-python---beginner-level)
5. [Control Flow: Making Decisions](#section-5-control-flow-making-decisions)
6. [Functions: Reusable Code Blocks](#section-6-functions-reusable-code-blocks)

### **Part 2: Intermediate Concepts (6-9 hours)**
7. [Data Structures: Lists, Tuples, Dictionaries, Sets](#section-7-data-structures-lists-tuples-dictionaries-sets)
8. [Algebra in Python - Intermediate Level](#section-8-algebra-in-python---intermediate-level)
9. [File Handling and Data Management](#section-9-file-handling-and-data-management)
10. [Error Handling and Debugging](#section-10-error-handling-and-debugging)
11. [Modules, Packages, and Code Organization](#section-11-modules-packages-and-code-organization)
12. [Object-Oriented Programming (OOP)](#section-12-object-oriented-programming-oop)

### **Part 3: Advanced Topics (6-9 hours)**
13. [Algebra in Python - Advanced Level](#section-13-algebra-in-python---advanced-level)
14. [Advanced Python Features](#section-14-advanced-features)
15. [Python for IT: Networking, System Administration, Automation](#section-15-it-applications)
16. [Working with APIs and Web Services](#section-16-apis)
17. [Database Operations with Python](#section-17-databases)
18. [Security and Best Practices](#section-18-security)

### **Part 4: Reference and Troubleshooting**
19. [Complete Function Reference](#section-19-function-reference)
20. [Troubleshooting Common Issues](#section-20-troubleshooting-common-issues)
21. [IT-Specific Python Projects](#section-21-it-specific-python-projects)

---

<a name="section-1-introduction-to-python-and-it"></a>
## Section 1: Introduction to Python and IT
**Estimated Time: 2-3 hours**

### What is Python? (Simple Explanation)

Think of Python like a universal translator between you and computers. Just like you might use English to talk to people, Python is a language you use to tell computers what to do.

**Real-World Analogy**: Imagine you're a manager (you) giving instructions to employees (the computer). Python is the clear, simple way you write those instructions so the employees understand exactly what you want.

### Why Python is Perfect for IT

In IT (Information Technology), we deal with:
- **Servers**: Computers that provide services to other computers
- **Networks**: Connections between computers
- **Data**: Information that needs to be stored, processed, and analyzed
- **Automation**: Making computers do repetitive tasks automatically
- **Security**: Protecting systems and data

Python helps with ALL of these because:
1. **It's Simple**: Easy to read and write, even when you're tired
2. **It's Powerful**: Can do complex tasks with simple code
3. **It's Versatile**: Works on Windows, Linux, Mac, servers, cloud platforms
4. **It Has Libraries**: Pre-built tools for almost everything IT-related

### Real IT Examples Where Python is Used

**Example 1: Network Monitoring**
```python
# A simple network ping checker (we'll learn how to write this later)
# This checks if servers are responding
servers = ["192.168.1.1", "192.168.1.2", "google.com"]
for server in servers:
    if server_is_online(server):
        print(f"{server} is UP ✓")
    else:
        print(f"{server} is DOWN ✗")
```

> **🌐 Related Reading**: Learn more about networking fundamentals, IP addresses, and subnetting in the [Networking Fundamentals](Networking-Fundamentals:-TCP-IP,-DNS,-DHCP,-Routing,-Switching,-Firewalls) and [Subnet Notes for Beginners](Subnet-Notes-for-Beginners) guides.

**Example 2: Log File Analysis**
```python
# Analyzing server logs to find errors
# This reads log files and finds problems
log_file = open("server.log")
for line in log_file:
    if "ERROR" in line:
        print(f"Found error: {line}")
```

**Example 3: User Account Management**
```python
# Creating user accounts automatically
# Instead of clicking 100 times, Python does it in seconds
users = ["alice", "bob", "charlie"]
for username in users:
    create_user_account(username)
    print(f"Created account for {username}")
```

### Key Features of Python (Why It's Great for ADHD Learners)

1. **Readable Code**: Python looks almost like English
   ```python
   # Compare Python to other languages:
   # Python (easy to read):
   if user_age >= 18:
       print("You are an adult")
   
   # Other languages (harder to read):
   # if (user_age >= 18) { printf("You are an adult"); }
   ```

2. **No Semicolons or Braces**: Less punctuation to worry about
   ```python
   # Python uses indentation (spaces) instead
   if condition:
       do_something()
   ```

3. **Interactive Mode**: Test code immediately
   ```python
   # You can type code and see results instantly
   >>> 2 + 2
   4
   >>> print("Hello")
   Hello
   ```

4. **Helpful Error Messages**: Python tells you what went wrong
   ```python
   # If you make a mistake, Python explains it:
   >>> print(hello)
   NameError: name 'hello' is not defined
   # Python says: "I don't know what 'hello' means"
   ```

### Python Versions: Python 2 vs Python 3

**Important**: Always use Python 3! Python 2 is old and no longer supported.

- **Python 3.8+**: Current and recommended
- **Python 2.7**: Old, don't use this

### How Python Works (The Big Picture)

1. **You Write Code**: You type Python instructions in a file
2. **Python Interprets**: Python reads your code line by line
3. **Computer Executes**: The computer follows your instructions
4. **You See Results**: Output appears on screen or in files

**Visual Flow**:
```
Your Code → Python Interpreter → Computer → Results
   ↓              ↓                  ↓          ↓
hello.py    Reads & Understands   Executes   "Hello!"
```

### IT Career Paths Using Python

1. **System Administrator**: Automate server management
2. **Network Engineer**: Monitor and configure networks
3. **DevOps Engineer**: Automate deployments and infrastructure
4. **Security Analyst**: Analyze threats and vulnerabilities
5. **Data Analyst**: Process and analyze IT data
6. **Cloud Engineer**: Manage cloud infrastructure
7. **Automation Engineer**: Create scripts for repetitive tasks

### Your First Python Program (IT-Focused)

Let's write a program that checks if a website is accessible (a real IT task):

```python
# This is a comment - Python ignores it, but it helps you remember
# File: check_website.py

# Print a message to the user
print("IT System Checker")
print("=" * 50)  # Prints 50 equal signs

# Check if a website is up (we'll learn the real way later)
website = "google.com"
print(f"Checking {website}...")
print(f"Status: {website} is accessible ✓")

# Show system information
import platform  # This is a built-in module
print(f"\nSystem: {platform.system()}")
print(f"Python Version: {platform.python_version()}")
```

**What Each Line Does**:
- `#` = Comment (notes for humans, Python ignores these)
- `print()` = Display text on screen
- `f"..."` = Formatted string (we'll learn this in detail)
- `import platform` = Use a built-in tool
- `platform.system()` = Get operating system name

### Key Concepts to Remember

1. **Python is a tool**: Like a hammer for a carpenter, Python is a tool for IT professionals
2. **Readability matters**: Code should be easy to read, like a good book
3. **Practice is essential**: You learn by doing, not just reading
4. **Errors are normal**: Everyone makes mistakes, even experts
5. **IT focus**: Everything we learn applies to real IT tasks

### Practice Exercise (Take 10 minutes)

1. Open a text editor (Notepad, VS Code, or any editor)
2. Type this code:
   ```python
   print("Hello, IT World!")
   print("I'm learning Python for IT")
   print("This is my first program")
   ```
3. Save it as `hello_it.py`
4. We'll run it in the next section!

### Section Summary

- ✅ Python is a programming language for talking to computers
- ✅ Python is perfect for IT tasks (automation, monitoring, management)
- ✅ Python is simple and readable (great for ADHD learners)
- ✅ Always use Python 3 (not Python 2)
- ✅ Python reads your code and executes it
- ✅ IT professionals use Python for many different jobs

**Next**: We'll set up Python on your computer and run your first program!

---

<a name="section-2-setting-up-your-python-environment"></a>
## Section 2: Setting Up Your Python Environment
**Estimated Time: 2-3 hours**

### Why Setup Matters in IT

In IT, having the right tools installed correctly is crucial. A misconfigured Python environment can cause:
- Scripts that work on your computer but fail on servers
- Security vulnerabilities
- Compatibility issues
- Wasted time debugging setup problems

We'll set it up correctly from the start!

### Step 1: Installing Python

#### For Windows Users

1. **Download Python**:
   - Go to https://www.python.org/downloads/
   - Click "Download Python 3.x.x" (latest version)
   - The file will be something like `python-3.11.5-amd64.exe`

2. **Run the Installer**:
   - Double-click the downloaded file
   - **IMPORTANT**: Check "Add Python to PATH" (this is crucial!)
   - Click "Install Now"
   - Wait for installation to complete

3. **Verify Installation**:
   - Open Command Prompt (Press Windows key, type "cmd", press Enter)
   - Type: `python --version`
   - You should see: `Python 3.11.x` (or similar)

```bash
# In Command Prompt, type:
python --version
# Expected output: Python 3.11.5 (or similar)
```

4. **If Python Command Doesn't Work**:
   - Try: `py --version` (Windows sometimes uses 'py' instead)
   - If still not working, Python wasn't added to PATH
   - Reinstall and make sure "Add Python to PATH" is checked

#### For Linux Users

Most Linux distributions come with Python 3 pre-installed!

1. **Check if Python is installed**:
   ```bash
   python3 --version
   # or
   python --version
   ```

2. **If not installed, use your package manager**:
   ```bash
   # Ubuntu/Debian:
   sudo apt update
   sudo apt install python3 python3-pip
   
   # Fedora/RHEL:
   sudo dnf install python3 python3-pip
   
   # Arch Linux:
   sudo pacman -S python python-pip
   ```

3. **Verify installation**:
   ```bash
   python3 --version
   pip3 --version
   ```

#### For macOS Users

1. **Check if Python is installed**:
   ```bash
   python3 --version
   ```

2. **If not installed**:
   - Option 1: Use Homebrew (recommended)
     ```bash
     brew install python3
     ```
   - Option 2: Download from python.org (same as Windows)

3. **Verify installation**:
   ```bash
   python3 --version
   pip3 --version
   ```

### Step 2: Understanding PATH (Important IT Concept)

**What is PATH?**
PATH is like a phone book for your computer. When you type `python`, your computer looks in the PATH to find where Python is installed.

**Why it matters in IT**:
- Scripts need to find Python
- Automation tools need to locate Python
- Multiple Python versions can cause confusion

**Check your PATH**:
```bash
# Windows (Command Prompt):
echo %PATH%

# Linux/macOS:
echo $PATH
```

You should see Python's directory in the output.

### Step 3: Installing pip (Python Package Manager)

**What is pip?**
pip is like an app store for Python. It lets you install libraries (pre-written code) that others have created.

**Check if pip is installed**:
```bash
# Windows:
pip --version
# or
python -m pip --version

# Linux/macOS:
pip3 --version
# or
python3 -m pip --version
```

**If pip is not installed**:
```bash
# Windows:
python -m ensurepip --upgrade

# Linux:
sudo apt install python3-pip  # Ubuntu/Debian
sudo dnf install python3-pip  # Fedora

# macOS:
python3 -m ensurepip --upgrade
```

### Step 4: Choosing a Code Editor (IT Best Practice)

**Why a good editor matters**:
- Syntax highlighting (colors help you see errors)
- Auto-completion (saves typing)
- Error detection (catches mistakes early)
- File management (organize your scripts)

**Recommended Editors**:

1. **Visual Studio Code (VS Code)** - Best for beginners
   - Free, works on all platforms
   - Great Python support
   - Download: https://code.visualstudio.com/
   - Install Python extension after installing VS Code

2. **PyCharm** - Professional choice
   - Free Community Edition available
   - Built specifically for Python
   - Download: https://www.jetbrains.com/pycharm/

3. **Sublime Text** - Lightweight
   - Fast and simple
   - Good for quick edits

**For this guide**: We recommend VS Code with Python extension.

### Step 5: Setting Up VS Code for Python

1. **Install VS Code**: Download from https://code.visualstudio.com/

2. **Install Python Extension**:
   - Open VS Code
   - Click Extensions icon (left sidebar, or Ctrl+Shift+X)
   - Search for "Python"
   - Click "Install" on the official Python extension by Microsoft

3. **Configure Python Interpreter**:
   - Press Ctrl+Shift+P (Cmd+Shift+P on Mac)
   - Type "Python: Select Interpreter"
   - Choose your Python version (should show Python 3.x.x)

4. **Test Setup**:
   - Create a new file: `test.py`
   - Type: `print("VS Code works!")`
   - Press F5 or click Run
   - You should see output in the terminal

### Step 6: Using Python Interactive Mode (REPL)

**What is REPL?**
REPL = Read, Evaluate, Print, Loop
- You type code
- Python reads it
- Python executes it
- Python shows the result
- Loop repeats

**How to use it**:
```bash
# Open Python interactive mode:
python
# or
python3

# You'll see:
Python 3.11.5 (main, ...)
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

**Try these commands**:
```python
>>> 2 + 2
4
>>> print("Hello, IT World!")
Hello, IT World!
>>> name = "Python"
>>> print(f"Learning {name}")
Learning Python
>>> exit()  # or press Ctrl+D to exit
```

**Why REPL is useful**:
- Test code quickly
- Experiment without creating files
- Learn by trying things
- Debug small problems

### Step 7: Running Your First Python Script

**Create a test script**:

1. **Create a file**: `first_script.py`
2. **Add this code**:
   ```python
   # first_script.py
   # My first Python script for IT
   
   print("=" * 50)
   print("IT System Information")
   print("=" * 50)
   
   # Get system info
   import platform
   import sys
   
   print(f"Operating System: {platform.system()}")
   print(f"OS Version: {platform.version()}")
   print(f"Python Version: {sys.version}")
   print(f"Computer Name: {platform.node()}")
   print(f"Processor: {platform.processor()}")
   
   print("\n" + "=" * 50)
   print("Setup Complete! ✓")
   print("=" * 50)
   ```

3. **Run the script**:

   **Method 1: Command Line** (IT professionals use this)
   ```bash
   # Windows:
   python first_script.py
   
   # Linux/macOS:
   python3 first_script.py
   ```

   **Method 2: VS Code**:
   - Open the file in VS Code
   - Press F5 or click the Run button
   - Output appears in the terminal

   **Method 3: Double-click** (Windows only):
   - Double-click the `.py` file
   - Window opens and closes quickly (add `input()` at end to keep it open)

**Expected Output**:
```
==================================================
IT System Information
==================================================
Operating System: Windows
OS Version: 10.0.19045
Python Version: 3.11.5
Computer Name: YOUR-COMPUTER-NAME
Processor: Intel64 Family 6 Model ...

==================================================
Setup Complete! ✓
==================================================
```

### Step 8: Virtual Environments (Advanced but Important)

**What is a virtual environment?**
Think of it as a separate, isolated workspace for each project. Like having different toolboxes for different jobs.

**Why IT professionals need this**:
- Different projects need different library versions
- Prevents conflicts between projects
- Makes deployment easier
- Industry standard practice

**Create a virtual environment**:
```bash
# Windows:
python -m venv my_project_env

# Linux/macOS:
python3 -m venv my_project_env
```

**Activate virtual environment**:
```bash
# Windows (Command Prompt):
my_project_env\Scripts\activate

# Windows (PowerShell):
my_project_env\Scripts\Activate.ps1

# Linux/macOS:
source my_project_env/bin/activate
```

**When activated, you'll see**:
```bash
(my_project_env) C:\Users\YourName>
# The (my_project_env) shows you're in the virtual environment
```

**Deactivate**:
```bash
deactivate
```

**Install packages in virtual environment**:
```bash
pip install requests  # Example: install requests library
```

### Step 9: Installing Common IT Libraries

**Essential libraries for IT work**:

```bash
# Make sure virtual environment is activated first!

# For network operations:
pip install requests

# For SSH connections:
pip install paramiko

# For system information:
pip install psutil

# For working with dates/times:
pip install python-dateutil

# For configuration files:
pip install configparser  # Usually built-in, but good to verify

# For working with JSON (data format):
# json is built-in, no install needed

# For working with CSV files:
# csv is built-in, no install needed
```

**Verify installation**:
```python
# test_imports.py
try:
    import requests
    print("✓ requests installed")
except ImportError:
    print("✗ requests not installed")

try:
    import paramiko
    print("✓ paramiko installed")
except ImportError:
    print("✗ paramiko not installed")

try:
    import psutil
    print("✓ psutil installed")
except ImportError:
    print("✗ psutil not installed")
```

### Step 10: Common Setup Issues and Solutions

**Problem 1: "python is not recognized"**
- **Solution**: Python not in PATH
  - Reinstall Python
  - Check "Add Python to PATH" during installation
  - Or manually add Python to PATH

**Problem 2: "pip is not recognized"**
- **Solution**: 
  ```bash
  python -m ensurepip --upgrade
  # Then use: python -m pip install package_name
  ```

**Problem 3: "Permission denied" (Linux/macOS)**
- **Solution**: Don't use sudo with pip in virtual environments
  ```bash
  # Wrong:
  sudo pip install package
  
  # Right:
  pip install package  # In virtual environment
  ```

**Problem 4: Multiple Python versions**
- **Solution**: Use `python3` explicitly
  ```bash
  python3 --version
  python3 script.py
  pip3 install package
  ```

**Problem 5: VS Code not finding Python**
- **Solution**: 
  1. Press Ctrl+Shift+P
  2. Type "Python: Select Interpreter"
  3. Choose the correct Python version
  4. Restart VS Code

### Practice Exercises

**Exercise 1: Verify Your Setup**
```python
# Create: verify_setup.py
import sys
import platform

print("Python Setup Verification")
print("-" * 40)
print(f"Python Version: {sys.version}")
print(f"Platform: {platform.platform()}")
print(f"Executable: {sys.executable}")
print("-" * 40)
print("If you see this, setup is working! ✓")
```

**Exercise 2: Test pip**
```bash
# Install a test package:
pip install requests

# Verify it works:
python -c "import requests; print('pip works!')"
```

**Exercise 3: Create Your First IT Script**
```python
# Create: system_check.py
import platform
import sys
import os

print("IT System Check")
print("=" * 50)
print(f"OS: {platform.system()} {platform.release()}")
print(f"Python: {sys.version.split()[0]}")
print(f"Current Directory: {os.getcwd()}")
print(f"User: {os.getenv('USER', os.getenv('USERNAME', 'Unknown'))}")
print("=" * 50)
print("System check complete!")
```

### Section Summary

- ✅ Python installed and verified
- ✅ pip (package manager) working
- ✅ Code editor set up (VS Code recommended)
- ✅ Can run Python scripts
- ✅ Understand virtual environments
- ✅ Know how to install libraries
- ✅ Can troubleshoot common issues

**Key IT Concepts Learned**:
- PATH environment variable
- Virtual environments (project isolation)
- Package management (pip)
- Command-line usage (essential for IT)

**Next**: We'll learn about variables, data types, and how to store information in Python!

---

<a name="section-3-variables-data-types-and-basic-operations"></a>
## Section 3: Variables, Data Types, and Basic Operations
**Estimated Time: 2-3 hours**

### What is a Variable? (Simple Explanation)

Think of a variable like a labeled box where you store things.

**Real-World Analogy**:
- You have a box labeled "server_name"
- You put "web-server-01" inside it
- Later, you can look in the box to see what's inside
- You can also change what's in the box

**In Python**:
```python
# Create a variable (box) called server_name
# Put the value "web-server-01" in it
server_name = "web-server-01"

# Look at what's in the box
print(server_name)  # Output: web-server-01

# Change what's in the box
server_name = "web-server-02"
print(server_name)  # Output: web-server-02
```

### Why Variables Matter in IT

In IT, we constantly work with changing data:
- Server names change
- IP addresses vary
- User counts fluctuate
- File sizes differ
- Status values update

Variables let us store and use this changing information.

**IT Example**:
```python
# Instead of typing the same thing over and over:
print("Checking server web-server-01...")
print("Server web-server-01 is online")
print("Backing up web-server-01")

# Use a variable (much better!):
server = "web-server-01"
print(f"Checking server {server}...")
print(f"Server {server} is online")
print(f"Backing up {server}")

# Now changing the server name is easy:
server = "web-server-02"  # Just change one line!
```

### Variable Naming Rules (Important!)

**Rules you MUST follow**:
1. **Start with a letter or underscore**: `server_name` ✓, `_temp` ✓
2. **Can contain letters, numbers, underscores**: `server_01` ✓, `ip_address` ✓
3. **Cannot start with a number**: `1server` ✗
4. **Cannot use spaces**: `server name` ✗ (use `server_name` instead)
5. **Cannot use Python keywords**: `if`, `for`, `print`, etc. are reserved

**Good Variable Names** (IT Examples):
```python
server_name = "web-01"
ip_address = "192.168.1.1"
user_count = 150
is_online = True
max_connections = 1000
backup_file_path = "/backups/data.db"
```

**Bad Variable Names**:
```python
# Don't do this:
1server = "web-01"        # Starts with number
server name = "web-01"    # Has space
if = "web-01"             # Uses keyword
print = "web-01"          # Uses built-in function name
```

**Naming Conventions (Best Practices)**:
```python
# Use lowercase with underscores (snake_case):
server_name = "web-01"
user_count = 100
is_active = True

# For constants (values that don't change), use UPPERCASE:
MAX_CONNECTIONS = 1000
DEFAULT_PORT = 8080
API_BASE_URL = "https://api.example.com"

# For class names, use PascalCase (we'll learn classes later):
class ServerManager:
    pass
```

### Data Types: What Can You Store?

Python has several data types. Think of them as different types of boxes:
- **String**: Text (like server names)
- **Integer**: Whole numbers (like user counts)
- **Float**: Decimal numbers (like file sizes in MB)
- **Boolean**: True or False (like is server online?)
- **List**: Collection of items (like list of servers)
- **Dictionary**: Key-value pairs (like server configs)
- **None**: Empty/nothing

### Type 1: Strings (Text Data)

**What is a string?**
A string is text - letters, numbers, symbols, anything you can type.

**Creating Strings**:
```python
# Three ways to create strings:

# Single quotes:
server_name = 'web-server-01'

# Double quotes:
server_name = "web-server-01"

# Triple quotes (for multi-line):
message = """This is a long message
that spans multiple lines.
Useful for documentation."""

# All three work the same for simple strings
```

**IT String Examples**:
```python
# Server information
hostname = "web-server-01.example.com"
ip_address = "192.168.1.100"
domain = "example.com"
error_message = "Connection timeout after 30 seconds"
log_entry = "2024-01-15 10:30:45 - User login successful"
```

**String Operations** (Common IT Tasks):

```python
# 1. Concatenation (joining strings)
server = "web"
number = "01"
full_name = server + "-" + number  # "web-01"

# 2. String formatting (f-strings - recommended!)
server_name = "web-server-01"
status = "online"
message = f"Server {server_name} is {status}"
# Output: "Server web-server-01 is online"

# 3. String methods (built-in functions for strings)
hostname = "Web-Server-01"

# Convert to uppercase
print(hostname.upper())        # "WEB-SERVER-01"

# Convert to lowercase
print(hostname.lower())        # "web-server-01"

# Capitalize first letter
print(hostname.capitalize())   # "Web-server-01"

# Replace text
url = "http://example.com"
secure_url = url.replace("http", "https")  # "https://example.com"

# Find text
log = "ERROR: Database connection failed"
if "ERROR" in log:
    print("Found an error!")

# Split string
ip = "192.168.1.1"
parts = ip.split(".")  # ["192", "168", "1", "1"]

# Join strings
parts = ["192", "168", "1", "1"]
ip = ".".join(parts)  # "192.168.1.1"

# Strip whitespace (remove spaces)
user_input = "  admin  "
clean_input = user_input.strip()  # "admin"

# Check if string starts/ends with something
filename = "backup_2024.db"
if filename.startswith("backup"):
    print("This is a backup file")
if filename.endswith(".db"):
    print("This is a database file")
```

**Complete String Method Reference**:
```python
text = "  Hello IT World  "

# Case conversion
text.upper()           # "  HELLO IT WORLD  "
text.lower()           # "  hello it world  "
text.title()           # "  Hello It World  "
text.capitalize()      # "  hello it world  "
text.swapcase()        # "  hELLO it wORLD  "

# Whitespace
text.strip()           # "Hello IT World" (remove both sides)
text.lstrip()          # "Hello IT World  " (remove left)
text.rstrip()          # "  Hello IT World" (remove right)

# Finding and replacing
text.find("IT")        # 7 (position of "IT")
text.replace("IT", "Python")  # "  Hello Python World  "
text.count("l")        # 3 (count occurrences)

# Checking content
text.startswith("Hello")  # False (has leading spaces)
text.endswith("World")    # False (has trailing spaces)
"IT" in text            # True
text.isdigit()          # False (not all digits)
text.isalpha()          # False (has spaces)

# Splitting and joining
"server1,server2,server3".split(",")  # ["server1", "server2", "server3"]
"-".join(["192", "168", "1", "1"])    # "192-168-1-1"

# Formatting
"Server: {}".format("web-01")         # "Server: web-01"
f"Server: {'web-01'}"                 # "Server: web-01" (f-string)
```

### Type 2: Integers (Whole Numbers)

**What is an integer?**
Whole numbers: -5, 0, 1, 100, 1000 (no decimals)

**IT Integer Examples**:
```python
# Server counts
total_servers = 25
active_servers = 20
offline_servers = 5

# User counts
total_users = 1500
active_users = 1200
inactive_users = 300

# Network ports
http_port = 80
https_port = 443
ssh_port = 22
database_port = 3306
```

> **🌐 Related Reading**: Understanding network ports and protocols? Check the [Networking Fundamentals](Networking-Fundamentals:-TCP-IP,-DNS,-DHCP,-Routing,-Switching,-Firewalls) guide for detailed explanations.

# File sizes (in bytes)
file_size = 1048576  # 1 MB
max_file_size = 1073741824  # 1 GB

# Connection limits
max_connections = 1000
current_connections = 750
available_connections = 250
```

**Integer Operations**:
```python
# Basic math
a = 10
b = 3

print(a + b)   # 13 (addition)
print(a - b)   # 7 (subtraction)
print(a * b)   # 30 (multiplication)
print(a / b)   # 3.333... (division - returns float!)
print(a // b)  # 3 (floor division - whole number result)
print(a % b)   # 1 (modulus - remainder)
print(a ** b)  # 1000 (exponentiation - a to the power of b)

# IT Example: Calculate server capacity
total_capacity = 1000
used_capacity = 750
available = total_capacity - used_capacity  # 250
usage_percent = (used_capacity / total_capacity) * 100  # 75.0
```

**Integer Functions**:
```python
# Convert string to integer
port_string = "8080"
port_number = int(port_string)  # 8080 (as integer)

# Get absolute value
negative = -10
positive = abs(negative)  # 10

# Maximum and minimum
servers = [10, 25, 5, 30, 15]
max_servers = max(servers)  # 30
min_servers = min(servers)  # 5

# Round numbers
usage = 75.678
rounded = round(usage)      # 76
rounded_2 = round(usage, 2) # 75.68 (2 decimal places)

# Power function
result = pow(2, 8)  # 256 (2 to the power of 8)
# Same as: 2 ** 8
```

### Type 3: Floats (Decimal Numbers)

**What is a float?**
Numbers with decimal points: 3.14, 0.5, 100.75, -10.5

**IT Float Examples**:
```python
# File sizes (in MB, GB)
file_size_mb = 125.5
disk_space_gb = 500.75
memory_usage_gb = 8.25

# Network speeds (in Mbps)
download_speed = 100.5
upload_speed = 25.75

# CPU usage percentages
cpu_usage = 45.67
memory_usage = 62.34
disk_usage = 78.91

# Response times (in seconds)
response_time = 0.125
ping_time = 12.5  # milliseconds
```

**Float Operations**:
```python
# Same operations as integers
a = 10.5
b = 3.2

print(a + b)   # 13.7
print(a - b)   # 7.3
print(a * b)   # 33.6
print(a / b)   # 3.28125
print(a // b)  # 3.0 (floor division)
print(a % b)   # 0.8999999999999995 (modulus)
print(a ** b)   # 1737.8... (exponentiation)

# Be careful with float precision!
result = 0.1 + 0.2
print(result)  # 0.30000000000000004 (not exactly 0.3!)
# This is normal in programming - floats are approximations
```

**Converting Between Types**:
```python
# String to float
size_string = "125.5"
size_float = float(size_string)  # 125.5

# Integer to float
count = 100
count_float = float(count)  # 100.0

# Float to integer (truncates, doesn't round)
usage = 75.9
usage_int = int(usage)  # 75 (not 76!)

# Better: round first
usage_int = int(round(usage))  # 76
```

### Type 4: Booleans (True or False)

**What is a boolean?**
A boolean has only two values: `True` or `False`. Think of it as a light switch - it's either ON (True) or OFF (False).

**IT Boolean Examples**:
```python
# Server status
is_online = True
is_offline = False

# Service status
is_running = True
is_stopped = False

# User permissions
has_admin_access = True
can_delete_files = False
is_authenticated = True

# Feature flags
feature_enabled = True
maintenance_mode = False
debug_mode = True
```

**Boolean Operations**:
```python
# Comparison operators (return True or False)
a = 10
b = 5

print(a == b)   # False (equal to)
print(a != b)   # True (not equal to)
print(a > b)    # True (greater than)
print(a < b)    # False (less than)
print(a >= b)   # True (greater than or equal)
print(a <= b)   # False (less than or equal)

# Logical operators
x = True
y = False

print(x and y)  # False (both must be True)
print(x or y)   # True (at least one must be True)
print(not x)    # False (opposite)

# IT Example: Check server status
server_online = True
database_connected = True
cache_available = False

# All services must be online
all_services_up = server_online and database_connected and cache_available
# False (because cache is not available)

# At least one service is up
any_service_up = server_online or database_connected or cache_available
# True (server and database are up)
```

**Boolean in Conditions** (We'll learn this more in control flow):
```python
# Check if server is online
is_online = True

if is_online:
    print("Server is running")
else:
    print("Server is down")

# Check multiple conditions
cpu_usage = 85.5
memory_usage = 90.2

if cpu_usage > 80 and memory_usage > 80:
    print("WARNING: High resource usage!")
```

### Type 5: None (Nothing/Empty)

**What is None?**
`None` represents "nothing" or "no value". It's like an empty box.

**IT None Examples**:
```python
# When a value hasn't been set yet
server_name = None  # Will be set later

# When a function doesn't return anything
def check_server():
    # ... check code ...
    return None  # No result yet

# When a configuration is missing
backup_location = None  # Not configured
```

**Checking for None**:
```python
value = None

# Check if value is None
if value is None:
    print("No value set")

# Set a default if None
server_name = None
display_name = server_name or "Unknown Server"  # "Unknown Server"

# Common pattern in IT scripts
config_value = get_config("setting")  # Might return None
if config_value is not None:
    use_config(config_value)
else:
    use_default()
```

### Type Checking (Finding Out What Type Something Is)

**How to check data types**:
```python
# Use type() function
server_name = "web-01"
print(type(server_name))  # <class 'str'>

user_count = 100
print(type(user_count))   # <class 'int'>

file_size = 125.5
print(type(file_size))    # <class 'float'>

is_online = True
print(type(is_online))    # <class 'bool'>

# Use isinstance() for checking (better for code)
if isinstance(server_name, str):
    print("It's a string!")

if isinstance(user_count, int):
    print("It's an integer!")
```

### Type Conversion (Changing Types)

**Converting between types**:
```python
# String to number
port_str = "8080"
port_int = int(port_str)      # 8080 (integer)
size_str = "125.5"
size_float = float(size_str)  # 125.5 (float)

# Number to string
port = 8080
port_str = str(port)          # "8080" (string)
size = 125.5
size_str = str(size)          # "125.5" (string)

# Number to number
count = 100
count_float = float(count)    # 100.0
usage = 75.9
usage_int = int(usage)        # 75 (truncates!)

# Boolean conversion
print(bool(1))        # True
print(bool(0))        # False
print(bool(""))       # False (empty string)
print(bool("text"))   # True (non-empty string)
print(bool(None))     # False

# Common IT conversion
port_input = input("Enter port: ")  # Returns string
port = int(port_input)  # Convert to integer
```

### Complete IT Example: System Information Script

```python
# system_info.py
# Demonstrates all data types in an IT context

# Strings
hostname = "web-server-01"
domain = "example.com"
full_hostname = f"{hostname}.{domain}"

# Integers
total_servers = 25
active_servers = 20
offline_servers = total_servers - active_servers

# Floats
cpu_usage = 45.67
memory_usage = 62.34
disk_usage = 78.91

# Booleans
is_online = True
maintenance_mode = False
backup_enabled = True

# None
last_backup = None  # Not set yet

# Display information
print("=" * 60)
print("SYSTEM INFORMATION")
print("=" * 60)
print(f"Hostname: {full_hostname}")
print(f"Total Servers: {total_servers}")
print(f"Active Servers: {active_servers}")
print(f"Offline Servers: {offline_servers}")
print(f"\nResource Usage:")
print(f"  CPU: {cpu_usage}%")
print(f"  Memory: {memory_usage}%")
print(f"  Disk: {disk_usage}%")
print(f"\nStatus:")
print(f"  Online: {is_online}")
print(f"  Maintenance Mode: {maintenance_mode}")
print(f"  Backup Enabled: {backup_enabled}")
print(f"  Last Backup: {last_backup or 'Never'}")
print("=" * 60)

# Type checking
print("\nData Types:")
print(f"hostname is {type(hostname).__name__}")
print(f"total_servers is {type(total_servers).__name__}")
print(f"cpu_usage is {type(cpu_usage).__name__}")
print(f"is_online is {type(is_online).__name__}")
```

### Practice Exercises

**Exercise 1: Server Information**
```python
# Create variables for:
# - Server name (string)
# - IP address (string)
# - Port number (integer)
# - Is online (boolean)
# - CPU usage (float)
# Display all information in a formatted way
```

**Exercise 2: Type Conversion**
```python
# Get user input (always a string)
# Convert to appropriate types:
# - Port number (string to int)
# - File size (string to float)
# - Status (string to boolean)
```

**Exercise 3: String Operations**
```python
# Take an IP address like "192.168.1.1"
# Split it into parts
# Join it back with dashes: "192-168-1-1"
# Convert to uppercase
```

### Section Summary

- ✅ Variables are labeled boxes for storing data
- ✅ Variable names must follow rules (no spaces, no keywords, etc.)
- ✅ Python has multiple data types: str, int, float, bool, None
- ✅ Strings are for text, integers for whole numbers, floats for decimals
- ✅ Booleans are True/False values
- ✅ None represents "nothing"
- ✅ You can convert between types
- ✅ You can check what type something is

**Key IT Concepts**:
- Server names, IPs, ports stored as strings/ints
- Status values stored as booleans
- Resource usage stored as floats
- Type conversion needed when reading user input or files

**Next**: We'll learn algebra basics in Python and how math applies to IT!

---

<a name="section-4-algebra-basics-in-python---beginner-level"></a>
## Section 4: Algebra Basics in Python - Beginner Level
**Estimated Time: 2-3 hours**

> **📚 Related Reading**: For a deeper dive into algebra concepts, see the [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) wiki page.

### Why Algebra Matters in IT

Algebra is everywhere in IT:
- **Network calculations**: Subnet masks, IP ranges
- **Performance metrics**: CPU usage, bandwidth calculations
- **Capacity planning**: Storage, memory, user limits
- **Security**: Encryption, hashing algorithms
- **Automation**: Formulas for scaling resources

**Real IT Example**: Calculating server capacity
```python
# If each user needs 50MB and you have 10GB available:
users_per_gb = 1000 / 50  # 20 users per GB
total_capacity_gb = 10
max_users = users_per_gb * total_capacity_gb  # 200 users
```

> **📚 Related Reading**: Need help with these calculations? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) covers working with formulas and solving equations step-by-step.

### Basic Arithmetic Operations

**The Four Basic Operations**:

```python
# Addition (+)
a = 10
b = 5
result = a + b  # 15

# Subtraction (-)
result = a - b  # 5

# Multiplication (*)
result = a * b  # 50

# Division (/)
result = a / b  # 2.0 (always returns float!)

# Floor Division (//) - whole number division
result = a // b  # 2 (integer result)

# Modulus (%) - remainder
result = a % b   # 0 (10 divided by 5 = 2 remainder 0)
result = 10 % 3  # 1 (10 divided by 3 = 3 remainder 1)

# Exponentiation (**) - power
result = a ** b  # 100000 (10 to the power of 5)
result = 2 ** 8   # 256 (2 to the power of 8)
```

**IT Examples of Each Operation**:

```python
# Addition: Adding servers
current_servers = 10
new_servers = 5
total_servers = current_servers + new_servers  # 15

# Subtraction: Removing capacity
total_storage = 1000  # GB
used_storage = 750     # GB
available_storage = total_storage - used_storage  # 250 GB

# Multiplication: Calculating total bandwidth
servers = 10
bandwidth_per_server = 100  # Mbps
total_bandwidth = servers * bandwidth_per_server  # 1000 Mbps

# Division: Average response time
total_time = 500  # milliseconds
requests = 100
avg_response_time = total_time / requests  # 5.0 ms per request

# Floor Division: Servers per rack
total_servers = 47
servers_per_rack = 20
full_racks = total_servers // servers_per_rack  # 2 full racks

# Modulus: Remaining servers
remaining_servers = total_servers % servers_per_rack  # 7 servers

# Exponentiation: Calculating binary values (important for networking!)
bits = 8
possible_values = 2 ** bits  # 256 (for 8-bit numbers)
```

### Order of Operations (PEMDAS)

**Remember**: Python follows math rules (PEMDAS):
- **P**arentheses
- **E**xponents
- **M**ultiplication / **D**ivision (left to right)
- **A**ddition / **S**ubtraction (left to right)

```python
# Example 1: Without parentheses
result = 2 + 3 * 4
# Step 1: 3 * 4 = 12
# Step 2: 2 + 12 = 14
print(result)  # 14

# Example 2: With parentheses
result = (2 + 3) * 4
# Step 1: 2 + 3 = 5
# Step 2: 5 * 4 = 20
print(result)  # 20

# IT Example: Calculate total cost
servers = 10
cost_per_server = 100
setup_fee = 500
total_cost = servers * cost_per_server + setup_fee  # 1500
# vs
total_cost_with_discount = (servers * cost_per_server) * 0.9 + setup_fee  # 1400
```

### Variables in Algebra

**Using Variables in Calculations**:

```python
# Basic variable assignment and calculation
x = 10
y = 5
z = x + y  # 15

# You can reuse variables
x = x + 5  # x is now 15 (add 5 to current value)
x += 5     # Same as above (shorthand)

# IT Example: Tracking server resources
cpu_usage = 45.5
memory_usage = 62.3
disk_usage = 78.9

# Calculate average usage
total_usage = cpu_usage + memory_usage + disk_usage
average_usage = total_usage / 3  # 62.233...

# Update values
cpu_usage += 5.2  # CPU usage increased
memory_usage -= 2.1  # Memory usage decreased
```

**Shorthand Operators** (Common in IT Scripts):

```python
# Instead of: x = x + 5
x += 5  # Add and assign

# Instead of: x = x - 5
x -= 5  # Subtract and assign

# Instead of: x = x * 5
x *= 5  # Multiply and assign

# Instead of: x = x / 5
x /= 5  # Divide and assign

# Instead of: x = x // 5
x //= 5  # Floor divide and assign

# Instead of: x = x % 5
x %= 5  # Modulus and assign

# Instead of: x = x ** 5
x **= 5  # Power and assign

# IT Example: Updating connection count
connections = 100
connections += 10   # 110 (10 new connections)
connections -= 5    # 105 (5 connections closed)
connections *= 2    # 210 (doubled)
connections //= 3   # 70 (divide by 3, whole number)
```

### Solving Simple Equations

**Basic Equation Solving**:

```python
# Example 1: Solve for x in: x + 5 = 10
# x = 10 - 5
x = 10 - 5  # x = 5

# Example 2: Solve for x in: x * 3 = 15
# x = 15 / 3
x = 15 / 3  # x = 5.0

# Example 3: Solve for x in: 2 * x + 3 = 13
# 2 * x = 13 - 3
# 2 * x = 10
# x = 10 / 2
x = (13 - 3) / 2  # x = 5.0

# IT Example: Calculate required servers
# Formula: total_users / users_per_server = servers_needed
total_users = 1000
users_per_server = 50
servers_needed = total_users / users_per_server  # 20.0

# Round up (always need whole servers)
import math
servers_needed = math.ceil(total_users / users_per_server)  # 20
```

### Working with Formulas

**Common IT Formulas**:

```python
# 1. Calculate percentage
part = 750
whole = 1000
percentage = (part / whole) * 100  # 75.0%

# 2. Calculate percentage of a number
number = 1000
percentage = 75
result = (percentage / 100) * number  # 750 (75% of 1000)

# 3. Calculate average
values = [45, 62, 78, 55, 90]
average = sum(values) / len(values)  # 66.0

# 4. Calculate total from percentage
# If 75% = 750, what is 100%?
known_part = 750
known_percentage = 75
total = (known_part / known_percentage) * 100  # 1000

# 5. Calculate growth rate
old_value = 1000
new_value = 1200
growth = ((new_value - old_value) / old_value) * 100  # 20% growth

# 6. Calculate compound values
# If something increases by 10% each year for 3 years:
initial = 1000
rate = 0.10  # 10%
years = 3
final = initial * (1 + rate) ** years  # 1331.0
```

**Complete IT Formula Examples**:

```python
# Formula 1: Bandwidth calculation
# Bandwidth (Mbps) = (File Size in MB * 8) / Time in seconds
file_size_mb = 100
time_seconds = 10
bandwidth_mbps = (file_size_mb * 8) / time_seconds  # 80 Mbps

# Formula 2: Storage efficiency
# Efficiency = (Used Space / Total Space) * 100
used_gb = 750
total_gb = 1000
efficiency = (used_gb / total_gb) * 100  # 75%

# Formula 3: Response time average
response_times = [12, 15, 18, 14, 16, 20, 13]  # milliseconds
avg_response = sum(response_times) / len(response_times)  # 15.43 ms

# Formula 4: Uptime percentage
# Uptime % = (Uptime seconds / Total seconds) * 100
uptime_seconds = 2592000  # 30 days
total_seconds = 2592000
downtime_seconds = 3600   # 1 hour
actual_uptime = uptime_seconds - downtime_seconds
uptime_percentage = (actual_uptime / total_seconds) * 100  # 99.86%

# Formula 5: Cost per user
total_cost = 10000
total_users = 500
cost_per_user = total_cost / total_users  # $20 per user
```

### Working with Negative Numbers

**Negative Numbers in IT**:

```python
# Negative numbers are valid
temperature = -10  # Below freezing
debt = -5000       # Owing money
loss = -100        # Negative profit

# Operations with negatives
a = 10
b = -5

print(a + b)   # 5 (10 + (-5) = 5)
print(a - b)   # 15 (10 - (-5) = 15)
print(a * b)   # -50 (10 * (-5) = -50)
print(a / b)   # -2.0 (10 / (-5) = -2.0)

# Absolute value (distance from zero)
print(abs(-10))   # 10
print(abs(10))    # 10
print(abs(-5.5))  # 5.5

# IT Example: Temperature monitoring
server_temp = -5  # Below freezing (problem!)
if server_temp < 0:
    print("WARNING: Server temperature is below freezing!")

# IT Example: Profit/Loss calculation
revenue = 10000
expenses = 12000
profit = revenue - expenses  # -2000 (loss)
if profit < 0:
    print(f"Loss of ${abs(profit)}")
```

### Working with Decimals and Precision

**Decimal Operations**:

```python
# Floats can have precision issues (normal in programming)
result = 0.1 + 0.2
print(result)  # 0.30000000000000004 (not exactly 0.3!)

# For precise calculations, use rounding
result = round(0.1 + 0.2, 2)  # 0.3

# IT Example: Precise calculations
cpu_usage = 45.67890123
rounded_cpu = round(cpu_usage, 2)  # 45.68 (2 decimal places)

# Formatting for display
print(f"CPU Usage: {cpu_usage:.2f}%")  # "CPU Usage: 45.68%"

# Multiple decimal places
disk_usage = 78.9123456
print(f"Disk Usage: {disk_usage:.1f}%")   # "Disk Usage: 78.9%"
print(f"Disk Usage: {disk_usage:.3f}%")   # "Disk Usage: 78.912%"
```

### Math Module (Built-in Functions)

**Using Python's Math Module**:

```python
import math

# Basic functions
print(math.sqrt(25))        # 5.0 (square root)
print(math.pow(2, 8))       # 256.0 (2 to the power of 8)
print(math.abs(-10))       # Error! Use abs() not math.abs()
print(abs(-10))             # 10 (abs is built-in)

# Rounding functions
print(math.ceil(4.2))      # 5 (round up)
print(math.floor(4.8))      # 4 (round down)
print(round(4.5))           # 4 (rounds to nearest, .5 rounds to even)

# Constants
print(math.pi)              # 3.141592653589793
print(math.e)               # 2.718281828459045

# Trigonometric functions (for advanced calculations)
print(math.sin(math.pi / 2))  # 1.0
print(math.cos(0))            # 1.0

# Logarithmic functions
print(math.log(100, 10))    # 2.0 (log base 10 of 100)
print(math.log10(100))      # 2.0 (log base 10)
print(math.log2(8))         # 3.0 (log base 2)

# IT Example: Calculate server capacity
import math

# If each server handles 50 users and you need 247 users:
users_needed = 247
users_per_server = 50
servers_needed = math.ceil(users_needed / users_per_server)  # 5 servers
# (Can't have 4.94 servers, need to round up!)
```

### Complete Beginner Algebra Example

```python
# algebra_basics.py
# Complete example showing algebra in IT context

# Problem: Calculate server resource requirements
# Given:
# - Each user needs 50MB storage
# - Each user needs 0.5% CPU
# - Each user needs 2MB RAM
# Calculate for 1000 users

# Define constants
users = 1000
storage_per_user_mb = 50
cpu_per_user_percent = 0.5
ram_per_user_mb = 2

# Calculate totals
total_storage_mb = users * storage_per_user_mb
total_storage_gb = total_storage_mb / 1024  # Convert to GB
total_cpu_percent = users * cpu_per_user_percent
total_ram_mb = users * ram_per_user_mb
total_ram_gb = total_ram_mb / 1024

# Display results
print("=" * 60)
print("SERVER RESOURCE CALCULATION")
print("=" * 60)
print(f"Number of Users: {users:,}")
print(f"\nStorage Requirements:")
print(f"  Per User: {storage_per_user_mb} MB")
print(f"  Total: {total_storage_mb:,} MB ({total_storage_gb:.2f} GB)")
print(f"\nCPU Requirements:")
print(f"  Per User: {cpu_per_user_percent}%")
print(f"  Total: {total_cpu_percent}%")
print(f"\nRAM Requirements:")
print(f"  Per User: {ram_per_user_mb} MB")
print(f"  Total: {total_ram_mb:,} MB ({total_ram_gb:.2f} GB)")
print("=" * 60)

# Calculate if current server can handle it
current_cpu = 40  # 40% currently used
current_ram_gb = 8  # 8 GB currently used
current_storage_gb = 200  # 200 GB currently used

available_cpu = 100 - current_cpu  # 60% available
if total_cpu_percent <= available_cpu:
    print(f"✓ CPU: Sufficient ({available_cpu}% available)")
else:
    print(f"✗ CPU: Insufficient (need {total_cpu_percent}%, have {available_cpu}%)")

if total_ram_gb <= (16 - current_ram_gb):  # Assuming 16GB total
    print(f"✓ RAM: Sufficient")
else:
    print(f"✗ RAM: Insufficient")

if total_storage_gb <= (500 - current_storage_gb):  # Assuming 500GB total
    print(f"✓ Storage: Sufficient")
else:
    print(f"✗ Storage: Insufficient")
```

### Practice Exercises

**Exercise 1: Basic Calculations**
```python
# Calculate:
# - Total bandwidth if 10 servers each provide 100 Mbps
# - Average response time from: [12, 15, 18, 14, 16] milliseconds
# - Storage efficiency: 750 GB used out of 1000 GB total
```

**Exercise 2: Formula Application**
```python
# If a server costs $1000 and handles 50 users:
# - What's the cost per user?
# - How many servers needed for 247 users?
# - What's the total cost for those servers?
```

**Exercise 3: Percentage Calculations**
```python
# Calculate:
# - What percentage is 750 out of 1000?
# - What is 75% of 1000?
# - If 75% = 750, what is 100%?
```

### Section Summary

- ✅ Basic arithmetic: +, -, *, /, //, %, **
- ✅ Order of operations (PEMDAS)
- ✅ Variables in calculations
- ✅ Shorthand operators (+=, -=, etc.)
- ✅ Solving simple equations
- ✅ Working with formulas
- ✅ Negative numbers
- ✅ Decimal precision
- ✅ Math module functions

**Key IT Applications**:
- Resource calculations (CPU, RAM, storage)
- Capacity planning
- Performance metrics
- Cost calculations
- Percentage calculations

**Next**: We'll learn control flow - how to make decisions in your code!

---

<a name="section-5-control-flow-making-decisions"></a>
## Section 5: Control Flow: Making Decisions
**Estimated Time: 2-3 hours**

### What is Control Flow?

Control flow is how your program makes decisions and repeats actions. Think of it like a flowchart:
- **If this condition is true, do this**
- **Otherwise, do that**
- **Repeat this action X times**
- **Keep doing this until a condition is met**

**Real-World IT Analogy**: 
- **If** server is online → send success message
- **Else** → send alert to admin
- **While** server is processing → show loading status
- **For** each user in the database → send welcome email

### Conditional Statements: if, elif, else

**Basic if Statement**:

```python
# Simple if statement
server_status = "online"

if server_status == "online":
    print("Server is running ✓")
    print("All systems operational")

# If condition is False, nothing happens
server_status = "offline"
if server_status == "online":
    print("This won't print")
```

**if-else Statement**:

```python
# If-else: do one thing OR another
cpu_usage = 85

if cpu_usage > 80:
    print("WARNING: High CPU usage!")
else:
    print("CPU usage is normal")

# IT Example: Check server response
response_time = 150  # milliseconds

if response_time < 100:
    print("✓ Fast response")
else:
    print("⚠ Slow response - investigate")
```

**if-elif-else Statement** (Multiple Conditions):

```python
# Check multiple conditions
cpu_usage = 75

if cpu_usage > 90:
    print("CRITICAL: CPU usage very high!")
elif cpu_usage > 70:
    print("WARNING: CPU usage high")
elif cpu_usage > 50:
    print("NOTICE: CPU usage moderate")
else:
    print("OK: CPU usage normal")

# IT Example: Server status levels
server_status = "degraded"

if server_status == "online":
    print("✓ Server fully operational")
elif server_status == "degraded":
    print("⚠ Server running with reduced performance")
elif server_status == "offline":
    print("✗ Server is down")
else:
    print("? Unknown server status")
```

**Nested if Statements** (if inside if):

```python
# Nested conditions
server_online = True
database_connected = True

if server_online:
    print("Server is online")
    if database_connected:
        print("  Database is connected ✓")
        print("  All systems ready")
    else:
        print("  Database is disconnected ✗")
        print("  Server online but database unavailable")
else:
    print("Server is offline")
    print("Cannot check database status")
```

### Comparison Operators

**All Comparison Operators**:

```python
# Equal to (==)
if server_name == "web-01":
    print("This is web server 01")

# Not equal to (!=)
if server_status != "offline":
    print("Server is not offline")

# Greater than (>)
if cpu_usage > 80:
    print("CPU usage is high")

# Less than (<)
if response_time < 100:
    print("Response is fast")

# Greater than or equal (>=)
if user_count >= 1000:
    print("Reached capacity limit")

# Less than or equal (<=)
if disk_usage <= 80:
    print("Disk space is sufficient")

# IT Example: Multiple comparisons
cpu = 75
memory = 85
disk = 60

if cpu > 80 and memory > 80:
    print("CRITICAL: Both CPU and memory high!")
elif cpu > 80 or memory > 80:
    print("WARNING: One resource is high")
else:
    print("Resources are normal")
```

### Logical Operators: and, or, not

**AND Operator** (Both must be True):

```python
# Both conditions must be True
server_online = True
database_connected = True

if server_online and database_connected:
    print("All systems operational")

# IT Example: Check multiple requirements
has_permission = True
is_authenticated = True
is_admin = False

if has_permission and is_authenticated:
    print("Access granted")
    if is_admin:
        print("Admin access enabled")
```

**OR Operator** (At least one must be True):

```python
# At least one condition must be True
backup_location1 = "/backup1"
backup_location2 = "/backup2"

if os.path.exists(backup_location1) or os.path.exists(backup_location2):
    print("At least one backup location is available")

# IT Example: Check if any server is online
server1_online = False
server2_online = True
server3_online = False

if server1_online or server2_online or server3_online:
    print("At least one server is online")
```

**NOT Operator** (Opposite):

```python
# NOT reverses the condition
maintenance_mode = False

if not maintenance_mode:
    print("System is in normal operation mode")

# IT Example: Check if NOT offline
server_status = "online"

if not server_status == "offline":
    print("Server is not offline (it's online or degraded)")
```

**Combining Logical Operators**:

```python
# Complex conditions
cpu_usage = 75
memory_usage = 85
disk_usage = 60

# Both CPU and memory high, OR disk is full
if (cpu_usage > 80 and memory_usage > 80) or disk_usage > 90:
    print("CRITICAL: System resources critical!")

# CPU high OR memory high, AND not in maintenance
maintenance_mode = False
if (cpu_usage > 80 or memory_usage > 80) and not maintenance_mode:
    print("WARNING: High resource usage detected")
```

### Loops: Repeating Actions

**For Loops** (Do something for each item):

```python
# Basic for loop
servers = ["web-01", "web-02", "web-03"]

for server in servers:
    print(f"Checking {server}...")
    print(f"  {server} is online ✓")

# IT Example: Check multiple servers
server_list = ["192.168.1.1", "192.168.1.2", "192.168.1.3"]

for ip in server_list:
    print(f"Pinging {ip}...")
    # In real code: ping_result = ping(ip)
    print(f"  {ip} responded")

# Using range() for numbers
for i in range(5):
    print(f"Attempt {i + 1}")

# Range with start, stop, step
for i in range(0, 10, 2):  # 0, 2, 4, 6, 8
    print(f"Even number: {i}")

# IT Example: Retry connection 3 times
max_retries = 3
for attempt in range(1, max_retries + 1):
    print(f"Connection attempt {attempt} of {max_retries}")
    # try_connect() would go here
```

**While Loops** (Do something while condition is True):

```python
# Basic while loop
count = 0
while count < 5:
    print(f"Count: {count}")
    count += 1  # Important: must change the condition!

# IT Example: Wait for server to come online
server_online = False
attempts = 0
max_attempts = 10

while not server_online and attempts < max_attempts:
    attempts += 1
    print(f"Checking server... (attempt {attempts})")
    # server_online = check_server_status()
    # For this example, let's simulate:
    if attempts >= 5:
        server_online = True  # Server comes online

if server_online:
    print("Server is now online!")
else:
    print("Server did not come online in time")

# IT Example: Process queue until empty
tasks = ["task1", "task2", "task3", "task4"]

while tasks:  # While list is not empty
    current_task = tasks.pop(0)  # Remove first item
    print(f"Processing {current_task}...")
    # process_task(current_task)

print("All tasks processed!")
```

**Loop Control: break and continue**:

```python
# break: Exit the loop immediately
for server in ["web-01", "web-02", "web-03", "web-04"]:
    if server == "web-03":
        print(f"Found {server}, stopping search")
        break  # Exit loop
    print(f"Checking {server}...")

# continue: Skip to next iteration
for server in ["web-01", "web-02", "web-03"]:
    if server == "web-02":
        print(f"Skipping {server}")
        continue  # Skip rest of loop, go to next iteration
    print(f"Processing {server}...")

# IT Example: Process files, skip .tmp files
files = ["data.txt", "temp.tmp", "config.txt", "backup.tmp", "log.txt"]

for filename in files:
    if filename.endswith(".tmp"):
        print(f"Skipping temporary file: {filename}")
        continue
    print(f"Processing: {filename}")
    # process_file(filename)

# IT Example: Find first online server
servers = ["server1", "server2", "server3", "server4"]
online_server = None

for server in servers:
    # is_online = check_server(server)
    is_online = False  # Simulate
    if server == "server2":
        is_online = True  # Simulate server2 being online
    
    if is_online:
        online_server = server
        print(f"Found online server: {server}")
        break  # Stop searching

if online_server:
    print(f"Using server: {online_server}")
else:
    print("No online servers found")
```

**Nested Loops** (Loop inside loop):

```python
# Nested loops: loop inside another loop
servers = ["web-01", "web-02"]
services = ["http", "https", "ssh"]

for server in servers:
    print(f"\nChecking {server}:")
    for service in services:
        print(f"  {service}: running ✓")

# IT Example: Check all servers and all ports
servers = ["192.168.1.1", "192.168.1.2"]
ports = [80, 443, 22, 3306]

for server in servers:
    print(f"\nScanning {server}:")
    for port in ports:
        # port_open = check_port(server, port)
        port_open = True  # Simulate
        status = "OPEN" if port_open else "CLOSED"
        print(f"  Port {port}: {status}")
```

### Complete IT Example: Server Monitoring Script

```python
# server_monitor.py
# Complete example using all control flow concepts

import time

# Simulated server data
servers = {
    "web-01": {"cpu": 45, "memory": 62, "status": "online"},
    "web-02": {"cpu": 85, "memory": 90, "status": "online"},
    "web-03": {"cpu": 30, "memory": 45, "status": "degraded"},
    "db-01": {"cpu": 75, "memory": 80, "status": "online"},
}

print("=" * 60)
print("SERVER MONITORING SYSTEM")
print("=" * 60)

# Check each server
for server_name, metrics in servers.items():
    print(f"\n{server_name}:")
    cpu = metrics["cpu"]
    memory = metrics["memory"]
    status = metrics["status"]
    
    # Check status
    if status == "online":
        print("  Status: ✓ Online")
    elif status == "degraded":
        print("  Status: ⚠ Degraded")
    else:
        print("  Status: ✗ Offline")
        continue  # Skip resource checks if offline
    
    # Check CPU
    if cpu > 90:
        print(f"  CPU: ✗ CRITICAL ({cpu}%)")
    elif cpu > 70:
        print(f"  CPU: ⚠ WARNING ({cpu}%)")
    else:
        print(f"  CPU: ✓ Normal ({cpu}%)")
    
    # Check Memory
    if memory > 90:
        print(f"  Memory: ✗ CRITICAL ({memory}%)")
    elif memory > 70:
        print(f"  Memory: ⚠ WARNING ({memory}%)")
    else:
        print(f"  Memory: ✓ Normal ({memory}%)")
    
    # Overall health
    if cpu > 80 and memory > 80:
        print("  Overall: ✗ CRITICAL - Both resources high!")
    elif cpu > 80 or memory > 80:
        print("  Overall: ⚠ WARNING - One resource high")
    else:
        print("  Overall: ✓ Healthy")

# Summary
print("\n" + "=" * 60)
print("SUMMARY")
print("=" * 60)

online_count = 0
critical_count = 0

for server_name, metrics in servers.items():
    if metrics["status"] == "online":
        online_count += 1
    if metrics["cpu"] > 80 or metrics["memory"] > 80:
        critical_count += 1

print(f"Online Servers: {online_count}/{len(servers)}")
print(f"Servers with Critical Resources: {critical_count}")

if online_count == len(servers) and critical_count == 0:
    print("✓ All systems operational")
elif critical_count > 0:
    print("⚠ Some servers need attention")
else:
    print("✗ Some servers are offline")
```

### Practice Exercises

**Exercise 1: User Access Control**
```python
# Create a script that checks:
# - If user is authenticated (True/False)
# - If user has admin role (True/False)
# - If user account is active (True/False)
# Display appropriate access level based on conditions
```

**Exercise 2: Resource Monitoring Loop**
```python
# Create a loop that:
# - Checks CPU usage 5 times
# - If CPU > 80%, print warning
# - Count how many times CPU was high
# - After 5 checks, display summary
```

**Exercise 3: Server Status Checker**
```python
# Create a list of servers
# Loop through each server
# For each server, check if it's online
# Count online vs offline servers
# Display final report
```

### Section Summary

- ✅ if, elif, else for making decisions
- ✅ Comparison operators: ==, !=, >, <, >=, <=
- ✅ Logical operators: and, or, not
- ✅ for loops for repeating with known items
- ✅ while loops for repeating until condition met
- ✅ break to exit loops early
- ✅ continue to skip to next iteration
- ✅ Nested loops and conditions

**Key IT Applications**:
- Server status checking
- Resource monitoring
- Access control
- Retry logic
- Batch processing
- Error handling

**Next**: We'll learn functions - how to create reusable code blocks!

---

<a name="section-6-functions-reusable-code-blocks"></a>
## Section 6: Functions: Reusable Code Blocks
**Estimated Time: 2-3 hours**

### What is a Function? (Simple Explanation)

A function is like a recipe. You write the recipe once, then you can use it whenever you need to cook that dish.

**Real-World Analogy**:
- **Recipe** = Function definition (the instructions)
- **Cooking** = Function call (using the recipe)
- **Ingredients** = Parameters (inputs to the function)
- **Finished dish** = Return value (output from the function)

**Why Functions Matter in IT**:
- **Avoid repetition**: Write once, use many times
- **Organization**: Group related code together
- **Testing**: Test one function at a time
- **Maintenance**: Fix bugs in one place
- **Reusability**: Use in multiple scripts

### Basic Function Syntax

**Creating a Function**:

```python
# Basic function definition
def function_name():
    # Code goes here
    print("This is a function")

# Calling (using) the function
function_name()  # Output: This is a function

# IT Example: Simple server check
def check_server():
    print("Checking server status...")
    print("Server is online ✓")

check_server()  # Call the function
```

**Function with Parameters** (Inputs):

```python
# Function that takes input
def greet_user(username):
    print(f"Hello, {username}!")
    print("Welcome to the system")

# Call with different values
greet_user("admin")      # Hello, admin!
greet_user("alice")      # Hello, alice!

# IT Example: Check specific server
def check_server(server_name):
    print(f"Checking {server_name}...")
    print(f"{server_name} is online ✓")

check_server("web-01")
check_server("db-01")
```

**Function with Return Value** (Output):

```python
# Function that returns a value
def add_numbers(a, b):
    result = a + b
    return result

# Use the returned value
sum_result = add_numbers(5, 3)
print(sum_result)  # 8

# IT Example: Calculate server capacity
def calculate_capacity(users, users_per_server):
    servers_needed = users / users_per_server
    return servers_needed

needed = calculate_capacity(1000, 50)
print(f"Servers needed: {needed}")  # 20.0
```

**Function with Multiple Parameters**:

```python
# Multiple parameters
def create_user(username, email, role):
    print(f"Creating user: {username}")
    print(f"Email: {email}")
    print(f"Role: {role}")
    print("User created ✓")

create_user("alice", "alice@example.com", "admin")

# IT Example: Server configuration
def configure_server(hostname, ip, port, services):
    print(f"Configuring {hostname}")
    print(f"IP: {ip}")
    print(f"Port: {port}")
    print(f"Services: {services}")

configure_server("web-01", "192.168.1.1", 80, ["http", "https"])
```

### Default Parameters

**Functions with Default Values**:

```python
# Parameter with default value
def greet_user(username, greeting="Hello"):
    print(f"{greeting}, {username}!")

greet_user("alice")                    # Hello, alice!
greet_user("bob", "Hi")                # Hi, bob!
greet_user("charlie", greeting="Hey")  # Hey, charlie!

# IT Example: Server check with default timeout
def check_server(server_name, timeout=5):
    print(f"Checking {server_name} with {timeout}s timeout...")
    # check_server_logic(server_name, timeout)

check_server("web-01")              # Uses default timeout of 5
check_server("web-01", timeout=10)  # Uses custom timeout of 10
```

**Multiple Default Parameters**:

```python
# Multiple defaults
def create_backup(source, destination="/backups", compress=True):
    print(f"Backing up {source} to {destination}")
    if compress:
        print("Compression enabled")
    else:
        print("Compression disabled")

create_backup("/data")                           # Uses defaults
create_backup("/data", "/custom/backup")          # Custom destination
create_backup("/data", compress=False)           # Custom compression
create_backup("/data", "/backup", False)          # All custom
```

### Keyword Arguments

**Using Parameter Names**:

```python
# Call function with parameter names
def configure_server(hostname, ip, port, ssl_enabled=True):
    print(f"Hostname: {hostname}")
    print(f"IP: {ip}")
    print(f"Port: {port}")
    print(f"SSL: {ssl_enabled}")

# Positional arguments (order matters)
configure_server("web-01", "192.168.1.1", 80)

# Keyword arguments (order doesn't matter)
configure_server(ip="192.168.1.1", port=80, hostname="web-01")

# Mix of positional and keyword
configure_server("web-01", "192.168.1.1", port=443, ssl_enabled=True)
```

### Variable Number of Arguments

***args (Variable Positional Arguments)**:

```python
# Function that accepts any number of arguments
def check_servers(*server_names):
    print(f"Checking {len(server_names)} servers...")
    for server in server_names:
        print(f"  {server}: online ✓")

check_servers("web-01")
check_servers("web-01", "web-02")
check_servers("web-01", "web-02", "web-03", "db-01")

# IT Example: Process multiple files
def process_files(*filenames):
    total_size = 0
    for filename in filenames:
        # file_size = get_file_size(filename)
        file_size = 100  # Simulate
        total_size += file_size
        print(f"Processed {filename}: {file_size} bytes")
    print(f"Total size: {total_size} bytes")

process_files("file1.txt", "file2.txt", "file3.txt")
```

****kwargs (Variable Keyword Arguments)**:

```python
# Function that accepts any number of keyword arguments
def configure_server(**settings):
    print("Server Configuration:")
    for key, value in settings.items():
        print(f"  {key}: {value}")

configure_server(hostname="web-01", ip="192.168.1.1", port=80)
configure_server(name="db-01", ip="192.168.1.2", port=3306, ssl=True)

# IT Example: Flexible logging
def log_event(**event_data):
    print("Event Logged:")
    for key, value in event_data.items():
        print(f"  {key}: {value}")

log_event(level="ERROR", message="Connection failed", server="web-01", time="10:30:45")
```

### Return Values

**Single Return Value**:

```python
# Return one value
def calculate_total(price, quantity):
    total = price * quantity
    return total

result = calculate_total(10, 5)
print(result)  # 50

# IT Example: Check if server is online
def is_server_online(server_name):
    # In real code: actual check would happen here
    if server_name == "web-01":
        return True
    return False

status = is_server_online("web-01")
if status:
    print("Server is online")
```

**Multiple Return Values**:

```python
# Return multiple values (as a tuple)
def get_server_info(server_name):
    cpu = 75
    memory = 62
    status = "online"
    return cpu, memory, status

# Unpack the return values
cpu, memory, status = get_server_info("web-01")
print(f"CPU: {cpu}%, Memory: {memory}%, Status: {status}")

# Or receive as tuple
info = get_server_info("web-01")
print(info)  # (75, 62, 'online')

# IT Example: Calculate server metrics
def calculate_metrics(users, storage_per_user):
    total_storage = users * storage_per_user
    storage_gb = total_storage / 1024
    cost_per_user = 1000 / users
    return total_storage, storage_gb, cost_per_user

storage, storage_gb, cost = calculate_metrics(1000, 50)
print(f"Total Storage: {storage} MB ({storage_gb:.2f} GB)")
print(f"Cost per User: ${cost:.2f}")
```

**Returning Early**:

```python
# Return before end of function
def check_access(username, is_admin):
    if not username:
        return False  # Return early if no username
    
    if is_admin:
        return True
    
    return False

# IT Example: Validate configuration
def validate_config(hostname, ip, port):
    if not hostname:
        return False, "Hostname is required"
    
    if not ip:
        return False, "IP address is required"
    
    if port < 1 or port > 65535:
        return False, "Port must be between 1 and 65535"
    
    return True, "Configuration valid"

valid, message = validate_config("web-01", "192.168.1.1", 80)
print(f"Valid: {valid}, Message: {message}")
```

### Scope: Local vs Global Variables

**Local Variables** (Inside Function):

```python
# Variables inside function are local
def calculate_total():
    price = 10  # Local variable
    quantity = 5
    total = price * quantity
    return total

result = calculate_total()
# print(price)  # Error! price doesn't exist outside function

# IT Example
def check_server():
    server_name = "web-01"  # Local variable
    status = "online"
    print(f"{server_name}: {status}")

check_server()
# print(server_name)  # Error! server_name is local
```

**Global Variables** (Outside Function):

```python
# Global variable
server_count = 5  # Global

def add_server():
    global server_count  # Must declare to modify global
    server_count += 1
    print(f"Server added. Total: {server_count}")

def get_server_count():
    return server_count  # Can read global without 'global' keyword

print(get_server_count())  # 5
add_server()                # Server added. Total: 6
print(get_server_count())   # 6

# IT Example: Global configuration
default_timeout = 5  # Global

def check_server(server_name, timeout=None):
    if timeout is None:
        timeout = default_timeout  # Use global default
    print(f"Checking {server_name} with {timeout}s timeout")

check_server("web-01")  # Uses global default_timeout
```

### Lambda Functions (Anonymous Functions)

**Simple Lambda Functions**:

```python
# Lambda: small anonymous function
# Regular function:
def square(x):
    return x ** 2

# Lambda equivalent:
square = lambda x: x ** 2

print(square(5))  # 25

# IT Example: Quick calculations
calculate_total = lambda price, quantity: price * quantity
print(calculate_total(10, 5))  # 50

# Using with map() and filter()
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x ** 2, numbers))
print(squared)  # [1, 4, 9, 16, 25]

# Filter even numbers
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)  # [2, 4]
```

### Complete IT Example: Server Management Functions

```python
# server_management.py
# Complete example with multiple functions

# Global server list
servers = {}

def add_server(server_name, ip, port=80):
    """Add a new server to the system"""
    servers[server_name] = {
        "ip": ip,
        "port": port,
        "status": "offline"
    }
    print(f"✓ Server {server_name} added")
    return True

def remove_server(server_name):
    """Remove a server from the system"""
    if server_name in servers:
        del servers[server_name]
        print(f"✓ Server {server_name} removed")
        return True
    else:
        print(f"✗ Server {server_name} not found")
        return False

def check_server_status(server_name):
    """Check if a server is online"""
    if server_name not in servers:
        return False, "Server not found"
    
    # Simulate status check
    server = servers[server_name]
    # In real code: actual ping/check would happen
    server["status"] = "online"  # Simulate
    return True, server["status"]

def get_server_info(server_name):
    """Get all information about a server"""
    if server_name not in servers:
        return None
    
    server = servers[server_name]
    return {
        "name": server_name,
        "ip": server["ip"],
        "port": server["port"],
        "status": server["status"]
    }

def list_all_servers():
    """List all servers in the system"""
    if not servers:
        print("No servers configured")
        return
    
    print("\nConfigured Servers:")
    print("-" * 50)
    for name, info in servers.items():
        print(f"{name}:")
        print(f"  IP: {info['ip']}")
        print(f"  Port: {info['port']}")
        print(f"  Status: {info['status']}")

def get_server_statistics():
    """Get statistics about all servers"""
    total = len(servers)
    online = sum(1 for s in servers.values() if s["status"] == "online")
    offline = total - online
    
    return {
        "total": total,
        "online": online,
        "offline": offline,
        "online_percentage": (online / total * 100) if total > 0 else 0
    }

# Usage example
print("=" * 60)
print("SERVER MANAGEMENT SYSTEM")
print("=" * 60)

# Add servers
add_server("web-01", "192.168.1.1", 80)
add_server("web-02", "192.168.1.2", 80)
add_server("db-01", "192.168.1.10", 3306)

# List all
list_all_servers()

# Check status
check_server_status("web-01")
check_server_status("web-02")

# Get info
info = get_server_info("web-01")
print(f"\nServer Info: {info}")

# Get statistics
stats = get_server_statistics()
print(f"\nStatistics:")
print(f"  Total: {stats['total']}")
print(f"  Online: {stats['online']}")
print(f"  Offline: {stats['offline']}")
print(f"  Online %: {stats['online_percentage']:.1f}%")
```

### Practice Exercises

**Exercise 1: Create Utility Functions**
```python
# Create functions for:
# - calculate_disk_usage(total, used) -> returns percentage
# - format_bytes(bytes) -> returns "X MB" or "X GB"
# - is_valid_ip(ip_string) -> returns True/False
```

**Exercise 2: Server Monitoring Function**
```python
# Create a function that:
# - Takes server name and checks multiple metrics
# - Returns dictionary with cpu, memory, disk usage
# - Includes status (healthy/warning/critical)
```

**Exercise 3: Batch Processing Function**
```python
# Create a function that:
# - Takes list of server names
# - Checks each server
# - Returns summary with online/offline counts
```

### Section Summary

- ✅ Functions are reusable code blocks
- ✅ Parameters pass data into functions
- ✅ Return values pass data out of functions
- ✅ Default parameters provide fallback values
- ✅ *args for variable positional arguments
- ✅ **kwargs for variable keyword arguments
- ✅ Local vs global variable scope
- ✅ Lambda functions for simple operations

**Key IT Applications**:
- Code organization and reusability
- Server management functions
- Utility functions for common tasks
- Modular script design
- Testing individual components

**Next**: We'll learn about data structures - lists, tuples, dictionaries, and sets!

---

<a name="section-7-data-structures-lists-tuples-dictionaries-sets"></a>
## Section 7: Data Structures: Lists, Tuples, Dictionaries, Sets
**Estimated Time: 2-3 hours**

### What are Data Structures?

Data structures are ways to organize and store multiple pieces of data. Think of them as different types of containers:
- **List**: Like a shopping list (ordered, can change)
- **Tuple**: Like coordinates (ordered, can't change)
- **Dictionary**: Like a phone book (key-value pairs)
- **Set**: Like a unique collection (no duplicates)

### Lists: Ordered, Changeable Collections

**Creating Lists**:

```python
# Empty list
servers = []

# List with items
servers = ["web-01", "web-02", "web-03"]

# List with different types
mixed = ["web-01", 192.168.1.1, True, 80]

# Using list() constructor
servers = list(("web-01", "web-02"))  # Note double parentheses
```

**Accessing List Items**:

```python
servers = ["web-01", "web-02", "web-03", "db-01"]

# By index (starts at 0)
print(servers[0])   # "web-01" (first item)
print(servers[1])   # "web-02" (second item)
print(servers[-1])  # "db-01" (last item)
print(servers[-2])  # "web-03" (second to last)

# Slicing (getting multiple items)
print(servers[0:2])    # ["web-01", "web-02"] (items 0 to 1)
print(servers[1:])     # ["web-02", "web-03", "db-01"] (from index 1 to end)
print(servers[:3])     # ["web-01", "web-02", "web-03"] (first 3 items)
print(servers[::2])    # ["web-01", "web-03"] (every 2nd item)
print(servers[::-1])   # ["db-01", "web-03", "web-02", "web-01"] (reversed)
```

**Modifying Lists**:

```python
servers = ["web-01", "web-02"]

# Add item to end
servers.append("web-03")  # ["web-01", "web-02", "web-03"]

# Insert at specific position
servers.insert(1, "db-01")  # ["web-01", "db-01", "web-02", "web-03"]

# Remove item by value
servers.remove("db-01")  # ["web-01", "web-02", "web-03"]

# Remove item by index
removed = servers.pop(0)  # Removes and returns "web-01"
print(removed)  # "web-01"

# Change item
servers[0] = "web-04"  # ["web-04", "web-03"]

# Extend list (add multiple items)
servers.extend(["db-01", "db-02"])  # Adds to end
```

**List Methods** (Complete Reference):

```python
servers = ["web-01", "web-02", "web-03"]

# Length
len(servers)  # 3

# Count occurrences
servers.count("web-01")  # 1

# Find index
servers.index("web-02")  # 1

# Sort (modifies original)
servers.sort()  # Alphabetical order
servers.sort(reverse=True)  # Reverse alphabetical

# Reverse (modifies original)
servers.reverse()

# Copy
servers_copy = servers.copy()
servers_copy = list(servers)  # Alternative

# Clear
servers.clear()  # Makes list empty
```

**List Comprehensions** (Advanced but Powerful):

```python
# Create list from range
numbers = [x for x in range(1, 6)]  # [1, 2, 3, 4, 5]

# With condition
evens = [x for x in range(1, 11) if x % 2 == 0]  # [2, 4, 6, 8, 10]

# With transformation
squares = [x**2 for x in range(1, 6)]  # [1, 4, 9, 16, 25]

# IT Example: Generate server names
servers = [f"web-{i:02d}" for i in range(1, 6)]  # ["web-01", "web-02", ...]

# IT Example: Filter online servers
all_servers = ["web-01", "web-02", "web-03"]
online_status = {"web-01": True, "web-02": False, "web-03": True}
online_servers = [s for s in all_servers if online_status.get(s, False)]
```

### Tuples: Ordered, Unchangeable Collections

**Creating Tuples**:

```python
# Empty tuple
coordinates = ()

# Tuple with items
coordinates = (10, 20)

# Single item tuple (note comma!)
single = (5,)  # Not (5) - that's just a number!

# Without parentheses (also works)
coordinates = 10, 20

# IT Example: Server configuration
server_config = ("web-01", "192.168.1.1", 80)
```

**Accessing Tuples**:

```python
config = ("web-01", "192.168.1.1", 80)

print(config[0])   # "web-01"
print(config[1])   # "192.168.1.1"
print(config[-1])  # 80

# Slicing works too
print(config[0:2])  # ("web-01", "192.168.1.1")
```

**Tuple Operations**:

```python
# Tuples are immutable (can't change)
config = ("web-01", "192.168.1.1", 80)
# config[0] = "web-02"  # Error! Can't modify tuple

# But you can create new tuple
new_config = ("web-02",) + config[1:]  # ("web-02", "192.168.1.1", 80)

# Unpacking (very useful!)
hostname, ip, port = config
print(hostname)  # "web-01"
print(ip)        # "192.168.1.1"
print(port)      # 80

# IT Example: Multiple server configs
servers = [
    ("web-01", "192.168.1.1", 80),
    ("web-02", "192.168.1.2", 80),
    ("db-01", "192.168.1.10", 3306)
]

for hostname, ip, port in servers:
    print(f"{hostname}: {ip}:{port}")
```

### Dictionaries: Key-Value Pairs

**Creating Dictionaries**:

```python
# Empty dictionary
server = {}

# Dictionary with items
server = {
    "name": "web-01",
    "ip": "192.168.1.1",
    "port": 80,
    "status": "online"
}

# Using dict() constructor
server = dict(name="web-01", ip="192.168.1.1", port=80)
```

**Accessing Dictionary Items**:

```python
server = {"name": "web-01", "ip": "192.168.1.1", "port": 80}

# By key
print(server["name"])  # "web-01"

# Using get() (safer - returns None if key doesn't exist)
print(server.get("name"))      # "web-01"
print(server.get("status"))    # None (key doesn't exist)
print(server.get("status", "unknown"))  # "unknown" (default value)

# Check if key exists
if "name" in server:
    print("Name exists")

# Get all keys
print(server.keys())  # dict_keys(['name', 'ip', 'port'])

# Get all values
print(server.values())  # dict_values(['web-01', '192.168.1.1', 80])

# Get all items (key-value pairs)
print(server.items())  # dict_items([('name', 'web-01'), ...])
```

**Modifying Dictionaries**:

```python
server = {"name": "web-01"}

# Add or update
server["ip"] = "192.168.1.1"  # Add new key
server["name"] = "web-02"     # Update existing key

# Update multiple items
server.update({"port": 80, "status": "online"})

# Remove item
del server["status"]
removed = server.pop("port")  # Remove and return value

# Remove last item (Python 3.7+)
server.popitem()  # Removes and returns (key, value) pair

# Clear all
server.clear()
```

**Dictionary Methods** (Complete Reference):

```python
server = {"name": "web-01", "ip": "192.168.1.1"}

# Copy
server_copy = server.copy()

# Get with default
name = server.get("name", "unknown")
status = server.get("status", "offline")  # Returns "offline" if key missing

# Set default (only if key doesn't exist)
server.setdefault("port", 80)  # Sets to 80 only if "port" doesn't exist

# Nested dictionaries
servers = {
    "web-01": {"ip": "192.168.1.1", "port": 80},
    "web-02": {"ip": "192.168.1.2", "port": 80}
}

print(servers["web-01"]["ip"])  # "192.168.1.1"
```

**Dictionary Comprehensions**:

```python
# Create dictionary from list
servers = ["web-01", "web-02", "web-03"]
server_dict = {name: f"192.168.1.{i+1}" for i, name in enumerate(servers)}
# {"web-01": "192.168.1.1", "web-02": "192.168.1.2", ...}

# With condition
online_servers = {name: "online" for name in servers if name.startswith("web")}

# IT Example: Server status mapping
servers = ["web-01", "web-02", "db-01"]
statuses = {server: "online" if "web" in server else "offline" for server in servers}
```

### Sets: Unique, Unordered Collections

**Creating Sets**:

```python
# Empty set (note: {} creates dict, not set!)
unique_servers = set()

# Set with items
unique_servers = {"web-01", "web-02", "web-03"}

# From list (removes duplicates)
servers = ["web-01", "web-02", "web-01", "web-03"]
unique = set(servers)  # {"web-01", "web-02", "web-03"}
```

**Set Operations**:

```python
set1 = {1, 2, 3, 4, 5}
set2 = {4, 5, 6, 7, 8}

# Union (all items from both)
print(set1 | set2)        # {1, 2, 3, 4, 5, 6, 7, 8}
print(set1.union(set2))  # Same

# Intersection (items in both)
print(set1 & set2)              # {4, 5}
print(set1.intersection(set2))  # Same

# Difference (items in set1 but not set2)
print(set1 - set2)            # {1, 2, 3}
print(set1.difference(set2))  # Same

# Symmetric difference (items in either, but not both)
print(set1 ^ set2)                    # {1, 2, 3, 6, 7, 8}
print(set1.symmetric_difference(set2))  # Same

# IT Example: Find common services
server1_services = {"http", "https", "ssh"}
server2_services = {"https", "ssh", "ftp"}
common = server1_services & server2_services  # {"https", "ssh"}
```

**Set Methods**:

```python
servers = {"web-01", "web-02"}

# Add item
servers.add("web-03")

# Remove item (error if not found)
servers.remove("web-01")

# Discard item (no error if not found)
servers.discard("web-04")

# Pop (remove and return arbitrary item)
item = servers.pop()

# Clear
servers.clear()

# Check membership
"web-01" in servers  # True/False
```

### Complete IT Example: Server Inventory System

```python
# server_inventory.py
# Complete example using all data structures

# Lists: Ordered collection of servers
server_list = ["web-01", "web-02", "web-03", "db-01"]

# Tuples: Immutable server configurations
server_configs = [
    ("web-01", "192.168.1.1", 80),
    ("web-02", "192.168.1.2", 80),
    ("web-03", "192.168.1.3", 443),
    ("db-01", "192.168.1.10", 3306)
]

# Dictionaries: Detailed server information
servers = {
    "web-01": {
        "ip": "192.168.1.1",
        "port": 80,
        "status": "online",
        "services": ["http", "https"]
    },
    "web-02": {
        "ip": "192.168.1.2",
        "port": 80,
        "status": "online",
        "services": ["http"]
    },
    "db-01": {
        "ip": "192.168.1.10",
        "port": 3306,
        "status": "online",
        "services": ["mysql"]
    }
}

# Sets: Unique service types
all_services = set()
for server_info in servers.values():
    all_services.update(server_info["services"])

print("=" * 60)
print("SERVER INVENTORY SYSTEM")
print("=" * 60)

print(f"\nTotal Servers: {len(server_list)}")
print(f"Server List: {', '.join(server_list)}")

print("\nServer Configurations:")
for hostname, ip, port in server_configs:
    print(f"  {hostname}: {ip}:{port}")

print("\nDetailed Server Information:")
for name, info in servers.items():
    print(f"\n{name}:")
    print(f"  IP: {info['ip']}")
    print(f"  Port: {info['port']}")
    print(f"  Status: {info['status']}")
    print(f"  Services: {', '.join(info['services'])}")

print(f"\nAll Unique Services: {', '.join(sorted(all_services))}")

# Find servers by service
print("\nServers by Service:")
for service in sorted(all_services):
    servers_with_service = [
        name for name, info in servers.items()
        if service in info["services"]
    ]
    print(f"  {service}: {', '.join(servers_with_service)}")
```

### Practice Exercises

**Exercise 1: List Operations**
```python
# Create a list of server names
# Add 3 new servers
# Remove the second server
# Sort alphabetically
# Print first and last server
```

**Exercise 2: Dictionary Operations**
```python
# Create dictionary with server info (name, ip, port)
# Add status to each server
# Find server with specific IP
# Count online vs offline servers
```

**Exercise 3: Set Operations**
```python
# Create sets of services for 3 servers
# Find common services across all servers
# Find unique services per server
# Create union of all services
```

### Section Summary

- ✅ Lists: Ordered, changeable collections
- ✅ Tuples: Ordered, unchangeable collections
- ✅ Dictionaries: Key-value pairs
- ✅ Sets: Unique, unordered collections
- ✅ List comprehensions for creating lists
- ✅ Dictionary comprehensions for creating dicts
- ✅ All have different use cases in IT

**Key IT Applications**:
- Lists: Server lists, log entries, file paths
- Tuples: Configuration data, coordinates, fixed data
- Dictionaries: Server configs, user data, settings
- Sets: Unique values, service lists, tags

**Next**: We'll learn intermediate algebra concepts in Python!

---

<a name="section-8-algebra-in-python---intermediate-level"></a>
## Section 8: Algebra in Python - Intermediate Level
**Estimated Time: 2-3 hours**

> **📚 Related Reading**: Building on beginner algebra? Review the [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) for foundational concepts before diving into intermediate topics.

### Working with Equations

**Solving Linear Equations**:

```python
# Equation: 2x + 5 = 15
# Solve for x: x = (15 - 5) / 2

def solve_linear(a, b, c):
    """
    Solve: ax + b = c
    Returns: x
    """
    if a == 0:
        return None  # Division by zero
    x = (c - b) / a
    return x

# Example: 2x + 5 = 15
result = solve_linear(2, 5, 15)
print(f"x = {result}")  # x = 5.0

# IT Example: Calculate required bandwidth
# Formula: bandwidth = (users * data_per_user) / time
def calculate_bandwidth(users, data_per_user_mb, time_seconds):
    total_data_mb = users * data_per_user_mb
    bandwidth_mbps = (total_data_mb * 8) / time_seconds
    return bandwidth_mbps

bandwidth = calculate_bandwidth(1000, 10, 60)  # 1000 users, 10MB each, 60 seconds
print(f"Required bandwidth: {bandwidth:.2f} Mbps")
```

> **📚 Related Reading**: Working with formulas and equations? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) explains how to set up and solve equations like this one.

**Systems of Equations**:

```python
# Solve system:
# 2x + 3y = 12
# x - y = 1

def solve_system(a1, b1, c1, a2, b2, c2):
    """
    Solve system:
    a1*x + b1*y = c1
    a2*x + b2*y = c2
    """
    # Using elimination method
    # Multiply second equation to eliminate y
    # a1*x + b1*y = c1
    # a2*x + b2*y = c2
    
    # Solve for y first
    # From second: y = (a2*x - c2) / (-b2)
    # Substitute into first...
    
    # Simplified approach using matrix method
    det = a1 * (-b2) - b1 * a2
    if det == 0:
        return None, None  # No unique solution
    
    x = (c1 * (-b2) - b1 * c2) / det
    y = (a1 * c2 - c1 * a2) / det
    
    return x, y

x, y = solve_system(2, 3, 12, 1, -1, 1)
print(f"x = {x}, y = {y}")  # x = 3.0, y = 2.0

# IT Example: Resource allocation
# Server A: 2 CPU + 3 RAM = 12 units
# Server B: 1 CPU + 1 RAM = 5 units
# Find CPU and RAM per unit
cpu_per_unit, ram_per_unit = solve_system(2, 3, 12, 1, 1, 5)
print(f"CPU per unit: {cpu_per_unit}, RAM per unit: {ram_per_unit}")
```

### Working with Functions (Mathematical Functions)

**Linear Functions**:

```python
# Linear function: f(x) = mx + b
def linear_function(x, m, b):
    """f(x) = mx + b"""
    return m * x + b

# Example: f(x) = 2x + 3
result = linear_function(5, 2, 3)
print(f"f(5) = {result}")  # f(5) = 13

# IT Example: Cost calculation
# Cost = base_cost + (users * cost_per_user)
def calculate_cost(users, base_cost, cost_per_user):
    return linear_function(users, cost_per_user, base_cost)

total_cost = calculate_cost(100, 1000, 10)  # $1000 base + $10 per user
print(f"Total cost for 100 users: ${total_cost}")
```

**Quadratic Functions**:

```python
# Quadratic function: f(x) = ax² + bx + c
def quadratic_function(x, a, b, c):
    """f(x) = ax² + bx + c"""
    return a * (x ** 2) + b * x + c

# Example: f(x) = 2x² + 3x + 1
result = quadratic_function(3, 2, 3, 1)
print(f"f(3) = {result}")  # f(3) = 28

# IT Example: Performance degradation
# Response time increases quadratically with load
def calculate_response_time(load, base_time, degradation_factor):
    # response_time = base_time + degradation_factor * load²
    return base_time + degradation_factor * (load ** 2)

response = calculate_response_time(10, 50, 0.5)  # 50ms base + 0.5 * 100
print(f"Response time at load 10: {response}ms")
```

**Exponential Functions**:

```python
import math

# Exponential function: f(x) = a * b^x
def exponential_function(x, a, b):
    """f(x) = a * b^x"""
    return a * (b ** x)

# Example: f(x) = 2 * 3^x
result = exponential_function(2, 2, 3)
print(f"f(2) = {result}")  # f(2) = 18

# IT Example: Growth projection
# Users grow exponentially: users = initial * growth_rate^years
def project_users(initial_users, growth_rate, years):
    return exponential_function(years, initial_users, growth_rate)

users_5_years = project_users(1000, 1.2, 5)  # 20% growth per year
print(f"Users after 5 years: {users_5_years:.0f}")
```

### Working with Sequences and Series

**Arithmetic Sequences**:

```python
# Arithmetic sequence: a, a+d, a+2d, a+3d, ...
# nth term: a_n = a + (n-1)*d

def arithmetic_term(n, first_term, common_difference):
    """Calculate nth term of arithmetic sequence"""
    return first_term + (n - 1) * common_difference

# Example: 2, 5, 8, 11, ... (first=2, difference=3)
term_5 = arithmetic_term(5, 2, 3)
print(f"5th term: {term_5}")  # 14

def arithmetic_sum(n, first_term, last_term):
    """Sum of arithmetic sequence"""
    return n * (first_term + last_term) / 2

# Sum of first 5 terms: 2 + 5 + 8 + 11 + 14
total = arithmetic_sum(5, 2, 14)
print(f"Sum: {total}")  # 40

# IT Example: Monthly server additions
# Add 3 servers each month, starting with 5
servers_month_6 = arithmetic_term(6, 5, 3)  # 20 servers
total_servers_6_months = arithmetic_sum(6, 5, 20)  # 75 total
```

**Geometric Sequences**:

```python
# Geometric sequence: a, ar, ar², ar³, ...
# nth term: a_n = a * r^(n-1)

def geometric_term(n, first_term, common_ratio):
    """Calculate nth term of geometric sequence"""
    return first_term * (common_ratio ** (n - 1))

# Example: 2, 6, 18, 54, ... (first=2, ratio=3)
term_4 = geometric_term(4, 2, 3)
print(f"4th term: {term_4}")  # 54

def geometric_sum(n, first_term, common_ratio):
    """Sum of geometric sequence"""
    if common_ratio == 1:
        return n * first_term
    return first_term * (1 - common_ratio ** n) / (1 - common_ratio)

# Sum of first 4 terms: 2 + 6 + 18 + 54
total = geometric_sum(4, 2, 3)
print(f"Sum: {total}")  # 80

# IT Example: Data replication
# Each server replicates to 2 others
# Start with 1 server, how many after 5 replications?
servers_after_5 = geometric_term(6, 1, 3)  # 243 servers
```

### Working with Matrices (2D Lists)

**Basic Matrix Operations**:

```python
# Matrix as list of lists
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

# Access element: matrix[row][column]
print(matrix[0][0])  # 1 (first row, first column)
print(matrix[1][2])  # 6 (second row, third column)

# Matrix addition
def matrix_add(a, b):
    """Add two matrices"""
    if len(a) != len(b) or len(a[0]) != len(b[0]):
        return None  # Matrices must be same size
    
    result = []
    for i in range(len(a)):
        row = []
        for j in range(len(a[0])):
            row.append(a[i][j] + b[i][j])
        result.append(row)
    return result

# Matrix multiplication
def matrix_multiply(a, b):
    """Multiply two matrices"""
    # a: m x n, b: n x p, result: m x p
    if len(a[0]) != len(b):
        return None  # Invalid dimensions
    
    result = []
    for i in range(len(a)):
        row = []
        for j in range(len(b[0])):
            sum_val = 0
            for k in range(len(b)):
                sum_val += a[i][k] * b[k][j]
            row.append(sum_val)
        result.append(row)
    return result

# IT Example: Resource allocation matrix
# Rows = servers, Columns = resources (CPU, RAM, Disk)
resources = [
    [40, 60, 50],  # Server 1: 40% CPU, 60% RAM, 50% Disk
    [75, 80, 70],  # Server 2: 75% CPU, 80% RAM, 70% Disk
    [30, 45, 40]   # Server 3: 30% CPU, 45% RAM, 40% Disk
]

# Find average usage per resource
num_servers = len(resources)
avg_cpu = sum(row[0] for row in resources) / num_servers
avg_ram = sum(row[1] for row in resources) / num_servers
avg_disk = sum(row[2] for row in resources) / num_servers

print(f"Average CPU: {avg_cpu:.1f}%")
print(f"Average RAM: {avg_ram:.1f}%")
print(f"Average Disk: {avg_disk:.1f}%")
```

> **📚 Related Reading**: Working with matrices and multi-dimensional data? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) covers matrix operations and mathematical concepts that apply here.

### Statistics and Data Analysis

> **📚 Related Reading**: For more on statistical concepts and mathematical analysis, see the [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) for foundational math concepts.

**Mean, Median, Mode**:

```python
import statistics

# Sample data
response_times = [12, 15, 18, 14, 16, 20, 13, 17, 19, 15]

# Mean (average)
mean = statistics.mean(response_times)
print(f"Mean: {mean}ms")  # 16.4ms

# Median (middle value)
median = statistics.median(response_times)
print(f"Median: {median}ms")  # 15.5ms

# Mode (most common)
mode = statistics.mode(response_times)
print(f"Mode: {mode}ms")  # 15ms

# Standard deviation
stdev = statistics.stdev(response_times)
print(f"Standard Deviation: {stdev:.2f}ms")

# IT Example: Server performance analysis
cpu_readings = [45, 50, 48, 52, 47, 49, 51, 46, 50, 48]
print(f"\nCPU Usage Statistics:")
print(f"  Mean: {statistics.mean(cpu_readings):.1f}%")
print(f"  Median: {statistics.median(cpu_readings):.1f}%")
print(f"  Std Dev: {statistics.stdev(cpu_readings):.2f}%")
```

> **📚 Related Reading**: Need help understanding mean, median, and statistical concepts? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) explains these mathematical concepts clearly.

**Percentiles and Quartiles**:

```python
import statistics

data = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

# Quartiles
q1 = statistics.quantiles(data, n=4)[0]  # 25th percentile
q2 = statistics.median(data)              # 50th percentile (median)
q3 = statistics.quantiles(data, n=4)[2]  # 75th percentile

print(f"Q1 (25th percentile): {q1}")
print(f"Q2 (50th percentile): {q2}")
print(f"Q3 (75th percentile): {q3}")

# IT Example: Response time percentiles
response_times = [12, 15, 18, 14, 16, 20, 13, 17, 19, 15, 21, 14, 16, 18, 20]
p95 = statistics.quantiles(response_times, n=20)[18]  # 95th percentile
p99 = statistics.quantiles(response_times, n=100)[98]  # 99th percentile

print(f"\nResponse Time Percentiles:")
print(f"  95th: {p95:.1f}ms")
print(f"  99th: {p99:.1f}ms")
```

> **📚 Related Reading**: Understanding percentiles and statistical analysis? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) covers mathematical foundations for data analysis.

### Complete Intermediate Algebra Example

```python
# intermediate_algebra.py
# Complete example showing intermediate algebra in IT context

import statistics
import math

# Problem: Analyze server performance and predict capacity needs

# 1. Current server metrics (over 10 days)
daily_users = [1000, 1050, 1100, 1080, 1120, 1150, 1180, 1200, 1220, 1250]
daily_cpu = [45, 47, 49, 48, 50, 52, 53, 55, 56, 58]

print("=" * 60)
print("SERVER PERFORMANCE ANALYSIS")
print("=" * 60)

# 2. Statistical Analysis
print("\nUser Statistics:")
print(f"  Mean: {statistics.mean(daily_users):.0f} users")
print(f"  Median: {statistics.median(daily_users):.0f} users")
print(f"  Std Dev: {statistics.stdev(daily_users):.2f} users")

print("\nCPU Statistics:")
print(f"  Mean: {statistics.mean(daily_cpu):.1f}%")
print(f"  Median: {statistics.median(daily_cpu):.1f}%")
print(f"  Std Dev: {statistics.stdev(daily_cpu):.2f}%")

# 3. Linear Regression (simplified)
# Find relationship: CPU = m * users + b
def linear_regression(x_data, y_data):
    """Simple linear regression"""
    n = len(x_data)
    sum_x = sum(x_data)
    sum_y = sum(y_data)
    sum_xy = sum(x * y for x, y in zip(x_data, y_data))
    sum_x2 = sum(x ** 2 for x in x_data)
    
    # Calculate slope (m) and intercept (b)
    m = (n * sum_xy - sum_x * sum_y) / (n * sum_x2 - sum_x ** 2)
    b = (sum_y - m * sum_x) / n
    
    return m, b

> **📚 Related Reading**: Working with equations and formulas? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) explains how to work with linear equations and solve for variables.

m, b = linear_regression(daily_users, daily_cpu)
print(f"\nCPU-User Relationship:")
print(f"  Formula: CPU = {m:.4f} * users + {b:.2f}")

# 4. Predictions
def predict_cpu(users, m, b):
    return m * users + b

future_users = [1300, 1400, 1500]
print("\nFuture Predictions:")
for users in future_users:
    predicted_cpu = predict_cpu(users, m, b)
    print(f"  {users} users → {predicted_cpu:.1f}% CPU")

# 5. Capacity Planning
max_cpu = 80  # Maximum acceptable CPU
# Solve: m * users + b = max_cpu
# users = (max_cpu - b) / m
max_users = (max_cpu - b) / m
print(f"\nCapacity Limit:")
print(f"  Maximum users at {max_cpu}% CPU: {max_users:.0f} users")

# 6. Growth Rate (exponential)
initial_users = daily_users[0]
final_users = daily_users[-1]
days = len(daily_users) - 1
growth_rate = (final_users / initial_users) ** (1 / days)
print(f"\nGrowth Analysis:")
print(f"  Daily growth rate: {(growth_rate - 1) * 100:.2f}%")

# Project 30 days ahead
days_ahead = 30
projected_users = initial_users * (growth_rate ** (days + days_ahead))
print(f"  Projected users in 30 days: {projected_users:.0f}")
```

### Practice Exercises

**Exercise 1: Solve Equations**
```python
# Solve: 3x + 7 = 22
# Solve: 5x - 3 = 2x + 9
# Create function to solve any linear equation
```

**Exercise 2: Function Analysis**
```python
# Create quadratic function: f(x) = 2x² + 5x - 3
# Calculate f(0), f(1), f(2)
# Find when f(x) = 0 (roots)
```

**Exercise 3: Statistical Analysis**
```python
# Given server response times
# Calculate mean, median, mode, standard deviation
# Find 90th and 95th percentiles
```

### Section Summary

- ✅ Solving linear equations
- ✅ Systems of equations
- ✅ Mathematical functions (linear, quadratic, exponential)
- ✅ Sequences (arithmetic, geometric)
- ✅ Matrix operations
- ✅ Statistics (mean, median, mode, percentiles)
- ✅ Linear regression for predictions

**Key IT Applications**:
- Performance analysis
- Capacity planning
- Growth projections
- Resource allocation
- Statistical monitoring

**Next**: We'll learn file handling - reading and writing data!

---

<a name="section-9-file-handling-and-data-management"></a>
## Section 9: File Handling and Data Management
**Estimated Time: 2-3 hours**

### Why File Handling Matters in IT

In IT, you constantly work with files:
- **Log files**: Server logs, application logs, error logs
- **Configuration files**: Server configs, application settings
- **Data files**: CSV exports, JSON data, database backups
- **Scripts**: Automation scripts, deployment scripts

Python makes file handling easy and safe!

### Opening and Closing Files

**Basic File Operations**:

```python
# Method 1: Manual open/close (old way - not recommended)
file = open("data.txt", "r")
content = file.read()
file.close()  # Must remember to close!

# Method 2: Using 'with' statement (recommended - auto-closes)
with open("data.txt", "r") as file:
    content = file.read()
# File automatically closed here, even if error occurs
```

**File Modes**:

```python
# 'r' - Read mode (default, file must exist)
with open("data.txt", "r") as file:
    content = file.read()

# 'w' - Write mode (overwrites if exists, creates if not)
with open("output.txt", "w") as file:
    file.write("New content")

# 'a' - Append mode (adds to end, creates if not exists)
with open("log.txt", "a") as file:
    file.write("New log entry\n")

# 'x' - Exclusive creation (fails if file exists)
with open("newfile.txt", "x") as file:
    file.write("Content")

# 'b' - Binary mode (for images, executables)
with open("image.jpg", "rb") as file:
    image_data = file.read()

# 't' - Text mode (default)
with open("data.txt", "rt") as file:  # Same as "r"
    content = file.read()

# Combined modes
with open("data.txt", "r+") as file:  # Read and write
    content = file.read()
    file.write("New content")
```

### Reading Files

**Reading Entire File**:

```python
# Read entire file as string
with open("server_log.txt", "r") as file:
    content = file.read()
    print(content)

# IT Example: Read configuration file
with open("server.conf", "r") as config_file:
    config = config_file.read()
    print("Server Configuration:")
    print(config)
```

**Reading Line by Line**:

```python
# Method 1: Read all lines into list
with open("servers.txt", "r") as file:
    lines = file.readlines()  # List of lines
    for line in lines:
        print(line.strip())  # strip() removes \n

# Method 2: Iterate directly (memory efficient)
with open("servers.txt", "r") as file:
    for line in file:
        print(line.strip())

# Method 3: Read one line at a time
with open("servers.txt", "r") as file:
    first_line = file.readline()  # First line
    second_line = file.readline()  # Second line

# IT Example: Process log file line by line
with open("app.log", "r") as log_file:
    error_count = 0
    for line_num, line in enumerate(log_file, 1):
        if "ERROR" in line:
            error_count += 1
            print(f"Line {line_num}: {line.strip()}")
    print(f"Total errors: {error_count}")
```

**Reading with Encoding**:

```python
# Specify encoding for special characters
with open("data.txt", "r", encoding="utf-8") as file:
    content = file.read()

# Common encodings:
# - utf-8 (most common, handles all characters)
# - ascii (basic English only)
# - latin-1 (Western European)
```

### Writing Files

**Writing Text**:

```python
# Write string to file
with open("output.txt", "w") as file:
    file.write("Hello, World!\n")
    file.write("This is line 2\n")

# Write multiple lines
lines = ["Server 1: online\n", "Server 2: offline\n", "Server 3: online\n"]
with open("server_status.txt", "w") as file:
    file.writelines(lines)

# IT Example: Create server inventory
servers = ["web-01", "web-02", "db-01", "cache-01"]
with open("inventory.txt", "w") as file:
    file.write("Server Inventory\n")
    file.write("=" * 40 + "\n")
    for server in servers:
        file.write(f"{server}\n")
```

**Appending to Files**:

```python
# Append to existing file
with open("log.txt", "a") as file:
    file.write("2024-01-15 10:30:45 - Server started\n")
    file.write("2024-01-15 10:31:00 - Database connected\n")

# IT Example: Log server events
import datetime

def log_event(message, log_file="server.log"):
    timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    with open(log_file, "a") as file:
        file.write(f"[{timestamp}] {message}\n")

log_event("Server started")
log_event("User logged in: admin")
log_event("Backup completed successfully")
```

### Working with CSV Files

> **💾 Related Reading**: Need to work with databases? Check out the [Databases: SQL vs NoSQL](Databases:-SQL-vs-NoSQL,-indexing,-normalization,-transactions.) guide for database concepts that complement file-based data storage.

**Reading CSV**:

```python
import csv

# Method 1: Using csv.reader
with open("servers.csv", "r") as file:
    reader = csv.reader(file)
    for row in reader:
        print(row)  # Each row is a list

# Method 2: Using csv.DictReader (better - uses headers)
with open("servers.csv", "r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(f"Server: {row['name']}, IP: {row['ip']}, Status: {row['status']}")

# IT Example: Process server inventory CSV
# servers.csv:
# name,ip,port,status
# web-01,192.168.1.1,80,online
# web-02,192.168.1.2,80,online
# db-01,192.168.1.10,3306,offline

with open("servers.csv", "r") as file:
    reader = csv.DictReader(file)
    online_count = 0
    for server in reader:
        if server['status'] == 'online':
            online_count += 1
            print(f"✓ {server['name']} is online")
    print(f"\nTotal online: {online_count}")
```

> **🌐 Related Reading**: Understanding IP addresses and network ports? Check the [Networking Fundamentals](Networking-Fundamentals:-TCP-IP,-DNS,-DHCP,-Routing,-Switching,-Firewalls) guide. For database concepts, see [Databases: SQL vs NoSQL](Databases:-SQL-vs-NoSQL,-indexing,-normalization,-transactions.).

**Writing CSV**:

```python
import csv

# Method 1: Using csv.writer
servers = [
    ["name", "ip", "port", "status"],
    ["web-01", "192.168.1.1", "80", "online"],
    ["web-02", "192.168.1.2", "80", "online"],
    ["db-01", "192.168.1.10", "3306", "offline"]
]

with open("servers.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(servers)

# Method 2: Using csv.DictWriter (better)
servers = [
    {"name": "web-01", "ip": "192.168.1.1", "port": "80", "status": "online"},
    {"name": "web-02", "ip": "192.168.1.2", "port": "80", "status": "online"},
    {"name": "db-01", "ip": "192.168.1.10", "port": "3306", "status": "offline"}
]

with open("servers.csv", "w", newline="") as file:
    fieldnames = ["name", "ip", "port", "status"]
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    writer.writeheader()  # Write column headers
    writer.writerows(servers)
```

### Working with JSON Files

**Reading JSON**:

```python
import json

# Read JSON file
with open("config.json", "r") as file:
    config = json.load(file)
    print(config)

# Example config.json:
# {
#   "servers": [
#     {"name": "web-01", "ip": "192.168.1.1", "port": 80},
#     {"name": "web-02", "ip": "192.168.1.2", "port": 80}
#   ],
#   "database": {
#     "host": "192.168.1.10",
#     "port": 3306,
#     "name": "app_db"
#   }
# }

# Access data
print(f"First server: {config['servers'][0]['name']}")
print(f"Database host: {config['database']['host']}")
```

**Writing JSON**:

```python
import json

# Create data structure
config = {
    "servers": [
        {"name": "web-01", "ip": "192.168.1.1", "port": 80},
        {"name": "web-02", "ip": "192.168.1.2", "port": 80}
    ],
    "database": {
        "host": "192.168.1.10",
        "port": 3306,
        "name": "app_db"
    }
}

# Write to file (pretty-printed)
with open("config.json", "w") as file:
    json.dump(config, file, indent=2)  # indent=2 for readable format

# Convert to string
config_string = json.dumps(config, indent=2)
print(config_string)
```

### File and Directory Operations

**Checking if File Exists**:

```python
import os

# Check if file exists
if os.path.exists("data.txt"):
    print("File exists")
else:
    print("File does not exist")

# Check if it's a file (not directory)
if os.path.isfile("data.txt"):
    print("It's a file")

# Check if it's a directory
if os.path.isdir("/backups"):
    print("It's a directory")
```

**File Information**:

```python
import os

# Get file size
size = os.path.getsize("data.txt")
print(f"File size: {size} bytes")

# Get file modification time
import time
mtime = os.path.getmtime("data.txt")
print(f"Modified: {time.ctime(mtime)}")

# Get absolute path
abs_path = os.path.abspath("data.txt")
print(f"Full path: {abs_path}")
```

**Directory Operations**:

```python
import os

# List directory contents
files = os.listdir(".")
for file in files:
    print(file)

# Create directory
os.makedirs("backups", exist_ok=True)  # exist_ok=True prevents error if exists

# Remove file
os.remove("old_file.txt")

# Remove directory (must be empty)
os.rmdir("empty_dir")

# Remove directory and contents (use shutil)
import shutil
shutil.rmtree("directory_with_files")
```

**Path Operations**:

```python
import os

# Join paths (works on any OS)
file_path = os.path.join("backups", "2024", "server_backup.db")
print(file_path)  # "backups/2024/server_backup.db" (or "backups\2024\server_backup.db" on Windows)

# Split path
directory, filename = os.path.split("/backups/2024/server_backup.db")
print(f"Directory: {directory}")  # "/backups/2024"
print(f"Filename: {filename}")     # "server_backup.db"

# Get directory and extension
base, ext = os.path.splitext("server_backup.db")
print(f"Base: {base}, Extension: {ext}")  # Base: "server_backup", Extension: ".db"
```

### Complete IT Example: Log Analyzer

```python
# log_analyzer.py
# Complete file handling example

import os
import csv
from datetime import datetime
from collections import defaultdict

def analyze_log_file(log_file_path):
    """Analyze server log file and generate report"""
    
    if not os.path.exists(log_file_path):
        print(f"Error: Log file '{log_file_path}' not found")
        return
    
    # Statistics
    total_lines = 0
    error_count = 0
    warning_count = 0
    info_count = 0
    errors_by_type = defaultdict(int)
    
    # Read and analyze
    with open(log_file_path, "r") as log_file:
        for line_num, line in enumerate(log_file, 1):
            total_lines += 1
            line_upper = line.upper()
            
            if "ERROR" in line_upper:
                error_count += 1
                # Extract error type (simplified)
                if "CONNECTION" in line_upper:
                    errors_by_type["Connection Errors"] += 1
                elif "TIMEOUT" in line_upper:
                    errors_by_type["Timeout Errors"] += 1
                else:
                    errors_by_type["Other Errors"] += 1
            elif "WARNING" in line_upper:
                warning_count += 1
            elif "INFO" in line_upper:
                info_count += 1
    
    # Generate report
    report = f"""
LOG FILE ANALYSIS REPORT
{'=' * 60}
File: {log_file_path}
Analyzed: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}
{'=' * 60}

Summary:
  Total Lines: {total_lines:,}
  Errors: {error_count}
  Warnings: {warning_count}
  Info Messages: {info_count}

Error Breakdown:
"""
    for error_type, count in errors_by_type.items():
        report += f"  {error_type}: {count}\n"
    
    report += f"\n{'=' * 60}\n"
    
    # Write report to file
    report_file = log_file_path.replace(".log", "_report.txt")
    with open(report_file, "w") as f:
        f.write(report)
    
    print(report)
    print(f"Report saved to: {report_file}")

# Usage
analyze_log_file("server.log")
```

### Practice Exercises

**Exercise 1: Log File Processor**
```python
# Create a function that:
# - Reads a log file
# - Counts ERROR, WARNING, INFO messages
# - Writes summary to a new file
```

**Exercise 2: Configuration Manager**
```python
# Create functions to:
# - Read JSON config file
# - Update a setting
# - Write back to file
# - Validate config structure
```

**Exercise 3: CSV Data Processor**
```python
# Read server inventory CSV
# Filter online servers
# Calculate statistics
# Write filtered data to new CSV
```

### Section Summary

- ✅ Opening and closing files safely (with statement)
- ✅ Reading files (entire file, line by line)
- ✅ Writing files (write, append)
- ✅ CSV file operations
- ✅ JSON file operations
- ✅ File and directory operations
- ✅ Path manipulation

**Key IT Applications**:
- Log file analysis
- Configuration management
- Data import/export
- Backup scripts
- Report generation

**Next**: We'll learn error handling and debugging!

---

<a name="section-10-error-handling-and-debugging"></a>
## Section 10: Error Handling and Debugging
**Estimated Time: 2-3 hours**

### Why Error Handling Matters in IT

In IT, things go wrong:
- Servers go offline
- Files don't exist
- Networks fail
- Permissions are denied
- Data is invalid

Error handling lets your code deal with problems gracefully instead of crashing!

### Try-Except Blocks

**Basic Error Handling**:

```python
# Without error handling (crashes on error)
number = int(input("Enter a number: "))
result = 10 / number
print(f"10 / {number} = {result}")

# With error handling (handles errors gracefully)
try:
    number = int(input("Enter a number: "))
    result = 10 / number
    print(f"10 / {number} = {result}")
except ValueError:
    print("That's not a valid number!")
except ZeroDivisionError:
    print("You can't divide by zero!")
```

**Multiple Exception Types**:

```python
try:
    # Code that might fail
    port = int(input("Enter port: "))
    file = open("config.txt", "r")
    data = file.read()
except ValueError:
    print("Invalid port number")
except FileNotFoundError:
    print("Config file not found")
except Exception as e:
    print(f"Unexpected error: {e}")
```

**Try-Except-Else-Finally**:

```python
try:
    # Try to do something
    server_status = check_server("web-01")
except ConnectionError:
    # Handle connection error
    print("Could not connect to server")
else:
    # Runs if NO error occurred
    print(f"Server status: {server_status}")
finally:
    # ALWAYS runs, error or not
    print("Cleanup complete")
```

### Common IT Error Handling Patterns

**Pattern 1: Retry Logic**

```python
import time

def connect_with_retry(server, max_attempts=3):
    for attempt in range(1, max_attempts + 1):
        try:
            # Try to connect
            result = connect_to_server(server)
            return result
        except ConnectionError:
            if attempt < max_attempts:
                wait_time = attempt * 2  # Exponential backoff
                print(f"Attempt {attempt} failed. Retrying in {wait_time}s...")
                time.sleep(wait_time)
            else:
                print(f"Failed after {max_attempts} attempts")
                raise
```

**Pattern 2: Default Values**

```python
def get_config_value(key, default=None):
    try:
        with open("config.json", "r") as f:
            config = json.load(f)
            return config.get(key, default)
    except FileNotFoundError:
        print("Config file not found, using defaults")
        return default
    except json.JSONDecodeError:
        print("Invalid JSON in config file")
        return default
```

**Pattern 3: Validation**

```python
def validate_port(port_string):
    try:
        port = int(port_string)
        if 1 <= port <= 65535:
            return port
        else:
            raise ValueError("Port must be between 1 and 65535")
    except ValueError as e:
        print(f"Invalid port: {e}")
        return None
```

### Raising Exceptions

**Creating Custom Errors**:

```python
# Define custom exception
class ServerOfflineError(Exception):
    """Raised when server is offline"""
    pass

class InvalidConfigError(Exception):
    """Raised when configuration is invalid"""
    def __init__(self, message, config_key):
        self.message = message
        self.config_key = config_key
        super().__init__(self.message)

# Use custom exceptions
def check_server(server_name):
    if server_name not in known_servers:
        raise ServerOfflineError(f"Server {server_name} is not available")
    return "online"

# Handle custom exceptions
try:
    status = check_server("unknown-server")
except ServerOfflineError as e:
    print(f"Error: {e}")
```

### Logging Errors

**Using the Logging Module**:

```python
import logging

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    filename='app.log'
)

def process_server(server_name):
    try:
        logging.info(f"Processing server: {server_name}")
        result = check_server(server_name)
        logging.info(f"Server {server_name} processed successfully")
        return result
    except Exception as e:
        logging.error(f"Error processing {server_name}: {e}", exc_info=True)
        raise
```

### Section Summary

- ✅ Try-except blocks for error handling
- ✅ Multiple exception types
- ✅ Else and finally clauses
- ✅ Custom exceptions
- ✅ Error logging
- ✅ Common IT error handling patterns

**Next**: We'll learn about modules and code organization!

---

<a name="section-11-modules-packages-and-code-organization"></a>
## Section 11: Modules, Packages, and Code Organization
**Estimated Time: 2-3 hours**

### What are Modules?

A module is a file containing Python code. Think of it as a toolbox - you put related tools (functions, classes) in one box (file) and use them when needed.

**Why Use Modules?**
- **Organization**: Group related code together
- **Reusability**: Use code in multiple scripts
- **Maintainability**: Fix bugs in one place
- **Namespace**: Avoid naming conflicts

### Creating Your Own Modules

**Simple Module Example**:

```python
# server_utils.py (this is your module)
"""Server utility functions for IT operations"""

def check_server_status(server_name):
    """Check if server is online"""
    # Implementation here
    return "online"

def get_server_info(server_name):
    """Get server information"""
    return {"name": server_name, "status": "online"}

# Using the module in another file
# main.py
import server_utils

status = server_utils.check_server_status("web-01")
print(status)
```

**Import Methods**:

```python
# Method 1: Import entire module
import server_utils
status = server_utils.check_server_status("web-01")

# Method 2: Import specific function
from server_utils import check_server_status
status = check_server_status("web-01")

# Method 3: Import with alias
import server_utils as su
status = su.check_server_status("web-01")

# Method 4: Import multiple items
from server_utils import check_server_status, get_server_info
status = check_server_status("web-01")
info = get_server_info("web-01")
```

### Standard Library Modules (IT-Focused)

**os Module** (Operating System):

```python
import os

# Environment variables
home = os.getenv("HOME")
path = os.getenv("PATH")

# File operations
os.makedirs("backups", exist_ok=True)
os.remove("old_file.txt")

# System information
hostname = os.uname().nodename
current_dir = os.getcwd()
```

> **🐧 Related Reading**: Working with Linux systems? The [Linux Fundamentals](Linux-Fundamentals) guide covers system administration, file operations, and command-line tools that complement Python scripting.

**sys Module** (System):

```python
import sys

# Command-line arguments
args = sys.argv  # List of command-line arguments

# Exit program
if error_occurred:
    sys.exit(1)  # Exit with error code

# Python version
print(sys.version)
```

**datetime Module** (Dates and Times):

```python
from datetime import datetime, timedelta

# Current time
now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M:%S"))

# Time calculations
tomorrow = now + timedelta(days=1)
last_week = now - timedelta(weeks=1)

# IT Example: Log timestamps
timestamp = datetime.now().isoformat()
log_entry = f"[{timestamp}] Server started"
```

**json Module** (JSON Data):

```python
import json

# Read JSON
with open("config.json", "r") as f:
    config = json.load(f)

# Write JSON
data = {"servers": ["web-01", "web-02"]}
with open("output.json", "w") as f:
    json.dump(data, f, indent=2)
```

**csv Module** (CSV Files):

```python
import csv

# Read CSV
with open("data.csv", "r") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)

# Write CSV
with open("output.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["name", "ip", "status"])
    writer.writerow(["web-01", "192.168.1.1", "online"])
```

### Creating Packages

**Package Structure**:

```
my_package/
    __init__.py          # Makes it a package
    server_utils.py      # Server functions
    network_utils.py     # Network functions
    file_utils.py        # File operations
```

**__init__.py File**:

```python
# my_package/__init__.py
from .server_utils import check_server_status
from .network_utils import ping_host

__all__ = ['check_server_status', 'ping_host']
```

**Using the Package**:

```python
# Import from package
from my_package import check_server_status
from my_package.network_utils import ping_host

# Use functions
status = check_server_status("web-01")
result = ping_host("192.168.1.1")
```

### Section Summary

- ✅ Creating and using modules
- ✅ Different import methods
- ✅ Standard library modules
- ✅ Creating packages
- ✅ Code organization best practices

**Next**: We'll learn Object-Oriented Programming!

---

<a name="section-12-object-oriented-programming-oop"></a>
## Section 12: Object-Oriented Programming (OOP)
**Estimated Time: 2-3 hours**

### What is OOP?

Object-Oriented Programming (OOP) organizes code into "objects" - things that have:
- **Properties** (data/attributes)
- **Methods** (functions/behaviors)

**Real-World Analogy**: A car is an object
- **Properties**: color, model, year, speed
- **Methods**: start(), stop(), accelerate(), brake()

### Classes and Objects

**Creating a Class**:

```python
class Server:
    """Represents a server in the IT infrastructure"""
    
    def __init__(self, name, ip, port=80):
        """Initialize server with name, IP, and port"""
        self.name = name
        self.ip = ip
        self.port = port
        self.status = "offline"
    
    def start(self):
        """Start the server"""
        self.status = "online"
        print(f"{self.name} is now online")
    
    def stop(self):
        """Stop the server"""
        self.status = "offline"
        print(f"{self.name} is now offline")
    
    def get_info(self):
        """Get server information"""
        return f"{self.name} ({self.ip}:{self.port}) - {self.status}"

# Create objects (instances)
server1 = Server("web-01", "192.168.1.1", 80)
server2 = Server("db-01", "192.168.1.10", 3306)

# Use objects
server1.start()
print(server1.get_info())
```

### Inheritance

**Base Class and Derived Classes**:

```python
class Server:
    """Base server class"""
    def __init__(self, name, ip):
        self.name = name
        self.ip = ip
        self.status = "offline"
    
    def start(self):
        self.status = "online"
    
    def stop(self):
        self.status = "offline"

class WebServer(Server):
    """Web server - inherits from Server"""
    def __init__(self, name, ip, port=80):
        super().__init__(name, ip)  # Call parent __init__
        self.port = port
        self.connections = 0
    
    def handle_request(self):
        """Web server specific method"""
        self.connections += 1
        print(f"Handled request #{self.connections}")

class DatabaseServer(Server):
    """Database server - inherits from Server"""
    def __init__(self, name, ip, db_type="MySQL"):
        super().__init__(name, ip)
        self.db_type = db_type
        self.queries = 0
    
    def execute_query(self, query):
        """Database server specific method"""
        self.queries += 1
        print(f"Executed query: {query}")

# Use inherited classes
web = WebServer("web-01", "192.168.1.1")
web.start()  # Inherited method
web.handle_request()  # Web server specific

db = DatabaseServer("db-01", "192.168.1.10")
db.start()  # Inherited method
db.execute_query("SELECT * FROM users")  # Database specific
```

### Encapsulation

**Private Attributes and Methods**:

```python
class Server:
    def __init__(self, name, ip):
        self.name = name  # Public attribute
        self.ip = ip      # Public attribute
        self._status = "offline"  # Protected (convention)
        self.__password = "secret"  # Private (name mangling)
    
    def get_status(self):
        """Public method to access status"""
        return self._status
    
    def set_status(self, status):
        """Public method to set status"""
        if status in ["online", "offline", "maintenance"]:
            self._status = status
        else:
            raise ValueError("Invalid status")

server = Server("web-01", "192.168.1.1")
print(server.get_status())  # OK
server.set_status("online")  # OK
# print(server.__password)  # Error! Private attribute
```

### Section Summary

- ✅ Classes and objects
- ✅ Properties and methods
- ✅ Inheritance
- ✅ Encapsulation
- ✅ OOP in IT applications

**Next**: We'll learn advanced algebra concepts!

---

<a name="section-13-algebra-in-python---advanced-level"></a>
## Section 13: Algebra in Python - Advanced Level
**Estimated Time: 2-3 hours**

> **📚 Related Reading**: Make sure you've mastered the basics! Review [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) and intermediate algebra concepts before tackling advanced topics.

### Advanced Mathematical Functions

**Logarithmic Functions**:

```python
import math

# Natural logarithm (base e)
result = math.log(100)  # ln(100)

# Logarithm base 10
result = math.log10(100)  # log₁₀(100) = 2

# Logarithm base 2
result = math.log2(8)  # log₂(8) = 3

# Custom base: log_b(x) = log(x) / log(b)
result = math.log(100, 5)  # log₅(100)

# IT Example: Calculate data growth
# If data doubles every year, how many years to reach 1000x?
initial = 1
target = 1000
growth_factor = 2
years = math.log(target / initial, growth_factor)
print(f"Years to reach 1000x: {years:.2f}")
```

> **📚 Related Reading**: Understanding exponential growth and logarithms? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) explains these mathematical concepts in simple terms.

**Trigonometric Functions**:

```python
import math

# Convert degrees to radians
angle_degrees = 45
angle_radians = math.radians(angle_degrees)

# Sine, cosine, tangent
sin_value = math.sin(angle_radians)
cos_value = math.cos(angle_radians)
tan_value = math.tan(angle_radians)

# Inverse functions
arcsin = math.asin(0.5)
arccos = math.acos(0.5)
arctan = math.atan(1)

# IT Example: Calculate signal strength
# Signal strength decreases with distance (sine wave pattern)
distance = 100
wavelength = 50
signal_strength = math.sin(2 * math.pi * distance / wavelength)
print(f"Signal strength: {signal_strength:.2f}")
```

**Complex Numbers**:

```python
# Complex numbers: a + bj
z1 = 3 + 4j
z2 = 1 + 2j

# Operations
sum_result = z1 + z2  # (3+4j) + (1+2j) = 4+6j
product = z1 * z2     # (3+4j) * (1+2j) = -5+10j

# Get real and imaginary parts
real_part = z1.real  # 3.0
imag_part = z1.imag  # 4.0

# Magnitude (absolute value)
magnitude = abs(z1)  # sqrt(3² + 4²) = 5.0

# IT Example: Signal processing
# Complex numbers used in signal analysis
signal = 3 + 4j
amplitude = abs(signal)
phase = math.atan2(signal.imag, signal.real)
print(f"Amplitude: {amplitude}, Phase: {phase:.2f} radians")
```

> **📚 Related Reading**: Working with complex numbers and trigonometry? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) covers mathematical foundations that help understand these concepts.

### Advanced Statistics

**Correlation and Regression**:

```python
import statistics

# Sample data
cpu_usage = [45, 50, 55, 60, 65, 70, 75]
response_time = [10, 12, 14, 16, 18, 20, 22]

# Calculate correlation (simplified)
def correlation(x, y):
    n = len(x)
    mean_x = statistics.mean(x)
    mean_y = statistics.mean(y)
    
    numerator = sum((x[i] - mean_x) * (y[i] - mean_y) for i in range(n))
    denominator_x = sum((x[i] - mean_x) ** 2 for i in range(n))
    denominator_y = sum((y[i] - mean_y) ** 2 for i in range(n))
    
    return numerator / math.sqrt(denominator_x * denominator_y)

corr = correlation(cpu_usage, response_time)
print(f"Correlation: {corr:.2f}")  # Should be close to 1.0 (strong positive)
```

**Normal Distribution**:

```python
import statistics
import math

def normal_pdf(x, mean, std_dev):
    """Probability density function for normal distribution"""
    coefficient = 1 / (std_dev * math.sqrt(2 * math.pi))
    exponent = -0.5 * ((x - mean) / std_dev) ** 2
    return coefficient * math.exp(exponent)

# IT Example: Server response time distribution
mean_response = 50  # milliseconds
std_dev = 10

# Probability of response time < 60ms
prob_under_60 = normal_pdf(60, mean_response, std_dev)
print(f"Probability: {prob_under_60:.4f}")
```

> **📚 Related Reading**: Understanding statistics and probability distributions? The [Algebra Complete Guide for Beginners](Algebra-Complete-Guide-for-Beginners) provides foundational math concepts that support statistical analysis.

### Section Summary

- ✅ Advanced math functions (logarithms, trigonometry)
- ✅ Complex numbers
- ✅ Advanced statistics
- ✅ Correlation and regression
- ✅ Normal distribution

**Key IT Applications**:
- Signal processing
- Performance analysis
- Predictive modeling
- Statistical monitoring

---

<a name="section-21-it-specific-python-projects"></a>
## Section 21: IT-Specific Python Projects
**Estimated Time: 2-3 hours**

### Project 1: Server Monitoring Script

```python
# server_monitor.py
import time
import json
from datetime import datetime

class ServerMonitor:
    def __init__(self):
        self.servers = {}
        self.log_file = "monitor.log"
    
    def add_server(self, name, ip):
        self.servers[name] = {"ip": ip, "status": "unknown"}
    
    def check_server(self, name):
        # Simulate server check
        import random
        is_online = random.choice([True, True, True, False])  # 75% online
        return "online" if is_online else "offline"
    
    def monitor_all(self):
        print("Starting server monitoring...")
        while True:
            for name, info in self.servers.items():
                status = self.check_server(name)
                info["status"] = status
                timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
                log_entry = f"[{timestamp}] {name}: {status}\n"
                
                with open(self.log_file, "a") as f:
                    f.write(log_entry)
                
                print(f"{name}: {status}")
            
            time.sleep(60)  # Check every minute

# Usage
monitor = ServerMonitor()
monitor.add_server("web-01", "192.168.1.1")
monitor.add_server("db-01", "192.168.1.10")
# monitor.monitor_all()  # Uncomment to run
```

### Project 2: Log File Analyzer

```python
# log_analyzer.py
from collections import defaultdict
import re

class LogAnalyzer:
    def __init__(self, log_file):
        self.log_file = log_file
        self.errors = defaultdict(int)
        self.warnings = defaultdict(int)
    
    def analyze(self):
        with open(self.log_file, "r") as f:
            for line in f:
                if "ERROR" in line:
                    # Extract error type
                    error_match = re.search(r'ERROR:\s*(\w+)', line)
                    if error_match:
                        self.errors[error_match.group(1)] += 1
                
                if "WARNING" in line:
                    warning_match = re.search(r'WARNING:\s*(\w+)', line)
                    if warning_match:
                        self.warnings[warning_match.group(1)] += 1
    
    def generate_report(self):
        print("=" * 60)
        print("LOG ANALYSIS REPORT")
        print("=" * 60)
        print("\nErrors:")
        for error_type, count in self.errors.items():
            print(f"  {error_type}: {count}")
        print("\nWarnings:")
        for warning_type, count in self.warnings.items():
            print(f"  {warning_type}: {count}")

# Usage
analyzer = LogAnalyzer("server.log")
analyzer.analyze()
analyzer.generate_report()
```

### Project 3: Configuration Manager

```python
# config_manager.py
import json
import os

class ConfigManager:
    def __init__(self, config_file="config.json"):
        self.config_file = config_file
        self.config = self.load_config()
    
    def load_config(self):
        if os.path.exists(self.config_file):
            with open(self.config_file, "r") as f:
                return json.load(f)
        return {}
    
    def save_config(self):
        with open(self.config_file, "w") as f:
            json.dump(self.config, f, indent=2)
    
    def get(self, key, default=None):
        return self.config.get(key, default)
    
    def set(self, key, value):
        self.config[key] = value
        self.save_config()
    
    def delete(self, key):
        if key in self.config:
            del self.config[key]
            self.save_config()

# Usage
config = ConfigManager()
config.set("server_name", "web-01")
config.set("port", 80)
server_name = config.get("server_name")
print(f"Server: {server_name}")
```

### Section Summary

- ✅ Server monitoring project
- ✅ Log file analyzer
- ✅ Configuration manager
- ✅ Real-world IT applications
- ✅ Complete working examples

**Next Steps**: Build your own projects using these as templates!

---

<a name="section-20-troubleshooting-common-issues"></a>
## Section 20: Troubleshooting Common Issues
**Estimated Time: 2-3 hours**

### Introduction to Troubleshooting

Troubleshooting is like being a detective - you find clues (error messages), investigate (check code), and solve the mystery (fix the bug). This section teaches you how to solve common Python problems in IT.

### Common Error Types and Solutions

**1. SyntaxError: Invalid Syntax**

**Problem**: Code has incorrect syntax
```python
# Wrong:
if server_status == "online"
    print("Server is up")

# Error: SyntaxError: expected ':'
```

**Solution**: Missing colon
```python
# Correct:
if server_status == "online":
    print("Server is up")
```

**Common Causes**:
- Missing colons after if/for/while/def
- Unclosed parentheses, brackets, or quotes
- Incorrect indentation

**2. NameError: Name Not Defined**

**Problem**: Using variable before defining it
```python
# Wrong:
print(server_name)
server_name = "web-01"

# Error: NameError: name 'server_name' is not defined
```

**Solution**: Define before use
```python
# Correct:
server_name = "web-01"
print(server_name)
```

**Common Causes**:
- Typo in variable name
- Variable defined in wrong scope
- Forgot to import module

**3. TypeError: Wrong Data Type**

**Problem**: Using wrong type for operation
```python
# Wrong:
server_count = "5"
total = server_count + 10

# Error: TypeError: can only concatenate str (not "int") to str
```

**Solution**: Convert to correct type
```python
# Correct:
server_count = "5"
total = int(server_count) + 10
# Or:
server_count = 5
total = server_count + 10
```

**Common Causes**:
- String instead of number
- Number instead of string
- None value where value expected

**4. ValueError: Invalid Value**

**Problem**: Value is wrong type or format
```python
# Wrong:
port = int("abc")

# Error: ValueError: invalid literal for int() with base 10: 'abc'
```

**Solution**: Validate before converting
```python
# Correct:
port_string = "abc"
try:
    port = int(port_string)
except ValueError:
    print(f"'{port_string}' is not a valid number")
    port = None
```

**5. IndexError: List Index Out of Range**

**Problem**: Accessing non-existent list item
```python
# Wrong:
servers = ["web-01", "web-02"]
print(servers[5])

# Error: IndexError: list index out of range
```

**Solution**: Check length first
```python
# Correct:
servers = ["web-01", "web-02"]
if len(servers) > 5:
    print(servers[5])
else:
    print("Index 5 doesn't exist")
```

**6. KeyError: Dictionary Key Not Found**

**Problem**: Accessing non-existent dictionary key
```python
# Wrong:
server = {"name": "web-01"}
print(server["ip"])

# Error: KeyError: 'ip'
```

**Solution**: Use .get() method
```python
# Correct:
server = {"name": "web-01"}
ip = server.get("ip", "Not set")  # Returns "Not set" if key missing
print(ip)
```

**7. FileNotFoundError: File Not Found**

**Problem**: Trying to open non-existent file
```python
# Wrong:
with open("nonexistent.txt", "r") as file:
    content = file.read()

# Error: FileNotFoundError: [Errno 2] No such file or directory: 'nonexistent.txt'
```

**Solution**: Check if file exists first
```python
# Correct:
import os
filename = "data.txt"
if os.path.exists(filename):
    with open(filename, "r") as file:
        content = file.read()
else:
    print(f"File '{filename}' not found")
```

**8. PermissionError: Permission Denied**

**Problem**: No permission to access file/directory
```python
# Wrong:
with open("/root/secret.txt", "r") as file:
    content = file.read()

# Error: PermissionError: [Errno 13] Permission denied: '/root/secret.txt'
```

**Solution**: Check permissions or use correct path
```python
# Correct:
import os
filename = "/root/secret.txt"
if os.access(filename, os.R_OK):
    with open(filename, "r") as file:
        content = file.read()
else:
    print("No read permission")
```

### Debugging Techniques

**1. Print Debugging** (Simple but Effective)

```python
# Add print statements to see what's happening
def check_server(server_name):
    print(f"DEBUG: Checking server: {server_name}")  # Debug line
    status = get_status(server_name)
    print(f"DEBUG: Status is: {status}")  # Debug line
    return status

# Remove debug lines when done
```

**2. Using pdb (Python Debugger)**

```python
import pdb

def process_servers(servers):
    pdb.set_trace()  # Execution stops here
    for server in servers:
        status = check_server(server)
        print(f"{server}: {status}")

# When execution stops:
# - Type variable names to see values
# - Type 'n' for next line
# - Type 'c' to continue
# - Type 'q' to quit
```

**3. Logging Instead of Print**

```python
import logging

# Configure logging
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

def check_server(server_name):
    logging.debug(f"Checking server: {server_name}")
    status = get_status(server_name)
    logging.info(f"Server {server_name} status: {status}")
    return status
```

### Common IT-Specific Issues

**Issue 1: Module Not Found**

**Problem**: Import fails
```python
import requests
# ModuleNotFoundError: No module named 'requests'
```

**Solution**: Install missing module
```bash
pip install requests
# or
pip3 install requests
```

**Issue 2: Connection Timeout**

**Problem**: Network operation times out
```python
import requests
response = requests.get("http://slow-server.com", timeout=5)
# requests.exceptions.Timeout
```

**Solution**: Increase timeout or handle error
```python
import requests
try:
    response = requests.get("http://server.com", timeout=30)
except requests.exceptions.Timeout:
    print("Connection timed out")
```

**Issue 3: Encoding Issues**

**Problem**: Special characters display incorrectly
```python
with open("data.txt", "r") as file:
    content = file.read()
# UnicodeDecodeError: 'utf-8' codec can't decode byte...
```

**Solution**: Specify encoding
```python
with open("data.txt", "r", encoding="utf-8") as file:
    content = file.read()
# Or try other encodings: latin-1, cp1252
```

### Troubleshooting Checklist

**When Code Doesn't Work**:

1. ✅ **Read the Error Message**
   - Error type tells you what went wrong
   - Line number shows where it happened
   - Error message explains the problem

2. ✅ **Check Your Code**
   - Look at the line mentioned in error
   - Check for typos
   - Verify indentation
   - Check parentheses/brackets are closed

3. ✅ **Check Variable Values**
   - Print variables to see their values
   - Verify types are correct
   - Check if variables are defined

4. ✅ **Test in Small Pieces**
   - Run code line by line
   - Test functions individually
   - Isolate the problem

5. ✅ **Search for Solutions**
   - Copy error message to Google
   - Check Stack Overflow
   - Read Python documentation

6. ✅ **Ask for Help**
   - Describe what you're trying to do
   - Include the full error message
   - Show the relevant code

### Section Summary

- ✅ Common error types and how to fix them
- ✅ Debugging techniques (print, pdb, logging)
- ✅ IT-specific troubleshooting
- ✅ Systematic troubleshooting approach

**Key Takeaways**:
- Read error messages carefully
- Check code line by line
- Test in small pieces
- Use debugging tools
- Don't panic - errors are learning opportunities!

---

<a name="section-19-function-reference"></a>
## Complete Function Reference

### Built-in Functions (Most Used in IT)

**Type Conversion**:
- `int(x)` - Convert to integer
- `float(x)` - Convert to float
- `str(x)` - Convert to string
- `bool(x)` - Convert to boolean
- `list(x)` - Convert to list
- `dict(x)` - Convert to dictionary

**Math Functions**:
- `abs(x)` - Absolute value
- `round(x, n)` - Round to n decimal places
- `min(iterable)` - Minimum value
- `max(iterable)` - Maximum value
- `sum(iterable)` - Sum of values
- `pow(x, y)` - x to the power of y

**String Functions**:
- `len(s)` - Length of string
- `str.upper()` - Convert to uppercase
- `str.lower()` - Convert to lowercase
- `str.strip()` - Remove whitespace
- `str.split()` - Split into list
- `str.join()` - Join list into string

**List Functions**:
- `len(list)` - Length of list
- `list.append(x)` - Add item to end
- `list.insert(i, x)` - Insert at index
- `list.remove(x)` - Remove first occurrence
- `list.pop(i)` - Remove and return item
- `list.sort()` - Sort in place
- `list.reverse()` - Reverse in place

**Dictionary Functions**:
- `dict.get(key, default)` - Get value with default
- `dict.keys()` - Get all keys
- `dict.values()` - Get all values
- `dict.items()` - Get key-value pairs
- `dict.update(other)` - Update with another dict

**File Functions**:
- `open(file, mode)` - Open file
- `file.read()` - Read entire file
- `file.readline()` - Read one line
- `file.readlines()` - Read all lines
- `file.write(str)` - Write string
- `file.writelines(list)` - Write multiple lines

**Other Useful Functions**:
- `range(start, stop, step)` - Generate number sequence
- `enumerate(iterable)` - Add index to items
- `zip(iter1, iter2)` - Combine iterables
- `sorted(iterable)` - Return sorted list
- `reversed(iterable)` - Return reversed iterator
- `any(iterable)` - True if any item is True
- `all(iterable)` - True if all items are True

---

## Conclusion

This comprehensive Python guide for IT professionals covers everything from basics to advanced topics, with a focus on practical IT applications. Remember:

1. **Practice Regularly**: Code every day, even if just 15 minutes
2. **Build Projects**: Apply what you learn to real IT tasks
3. **Read Code**: Study other people's code to learn
4. **Don't Give Up**: Every programmer makes mistakes - it's how you learn!
5. **Ask Questions**: The Python community is helpful and welcoming

**Next Steps**:
- Build automation scripts for your IT tasks
- Contribute to open-source Python projects
- Learn Python libraries: requests, paramiko, psutil
- Practice with coding challenges
- Join Python communities online

**Remember**: Programming is a skill that improves with practice. Start small, build gradually, and don't be afraid to experiment. Good luck on your Python journey! 🐍✨
