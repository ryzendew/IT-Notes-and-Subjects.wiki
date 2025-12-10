# The Complete Python Guide for IT Professionals - ADHD-Friendly Edition

> **Note for ADHD Learners**: This guide is designed with you in mind. Each section is 2-3 hours long with extensive examples, clear explanations, and practical IT applications. Take breaks between sections, practice as you go, and don't worry about memorizing everything at once. Understanding comes through practice!

---

## 📚 Table of Contents

### **Part 1: Foundations (Beginner Level - 6-9 hours)**
1. [Introduction to Python and IT](#section-1-introduction-to-python-and-it)
2. [Setting Up Your Python Environment](#section-2-setting-up-your-python-environment)
3. [Variables, Data Types, and Basic Operations](#section-3-variables-data-types-and-basic-operations)
4. [Conditional Statements - Complete Beginner's Guide](#section-4-conditional-statements-complete-guide) ⚠️ **CRITICAL - READ THIS FIRST!**
5. [Algebra Basics in Python - Beginner Level](#section-5-algebra-basics-in-python---beginner-level)
6. [Control Flow: Making Decisions (Loops)](#section-6-control-flow-making-decisions)
7. [Functions: Reusable Code Blocks](#section-7-functions-reusable-code-blocks)

### **Part 2: Intermediate Concepts (6-9 hours)**
7. [Data Structures: Lists, Tuples, Dictionaries, Sets](#section-7-data-structures-lists-tuples-dictionaries-sets)
8. [Algebra in Python - Intermediate Level](#section-8-algebra-in-python---intermediate-level)
9. [File Handling and Data Management](#section-9-file-handling-and-data-management)
10. [Error Handling and Debugging](#section-10-error-handling-and-debugging)
11. [Modules, Packages, and Code Organization](#section-11-modules-packages-and-code-organization)
12. [Object-Oriented Programming (OOP)](#section-12-object-oriented-programming-oop)

### **Part 3: Advanced Topics (30-42 hours)**
13. [Algebra in Python - Advanced Level](#section-13-algebra-in-python---advanced-level)
14. [Advanced Python Features](#section-14-advanced-features)
15. [Python for IT: Networking, System Administration, Automation](#section-15-it-applications)
16. [Working with APIs and Web Services](#section-16-apis)
17. [Database Operations with Python](#section-17-databases)
18. [Security and Best Practices](#section-18-security)
22. [Asynchronous Programming](#section-22-async)
23. [Testing and Quality Assurance](#section-23-testing)
24. [Performance Optimization](#section-24-performance)
25. [Advanced Data Structures and Algorithms](#section-25-data-structures)
26. [Regular Expressions](#section-26-regex)
27. [Working with Dates and Times](#section-27-datetime)
28. [Logging and Monitoring](#section-28-logging)
29. [Configuration Management](#section-29-config)
30. [Package Management and Distribution](#section-30-packages)
31. [Web Development Basics](#section-31-web)
32. [Data Processing and Analysis](#section-32-data)

### **Part 4: Reference, Troubleshooting, and Advanced Projects**
19. [Complete Function Reference](#section-19-function-reference)
20. [Troubleshooting Common Issues](#section-20-troubleshooting-common-issues)
21. [IT-Specific Python Projects](#section-21-it-specific-python-projects)
33. [Cloud Integration](#section-33-cloud)
34. [DevOps Automation](#section-34-devops)
35. [Advanced IT Projects](#section-35-projects)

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

**Next**: We'll learn conditional statements - how to make decisions in your code! This is CRITICAL to understand before moving forward!

---

<a name="section-5-algebra-basics-in-python---beginner-level"></a>
## Section 5: Algebra Basics in Python - Beginner Level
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

**Next**: We'll learn conditional statements - how to make decisions in your code! This is CRITICAL to understand before moving forward!

---

<a name="section-4-conditional-statements-complete-guide"></a>
## Section 4: Conditional Statements - Complete Beginner's Guide
**Estimated Time: 3-4 hours**

> **⚠️ CRITICAL SECTION**: This section explains HOW conditional statements work in complete detail. Understanding this is essential before learning anything else in Python. Take your time, read every example, and practice each concept!

### Why Conditional Statements Are Essential

**Think of it this way**: Without conditional statements, Python can only do things in a straight line, like a robot that does the same thing every time. But in IT, we need our programs to:
- **Check** if a server is online before trying to connect
- **Decide** what to do based on different situations
- **Respond** differently to different inputs
- **Handle** errors and edge cases

**Real-World IT Analogy**: 
Imagine you're a security guard at a data center:
- **IF** someone has a valid ID badge → let them in
- **ELSE IF** they're a visitor → check them in at the front desk
- **ELSE** → deny access and alert security

This is exactly what conditional statements do in code!

### What is a Conditional Statement? (Complete Explanation)

A conditional statement is code that says: **"IF something is true, THEN do this, OTHERWISE do that."**

**The Simplest Form**:
```python
if condition:
    do_something()
```

**Breaking it down word by word**:
1. **`if`** - This is a Python keyword that means "check if"
2. **`condition`** - This is something that can be True or False
3. **`:`** - The colon tells Python "here comes the code to run IF the condition is True"
4. **`do_something()`** - This is the code that runs ONLY if the condition is True

**Visual Representation**:
```
Start
  ↓
Is condition True?
  ↓           ↓
 YES         NO
  ↓           ↓
Do this    Skip this
  ↓           ↓
  └─────→ Continue
```

### Understanding True and False (Boolean Values)

Before we can use conditionals, you MUST understand True and False.

**In Python**:
- `True` means "yes" or "correct" or "this is happening"
- `False` means "no" or "incorrect" or "this is not happening"

**Examples**:
```python
# These are all True
server_online = True
user_authenticated = True
file_exists = True

# These are all False
server_online = False
user_authenticated = False
file_exists = False
```

**Important**: In Python, `True` and `False` must be capitalized exactly like that!

### How Python Evaluates Conditions

Python looks at a condition and asks: "Is this True or False?"

**Example 1: Simple Comparison**
```python
cpu_usage = 85

# Python evaluates: is 85 > 80?
# Answer: YES, so this is True
if cpu_usage > 80:
    print("CPU is high!")
```

**Step-by-Step What Happens**:
1. Python sees `if cpu_usage > 80:`
2. Python looks at `cpu_usage` - it's 85
3. Python asks: "Is 85 > 80?" 
4. Answer: YES (True)
5. Since it's True, Python runs the code inside (the print statement)
6. Output: "CPU is high!"

**Example 2: When Condition is False**
```python
cpu_usage = 50

# Python evaluates: is 50 > 80?
# Answer: NO, so this is False
if cpu_usage > 80:
    print("This won't print!")

# Since condition was False, Python skips the print
# Nothing happens - no output!
```

**Step-by-Step What Happens**:
1. Python sees `if cpu_usage > 80:`
2. Python looks at `cpu_usage` - it's 50
3. Python asks: "Is 50 > 80?"
4. Answer: NO (False)
5. Since it's False, Python SKIPS the code inside
6. No output - the program continues to the next line

### The if Statement - Complete Breakdown

**Basic Structure**:
```python
if condition:
    # Code here runs ONLY if condition is True
    action1()
    action2()
    action3()
# Code here always runs (outside the if)
always_runs()
```

**Key Rules**:
1. **Colon (`:`) is REQUIRED** after the condition
2. **Indentation is REQUIRED** - Python uses spaces/tabs to know what's "inside" the if
3. **All indented code** runs if condition is True
4. **Code at same level as `if`** always runs (not inside the if)

**Example 1: Simple if Statement**
```python
server_status = "online"

if server_status == "online":
    print("Server is running!")
    print("All systems operational")
    print("Ready to accept connections")

print("This always prints, regardless of server status")
```

**What Happens**:
- Line 1: `server_status` is set to "online"
- Line 3: Python checks: is "online" == "online"? YES (True)
- Lines 4-6: These run because condition is True
- Line 8: This ALWAYS runs (it's not indented, so it's outside the if)

**Output**:
```
Server is running!
All systems operational
Ready to accept connections
This always prints, regardless of server status
```

**Example 2: When Condition is False**
```python
server_status = "offline"

if server_status == "online":
    print("Server is running!")
    print("All systems operational")

print("This always prints")
```

**What Happens**:
- Line 1: `server_status` is set to "offline"
- Line 3: Python checks: is "offline" == "online"? NO (False)
- Lines 4-5: These are SKIPPED because condition is False
- Line 7: This ALWAYS runs

**Output**:
```
This always prints
```

### Indentation - CRITICAL to Understand!

**Indentation means using spaces or tabs at the beginning of a line.**

**Correct Indentation**:
```python
if condition:
    print("This is inside the if")  # 4 spaces
    print("This is also inside")    # 4 spaces
print("This is outside")             # No spaces - not inside if
```

**Wrong Indentation (Will Cause Error!)**:
```python
if condition:
print("This will ERROR!")  # Missing indentation!
```

**Python's Indentation Rules**:
1. After a colon (`:`), the next line MUST be indented
2. All code that should run "inside" the if must have the SAME indentation
3. Python doesn't care if you use spaces or tabs, but you must be consistent
4. Most Python code uses 4 spaces (this is the standard)

**Visual Example**:
```python
# Level 0 (no indentation)
if server_online:              # Level 0
    # Level 1 (4 spaces) - INSIDE the if
    print("Server is up")       # Level 1
    if database_connected:      # Level 1 - inside first if
        # Level 2 (8 spaces) - INSIDE nested if
        print("DB connected")  # Level 2
    print("Still in first if") # Level 1 - back to first if
# Level 0 (no indentation) - OUTSIDE all ifs
print("Outside everything")     # Level 0
```

### Comparison Operators - How to Compare Things

To make conditions, you need to compare values. Here are ALL the comparison operators:

#### 1. Equal To (`==`)

**Checks if two values are the same**

```python
# Example 1: Numbers
cpu_usage = 85
if cpu_usage == 85:
    print("CPU is exactly 85%")

# Example 2: Strings
server_name = "web-01"
if server_name == "web-01":
    print("This is web server 01")

# Example 3: What happens when NOT equal
server_name = "web-02"
if server_name == "web-01":
    print("This won't print")  # Won't run because "web-02" != "web-01"
```

**Important**: 
- Use `==` (double equals) to compare
- `=` (single equals) is for assigning values, NOT comparing!

**Common Mistake**:
```python
# WRONG - this assigns, doesn't compare!
if server_status = "online":  # ERROR!
    print("Server online")

# CORRECT - this compares
if server_status == "online":  # Correct!
    print("Server online")
```

#### 2. Not Equal To (`!=`)

**Checks if two values are DIFFERENT**

```python
# Example 1
server_status = "offline"
if server_status != "online":  # "offline" is NOT equal to "online"
    print("Server is not online!")

# Example 2
user_role = "guest"
if user_role != "admin":
    print("You don't have admin access")
```

**Step-by-Step Example**:
```python
cpu_usage = 50

# Python asks: Is 50 != 80? (Is 50 different from 80?)
# Answer: YES, they're different, so this is True
if cpu_usage != 80:
    print("CPU is not 80%")
```

#### 3. Greater Than (`>`)

**Checks if first value is LARGER than second**

```python
# Example 1
cpu_usage = 85
if cpu_usage > 80:  # Is 85 greater than 80? YES
    print("CPU usage is high!")

# Example 2
disk_space = 95
if disk_space > 90:  # Is 95 greater than 90? YES
    print("WARNING: Disk space critical!")

# Example 3: When False
cpu_usage = 50
if cpu_usage > 80:  # Is 50 greater than 80? NO
    print("This won't print")
```

**Visual Help**:
```
Number line:  ... 70 --- 80 --- 85 --- 90 --- 100 ...
                              ↑
                        cpu_usage = 85
                        
Is 85 > 80? YES (85 is to the right of 80)
```

#### 4. Less Than (`<`)

**Checks if first value is SMALLER than second**

```python
# Example 1
response_time = 50  # milliseconds
if response_time < 100:  # Is 50 less than 100? YES
    print("Response is fast!")

# Example 2
user_count = 500
if user_count < 1000:  # Is 500 less than 1000? YES
    print("Below capacity limit")

# Example 3: When False
response_time = 150
if response_time < 100:  # Is 150 less than 100? NO
    print("This won't print")
```

#### 5. Greater Than or Equal To (`>=`)

**Checks if first value is LARGER OR EQUAL to second**

```python
# Example 1: Greater than
cpu_usage = 85
if cpu_usage >= 80:  # Is 85 >= 80? YES (85 is greater)
    print("CPU is at or above 80%")

# Example 2: Equal to
cpu_usage = 80
if cpu_usage >= 80:  # Is 80 >= 80? YES (they're equal)
    print("CPU is exactly 80%")

# Example 3: Less than (False)
cpu_usage = 75
if cpu_usage >= 80:  # Is 75 >= 80? NO
    print("This won't print")
```

**Key Point**: `>=` means "greater than OR equal to" - either one makes it True!

#### 6. Less Than or Equal To (`<=`)

**Checks if first value is SMALLER OR EQUAL to second**

```python
# Example 1: Less than
disk_usage = 60
if disk_usage <= 80:  # Is 60 <= 80? YES (60 is less)
    print("Disk space is sufficient")

# Example 2: Equal to
disk_usage = 80
if disk_usage <= 80:  # Is 80 <= 80? YES (they're equal)
    print("Disk at 80% threshold")

# Example 3: Greater than (False)
disk_usage = 85
if disk_usage <= 80:  # Is 85 <= 80? NO
    print("This won't print")
```

### Complete Comparison Examples with Step-by-Step

**Example 1: Server Status Check**
```python
server_status = "online"

# Step 1: Python sees the if statement
# Step 2: Python looks at server_status - it's "online"
# Step 3: Python asks: Is "online" == "online"?
# Step 4: Answer: YES (True)
# Step 5: Python runs the code inside
if server_status == "online":
    print("✓ Server is operational")
    print("  All services running")
    print("  Ready for traffic")

# This always runs (outside the if)
print("Status check complete")
```

**Output**:
```
✓ Server is operational
  All services running
  Ready for traffic
Status check complete
```

**Example 2: CPU Usage Alert**
```python
cpu_usage = 92

# Step 1: Python evaluates: is 92 > 90?
# Step 2: Answer: YES (True)
# Step 3: Python runs the code inside
if cpu_usage > 90:
    print("🚨 CRITICAL ALERT!")
    print(f"CPU usage is {cpu_usage}%")
    print("Immediate action required!")

print("Monitoring continues...")
```

**Output**:
```
🚨 CRITICAL ALERT!
CPU usage is 92%
Immediate action required!
Monitoring continues...
```

**Example 3: When Condition is False**
```python
cpu_usage = 45

# Step 1: Python evaluates: is 45 > 90?
# Step 2: Answer: NO (False)
# Step 3: Python SKIPS the code inside
if cpu_usage > 90:
    print("This won't print")
    print("This also won't print")

# This always runs
print("CPU usage is normal")
print("No action needed")
```

**Output**:
```
CPU usage is normal
No action needed
```

### The if-else Statement - Two Choices

**Structure**:
```python
if condition:
    # Code here if condition is True
    do_this()
else:
    # Code here if condition is False
    do_that()
```

**How It Works**:
1. Python checks the `if` condition
2. **IF True**: Run code in `if` block, skip `else` block
3. **IF False**: Skip `if` block, run code in `else` block
4. One of them ALWAYS runs (never both, never neither)

**Visual Flow**:
```
Start
  ↓
Check condition
  ↓           ↓
True        False
  ↓           ↓
Do this    Do that
  ↓           ↓
  └─────→ Continue
```

**Example 1: Server Online/Offline**
```python
server_status = "online"

# Step 1: Check if server_status == "online"
# Step 2: It IS "online", so this is True
# Step 3: Run the if block, skip the else block
if server_status == "online":
    print("✓ Server is online")
    print("  All systems operational")
else:
    print("✗ Server is offline")
    print("  Connection failed")

print("Check complete")
```

**Output**:
```
✓ Server is online
  All systems operational
Check complete
```

**Now with offline status**:
```python
server_status = "offline"

# Step 1: Check if server_status == "online"
# Step 2: It's NOT "online" (it's "offline"), so this is False
# Step 3: Skip the if block, run the else block
if server_status == "online":
    print("✓ Server is online")
    print("  All systems operational")
else:
    print("✗ Server is offline")
    print("  Connection failed")

print("Check complete")
```

**Output**:
```
✗ Server is offline
  Connection failed
Check complete
```

**Example 2: CPU Usage Check**
```python
cpu_usage = 85

# Step 1: Check if cpu_usage > 80
# Step 2: 85 > 80 is True
# Step 3: Run if block
if cpu_usage > 80:
    print("⚠ WARNING: High CPU usage!")
    print(f"Current usage: {cpu_usage}%")
    print("Consider scaling up resources")
else:
    print("✓ CPU usage is normal")
    print(f"Current usage: {cpu_usage}%")
    print("No action needed")
```

**Output**:
```
⚠ WARNING: High CPU usage!
Current usage: 85%
Consider scaling up resources
```

**Example 3: User Authentication**
```python
is_authenticated = False

# Step 1: Check if is_authenticated is True
# Step 2: It's False
# Step 3: Run else block
if is_authenticated:
    print("✓ Access granted")
    print("Welcome to the system")
    print("Loading dashboard...")
else:
    print("✗ Access denied")
    print("Please log in first")
    print("Redirecting to login page...")
```

**Output**:
```
✗ Access denied
Please log in first
Redirecting to login page...
```

### The if-elif-else Statement - Multiple Choices

**Structure**:
```python
if condition1:
    # Code if condition1 is True
    do_this()
elif condition2:
    # Code if condition1 is False BUT condition2 is True
    do_that()
elif condition3:
    # Code if condition1 and condition2 are False BUT condition3 is True
    do_other()
else:
    # Code if ALL conditions above are False
    do_default()
```

**How It Works**:
1. Python checks `condition1`
2. **IF True**: Run `if` block, skip everything else
3. **IF False**: Check `condition2`
4. **IF condition2 True**: Run `elif` block, skip rest
5. **IF condition2 False**: Check `condition3`
6. Continue until one is True, or reach `else`
7. **Only ONE block runs** (the first one that's True)

**Visual Flow**:
```
Start
  ↓
Check condition1
  ↓           ↓
True        False
  ↓           ↓
Do this    Check condition2
              ↓           ↓
            True        False
              ↓           ↓
            Do that    Check condition3
                          ↓           ↓
                        True        False
                          ↓           ↓
                        Do other   Do default
                          ↓           ↓
                          └─────→ Continue
```

**Example 1: CPU Usage Levels**
```python
cpu_usage = 75

# Step 1: Check if cpu_usage > 90
# Step 2: 75 > 90? NO (False)
# Step 3: Move to next condition
# Step 4: Check if cpu_usage > 70
# Step 5: 75 > 70? YES (True)
# Step 6: Run this elif block, skip rest
if cpu_usage > 90:
    print("🚨 CRITICAL: CPU usage very high!")
    print("Immediate action required")
elif cpu_usage > 70:
    print("⚠ WARNING: CPU usage is high")
    print("Monitor closely")
elif cpu_usage > 50:
    print("ℹ NOTICE: CPU usage is moderate")
    print("Normal operation")
else:
    print("✓ CPU usage is normal")
    print("All good")
```

**Output**:
```
⚠ WARNING: CPU usage is high
Monitor closely
```

**Example 2: Server Status Levels**
```python
server_status = "degraded"

# Step 1: Check if "degraded" == "online"? NO
# Step 2: Check if "degraded" == "degraded"? YES
# Step 3: Run this elif block
if server_status == "online":
    print("✓ Server fully operational")
    print("  All services running normally")
    print("  Response time: Excellent")
elif server_status == "degraded":
    print("⚠ Server running with reduced performance")
    print("  Some services may be slow")
    print("  Response time: Degraded")
elif server_status == "offline":
    print("✗ Server is completely offline")
    print("  No services available")
    print("  Connection failed")
else:
    print("? Unknown server status")
    print("  Status unclear - investigate")
```

**Output**:
```
⚠ Server running with reduced performance
  Some services may be slow
  Response time: Degraded
```

**Example 3: User Access Levels**
```python
user_role = "admin"

# Step 1: Check if "admin" == "admin"? YES
# Step 2: Run this if block, skip everything else
if user_role == "admin":
    print("🔑 Admin Access")
    print("  Full system access granted")
    print("  Can modify all settings")
    print("  Can manage users")
elif user_role == "moderator":
    print("👤 Moderator Access")
    print("  Can manage content")
    print("  Can view reports")
    print("  Cannot modify system settings")
elif user_role == "user":
    print("👤 User Access")
    print("  Standard user permissions")
    print("  Can access basic features")
else:
    print("❌ No Access")
    print("  Invalid user role")
    print("  Access denied")
```

**Output**:
```
🔑 Admin Access
  Full system access granted
  Can modify all settings
  Can manage users
```

### Nested if Statements - if Inside if

**Structure**:
```python
if outer_condition:
    # Code here runs if outer_condition is True
    do_something()
    
    if inner_condition:
        # Code here runs if BOTH conditions are True
        do_more()
    else:
        # Code here runs if outer is True BUT inner is False
        do_other()
else:
    # Code here runs if outer_condition is False
    do_else()
```

**How It Works**:
1. Check outer condition first
2. **IF True**: Go inside, then check inner condition
3. **IF inner True**: Run inner if block
4. **IF inner False**: Run inner else block
5. **IF outer False**: Skip everything inside, run outer else

**Example 1: Server and Database Check**
```python
server_online = True
database_connected = True

# Step 1: Check outer condition: is server_online True?
# Step 2: YES, it's True
# Step 3: Go inside the if block
# Step 4: Check inner condition: is database_connected True?
# Step 5: YES, it's True
# Step 6: Run the inner if block
if server_online:
    print("✓ Server is online")
    
    if database_connected:
        print("  ✓ Database is connected")
        print("  ✓ All systems ready")
        print("  ✓ Application fully operational")
    else:
        print("  ✗ Database is disconnected")
        print("  ⚠ Server online but database unavailable")
else:
    print("✗ Server is offline")
    print("Cannot check database status")
```

**Output**:
```
✓ Server is online
  ✓ Database is connected
  ✓ All systems ready
  ✓ Application fully operational
```

**Example 2: User Authentication and Permissions**
```python
is_authenticated = True
is_admin = False

# Step 1: Check if is_authenticated is True? YES
# Step 2: Go inside
# Step 3: Check if is_admin is True? NO
# Step 4: Run the inner else block
if is_authenticated:
    print("✓ User is authenticated")
    print("  Access granted")
    
    if is_admin:
        print("  🔑 Admin privileges enabled")
        print("  Can access admin panel")
        print("  Can modify system settings")
    else:
        print("  👤 Standard user privileges")
        print("  Can access user features")
        print("  Cannot access admin panel")
else:
    print("✗ User not authenticated")
    print("  Access denied")
    print("  Please log in")
```

**Output**:
```
✓ User is authenticated
  Access granted
  👤 Standard user privileges
  Can access user features
  Cannot access admin panel
```

**Example 3: Resource Monitoring**
```python
cpu_usage = 85
memory_usage = 75

# Step 1: Check if cpu_usage > 80? YES (85 > 80)
# Step 2: Go inside
# Step 3: Check if memory_usage > 80? NO (75 is not > 80)
# Step 4: Run the inner else block
if cpu_usage > 80:
    print("⚠ CPU usage is high")
    
    if memory_usage > 80:
        print("  🚨 CRITICAL: Both CPU and memory high!")
        print("  System under heavy load")
        print("  Immediate scaling required")
    else:
        print("  ℹ Memory usage is acceptable")
        print("  CPU is the bottleneck")
        print("  Consider CPU optimization")
else:
    print("✓ CPU usage is normal")
```

**Output**:
```
⚠ CPU usage is high
  ℹ Memory usage is acceptable
  CPU is the bottleneck
  Consider CPU optimization
```

### Logical Operators - Combining Conditions

Sometimes you need to check MULTIPLE conditions at once. That's where logical operators come in.

#### The `and` Operator - Both Must Be True

**Structure**: `condition1 and condition2`

**How It Works**:
- **BOTH** conditions must be True for the whole thing to be True
- If **either** is False, the whole thing is False

**Truth Table**:
```
Condition1 | Condition2 | Result
-----------|-----------|-------
True       | True      | True
True       | False     | False
False      | True      | False
False      | False     | False
```

**Example 1: Both Conditions True**
```python
server_online = True
database_connected = True

# Step 1: Check server_online - it's True
# Step 2: Check database_connected - it's True
# Step 3: Both are True, so the whole condition is True
# Step 4: Run the code inside
if server_online and database_connected:
    print("✓ All systems operational")
    print("  Server: Online")
    print("  Database: Connected")
    print("  Ready to serve requests")
```

**Output**:
```
✓ All systems operational
  Server: Online
  Database: Connected
  Ready to serve requests
```

**Example 2: One Condition False**
```python
server_online = True
database_connected = False

# Step 1: Check server_online - it's True
# Step 2: Check database_connected - it's False
# Step 3: Both are NOT True (one is False), so whole condition is False
# Step 4: Skip the code inside
if server_online and database_connected:
    print("This won't print")

print("System check complete")
```

**Output**:
```
System check complete
```

**Example 3: IT Resource Check**
```python
cpu_usage = 85
memory_usage = 90

# Step 1: Check cpu_usage > 80 - 85 > 80 is True
# Step 2: Check memory_usage > 80 - 90 > 80 is True
# Step 3: Both are True, so whole condition is True
if cpu_usage > 80 and memory_usage > 80:
    print("🚨 CRITICAL ALERT!")
    print("Both CPU and memory are high!")
    print("System resources critical")
    print("Immediate action required")
```

**Output**:
```
🚨 CRITICAL ALERT!
Both CPU and memory are high!
System resources critical
Immediate action required
```

#### The `or` Operator - At Least One Must Be True

**Structure**: `condition1 or condition2`

**How It Works**:
- **AT LEAST ONE** condition must be True for the whole thing to be True
- Only False if **BOTH** are False

**Truth Table**:
```
Condition1 | Condition2 | Result
-----------|-----------|-------
True       | True      | True
True       | False     | True
False      | True      | True
False      | False     | False
```

**Example 1: At Least One True**
```python
backup_location1_exists = False
backup_location2_exists = True

# Step 1: Check backup_location1_exists - it's False
# Step 2: Check backup_location2_exists - it's True
# Step 3: At least one is True, so whole condition is True
# Step 4: Run the code inside
if backup_location1_exists or backup_location2_exists:
    print("✓ At least one backup location is available")
    print("  Backup system operational")
```

**Output**:
```
✓ At least one backup location is available
  Backup system operational
```

**Example 2: Both False**
```python
server1_online = False
server2_online = False

# Step 1: Check server1_online - it's False
# Step 2: Check server2_online - it's False
# Step 3: Both are False, so whole condition is False
# Step 4: Skip the code inside
if server1_online or server2_online:
    print("This won't print")

print("No servers are online")
```

**Output**:
```
No servers are online
```

**Example 3: IT Server Check**
```python
web_server_online = False
api_server_online = True
db_server_online = False

# Step 1: Check web_server_online - False
# Step 2: Check api_server_online - True
# Step 3: At least one is True, so whole condition is True
if web_server_online or api_server_online or db_server_online:
    print("✓ At least one server is online")
    print("  Some services are available")
else:
    print("✗ All servers are offline")
    print("  Complete system outage")
```

**Output**:
```
✓ At least one server is online
  Some services are available
```

#### The `not` Operator - Reverse the Condition

**Structure**: `not condition`

**How It Works**:
- Reverses True to False
- Reverses False to True

**Truth Table**:
```
Condition | not Condition
----------|---------------
True      | False
False     | True
```

**Example 1: Reversing True**
```python
maintenance_mode = False

# Step 1: maintenance_mode is False
# Step 2: not False = True
# Step 3: Condition is True, so run the code
if not maintenance_mode:
    print("✓ System is in normal operation")
    print("  All features available")
```

**Output**:
```
✓ System is in normal operation
  All features available
```

**Example 2: Reversing False**
```python
maintenance_mode = True

# Step 1: maintenance_mode is True
# Step 2: not True = False
# Step 3: Condition is False, so skip the code
if not maintenance_mode:
    print("This won't print")

print("System is in maintenance mode")
```

**Output**:
```
System is in maintenance mode
```

**Example 3: IT Status Check**
```python
server_status = "offline"

# Step 1: Check if server_status == "offline" - YES, it's True
# Step 2: not True = False
# Step 3: Condition is False, so skip
if not server_status == "offline":
    print("Server is not offline")
else:
    print("Server is offline")
```

**Output**:
```
Server is offline
```

### Combining Logical Operators - Complex Conditions

You can combine `and`, `or`, and `not` to create complex conditions.

**Example 1: Using Parentheses for Clarity**
```python
cpu_usage = 85
memory_usage = 75
maintenance_mode = False

# Step 1: Check (cpu_usage > 80 and memory_usage > 80)
#   - cpu_usage > 80: 85 > 80 is True
#   - memory_usage > 80: 75 > 80 is False
#   - True and False = False
# Step 2: Check disk_usage > 90 - we don't have this variable, but let's say it's 60
#   - 60 > 90 is False
# Step 3: False or False = False
# Step 4: Skip the code

# Actually, let's fix this example:
disk_usage = 95

if (cpu_usage > 80 and memory_usage > 80) or disk_usage > 90:
    print("🚨 CRITICAL: System resources critical!")
```

**Breaking it down**:
- `(cpu_usage > 80 and memory_usage > 80)`: False (because memory is not > 80)
- `disk_usage > 90`: True (95 > 90)
- `False or True`: True
- So the condition is True!

**Output**:
```
🚨 CRITICAL: System resources critical!
```

**Example 2: Complex IT Condition**
```python
cpu_usage = 75
memory_usage = 85
maintenance_mode = False

# Step 1: Check (cpu_usage > 80 or memory_usage > 80)
#   - cpu_usage > 80: 75 > 80 is False
#   - memory_usage > 80: 85 > 80 is True
#   - False or True = True
# Step 2: Check not maintenance_mode
#   - maintenance_mode is False
#   - not False = True
# Step 3: True and True = True
# Step 4: Run the code
if (cpu_usage > 80 or memory_usage > 80) and not maintenance_mode:
    print("⚠ WARNING: High resource usage detected")
    print("  System is not in maintenance mode")
    print("  Alerting operations team")
```

**Output**:
```
⚠ WARNING: High resource usage detected
  System is not in maintenance mode
  Alerting operations team
```

### Complete Real-World IT Examples

**Example 1: Complete Server Monitoring Script**
```python
# server_monitor.py
# This script checks server status and resources

# Simulated server data
server_name = "web-01"
server_status = "online"
cpu_usage = 85
memory_usage = 75
disk_usage = 60
database_connected = True

print("=" * 60)
print(f"SERVER MONITOR: {server_name}")
print("=" * 60)

# Check server status
if server_status == "online":
    print("✓ Server Status: ONLINE")
    
    # Check database connection
    if database_connected:
        print("  ✓ Database: Connected")
    else:
        print("  ✗ Database: Disconnected")
        print("  ⚠ Server online but database unavailable")
    
    # Check CPU
    if cpu_usage > 90:
        print(f"  🚨 CPU: CRITICAL ({cpu_usage}%)")
    elif cpu_usage > 70:
        print(f"  ⚠ CPU: WARNING ({cpu_usage}%)")
    else:
        print(f"  ✓ CPU: Normal ({cpu_usage}%)")
    
    # Check Memory
    if memory_usage > 90:
        print(f"  🚨 Memory: CRITICAL ({memory_usage}%)")
    elif memory_usage > 70:
        print(f"  ⚠ Memory: WARNING ({memory_usage}%)")
    else:
        print(f"  ✓ Memory: Normal ({memory_usage}%)")
    
    # Check Disk
    if disk_usage > 90:
        print(f"  🚨 Disk: CRITICAL ({disk_usage}%)")
    elif disk_usage > 70:
        print(f"  ⚠ Disk: WARNING ({disk_usage}%)")
    else:
        print(f"  ✓ Disk: Normal ({disk_usage}%)")
    
    # Overall health check
    if (cpu_usage > 80 and memory_usage > 80) or disk_usage > 90:
        print("\n🚨 OVERALL: CRITICAL - Immediate action required!")
    elif cpu_usage > 80 or memory_usage > 80:
        print("\n⚠ OVERALL: WARNING - Monitor closely")
    else:
        print("\n✓ OVERALL: Healthy - All systems normal")
        
elif server_status == "degraded":
    print("⚠ Server Status: DEGRADED")
    print("  Running with reduced performance")
    print("  Some services may be slow")
    
elif server_status == "offline":
    print("✗ Server Status: OFFLINE")
    print("  Server is completely down")
    print("  No services available")
    print("  Immediate investigation required")
    
else:
    print("? Server Status: UNKNOWN")
    print("  Status unclear - investigate")

print("=" * 60)
print("Monitoring check complete")
```

**Output**:
```
============================================================
SERVER MONITOR: web-01
============================================================
✓ Server Status: ONLINE
  ✓ Database: Connected
  ⚠ CPU: WARNING (85%)
  ✓ Memory: Normal (75%)
  ✓ Disk: Normal (60%)

⚠ OVERALL: WARNING - Monitor closely
============================================================
Monitoring check complete
```

**Example 2: User Access Control System**
```python
# access_control.py
# Complete user access control system

# User information
username = "alice"
is_authenticated = True
user_role = "admin"
account_active = True
has_2fa = True

print("=" * 60)
print(f"ACCESS CONTROL CHECK: {username}")
print("=" * 60)

# First check: Is user authenticated?
if is_authenticated:
    print("✓ Authentication: Verified")
    
    # Second check: Is account active?
    if account_active:
        print("✓ Account Status: Active")
        
        # Third check: What's the user's role?
        if user_role == "admin":
            print("🔑 Role: Administrator")
            print("  ✓ Full system access granted")
            print("  ✓ Can modify all settings")
            print("  ✓ Can manage users")
            print("  ✓ Can access admin panel")
            
            # Admin-specific: 2FA check
            if has_2fa:
                print("  ✓ Two-factor authentication enabled")
                print("  ✓ Admin access fully authorized")
            else:
                print("  ⚠ Two-factor authentication required for admin")
                print("  ⚠ Limited admin access")
                
        elif user_role == "moderator":
            print("👤 Role: Moderator")
            print("  ✓ Can manage content")
            print("  ✓ Can view reports")
            print("  ✗ Cannot modify system settings")
            print("  ✗ Cannot access admin panel")
            
        elif user_role == "user":
            print("👤 Role: Standard User")
            print("  ✓ Can access basic features")
            print("  ✗ Cannot manage content")
            print("  ✗ Cannot view reports")
            print("  ✗ Cannot access admin panel")
            
        else:
            print("❌ Role: Invalid")
            print("  Access denied - unknown role")
    else:
        print("✗ Account Status: Inactive")
        print("  Access denied - account is disabled")
        print("  Contact administrator")
else:
    print("✗ Authentication: Failed")
    print("  Access denied - please log in")
    print("  Redirecting to login page...")

print("=" * 60)
```

**Output**:
```
============================================================
ACCESS CONTROL CHECK: alice
============================================================
✓ Authentication: Verified
✓ Account Status: Active
🔑 Role: Administrator
  ✓ Full system access granted
  ✓ Can modify all settings
  ✓ Can manage users
  ✓ Can access admin panel
  ✓ Two-factor authentication enabled
  ✓ Admin access fully authorized
============================================================
```

### Common Mistakes and How to Avoid Them

**Mistake 1: Using `=` instead of `==`**
```python
# WRONG - this assigns instead of comparing!
if server_status = "online":  # ERROR!
    print("Server online")

# CORRECT
if server_status == "online":
    print("Server online")
```

**Mistake 2: Missing Colon**
```python
# WRONG - missing colon
if server_status == "online"  # ERROR!
    print("Server online")

# CORRECT
if server_status == "online":  # Colon is required!
    print("Server online")
```

**Mistake 3: Wrong Indentation**
```python
# WRONG - no indentation
if server_status == "online":
print("Server online")  # ERROR!

# CORRECT
if server_status == "online":
    print("Server online")  # Must be indented!
```

**Mistake 4: Using `and` when you mean `or`**
```python
# WRONG - this requires BOTH to be True
if cpu_usage > 80 and memory_usage > 80:  # Both must be high
    print("High usage")

# CORRECT - if you want EITHER to trigger
if cpu_usage > 80 or memory_usage > 80:  # Either one triggers
    print("High usage")
```

**Mistake 5: Forgetting `else` when you need it**
```python
# This works, but might be confusing
if server_online:
    print("Server is online")
# What if server is offline? Nothing happens!

# BETTER - handle both cases
if server_online:
    print("Server is online")
else:
    print("Server is offline")
```

### Practice Exercises with Solutions

**Exercise 1: Simple Status Check**
```python
# Write code that checks if a server is online
# If online, print "Server is operational"
# If offline, print "Server is down"

server_status = "online"  # Try changing this to "offline"

# Your code here:
if server_status == "online":
    print("Server is operational")
else:
    print("Server is down")
```

**Exercise 2: CPU Usage Alert**
```python
# Write code that checks CPU usage
# If > 90, print "CRITICAL"
# If > 70, print "WARNING"
# Otherwise, print "Normal"

cpu_usage = 85  # Try different values: 95, 60, 75

# Your code here:
if cpu_usage > 90:
    print("CRITICAL")
elif cpu_usage > 70:
    print("WARNING")
else:
    print("Normal")
```

**Exercise 3: User Role Check**
```python
# Write code that checks user role
# If admin, print "Full access"
# If moderator, print "Content management access"
# If user, print "Standard access"
# Otherwise, print "No access"

user_role = "admin"  # Try: "moderator", "user", "guest"

# Your code here:
if user_role == "admin":
    print("Full access")
elif user_role == "moderator":
    print("Content management access")
elif user_role == "user":
    print("Standard access")
else:
    print("No access")
```

### Section Summary

**What You Learned**:
- ✅ What conditional statements are and why they're essential
- ✅ How Python evaluates conditions (True/False)
- ✅ The `if` statement - basic decision making
- ✅ The `if-else` statement - two choices
- ✅ The `if-elif-else` statement - multiple choices
- ✅ Nested if statements - conditions inside conditions
- ✅ Comparison operators: `==`, `!=`, `>`, `<`, `>=`, `<=`
- ✅ Logical operators: `and`, `or`, `not`
- ✅ How to combine conditions
- ✅ Indentation rules (CRITICAL!)
- ✅ Common mistakes and how to avoid them

**Key Concepts**:
- Conditions are evaluated as True or False
- Only ONE block runs in if-elif-else chains
- Indentation determines what code is "inside" the if
- `and` requires both conditions to be True
- `or` requires at least one condition to be True
- `not` reverses True/False

**Next**: Now that you understand conditionals, you're ready to learn about loops (Section 6) and then functions (Section 7)!

---

<a name="section-6-control-flow-making-decisions"></a>
## Section 6: Control Flow: Making Decisions (Loops)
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

<a name="section-7-functions-reusable-code-blocks"></a>
## Section 7: Functions: Reusable Code Blocks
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

### The `nonlocal` Keyword - Modifying Variables in Outer (But Not Global) Scope

**What is `nonlocal`?**

`nonlocal` is used when you have a function inside another function, and you want to modify a variable from the outer function (but it's not a global variable).

**The Problem Without `nonlocal`**:

```python
def outer_function():
    count = 0  # Variable in outer function
    
    def inner_function():
        count = count + 1  # ERROR! Python thinks count is local
        return count
    
    return inner_function()

# This will cause an error!
# UnboundLocalError: local variable 'count' referenced before assignment
```

**Why This Happens**:
- Python sees `count = count + 1` inside `inner_function()`
- Python thinks: "Oh, you're assigning to `count`, so it must be a local variable"
- But then it tries to read `count` on the right side before it's been assigned
- ERROR!

**The Solution: Use `nonlocal`**:

```python
def outer_function():
    count = 0  # Variable in outer function (not global)
    
    def inner_function():
        nonlocal count  # Tell Python: "count is from the outer function"
        count = count + 1  # Now this works!
        return count
    
    result = inner_function()
    print(f"Count is now: {count}")  # Count is now: 1
    return result

outer_function()
```

**Step-by-Step Explanation**:

**Example 1: Counter Function**
```python
def create_counter():
    """Create a counter that remembers its value"""
    count = 0  # This is in the outer function's scope
    
    def increment():
        nonlocal count  # "I want to modify count from outer function"
        count = count + 1
        return count
    
    def get_count():
        return count  # Can read without nonlocal
    
    def reset():
        nonlocal count  # Need nonlocal to modify
        count = 0
    
    # Return functions that can access and modify count
    return increment, get_count, reset

# Create a counter
increment, get_count, reset = create_counter()

# Use the counter
print(get_count())    # 0
increment()            # count becomes 1
increment()            # count becomes 2
print(get_count())    # 2
reset()                # count becomes 0
print(get_count())    # 0
```

**Example 2: IT Server Status Tracker**
```python
def create_server_monitor():
    """Create a server monitor that tracks status changes"""
    status_count = {"online": 0, "offline": 0, "degraded": 0}
    
    def update_status(new_status):
        nonlocal status_count  # Modify the outer function's variable
        if new_status in status_count:
            status_count[new_status] += 1
            print(f"Status updated: {new_status}")
            print(f"Counts: {status_count}")
        else:
            print(f"Unknown status: {new_status}")
    
    def get_statistics():
        return status_count.copy()  # Return a copy
    
    def reset_statistics():
        nonlocal status_count
        status_count = {"online": 0, "offline": 0, "degraded": 0}
        print("Statistics reset")
    
    return update_status, get_statistics, reset_statistics

# Create monitor
update, get_stats, reset = create_server_monitor()

# Track status changes
update("online")      # Status updated: online
update("online")      # Status updated: online
update("offline")     # Status updated: offline
update("degraded")    # Status updated: degraded

print("\nFinal Statistics:")
print(get_stats())    # {'online': 2, 'offline': 1, 'degraded': 1}

reset()                # Statistics reset
print(get_stats())    # {'online': 0, 'offline': 0, 'degraded': 0}
```

**Example 3: Nested Functions - Three Levels**
```python
def level_one():
    level_one_var = "Level 1"
    
    def level_two():
        level_two_var = "Level 2"
        
        def level_three():
            nonlocal level_two_var  # Modify level_two's variable
            level_two_var = "Modified in Level 3"
            print(f"Level 3 sees: {level_two_var}")
        
        level_three()
        print(f"Level 2 sees: {level_two_var}")  # Modified!
    
    level_two()

level_one()
```

**Output**:
```
Level 3 sees: Modified in Level 3
Level 2 sees: Modified in Level 3
```

**Key Differences: `global` vs `nonlocal`**:

```python
# Global variable (module level)
global_var = "I'm global"

def outer():
    outer_var = "I'm in outer function"
    
    def inner():
        global global_var        # Refers to module-level variable
        nonlocal outer_var       # Refers to outer function's variable
        
        global_var = "Modified global"
        outer_var = "Modified outer"
    
    inner()
    print(outer_var)  # "Modified outer"

outer()
print(global_var)    # "Modified global"
```

**When to Use `nonlocal`**:
- When you have nested functions (function inside function)
- When the inner function needs to MODIFY (not just read) a variable from the outer function
- When that variable is NOT a global variable

**When NOT to Use `nonlocal`**:
- If you only need to READ the variable (no `nonlocal` needed)
- If the variable is global (use `global` instead)
- If you're not modifying the variable (just reading)

### The `pass` Statement - The "Do Nothing" Placeholder

**What is `pass`?**

`pass` is a statement that does absolutely nothing. It's a placeholder that tells Python: "I know this block needs code, but I'll add it later."

**Why Do We Need `pass`?**

In Python, you can't have empty code blocks. Python requires SOMETHING after a colon (`:`).

**Example 1: Empty Function (Without `pass` - ERROR!)**
```python
def check_server():
    # This will cause an error!
    # SyntaxError: expected an indented block

def check_server():
    pass  # This works! Function is valid but does nothing
```

**Example 2: Empty if Block**
```python
server_status = "online"

if server_status == "online":
    pass  # Do nothing for now, will add code later
else:
    print("Server is offline")

# Without pass, this would be a syntax error!
```

**Example 3: Placeholder for Future Code**
```python
def process_log_file(filename):
    """Process log file - implementation coming soon"""
    pass  # TODO: Add log processing logic

def backup_database():
    """Backup database - not implemented yet"""
    pass  # TODO: Implement backup functionality

def send_alert(message):
    """Send alert - placeholder"""
    pass  # TODO: Add alert sending code

# These functions are valid and can be called
# They just don't do anything yet
process_log_file("server.log")
backup_database()
send_alert("Test")
```

**Example 4: Empty Class Definition**
```python
class ServerManager:
    """Server management class - to be implemented"""
    pass  # Class exists but has no methods yet

# You can create instances even though class is empty
manager = ServerManager()
print(type(manager))  # <class '__main__.ServerManager'>
```

**Example 5: Empty Exception Handler**
```python
try:
    result = risky_operation()
except Exception:
    pass  # Silently ignore all errors (usually not recommended!)
    # Better: log the error or handle it properly
```

**Example 6: Empty Loop (Rare but Valid)**
```python
# Wait for condition (infinite loop with break)
while True:
    if server_is_online():
        break
    pass  # Do nothing while waiting
    # Could also just have nothing, but pass makes intent clear
```

**When to Use `pass`**:
1. **Placeholder code**: When you're planning structure but not ready to implement
2. **Empty blocks**: When Python requires code but you don't need any
3. **Stub functions**: When creating function signatures for later implementation
4. **Temporary code**: When commenting out code but need something to keep syntax valid

**When NOT to Use `pass`**:
- Don't use it to ignore errors silently (handle errors properly!)
- Don't use it in production code without a TODO comment
- Don't use it when you can write the actual code

**Complete IT Example: API Stub**
```python
# api_stubs.py
# Placeholder functions for API that will be implemented later

class APIClient:
    """API client - methods to be implemented"""
    
    def __init__(self, api_key):
        self.api_key = api_key
        pass  # Could add initialization code later
    
    def get_server_status(self, server_id):
        """Get server status from API"""
        pass  # TODO: Implement API call
    
    def update_server_config(self, server_id, config):
        """Update server configuration"""
        pass  # TODO: Implement API call
    
    def delete_server(self, server_id):
        """Delete server via API"""
        pass  # TODO: Implement API call

# You can create the client and call methods
# They just don't do anything yet
client = APIClient("my-api-key")
client.get_server_status("server-123")  # Does nothing, but no error
```

### The `assert` Statement - Debugging and Validation

**What is `assert`?**

`assert` is a debugging tool that checks if a condition is True. If the condition is False, Python raises an `AssertionError` and stops the program.

**Basic Syntax**:
```python
assert condition, "Error message (optional)"
```

**How It Works**:
1. Python evaluates the condition
2. **If True**: Nothing happens, program continues
3. **If False**: Python raises `AssertionError` and stops (or shows your message)

**Example 1: Simple Assertion**
```python
# Check if server name is not empty
server_name = "web-01"

assert server_name != "", "Server name cannot be empty"
print("Server name is valid")  # This runs

# Now with empty name
server_name = ""
assert server_name != "", "Server name cannot be empty"
# AssertionError: Server name cannot be empty
# Program stops here!
```

**Example 2: Type Checking**
```python
def calculate_total(price, quantity):
    """Calculate total price"""
    # Assert that inputs are numbers
    assert isinstance(price, (int, float)), "Price must be a number"
    assert isinstance(quantity, int), "Quantity must be an integer"
    assert price > 0, "Price must be positive"
    assert quantity > 0, "Quantity must be positive"
    
    return price * quantity

# Valid call
result = calculate_total(10.5, 3)
print(result)  # 31.5

# Invalid call - will raise AssertionError
result = calculate_total(-5, 3)  # AssertionError: Price must be positive
```

**Example 3: IT Server Status Validation**
```python
def update_server_status(server_name, status):
    """Update server status with validation"""
    # Validate inputs
    assert server_name, "Server name cannot be empty"
    assert status in ["online", "offline", "degraded"], \
        f"Invalid status: {status}. Must be online, offline, or degraded"
    
    print(f"Updating {server_name} to {status}")
    # ... update logic here ...

# Valid call
update_server_status("web-01", "online")  # Works

# Invalid call
update_server_status("web-01", "broken")  
# AssertionError: Invalid status: broken. Must be online, offline, or degraded
```

**Example 4: Range Validation**
```python
def set_cpu_threshold(threshold):
    """Set CPU threshold (must be between 0 and 100)"""
    assert 0 <= threshold <= 100, \
        f"Threshold must be between 0 and 100, got {threshold}"
    
    print(f"CPU threshold set to {threshold}%")

# Valid
set_cpu_threshold(80)  # Works

# Invalid
set_cpu_threshold(150)  
# AssertionError: Threshold must be between 0 and 100, got 150
```

**Example 5: List/Data Validation**
```python
def process_servers(servers):
    """Process list of servers"""
    assert isinstance(servers, list), "servers must be a list"
    assert len(servers) > 0, "servers list cannot be empty"
    
    for server in servers:
        assert isinstance(server, str), f"Server name must be string, got {type(server)}"
        assert server, "Server name cannot be empty"
        print(f"Processing: {server}")

# Valid
process_servers(["web-01", "web-02"])  # Works

# Invalid
process_servers([])  # AssertionError: servers list cannot be empty
```

**Example 6: State Validation**
```python
class ServerManager:
    def __init__(self):
        self.initialized = False
        self.servers = []
    
    def initialize(self):
        """Initialize the server manager"""
        self.initialized = True
        print("Server manager initialized")
    
    def add_server(self, server_name):
        """Add a server (must be initialized first)"""
        assert self.initialized, "Server manager must be initialized first"
        assert server_name not in self.servers, f"Server {server_name} already exists"
        
        self.servers.append(server_name)
        print(f"Added server: {server_name}")
    
    def get_server_count(self):
        """Get number of servers"""
        assert self.initialized, "Server manager must be initialized first"
        return len(self.servers)

# Usage
manager = ServerManager()
# manager.add_server("web-01")  # AssertionError: Must be initialized first

manager.initialize()  # Initialize first
manager.add_server("web-01")  # Works
manager.add_server("web-02")  # Works
print(manager.get_server_count())  # 2
```

**When to Use `assert`**:
1. **Debugging**: Check assumptions during development
2. **Input validation**: Verify function parameters
3. **State checking**: Ensure objects are in expected state
4. **Testing**: Verify expected conditions in test code
5. **Documentation**: Show what conditions must be true

**When NOT to Use `assert`**:
1. **Production error handling**: Use `try/except` instead
2. **User input validation**: Users can disable assertions!
3. **Critical checks**: Assertions can be turned off with `-O` flag
4. **Expected errors**: Use proper error handling

**Important Warning**:
```python
# Assertions can be disabled!
# If you run Python with -O flag: python -O script.py
# All assertions are removed - they don't run at all!

# So don't rely on assert for critical validation:
def process_payment(amount):
    # BAD - assertions can be disabled!
    assert amount > 0, "Amount must be positive"
    
    # GOOD - proper validation
    if amount <= 0:
        raise ValueError("Amount must be positive")
```

**Complete IT Example: Configuration Validator**
```python
def validate_server_config(config):
    """Validate server configuration dictionary"""
    # Check config is a dictionary
    assert isinstance(config, dict), "Config must be a dictionary"
    
    # Check required keys exist
    required_keys = ["hostname", "port", "timeout"]
    for key in required_keys:
        assert key in config, f"Missing required key: {key}"
    
    # Validate hostname
    assert isinstance(config["hostname"], str), "hostname must be a string"
    assert config["hostname"], "hostname cannot be empty"
    
    # Validate port
    assert isinstance(config["port"], int), "port must be an integer"
    assert 1 <= config["port"] <= 65535, "port must be between 1 and 65535"
    
    # Validate timeout
    assert isinstance(config["timeout"], (int, float)), "timeout must be a number"
    assert config["timeout"] > 0, "timeout must be positive"
    
    print("✓ Configuration is valid")
    return True

# Valid config
valid_config = {
    "hostname": "web-01.example.com",
    "port": 8080,
    "timeout": 30
}
validate_server_config(valid_config)  # ✓ Configuration is valid

# Invalid config
invalid_config = {
    "hostname": "web-01",
    "port": 70000  # Invalid port
}
validate_server_config(invalid_config)  
# AssertionError: port must be between 1 and 65535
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
- ✅ `nonlocal` keyword for nested function scope
- ✅ `pass` statement for placeholders
- ✅ `assert` statement for debugging and validation

**Key IT Applications**:
- Code organization and reusability
- Server management functions
- Utility functions for common tasks
- Modular script design
- Testing individual components

**Next**: We'll learn about Python's built-in functions - tools that come with Python!

---

<a name="section-7-5-built-in-functions-complete-guide"></a>
## Section 7.5: Python Built-in Functions - Complete Reference Guide
**Estimated Time: 2-3 hours**

> **⚠️ CRITICAL SECTION**: Python comes with many built-in functions that you'll use constantly. Understanding these is essential for writing Python code. Every function is explained with full examples!

### What are Built-in Functions?

Built-in functions are functions that come with Python - you don't need to import them or define them. They're always available, ready to use!

**Think of them like**: Tools that come in a toolbox - you don't need to make the hammer, it's already there!

### Output Functions

#### `print()` - Display Output

**What it does**: Prints text or values to the screen (or file).

**Basic Syntax**:
```python
print(value1, value2, ..., sep=' ', end='\n', file=sys.stdout)
```

**Example 1: Simple Print**
```python
print("Hello, World!")
# Output: Hello, World!

print(42)
# Output: 42

print("Server status:", "online")
# Output: Server status: online
```

**Example 2: Multiple Values**
```python
server_name = "web-01"
status = "online"
cpu = 75

print(server_name, status, cpu)
# Output: web-01 online 75

# Custom separator
print(server_name, status, cpu, sep=" | ")
# Output: web-01 | online | 75
```

**Example 3: Custom End Character**
```python
print("Loading", end="...")
print("Done")
# Output: Loading...Done (all on one line!)

print("Line 1", end="")
print("Line 2")
# Output: Line 1Line 2
```

**Example 4: Formatted Output (f-strings)**
```python
server = "web-01"
cpu = 85
memory = 75

print(f"Server: {server}, CPU: {cpu}%, Memory: {memory}%")
# Output: Server: web-01, CPU: 85%, Memory: 75%
```

**Example 5: Print to File**
```python
# Print to a file instead of screen
with open("log.txt", "w") as log_file:
    print("Server started", file=log_file)
    print("CPU: 45%", file=log_file)
    print("Memory: 60%", file=log_file)

# Now log.txt contains:
# Server started
# CPU: 45%
# Memory: 60%
```

### Type and Value Functions

#### `type()` - Get the Type of an Object

**What it does**: Returns the type (class) of an object.

**Syntax**: `type(object)`

**Example 1: Basic Types**
```python
print(type(5))           # <class 'int'>
print(type(3.14))       # <class 'float'>
print(type("hello"))    # <class 'str'>
print(type(True))        # <class 'bool'>
print(type([1, 2, 3]))   # <class 'list'>
print(type({"a": 1}))    # <class 'dict'>
```

**Example 2: IT Usage - Type Checking**
```python
def process_data(data):
    """Process data based on its type"""
    data_type = type(data)
    
    if data_type == str:
        print(f"Processing string: {data}")
    elif data_type == int:
        print(f"Processing integer: {data}")
    elif data_type == list:
        print(f"Processing list with {len(data)} items")
    else:
        print(f"Unknown type: {data_type}")

process_data("server-01")     # Processing string: server-01
process_data(42)              # Processing integer: 42
process_data([1, 2, 3])       # Processing list with 3 items
```

#### `isinstance()` - Check if Object is Instance of Type

**What it does**: Checks if an object is an instance of a specific type (or tuple of types).

**Syntax**: `isinstance(object, type)`

**Example 1: Basic Usage**
```python
# Check if value is a string
value = "hello"
print(isinstance(value, str))    # True

# Check if value is an integer
value = 42
print(isinstance(value, int))    # True
print(isinstance(value, str))    # False
```

**Example 2: Multiple Types**
```python
# Check if value is int OR float
value = 3.14
print(isinstance(value, (int, float)))  # True

value = 42
print(isinstance(value, (int, float)))  # True

value = "42"
print(isinstance(value, (int, float)))  # False
```

**Example 3: IT Usage - Input Validation**
```python
def calculate_total(price, quantity):
    """Calculate total - validate inputs"""
    if not isinstance(price, (int, float)):
        raise TypeError("Price must be a number")
    if not isinstance(quantity, int):
        raise TypeError("Quantity must be an integer")
    
    return price * quantity

# Valid
result = calculate_total(10.5, 3)  # 31.5

# Invalid
result = calculate_total("10", 3)  # TypeError: Price must be a number
```

**Why `isinstance()` is Better Than `type()`**:
```python
# type() checks exact type
class Server:
    pass

server = Server()
print(type(server) == Server)        # True
print(type(server) == object)        # False (exact match only)

# isinstance() checks type hierarchy
print(isinstance(server, Server))   # True
print(isinstance(server, object))   # True (also checks parent classes)
```

### Sequence Functions

#### `len()` - Get Length

**What it does**: Returns the number of items in a sequence (string, list, tuple, dict, etc.).

**Syntax**: `len(sequence)`

**Example 1: Strings**
```python
server_name = "web-server-01"
print(len(server_name))  # 14 (14 characters)
```

**Example 2: Lists**
```python
servers = ["web-01", "web-02", "web-03"]
print(len(servers))  # 3
```

**Example 3: Dictionaries**
```python
server_config = {
    "hostname": "web-01",
    "port": 8080,
    "timeout": 30
}
print(len(server_config))  # 3 (3 key-value pairs)
```

**Example 4: IT Usage - Check if Empty**
```python
def process_servers(servers):
    """Process servers if list is not empty"""
    if len(servers) == 0:
        print("No servers to process")
        return
    
    print(f"Processing {len(servers)} servers...")
    for server in servers:
        print(f"  Processing: {server}")

process_servers([])  # No servers to process
process_servers(["web-01", "web-02"])  # Processing 2 servers...
```

#### `range()` - Generate Number Sequences

**What it does**: Creates a sequence of numbers (used in loops).

**Syntax**:
- `range(stop)` - 0 to stop-1
- `range(start, stop)` - start to stop-1
- `range(start, stop, step)` - start to stop-1, incrementing by step

**Example 1: Basic Range**
```python
# Generate 0 to 4
for i in range(5):
    print(i)
# Output: 0, 1, 2, 3, 4

# Generate 1 to 5
for i in range(1, 6):
    print(i)
# Output: 1, 2, 3, 4, 5

# Generate 0 to 10, step 2
for i in range(0, 11, 2):
    print(i)
# Output: 0, 2, 4, 6, 8, 10
```

**Example 2: IT Usage - Retry Logic**
```python
def connect_to_server(server_name, max_retries=3):
    """Try to connect with retries"""
    for attempt in range(1, max_retries + 1):
        print(f"Connection attempt {attempt} of {max_retries}")
        # try_connect() would go here
        if attempt == max_retries:
            print("Max retries reached")
        else:
            print("Retrying...")

connect_to_server("web-01")
# Output:
# Connection attempt 1 of 3
# Retrying...
# Connection attempt 2 of 3
# Retrying...
# Connection attempt 3 of 3
# Max retries reached
```

**Example 3: Creating Lists from Range**
```python
# Create list of numbers
numbers = list(range(10))
print(numbers)  # [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

# Create list of even numbers
evens = list(range(0, 20, 2))
print(evens)  # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

# Create list of server IDs
server_ids = [f"server-{i:03d}" for i in range(1, 6)]
print(server_ids)  # ['server-001', 'server-002', 'server-003', 'server-004', 'server-005']
```

#### `enumerate()` - Add Index to Iteration

**What it does**: Adds a counter to an iterable, returns (index, value) pairs.

**Syntax**: `enumerate(iterable, start=0)`

**Example 1: Basic Usage**
```python
servers = ["web-01", "web-02", "web-03"]

for index, server in enumerate(servers):
    print(f"{index}: {server}")
# Output:
# 0: web-01
# 1: web-02
# 2: web-03
```

**Example 2: Custom Start Index**
```python
servers = ["web-01", "web-02", "web-03"]

for index, server in enumerate(servers, start=1):
    print(f"Server #{index}: {server}")
# Output:
# Server #1: web-01
# Server #2: web-02
# Server #3: web-03
```

**Example 3: IT Usage - Status Report**
```python
server_statuses = ["online", "offline", "online", "degraded"]

print("Server Status Report:")
for num, status in enumerate(server_statuses, start=1):
    print(f"  Server {num}: {status}")
# Output:
# Server Status Report:
#   Server 1: online
#   Server 2: offline
#   Server 3: online
#   Server 4: degraded
```

#### `zip()` - Combine Multiple Sequences

**What it does**: Combines multiple sequences element by element.

**Syntax**: `zip(iterable1, iterable2, ...)`

**Example 1: Basic Usage**
```python
servers = ["web-01", "web-02", "web-03"]
ips = ["192.168.1.1", "192.168.1.2", "192.168.1.3"]

for server, ip in zip(servers, ips):
    print(f"{server}: {ip}")
# Output:
# web-01: 192.168.1.1
# web-02: 192.168.1.2
# web-03: 192.168.1.3
```

**Example 2: Creating Dictionary**
```python
servers = ["web-01", "web-02", "web-03"]
ips = ["192.168.1.1", "192.168.1.2", "192.168.1.3"]

server_dict = dict(zip(servers, ips))
print(server_dict)
# Output: {'web-01': '192.168.1.1', 'web-02': '192.168.1.2', 'web-03': '192.168.1.3'}
```

**Example 3: IT Usage - Server Configuration**
```python
server_names = ["web-01", "web-02", "db-01"]
ports = [80, 8080, 3306]
statuses = ["online", "online", "offline"]

print("Server Configuration:")
for name, port, status in zip(server_names, ports, statuses):
    print(f"  {name}: Port {port}, Status: {status}")
# Output:
# Server Configuration:
#   web-01: Port 80, Status: online
#   web-02: Port 8080, Status: online
#   db-01: Port 3306, Status: offline
```

### Mathematical Functions

#### `sum()` - Sum of Numbers

**What it does**: Returns the sum of all numbers in an iterable.

**Syntax**: `sum(iterable, start=0)`

**Example 1: Basic Usage**
```python
numbers = [1, 2, 3, 4, 5]
total = sum(numbers)
print(total)  # 15

# With start value
total = sum(numbers, 10)
print(total)  # 25 (15 + 10)
```

**Example 2: IT Usage - Resource Totals**
```python
cpu_usage = [45, 60, 75, 80, 65]
total_cpu = sum(cpu_usage)
average_cpu = total_cpu / len(cpu_usage)
print(f"Total CPU: {total_cpu}%, Average: {average_cpu}%")
# Output: Total CPU: 325%, Average: 65.0%
```

#### `min()` - Minimum Value

**What it does**: Returns the smallest value.

**Syntax**: `min(iterable)` or `min(arg1, arg2, ...)`

**Example 1: Basic Usage**
```python
numbers = [5, 2, 8, 1, 9]
print(min(numbers))  # 1

# With multiple arguments
print(min(5, 2, 8, 1, 9))  # 1
```

**Example 2: IT Usage - Find Lowest Resource**
```python
cpu_usage = [45, 60, 75, 80, 65]
lowest_cpu = min(cpu_usage)
print(f"Lowest CPU usage: {lowest_cpu}%")  # Lowest CPU usage: 45%
```

#### `max()` - Maximum Value

**What it does**: Returns the largest value.

**Syntax**: `max(iterable)` or `max(arg1, arg2, ...)`

**Example 1: Basic Usage**
```python
numbers = [5, 2, 8, 1, 9]
print(max(numbers))  # 9

# With multiple arguments
print(max(5, 2, 8, 1, 9))  # 9
```

**Example 2: IT Usage - Find Highest Resource**
```python
cpu_usage = [45, 60, 75, 80, 65]
highest_cpu = max(cpu_usage)
print(f"Highest CPU usage: {highest_cpu}%")  # Highest CPU usage: 80%
```

#### `abs()` - Absolute Value

**What it does**: Returns the absolute value (distance from zero).

**Syntax**: `abs(number)`

**Example 1: Basic Usage**
```python
print(abs(5))    # 5
print(abs(-5))   # 5
print(abs(0))    # 0
print(abs(-3.14))  # 3.14
```

**Example 2: IT Usage - Error Tolerance**
```python
target_response_time = 100  # milliseconds
actual_response_time = 95

error = abs(actual_response_time - target_response_time)
tolerance = 10

if error <= tolerance:
    print(f"Response time acceptable (error: {error}ms)")
else:
    print(f"Response time out of tolerance (error: {error}ms)")
# Output: Response time acceptable (error: 5ms)
```

#### `round()` - Round Numbers

**What it does**: Rounds a number to specified decimal places.

**Syntax**: `round(number, ndigits=0)`

**Example 1: Basic Usage**
```python
print(round(3.7))      # 4
print(round(3.2))      # 3
print(round(3.14159, 2))  # 3.14
print(round(3.14159, 3))  # 3.142
```

**Example 2: IT Usage - Percentage Display**
```python
cpu_usage = 75.6789
print(f"CPU: {round(cpu_usage, 1)}%")  # CPU: 75.7%
print(f"CPU: {round(cpu_usage, 0)}%")  # CPU: 76.0%
```

### Conversion Functions

#### `str()` - Convert to String

**What it does**: Converts any value to a string.

**Syntax**: `str(object)`

**Example 1: Basic Usage**
```python
print(str(42))        # "42"
print(str(3.14))       # "3.14"
print(str(True))       # "True"
print(str([1, 2, 3]))  # "[1, 2, 3]"
```

**Example 2: IT Usage - Logging**
```python
server_id = 12345
status = True
cpu = 75.5

log_message = f"Server {str(server_id)}: Status={str(status)}, CPU={str(cpu)}%"
print(log_message)
# Output: Server 12345: Status=True, CPU=75.5%
```

#### `int()` - Convert to Integer

**What it does**: Converts a value to an integer.

**Syntax**: `int(value, base=10)`

**Example 1: Basic Usage**
```python
print(int("42"))       # 42
print(int(3.14))       # 3 (truncates, doesn't round)
print(int(3.9))        # 3
print(int(True))       # 1
print(int(False))      # 0
```

**Example 2: IT Usage - Port Validation**
```python
port_string = "8080"
port = int(port_string)
print(f"Port: {port}")  # Port: 8080

# With base (for hex, binary, etc.)
hex_port = "1F40"  # 8000 in hex
port = int(hex_port, 16)
print(f"Port: {port}")  # Port: 8000
```

#### `float()` - Convert to Float

**What it does**: Converts a value to a floating-point number.

**Syntax**: `float(value)`

**Example 1: Basic Usage**
```python
print(float("3.14"))   # 3.14
print(float("42"))     # 42.0
print(float(42))        # 42.0
```

**Example 2: IT Usage - Percentage Calculation**
```python
cpu_string = "75.5"
cpu = float(cpu_string)
print(f"CPU: {cpu}%")  # CPU: 75.5%
```

#### `bool()` - Convert to Boolean

**What it does**: Converts a value to True or False.

**Syntax**: `bool(value)`

**Example 1: Basic Usage**
```python
print(bool(1))         # True
print(bool(0))         # False
print(bool("hello"))   # True
print(bool(""))        # False
print(bool([]))        # False
print(bool([1, 2]))    # True
print(bool(None))      # False
```

**Example 2: IT Usage - Check if Value Exists**
```python
def check_server_status(server_name):
    """Check if server name is provided"""
    if bool(server_name):
        print(f"Checking server: {server_name}")
    else:
        print("No server name provided")

check_server_status("web-01")  # Checking server: web-01
check_server_status("")        # No server name provided
```

#### `list()` - Convert to List

**What it does**: Converts an iterable to a list.

**Syntax**: `list(iterable)`

**Example 1: Basic Usage**
```python
print(list("hello"))           # ['h', 'e', 'l', 'l', 'o']
print(list(range(5)))          # [0, 1, 2, 3, 4]
print(list((1, 2, 3)))         # [1, 2, 3]
print(list({"a": 1, "b": 2}))  # ['a', 'b'] (keys only)
```

**Example 2: IT Usage - Server List**
```python
server_string = "web-01,web-02,web-03"
servers = server_string.split(",")
server_list = list(servers)
print(server_list)  # ['web-01', 'web-02', 'web-03']
```

#### `dict()` - Create Dictionary

**What it does**: Creates a dictionary from key-value pairs.

**Syntax**: `dict(**kwargs)` or `dict(iterable)`

**Example 1: Basic Usage**
```python
# From keyword arguments
config = dict(hostname="web-01", port=8080, timeout=30)
print(config)  # {'hostname': 'web-01', 'port': 8080, 'timeout': 30}

# From list of tuples
pairs = [("hostname", "web-01"), ("port", 8080)]
config = dict(pairs)
print(config)  # {'hostname': 'web-01', 'port': 8080}
```

**Example 2: IT Usage - Server Configuration**
```python
server_config = dict(
    hostname="web-01.example.com",
    ip="192.168.1.10",
    port=8080,
    ssl_enabled=True
)
print(server_config)
# {'hostname': 'web-01.example.com', 'ip': '192.168.1.10', 'port': 8080, 'ssl_enabled': True}
```

### Search and Check Functions

#### `in` - Membership Test

**What it does**: Checks if a value is in a sequence (not a function, but an operator).

**Syntax**: `value in sequence`

**Example 1: Basic Usage**
```python
servers = ["web-01", "web-02", "web-03"]
print("web-01" in servers)  # True
print("web-04" in servers)  # False

# With strings
text = "server error"
print("error" in text)  # True
print("success" in text)  # False
```

**Example 2: IT Usage - Access Control**
```python
admin_users = ["alice", "bob", "charlie"]
user = "alice"

if user in admin_users:
    print(f"{user} has admin access")
else:
    print(f"{user} does not have admin access")
```

#### `sorted()` - Sort Sequences

**What it does**: Returns a sorted list from an iterable.

**Syntax**: `sorted(iterable, key=None, reverse=False)`

**Example 1: Basic Usage**
```python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]
sorted_numbers = sorted(numbers)
print(sorted_numbers)  # [1, 1, 2, 3, 4, 5, 6, 9]

# Reverse order
sorted_numbers = sorted(numbers, reverse=True)
print(sorted_numbers)  # [9, 6, 5, 4, 3, 2, 1, 1]
```

**Example 2: IT Usage - Sort Servers by CPU**
```python
servers = [
    {"name": "web-01", "cpu": 85},
    {"name": "web-02", "cpu": 45},
    {"name": "web-03", "cpu": 75}
]

# Sort by CPU usage
sorted_servers = sorted(servers, key=lambda s: s["cpu"], reverse=True)
for server in sorted_servers:
    print(f"{server['name']}: {server['cpu']}%")
# Output:
# web-01: 85%
# web-03: 75%
# web-02: 45%
```

### Complete IT Example: Using Multiple Built-in Functions

```python
# server_analytics.py
# Complete example using many built-in functions

servers = ["web-01", "web-02", "web-03", "web-04", "web-05"]
cpu_usage = [85, 45, 75, 90, 60]
memory_usage = [70, 50, 80, 85, 65]

print("=" * 60)
print("SERVER ANALYTICS REPORT")
print("=" * 60)

# Use len() to count servers
print(f"\nTotal Servers: {len(servers)}")

# Use enumerate() to number servers
print("\nServer Status:")
for num, server in enumerate(servers, start=1):
    print(f"  {num}. {server}")

# Use zip() to combine data
print("\nResource Usage:")
for server, cpu, memory in zip(servers, cpu_usage, memory_usage):
    print(f"  {server}: CPU={cpu}%, Memory={memory}%")

# Use min(), max(), sum() for statistics
print("\nCPU Statistics:")
print(f"  Minimum: {min(cpu_usage)}%")
print(f"  Maximum: {max(cpu_usage)}%")
print(f"  Average: {round(sum(cpu_usage) / len(cpu_usage), 1)}%")

# Use sorted() to find top servers
print("\nServers by CPU Usage (Highest First):")
server_cpu_pairs = list(zip(servers, cpu_usage))
sorted_pairs = sorted(server_cpu_pairs, key=lambda x: x[1], reverse=True)
for server, cpu in sorted_pairs:
    print(f"  {server}: {cpu}%")

# Use in to check membership
print("\nServer Checks:")
check_server = "web-03"
if check_server in servers:
    index = servers.index(check_server)
    print(f"  ✓ {check_server} found at index {index}")
    print(f"    CPU: {cpu_usage[index]}%")
    print(f"    Memory: {memory_usage[index]}%")
else:
    print(f"  ✗ {check_server} not found")

# Use type() and isinstance() for validation
print("\nData Validation:")
print(f"  servers type: {type(servers).__name__}")
print(f"  Is list? {isinstance(servers, list)}")
print(f"  cpu_usage type: {type(cpu_usage).__name__}")
print(f"  Is list? {isinstance(cpu_usage, list)}")

# Use str() for formatting
print("\nFormatted Report:")
for server, cpu, memory in zip(servers, cpu_usage, memory_usage):
    report_line = f"{str(server).upper()}: CPU={str(cpu)}%, MEM={str(memory)}%"
    print(f"  {report_line}")

print("\n" + "=" * 60)
```

**Output**:
```
============================================================
SERVER ANALYTICS REPORT
============================================================

Total Servers: 5

Server Status:
  1. web-01
  2. web-02
  3. web-03
  4. web-04
  5. web-05

Resource Usage:
  web-01: CPU=85%, Memory=70%
  web-02: CPU=45%, Memory=50%
  web-03: CPU=75%, Memory=80%
  web-04: CPU=90%, Memory=85%
  web-05: CPU=60%, Memory=65%

CPU Statistics:
  Minimum: 45%
  Maximum: 90%
  Average: 71.0%

Servers by CPU Usage (Highest First):
  web-04: 90%
  web-01: 85%
  web-03: 75%
  web-05: 60%
  web-02: 45%

Server Checks:
  ✓ web-03 found at index 2
    CPU: 75%
    Memory: 80%

Data Validation:
  servers type: list
  Is list? True
  cpu_usage type: list
  Is list? True

Formatted Report:
  WEB-01: CPU=85%, MEM=70%
  WEB-02: CPU=45%, MEM=50%
  WEB-03: CPU=75%, MEM=80%
  WEB-04: CPU=90%, MEM=85%
  WEB-05: CPU=60%, MEM=65%

============================================================
```

### Section Summary

**Built-in Functions Covered**:
- ✅ `print()` - Output to screen or file
- ✅ `type()` - Get object type
- ✅ `isinstance()` - Check if object is instance of type
- ✅ `len()` - Get length of sequence
- ✅ `range()` - Generate number sequences
- ✅ `enumerate()` - Add index to iteration
- ✅ `zip()` - Combine sequences
- ✅ `sum()` - Sum of numbers
- ✅ `min()` - Minimum value
- ✅ `max()` - Maximum value
- ✅ `abs()` - Absolute value
- ✅ `round()` - Round numbers
- ✅ `str()` - Convert to string
- ✅ `int()` - Convert to integer
- ✅ `float()` - Convert to float
- ✅ `bool()` - Convert to boolean
- ✅ `list()` - Convert to list
- ✅ `dict()` - Create dictionary
- ✅ `in` - Membership test
- ✅ `sorted()` - Sort sequences

**Key Concepts**:
- Built-in functions are always available
- No import needed
- Essential tools for Python programming
- Used constantly in IT work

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

<a name="section-14-advanced-features"></a>
## Section 14: Advanced Python Features
**Estimated Time: 2-3 hours**

### Introduction to Advanced Features

Advanced Python features help you write more efficient, elegant, and maintainable code. These aren't just "nice to have" - they're essential for professional IT work. Think of them as power tools: once you learn them, you'll wonder how you ever worked without them!

**Why Advanced Features Matter in IT**:
- **Decorators**: Add functionality without changing code (logging, timing, retries)
- **Generators**: Process huge files without running out of memory
- **Context Managers**: Ensure resources are properly cleaned up
- **Async/Await**: Handle multiple network operations simultaneously
- **Comprehensions**: Write cleaner, faster code

### Decorators: Adding Functionality to Functions

**What is a Decorator?**
A decorator is like a wrapper around a function. It lets you add behavior before or after a function runs, without modifying the function itself.

**Real-World Analogy**: Think of a security guard at a building entrance. The guard (decorator) checks everyone (function calls) before they enter, logs who came in, and might do something after they leave - all without changing what happens inside the building (the function).

**Basic Decorator Syntax**:

```python
# Simple decorator example
def my_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
# Output:
# Something is happening before the function is called.
# Hello!
# Something is happening after the function is called.
```

**IT Example: Timing Decorator**:

```python
import time
from functools import wraps

def timer(func):
    """Decorator that measures how long a function takes to run"""
    @wraps(func)  # Preserves function metadata
    def wrapper(*args, **kwargs):
        start_time = time.time()
        result = func(*args, **kwargs)
        end_time = time.time()
        duration = end_time - start_time
        print(f"{func.__name__} took {duration:.4f} seconds")
        return result
    return wrapper

@timer
def check_server(server_name):
    """Simulate checking a server"""
    time.sleep(0.5)  # Simulate network delay
    return f"{server_name} is online"

result = check_server("web-01")
# Output: check_server took 0.5001 seconds
```

**IT Example: Retry Decorator**:

```python
import time
from functools import wraps

def retry(max_attempts=3, delay=1):
    """Decorator that retries a function if it fails"""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise  # Re-raise on final attempt
                    print(f"Attempt {attempt} failed: {e}. Retrying in {delay}s...")
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(max_attempts=3, delay=2)
def connect_to_database():
    """Simulate database connection that might fail"""
    import random
    if random.random() < 0.7:  # 70% chance of failure
        raise ConnectionError("Database connection failed")
    return "Connected successfully"

# Will retry up to 3 times if connection fails
result = connect_to_database()
```

**IT Example: Logging Decorator**:

```python
import logging
from functools import wraps
from datetime import datetime

# Setup logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def log_function_call(func):
    """Decorator that logs function calls"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        logger.info(f"Calling {func.__name__} with args={args}, kwargs={kwargs}")
        try:
            result = func(*args, **kwargs)
            logger.info(f"{func.__name__} completed successfully")
            return result
        except Exception as e:
            logger.error(f"{func.__name__} failed with error: {e}")
            raise
    return wrapper

@log_function_call
def backup_database(db_name):
    """Simulate database backup"""
    print(f"Backing up {db_name}...")
    return f"Backup of {db_name} completed"

backup_database("production_db")
# Logs: INFO - Calling backup_database with args=('production_db',), kwargs={}
```

**IT Example: Authorization Decorator**:

```python
from functools import wraps

def require_admin(func):
    """Decorator that checks if user is admin"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        # In real code, check actual user permissions
        user_role = kwargs.get('user_role', 'user')
        if user_role != 'admin':
            raise PermissionError("Admin access required")
        return func(*args, **kwargs)
    return wrapper

@require_admin
def delete_server(server_name, user_role):
    """Delete a server (admin only)"""
    print(f"Deleting server {server_name}...")
    return f"Server {server_name} deleted"

# This will work
delete_server("old-server", user_role="admin")

# This will raise PermissionError
# delete_server("old-server", user_role="user")
```

**Multiple Decorators**:

```python
@timer
@log_function_call
@retry(max_attempts=3)
def critical_operation():
    """Operation with multiple decorators"""
    print("Performing critical operation...")
    return "Success"

# Decorators are applied from bottom to top:
# 1. First retry is applied
# 2. Then logging
# 3. Then timing
```

### Generators: Memory-Efficient Iteration

**What is a Generator?**
A generator is a function that returns an iterator. Instead of creating a list and storing all values in memory, it generates values one at a time as you need them.

**Why Generators Matter in IT**:
- Process huge log files without running out of memory
- Read large database result sets efficiently
- Generate infinite sequences (like monitoring data)
- Save memory when working with large datasets

**Basic Generator**:

```python
def countdown(n):
    """Generator that counts down from n to 1"""
    while n > 0:
        yield n  # yield instead of return
        n -= 1

# Use the generator
for number in countdown(5):
    print(number)
# Output: 5, 4, 3, 2, 1

# Or get values one at a time
gen = countdown(3)
print(next(gen))  # 3
print(next(gen))  # 2
print(next(gen))  # 1
# print(next(gen))  # StopIteration error
```

**IT Example: Reading Large Log Files**:

```python
def read_large_log_file(filename):
    """Generator that reads a log file line by line"""
    with open(filename, 'r') as file:
        for line in file:
            yield line.strip()

# Process 1GB log file without loading it all into memory
for line in read_large_log_file("huge_server.log"):
    if "ERROR" in line:
        print(f"Found error: {line}")
    # Process one line at a time - memory efficient!
```

**IT Example: Processing Server List**:

```python
def server_generator(server_names):
    """Generator that processes servers one at a time"""
    for server in server_names:
        # Simulate checking server
        status = "online"  # In real code: actual check
        yield {"name": server, "status": status}

servers = ["web-01", "web-02", "web-03", "db-01", "cache-01"]

# Process servers one at a time
for server_info in server_generator(servers):
    print(f"{server_info['name']}: {server_info['status']}")
```

**Generator Expressions** (Like List Comprehensions):

```python
# List comprehension (creates entire list in memory)
squares_list = [x**2 for x in range(1000000)]  # Uses lots of memory

# Generator expression (generates on demand)
squares_gen = (x**2 for x in range(1000000))  # Uses minimal memory

# Use generator expression
for square in squares_gen:
    if square > 100:
        break  # Stop early - never generated the rest!
    print(square)

# IT Example: Filter log entries
log_lines = ("ERROR: Connection failed", "INFO: Server started", "ERROR: Timeout")

# Generator expression - memory efficient
error_lines = (line for line in log_lines if "ERROR" in line)

for error in error_lines:
    print(error)
```

**IT Example: Infinite Monitoring Data**:

```python
import time
import random

def monitor_cpu_usage():
    """Generator that yields CPU usage continuously"""
    while True:
        cpu_usage = random.uniform(0, 100)  # Simulate CPU reading
        yield cpu_usage
        time.sleep(1)  # Wait 1 second

# Monitor CPU for 5 readings
monitor = monitor_cpu_usage()
for i in range(5):
    cpu = next(monitor)
    print(f"CPU Usage: {cpu:.1f}%")
    if cpu > 80:
        print("WARNING: High CPU usage!")
```

### Context Managers: Proper Resource Management

**What is a Context Manager?**
A context manager ensures that setup and cleanup code runs properly, even if errors occur. The `with` statement uses context managers.

**Why Context Managers Matter in IT**:
- Always close files, even if errors occur
- Always close database connections
- Always release network resources
- Prevent resource leaks

**Built-in Context Managers**:

```python
# File handling (we've seen this)
with open("data.txt", "r") as file:
    content = file.read()
# File automatically closed, even if error occurs

# Multiple context managers
with open("input.txt", "r") as infile, open("output.txt", "w") as outfile:
    data = infile.read()
    outfile.write(data.upper())
# Both files closed automatically
```

**Creating Custom Context Managers**:

```python
class DatabaseConnection:
    """Custom context manager for database connections"""
    
    def __init__(self, db_name):
        self.db_name = db_name
        self.connection = None
    
    def __enter__(self):
        """Called when entering 'with' block"""
        print(f"Connecting to {self.db_name}...")
        # In real code: self.connection = connect_to_db(self.db_name)
        self.connection = f"Connection to {self.db_name}"
        return self.connection
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        """Called when exiting 'with' block"""
        print(f"Closing connection to {self.db_name}...")
        self.connection = None
        # Return False to propagate exceptions, True to suppress them
        return False

# Use the context manager
with DatabaseConnection("production_db") as db:
    print(f"Using: {db}")
    # Database operations here
# Connection automatically closed, even if error occurs
```

**IT Example: Server Connection Context Manager**:

```python
import socket

class ServerConnection:
    """Context manager for server connections"""
    
    def __init__(self, host, port):
        self.host = host
        self.port = port
        self.sock = None
    
    def __enter__(self):
        self.sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.sock.connect((self.host, self.port))
        print(f"Connected to {self.host}:{self.port}")
        return self.sock
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.sock:
            self.sock.close()
            print(f"Disconnected from {self.host}:{self.port}")
        return False

# Use it
with ServerConnection("192.168.1.1", 22) as connection:
    # Send data
    connection.send(b"Hello server")
    # Connection automatically closed
```

**IT Example: Timing Context Manager**:

```python
import time
from contextlib import contextmanager

@contextmanager
def timer(operation_name):
    """Context manager that times an operation"""
    start_time = time.time()
    print(f"Starting {operation_name}...")
    try:
        yield
    finally:
        end_time = time.time()
        duration = end_time - start_time
        print(f"{operation_name} completed in {duration:.4f} seconds")

# Use it
with timer("Database backup"):
    # Simulate backup operation
    time.sleep(2)
    print("Backup in progress...")
# Automatically prints timing information
```

**IT Example: Temporary Configuration**:

```python
from contextlib import contextmanager
import os

@contextmanager
def temporary_env_var(key, value):
    """Temporarily set an environment variable"""
    old_value = os.environ.get(key)
    os.environ[key] = value
    try:
        yield
    finally:
        if old_value is None:
            os.environ.pop(key, None)
        else:
            os.environ[key] = old_value

# Temporarily change environment
with temporary_env_var("DEBUG", "1"):
    print(f"DEBUG is {os.environ.get('DEBUG')}")
# DEBUG is automatically restored
```

### Comprehensions: Elegant Data Creation

**List Comprehensions** (Advanced Patterns):

```python
# Basic list comprehension
squares = [x**2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# With condition
evens = [x for x in range(20) if x % 2 == 0]
# [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

# IT Example: Generate server names
servers = [f"web-{i:02d}" for i in range(1, 11)]
# ['web-01', 'web-02', ..., 'web-10']
```

**Dictionary Comprehensions**:

```python
# Create dictionary from list
servers = ["web-01", "web-02", "web-03"]
server_dict = {name: f"192.168.1.{i+1}" for i, name in enumerate(servers)}
# {'web-01': '192.168.1.1', 'web-02': '192.168.1.2', 'web-03': '192.168.1.3'}

# With condition
online_servers = {name: "online" for name in servers if name.startswith("web")}

# IT Example: Status mapping
server_statuses = ["web-01", "web-02", "db-01"]
status_map = {server: "online" if "web" in server else "offline" 
              for server in server_statuses}
```

**Set Comprehensions**:

```python
# Create set from list (removes duplicates)
numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4]
unique = {x for x in numbers}
# {1, 2, 3, 4}

# IT Example: Unique services
all_services = ["http", "https", "ssh", "http", "https", "ftp"]
unique_services = {service for service in all_services}
# {'http', 'https', 'ssh', 'ftp'}
```

**Nested Comprehensions**:

```python
# Nested list comprehension
matrix = [[i*j for j in range(3)] for i in range(3)]
# [[0, 0, 0], [0, 1, 2], [0, 2, 4]]

# IT Example: Server resource matrix
servers = ["web-01", "web-02"]
resources = ["CPU", "RAM", "Disk"]
resource_matrix = [[f"{server}-{resource}" for resource in resources] 
                    for server in servers]
# [['web-01-CPU', 'web-01-RAM', 'web-01-Disk'], 
#  ['web-02-CPU', 'web-02-RAM', 'web-02-Disk']]
```

### Functional Programming Concepts

**map() Function**:

```python
# Apply function to every item in iterable
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
# [1, 4, 9, 16, 25]

# IT Example: Convert server names to uppercase
servers = ["web-01", "web-02", "db-01"]
uppercase = list(map(str.upper, servers))
# ['WEB-01', 'WEB-02', 'DB-01']
```

**filter() Function**:

```python
# Filter items based on condition
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = list(filter(lambda x: x % 2 == 0, numbers))
# [2, 4, 6, 8, 10]

# IT Example: Filter online servers
servers = [
    {"name": "web-01", "status": "online"},
    {"name": "web-02", "status": "offline"},
    {"name": "db-01", "status": "online"}
]
online = list(filter(lambda s: s["status"] == "online", servers))
# [{'name': 'web-01', 'status': 'online'}, {'name': 'db-01', 'status': 'online'}]
```

**reduce() Function**:

```python
from functools import reduce

# Reduce iterable to single value
numbers = [1, 2, 3, 4, 5]
sum_result = reduce(lambda x, y: x + y, numbers)
# 15

# IT Example: Calculate total server capacity
server_capacities = [100, 150, 200, 250]
total_capacity = reduce(lambda x, y: x + y, server_capacities)
# 700
```

### Closures and Nested Functions

**What is a Closure?**
A closure is a function that remembers variables from its enclosing scope, even after the outer function has finished executing.

```python
def create_multiplier(factor):
    """Factory function that creates multiplier functions"""
    def multiplier(number):
        return number * factor
    return multiplier

# Create specific multiplier functions
double = create_multiplier(2)
triple = create_multiplier(3)

print(double(5))  # 10
print(triple(5))  # 15

# IT Example: Create server checkers
def create_server_checker(timeout):
    """Factory function that creates server checkers with specific timeout"""
    def check_server(server_name):
        print(f"Checking {server_name} with {timeout}s timeout...")
        # In real code: actual check with timeout
        return f"{server_name} checked"
    return check_server

# Create checkers with different timeouts
quick_check = create_server_checker(5)
thorough_check = create_server_checker(30)

quick_check("web-01")
thorough_check("db-01")
```

### Partial Functions

**Partial Functions** allow you to "freeze" some arguments of a function:

```python
from functools import partial

def connect_to_server(host, port, timeout, ssl):
    """Connect to server with all parameters"""
    print(f"Connecting to {host}:{port} with timeout={timeout}, ssl={ssl}")
    return "Connected"

# Create partial function with some arguments pre-filled
connect_secure = partial(connect_to_server, timeout=30, ssl=True)

# Now only need to provide host and port
connect_secure("example.com", 443)
# Equivalent to: connect_to_server("example.com", 443, timeout=30, ssl=True)
```

### Complete Advanced Features Example

```python
# advanced_features_demo.py
# Complete example using all advanced features

import time
from functools import wraps, partial
from contextlib import contextmanager

# Decorator: Timing
def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        duration = time.time() - start
        print(f"⏱️  {func.__name__} took {duration:.3f}s")
        return result
    return wrapper

# Decorator: Retry
def retry(max_attempts=3):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    print(f"⚠️  Attempt {attempt} failed, retrying...")
                    time.sleep(1)
        return wrapper
    return decorator

# Generator: Process servers
def server_processor(servers):
    """Generator that processes servers one at a time"""
    for server in servers:
        yield f"Processing {server}..."
        time.sleep(0.1)  # Simulate work

# Context Manager: Resource management
@contextmanager
def managed_resource(resource_name):
    print(f"🔓 Acquiring {resource_name}...")
    try:
        yield resource_name
    finally:
        print(f"🔒 Releasing {resource_name}...")

# Using all features together
@timer
@retry(max_attempts=3)
def process_servers(servers):
    """Process list of servers"""
    with managed_resource("server_pool"):
        results = []
        for status in server_processor(servers):
            results.append(status)
        return results

# Usage
servers = ["web-01", "web-02", "db-01"]
results = process_servers(servers)
for result in results:
    print(result)
```

### Practice Exercises

**Exercise 1: Create a Decorator**
```python
# Create a decorator that:
# - Logs function name and arguments
# - Measures execution time
# - Handles exceptions gracefully
# - Returns the result
```

**Exercise 2: Create a Generator**
```python
# Create a generator that:
# - Reads a large file line by line
# - Filters lines containing "ERROR"
# - Yields only error lines
# - Processes without loading entire file into memory
```

**Exercise 3: Create a Context Manager**
```python
# Create a context manager that:
# - Opens a database connection
# - Ensures connection is closed
# - Handles errors properly
# - Logs connection lifecycle
```

### Section Summary

- ✅ Decorators: Add functionality without modifying code
- ✅ Generators: Memory-efficient iteration
- ✅ Context Managers: Proper resource management
- ✅ Comprehensions: Elegant data creation
- ✅ Functional Programming: map, filter, reduce
- ✅ Closures: Functions that remember their environment
- ✅ Partial Functions: Pre-fill function arguments
- ✅ Magic Methods: Customize object behavior
- ✅ Property Decorators: Attribute-like methods with validation
- ✅ Iterators vs Iterables: Understanding iteration
- ✅ Descriptors: Advanced attribute control
- ✅ Metaclasses: Classes of classes (advanced)

### Magic Methods (Dunder Methods)

**What are Magic Methods?**
Magic methods (also called dunder methods because they have double underscores) let you define how objects behave with built-in operations like `+`, `==`, `len()`, etc.

**Common Magic Methods**:

```python
class Server:
    def __init__(self, name, ip, port=80):
        self.name = name
        self.ip = ip
        self.port = port
    
    def __str__(self):
        """String representation (for users)"""
        return f"Server: {self.name} ({self.ip}:{self.port})"
    
    def __repr__(self):
        """String representation (for developers)"""
        return f"Server(name='{self.name}', ip='{self.ip}', port={self.port})"
    
    def __eq__(self, other):
        """Define equality (==)"""
        if not isinstance(other, Server):
            return False
        return self.ip == other.ip and self.port == other.port
    
    def __len__(self):
        """Define len() behavior"""
        return len(self.name)
    
    def __add__(self, other):
        """Define + operator"""
        if isinstance(other, Server):
            return f"{self.name} + {other.name}"
        return f"{self.name} + {other}"

# Usage
server1 = Server("web-01", "192.168.1.1", 80)
server2 = Server("web-01", "192.168.1.1", 80)

print(server1)  # Server: web-01 (192.168.1.1:80)
print(repr(server1))  # Server(name='web-01', ip='192.168.1.1', port=80)
print(server1 == server2)  # True
print(len(server1))  # 6
print(server1 + server2)  # web-01 + web-01
```

**IT Example: Server Comparison**:

```python
class Server:
    def __init__(self, name, cpu_usage, memory_usage):
        self.name = name
        self.cpu_usage = cpu_usage
        self.memory_usage = memory_usage
    
    def __lt__(self, other):
        """Less than (<) - compare by CPU usage"""
        return self.cpu_usage < other.cpu_usage
    
    def __gt__(self, other):
        """Greater than (>) - compare by CPU usage"""
        return self.cpu_usage > other.cpu_usage
    
    def __le__(self, other):
        """Less than or equal (<=)"""
        return self.cpu_usage <= other.cpu_usage
    
    def __ge__(self, other):
        """Greater than or equal (>=)"""
        return self.cpu_usage >= other.cpu_usage

# Usage
server1 = Server("web-01", 45, 60)
server2 = Server("web-02", 80, 70)

print(server1 < server2)  # True (45 < 80)
print(server1 > server2)  # False
servers = [server2, server1]
sorted_servers = sorted(servers)  # Sorts by CPU usage
```

### Property Decorators

**What are Properties?**
Properties let you use methods like attributes, with automatic getters and setters.

```python
class Server:
    def __init__(self, name, ip):
        self._name = name
        self._ip = ip
        self._status = "offline"
    
    @property
    def name(self):
        """Getter for name"""
        return self._name
    
    @name.setter
    def name(self, value):
        """Setter for name with validation"""
        if not value:
            raise ValueError("Server name cannot be empty")
        self._name = value
    
    @property
    def status(self):
        """Getter for status"""
        return self._status
    
    @status.setter
    def status(self, value):
        """Setter for status with validation"""
        if value not in ["online", "offline", "maintenance"]:
            raise ValueError(f"Invalid status: {value}")
        self._status = value

# Usage
server = Server("web-01", "192.168.1.1")
print(server.name)  # web-01 (accessed like attribute)
server.name = "web-02"  # Uses setter
server.status = "online"  # Uses setter with validation
# server.status = "invalid"  # Raises ValueError
```

### Iterators vs Iterables

**What's the Difference?**
- **Iterable**: An object you can loop over (has `__iter__()`)
- **Iterator**: An object that produces values one at a time (has `__next__()`)

```python
# List is iterable
my_list = [1, 2, 3]
for item in my_list:  # my_list is iterable
    print(item)

# Create iterator from iterable
my_iterator = iter(my_list)  # Creates iterator
print(next(my_iterator))  # 1
print(next(my_iterator))  # 2
print(next(my_iterator))  # 3
# print(next(my_iterator))  # Raises StopIteration

# Custom iterator
class ServerIterator:
    def __init__(self, servers):
        self.servers = servers
        self.index = 0
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.index < len(self.servers):
            server = self.servers[self.index]
            self.index += 1
            return server
        raise StopIteration

# Usage
servers = ["web-01", "web-02", "db-01"]
iterator = ServerIterator(servers)
for server in iterator:
    print(server)
```

### Descriptors

**What are Descriptors?**
Descriptors let you customize attribute access. They're used by properties under the hood.

```python
class ValidatedIP:
    """Descriptor that validates IP addresses"""
    
    def __init__(self, name):
        self.name = name
    
    def __get__(self, obj, objtype=None):
        return obj.__dict__.get(self.name)
    
    def __set__(self, obj, value):
        import re
        pattern = r'^(\d{1,3}\.){3}\d{1,3}$'
        if not re.match(pattern, value):
            raise ValueError(f"Invalid IP address: {value}")
        obj.__dict__[self.name] = value

class Server:
    ip = ValidatedIP('ip')  # Descriptor
    
    def __init__(self, name, ip):
        self.name = name
        self.ip = ip  # Uses descriptor's __set__

# Usage
server = Server("web-01", "192.168.1.1")  # Valid
# server.ip = "invalid"  # Raises ValueError
```

### Metaclasses (Advanced)

**What are Metaclasses?**
Metaclasses are "classes of classes" - they define how classes are created. This is very advanced!

```python
class ServerMeta(type):
    """Metaclass that automatically registers servers"""
    
    def __new__(cls, name, bases, attrs):
        # Create the class
        new_class = super().__new__(cls, name, bases, attrs)
        
        # Register it if it has a 'server_type' attribute
        if 'server_type' in attrs:
            if not hasattr(cls, '_registry'):
                cls._registry = {}
            cls._registry[attrs['server_type']] = new_class
        
        return new_class

class WebServer(metaclass=ServerMeta):
    server_type = 'web'
    
    def __init__(self, name):
        self.name = name

class DatabaseServer(metaclass=ServerMeta):
    server_type = 'database'
    
    def __init__(self, name):
        self.name = name

# Access registry
print(ServerMeta._registry)
# {'web': <class '__main__.WebServer'>, 'database': <class '__main__.DatabaseServer'>}
```

**Note**: Metaclasses are very advanced. You rarely need them, but they're powerful for frameworks and libraries.

### Practice Exercises

**Exercise 1: Magic Methods**
```python
# Create a Server class with magic methods:
# - __str__ and __repr__
# - __eq__ for comparison
# - __lt__ for sorting by CPU usage
# - __len__ for server name length
```

**Exercise 2: Properties**
```python
# Create a Configuration class with properties:
# - port (must be 1-65535)
# - hostname (must be non-empty)
# - debug (must be boolean)
```

**Exercise 3: Custom Iterator**
```python
# Create an iterator that yields server statuses:
# - Iterate through servers
# - Check each server's status
# - Yield only online servers
```

**Key IT Applications**:
- Decorators for logging, timing, retries, authorization
- Generators for processing large files and datasets
- Context managers for resource cleanup
- Comprehensions for data transformation
- Functional programming for data processing

**Next**: We'll learn Python for networking and system administration!

---

<a name="section-15-it-applications"></a>
## Section 15: Python for IT: Networking, System Administration, Automation
**Estimated Time: 2-3 hours**

> **🌐 Related Reading**: For networking fundamentals, see the [Networking Fundamentals](Networking-Fundamentals:-TCP-IP,-DNS,-DHCP,-Routing,-Switching,-Firewalls) guide. For Linux system administration, see [Linux Fundamentals](Linux-Fundamentals).

### Introduction to IT Automation with Python

Python is the go-to language for IT automation because it's simple, powerful, and has libraries for almost everything. In this section, you'll learn to automate real IT tasks that would take hours to do manually.

**What You'll Learn**:
- Network programming and communication
- System administration tasks
- Process and resource management
- File system operations
- Running system commands
- Monitoring and automation

### Network Programming: Socket Module

**What are Sockets?**
Sockets are endpoints for communication between computers over a network. Think of them like phone lines - one computer calls another, they connect, and exchange information.

**Basic Socket Client**:

```python
import socket

# Create a socket
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Connect to a server
server_address = ('192.168.1.1', 80)  # IP and port
sock.connect(server_address)

# Send data
message = b"GET / HTTP/1.1\r\nHost: example.com\r\n\r\n"
sock.sendall(message)

# Receive response
response = sock.recv(4096)
print(response.decode())

# Close connection
sock.close()
```

**Basic Socket Server**:

```python
import socket

# Create socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind to address and port
server_address = ('localhost', 8080)
server_socket.bind(server_address)

# Listen for connections
server_socket.listen(1)
print("Server listening on port 8080...")

while True:
    # Wait for connection
    client_socket, client_address = server_socket.accept()
    print(f"Connection from {client_address}")
    
    # Receive data
    data = client_socket.recv(1024)
    print(f"Received: {data.decode()}")
    
    # Send response
    response = b"Message received!"
    client_socket.sendall(response)
    
    # Close client connection
    client_socket.close()
```

**IT Example: Port Scanner**:

```python
import socket
import sys

def scan_port(host, port, timeout=1):
    """Scan a single port on a host"""
    try:
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(timeout)
        result = sock.connect_ex((host, port))
        sock.close()
        return result == 0  # 0 means connection successful
    except socket.error:
        return False

def scan_host(host, ports):
    """Scan multiple ports on a host"""
    print(f"Scanning {host}...")
    open_ports = []
    
    for port in ports:
        if scan_port(host, port):
            open_ports.append(port)
            print(f"  Port {port}: OPEN")
        else:
            print(f"  Port {port}: CLOSED")
    
    return open_ports

# Scan common ports
common_ports = [22, 80, 443, 3306, 5432]
open_ports = scan_host("192.168.1.1", common_ports)
print(f"\nOpen ports: {open_ports}")
```

### HTTP Requests: requests Library

**Installing requests**:
```bash
pip install requests
```

**Basic GET Request**:

```python
import requests

# Simple GET request
response = requests.get("https://api.github.com")
print(f"Status Code: {response.status_code}")
print(f"Response: {response.text[:100]}")  # First 100 characters
```

**IT Example: Check Website Status**:

```python
import requests
from datetime import datetime

def check_website(url, timeout=5):
    """Check if a website is accessible"""
    try:
        start_time = datetime.now()
        response = requests.get(url, timeout=timeout)
        end_time = datetime.now()
        
        duration = (end_time - start_time).total_seconds()
        
        return {
            "url": url,
            "status": "online" if response.status_code == 200 else "error",
            "status_code": response.status_code,
            "response_time": duration,
            "timestamp": datetime.now().isoformat()
        }
    except requests.exceptions.RequestException as e:
        return {
            "url": url,
            "status": "offline",
            "error": str(e),
            "timestamp": datetime.now().isoformat()
        }

# Check multiple websites
websites = [
    "https://google.com",
    "https://github.com",
    "https://example.com"
]

for website in websites:
    result = check_website(website)
    print(f"{result['url']}: {result['status']} "
          f"(Response time: {result.get('response_time', 'N/A')}s)")
```

**IT Example: API Monitoring**:

```python
import requests
import time
import json

def monitor_api(api_url, interval=60):
    """Monitor an API endpoint continuously"""
    print(f"Monitoring {api_url} every {interval} seconds...")
    
    while True:
        try:
            response = requests.get(api_url, timeout=10)
            
            if response.status_code == 200:
                print(f"✓ {time.strftime('%H:%M:%S')} - API is healthy")
            else:
                print(f"⚠ {time.strftime('%H:%M:%S')} - API returned {response.status_code}")
                
        except requests.exceptions.RequestException as e:
            print(f"✗ {time.strftime('%H:%M:%S')} - API is down: {e}")
        
        time.sleep(interval)

# Uncomment to run (monitors every 60 seconds)
# monitor_api("https://api.example.com/health")
```

**POST Request with Data**:

```python
import requests

# POST request with JSON data
url = "https://httpbin.org/post"
data = {
    "server_name": "web-01",
    "status": "online",
    "cpu_usage": 45.5
}

response = requests.post(url, json=data)
print(f"Status: {response.status_code}")
print(f"Response: {response.json()}")
```

**Request with Headers and Authentication**:

```python
import requests

# Request with custom headers
headers = {
    "User-Agent": "IT-Monitoring-Script/1.0",
    "Authorization": "Bearer your-token-here"
}

response = requests.get(
    "https://api.example.com/servers",
    headers=headers
)

print(response.json())
```

### System Administration: subprocess Module

**Running System Commands**:

```python
import subprocess

# Run a simple command
result = subprocess.run(["ls", "-la"], capture_output=True, text=True)
print(result.stdout)

# Run command and get return code
result = subprocess.run(["ping", "-c", "4", "google.com"], 
                        capture_output=True, text=True)
print(f"Return code: {result.returncode}")
print(result.stdout)
```

**IT Example: Check Disk Usage**:

```python
import subprocess
import json

def get_disk_usage(path="/"):
    """Get disk usage for a path"""
    try:
        result = subprocess.run(
            ["df", "-h", path],
            capture_output=True,
            text=True,
            check=True
        )
        
        # Parse output (simplified)
        lines = result.stdout.strip().split('\n')
        if len(lines) > 1:
            parts = lines[1].split()
            return {
                "filesystem": parts[0],
                "size": parts[1],
                "used": parts[2],
                "available": parts[3],
                "use_percent": parts[4],
                "mounted": parts[5]
            }
    except subprocess.CalledProcessError as e:
        return {"error": str(e)}

# Check disk usage
disk_info = get_disk_usage("/")
print(f"Disk Usage: {disk_info.get('use_percent', 'N/A')}")
print(f"Available: {disk_info.get('available', 'N/A')}")
```

**IT Example: System Information**:

```python
import subprocess
import platform

def get_system_info():
    """Gather system information"""
    info = {
        "os": platform.system(),
        "os_version": platform.version(),
        "hostname": platform.node(),
        "processor": platform.processor(),
        "python_version": platform.python_version()
    }
    
    # Get uptime (Linux)
    if platform.system() == "Linux":
        try:
            result = subprocess.run(
                ["uptime"],
                capture_output=True,
                text=True,
                check=True
            )
            info["uptime"] = result.stdout.strip()
        except:
            info["uptime"] = "N/A"
    
    return info

# Display system info
system_info = get_system_info()
for key, value in system_info.items():
    print(f"{key}: {value}")
```

### Process Management: psutil Library

**Installing psutil**:
```bash
pip install psutil
```

**System Resource Monitoring**:

```python
import psutil
import time

def monitor_system_resources(duration=60, interval=5):
    """Monitor system resources for a duration"""
    print("Monitoring system resources...")
    print("=" * 60)
    
    start_time = time.time()
    while time.time() - start_time < duration:
        # CPU usage
        cpu_percent = psutil.cpu_percent(interval=1)
        
        # Memory usage
        memory = psutil.virtual_memory()
        memory_percent = memory.percent
        
        # Disk usage
        disk = psutil.disk_usage('/')
        disk_percent = disk.percent
        
        # Print status
        print(f"CPU: {cpu_percent:.1f}% | "
              f"Memory: {memory_percent:.1f}% | "
              f"Disk: {disk_percent:.1f}%")
        
        # Check for high usage
        if cpu_percent > 80:
            print("⚠️  WARNING: High CPU usage!")
        if memory_percent > 80:
            print("⚠️  WARNING: High memory usage!")
        if disk_percent > 80:
            print("⚠️  WARNING: High disk usage!")
        
        time.sleep(interval)

# Monitor for 60 seconds, check every 5 seconds
# monitor_system_resources(duration=60, interval=5)
```

**Process Management**:

```python
import psutil

def list_processes():
    """List all running processes"""
    processes = []
    
    for proc in psutil.process_iter(['pid', 'name', 'cpu_percent', 'memory_percent']):
        try:
            processes.append(proc.info)
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            pass
    
    return processes

def find_process_by_name(name):
    """Find processes by name"""
    matching = []
    for proc in psutil.process_iter(['pid', 'name']):
        try:
            if name.lower() in proc.info['name'].lower():
                matching.append(proc.info)
        except (psutil.NoSuchProcess, psutil.AccessDenied):
            pass
    return matching

# Find Python processes
python_procs = find_process_by_name("python")
print(f"Found {len(python_procs)} Python processes:")
for proc in python_procs:
    print(f"  PID {proc['pid']}: {proc['name']}")
```

**Network Connections**:

```python
import psutil

def list_network_connections():
    """List all network connections"""
    connections = psutil.net_connections(kind='inet')
    
    print("Active Network Connections:")
    print("-" * 60)
    
    for conn in connections:
        if conn.status == 'ESTABLISHED':
            print(f"PID {conn.pid}: {conn.laddr.ip}:{conn.laddr.port} -> "
                  f"{conn.raddr.ip if conn.raddr else 'N/A'}:"
                  f"{conn.raddr.port if conn.raddr else 'N/A'}")
```

### File System Operations: Advanced

**Recursive Directory Operations**:

```python
import os
from pathlib import Path

def find_files_by_extension(directory, extension):
    """Find all files with a specific extension"""
    matches = []
    
    for root, dirs, files in os.walk(directory):
        for file in files:
            if file.endswith(extension):
                full_path = os.path.join(root, file)
                matches.append(full_path)
    
    return matches

# Find all Python files
python_files = find_files_by_extension(".", ".py")
print(f"Found {len(python_files)} Python files")
for file in python_files[:5]:  # Show first 5
    print(f"  {file}")
```

**IT Example: Log File Cleanup**:

```python
import os
import time
from datetime import datetime, timedelta

def cleanup_old_logs(log_directory, days_old=30):
    """Delete log files older than specified days"""
    cutoff_date = datetime.now() - timedelta(days=days_old)
    deleted_count = 0
    total_size_freed = 0
    
    for root, dirs, files in os.walk(log_directory):
        for file in files:
            if file.endswith('.log'):
                file_path = os.path.join(root, file)
                
                # Get file modification time
                mtime = os.path.getmtime(file_path)
                file_date = datetime.fromtimestamp(mtime)
                
                # Delete if older than cutoff
                if file_date < cutoff_date:
                    file_size = os.path.getsize(file_path)
                    os.remove(file_path)
                    deleted_count += 1
                    total_size_freed += file_size
                    print(f"Deleted: {file_path} ({file_size} bytes)")
    
    print(f"\nCleanup complete:")
    print(f"  Files deleted: {deleted_count}")
    print(f"  Space freed: {total_size_freed / (1024*1024):.2f} MB")

# Clean up logs older than 30 days
# cleanup_old_logs("/var/log", days_old=30)
```

### Environment Variables and Configuration

**Working with Environment Variables**:

```python
import os

# Get environment variable
home_dir = os.getenv("HOME")
python_path = os.getenv("PYTHONPATH", "Not set")  # With default

# Set environment variable (for current process)
os.environ["DEBUG"] = "1"

# IT Example: Configuration from environment
class Config:
    def __init__(self):
        self.db_host = os.getenv("DB_HOST", "localhost")
        self.db_port = int(os.getenv("DB_PORT", "3306"))
        self.db_user = os.getenv("DB_USER", "admin")
        self.db_password = os.getenv("DB_PASSWORD", "")
        self.debug = os.getenv("DEBUG", "0") == "1"

# Use configuration
config = Config()
print(f"Database: {config.db_host}:{config.db_port}")
print(f"Debug mode: {config.debug}")
```

### Complete IT Automation Example

```python
# it_automation_demo.py
# Complete example of IT automation

import os
import subprocess
import psutil
import requests
from datetime import datetime

class SystemMonitor:
    """Monitor system health and services"""
    
    def __init__(self):
        self.alerts = []
    
    def check_cpu(self, threshold=80):
        """Check CPU usage"""
        cpu_percent = psutil.cpu_percent(interval=1)
        if cpu_percent > threshold:
            self.alerts.append(f"High CPU: {cpu_percent:.1f}%")
        return cpu_percent
    
    def check_memory(self, threshold=80):
        """Check memory usage"""
        memory = psutil.virtual_memory()
        if memory.percent > threshold:
            self.alerts.append(f"High Memory: {memory.percent:.1f}%")
        return memory.percent
    
    def check_disk(self, path="/", threshold=80):
        """Check disk usage"""
        disk = psutil.disk_usage(path)
        if disk.percent > threshold:
            self.alerts.append(f"High Disk Usage: {disk.percent:.1f}%")
        return disk.percent
    
    def check_service(self, service_url, timeout=5):
        """Check if a web service is responding"""
        try:
            response = requests.get(service_url, timeout=timeout)
            if response.status_code == 200:
                return True, "Service is online"
            else:
                return False, f"Service returned {response.status_code}"
        except Exception as e:
            return False, f"Service is down: {e}"
    
    def run_health_check(self):
        """Run complete health check"""
        print("=" * 60)
        print("SYSTEM HEALTH CHECK")
        print("=" * 60)
        print(f"Time: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}")
        print()
        
        # Check resources
        cpu = self.check_cpu()
        memory = self.check_memory()
        disk = self.check_disk()
        
        print(f"CPU Usage: {cpu:.1f}%")
        print(f"Memory Usage: {memory:.1f}%")
        print(f"Disk Usage: {disk:.1f}%")
        print()
        
        # Check services
        services = [
            "https://google.com",
            "https://github.com"
        ]
        
        print("Service Status:")
        for service in services:
            is_online, message = self.check_service(service)
            status = "✓" if is_online else "✗"
            print(f"  {status} {service}: {message}")
        
        print()
        
        # Show alerts
        if self.alerts:
            print("⚠️  ALERTS:")
            for alert in self.alerts:
                print(f"  - {alert}")
        else:
            print("✓ All systems operational")
        
        print("=" * 60)

# Run health check
monitor = SystemMonitor()
monitor.run_health_check()
```

### Practice Exercises

**Exercise 1: Network Monitor**
```python
# Create a script that:
# - Checks multiple websites
# - Measures response times
# - Logs results to a file
# - Sends alert if any site is down
```

**Exercise 2: System Resource Monitor**
```python
# Create a script that:
# - Monitors CPU, memory, disk usage
# - Logs data every minute
# - Generates report after 1 hour
# - Alerts if thresholds exceeded
```

**Exercise 3: Automated Backup**
```python
# Create a script that:
# - Backs up specified directories
# - Compresses backups
# - Removes backups older than 7 days
# - Logs backup operations
```

### SSH Connections with paramiko

**Installing paramiko**:
```bash
pip install paramiko
```

**Basic SSH Connection**:

```python
import paramiko

def ssh_connect(hostname, username, password, port=22):
    """Connect to server via SSH"""
    ssh = paramiko.SSHClient()
    ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
    
    try:
        ssh.connect(hostname, port=port, username=username, password=password)
        return ssh
    except Exception as e:
        print(f"SSH connection failed: {e}")
        return None

def execute_ssh_command(ssh, command):
    """Execute command on remote server"""
    stdin, stdout, stderr = ssh.exec_command(command)
    return stdout.read().decode(), stderr.read().decode()

# Usage
ssh = ssh_connect("192.168.1.1", "admin", "password")
if ssh:
    output, error = execute_ssh_command(ssh, "uptime")
    print(f"Uptime: {output}")
    ssh.close()
```

**IT Example: Remote Server Management**:

```python
import paramiko
from typing import List, Dict

class RemoteServerManager:
    """Manage remote servers via SSH"""
    
    def __init__(self, hostname, username, password):
        self.hostname = hostname
        self.username = username
        self.password = password
        self.ssh = None
    
    def connect(self):
        """Establish SSH connection"""
        self.ssh = paramiko.SSHClient()
        self.ssh.set_missing_host_key_policy(paramiko.AutoAddPolicy())
        self.ssh.connect(self.hostname, username=self.username, password=self.password)
    
    def execute(self, command: str) -> Dict[str, str]:
        """Execute command and return output"""
        stdin, stdout, stderr = self.ssh.exec_command(command)
        return {
            "stdout": stdout.read().decode(),
            "stderr": stderr.read().decode(),
            "exit_status": stdout.channel.recv_exit_status()
        }
    
    def get_system_info(self) -> Dict:
        """Get system information"""
        uptime = self.execute("uptime")
        disk = self.execute("df -h")
        memory = self.execute("free -h")
        
        return {
            "uptime": uptime["stdout"],
            "disk": disk["stdout"],
            "memory": memory["stdout"]
        }
    
    def close(self):
        """Close SSH connection"""
        if self.ssh:
            self.ssh.close()

# Usage
manager = RemoteServerManager("192.168.1.1", "admin", "password")
manager.connect()
info = manager.get_system_info()
print(info)
manager.close()
```

### Network Device Automation with netmiko

**Installing netmiko**:
```bash
pip install netmiko
```

**Basic Network Device Connection**:

```python
from netmiko import ConnectHandler

# Cisco device
device = {
    'device_type': 'cisco_ios',
    'host': '192.168.1.1',
    'username': 'admin',
    'password': 'password',
}

connection = ConnectHandler(**device)
output = connection.send_command('show version')
print(output)
connection.disconnect()
```

**IT Example: Network Configuration**:

```python
from netmiko import ConnectHandler
from typing import List

class NetworkDeviceManager:
    """Manage network devices"""
    
    def __init__(self, device_type, host, username, password):
        self.device = {
            'device_type': device_type,
            'host': host,
            'username': username,
            'password': password,
        }
        self.connection = None
    
    def connect(self):
        """Connect to device"""
        self.connection = ConnectHandler(**self.device)
    
    def send_command(self, command: str) -> str:
        """Send command to device"""
        return self.connection.send_command(command)
    
    def send_config_set(self, commands: List[str]) -> str:
        """Send configuration commands"""
        return self.connection.send_config_set(commands)
    
    def backup_config(self) -> str:
        """Backup device configuration"""
        return self.send_command('show running-config')
    
    def disconnect(self):
        """Disconnect from device"""
        if self.connection:
            self.connection.disconnect()

# Usage
manager = NetworkDeviceManager('cisco_ios', '192.168.1.1', 'admin', 'password')
manager.connect()
config = manager.backup_config()
print(config)
manager.disconnect()
```

### Email Automation with smtplib

**Sending Emails**:

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from datetime import datetime

def send_email(sender, recipient, subject, body, smtp_server, smtp_port, password):
    """Send email via SMTP"""
    msg = MIMEMultipart()
    msg['From'] = sender
    msg['To'] = recipient
    msg['Subject'] = subject
    msg.attach(MIMEText(body, 'plain'))
    
    try:
        server = smtplib.SMTP(smtp_server, smtp_port)
        server.starttls()
        server.login(sender, password)
        server.send_message(msg)
        server.quit()
        return True
    except Exception as e:
        print(f"Failed to send email: {e}")
        return False

# Usage
send_email(
    "alerts@example.com",
    "admin@example.com",
    "Server Alert",
    "Server web-01 is down!",
    "smtp.gmail.com",
    587,
    "your-password"
)
```

**IT Example: Alert System**:

```python
import smtplib
from email.mime.text import MIMEText
from typing import List
from datetime import datetime

class AlertSystem:
    """Send alerts via email"""
    
    def __init__(self, smtp_server, smtp_port, sender_email, password):
        self.smtp_server = smtp_server
        self.smtp_port = smtp_port
        self.sender_email = sender_email
        self.password = password
    
    def send_alert(self, recipient: str, subject: str, message: str):
        """Send alert email"""
        msg = MIMEText(message)
        msg['From'] = self.sender_email
        msg['To'] = recipient
        msg['Subject'] = subject
        
        try:
            server = smtplib.SMTP(self.smtp_server, self.smtp_port)
            server.starttls()
            server.login(self.sender_email, self.password)
            server.send_message(msg)
            server.quit()
            return True
        except Exception as e:
            print(f"Alert failed: {e}")
            return False
    
    def send_server_down_alert(self, recipient: str, server_name: str):
        """Send server down alert"""
        subject = f"ALERT: {server_name} is DOWN"
        message = f"""
Server Alert
        
Server: {server_name}
Status: DOWN
Time: {datetime.now()}
        
Please investigate immediately.
        """
        return self.send_alert(recipient, subject, message)

# Usage
alert = AlertSystem("smtp.gmail.com", 587, "alerts@example.com", "password")
alert.send_server_down_alert("admin@example.com", "web-01")
```

### DNS Operations

**Using socket for DNS Lookup**:

```python
import socket

def resolve_hostname(hostname):
    """Resolve hostname to IP address"""
    try:
        ip = socket.gethostbyname(hostname)
        return ip
    except socket.gaierror:
        return None

def reverse_lookup(ip):
    """Reverse DNS lookup - IP to hostname"""
    try:
        hostname = socket.gethostbyaddr(ip)[0]
        return hostname
    except socket.herror:
        return None

# Usage
ip = resolve_hostname("google.com")
print(f"Google.com IP: {ip}")

hostname = reverse_lookup("8.8.8.8")
print(f"8.8.8.8 hostname: {hostname}")
```

**Using dnspython for Advanced DNS**:

```python
# Install: pip install dnspython
import dns.resolver

def get_mx_records(domain):
    """Get MX (mail exchange) records"""
    try:
        mx_records = dns.resolver.resolve(domain, 'MX')
        return [(record.preference, str(record.exchange)) for record in mx_records]
    except Exception as e:
        print(f"DNS query failed: {e}")
        return []

def get_all_records(domain):
    """Get all DNS records for domain"""
    records = {}
    record_types = ['A', 'AAAA', 'MX', 'TXT', 'NS', 'CNAME']
    
    for record_type in record_types:
        try:
            answers = dns.resolver.resolve(domain, record_type)
            records[record_type] = [str(rdata) for rdata in answers]
        except:
            pass
    
    return records

# Usage
mx = get_mx_records("example.com")
print(f"MX records: {mx}")

all_records = get_all_records("example.com")
print(f"All records: {all_records}")
```

### Task Scheduling and Cron Jobs

**Using schedule Library**:

```python
# Install: pip install schedule
import schedule
import time

def backup_database():
    """Backup database"""
    print(f"Backing up database at {time.strftime('%Y-%m-%d %H:%M:%S')}")

def check_servers():
    """Check server status"""
    print(f"Checking servers at {time.strftime('%Y-%m-%d %H:%M:%S')}")

# Schedule tasks
schedule.every().day.at("02:00").do(backup_database)
schedule.every(30).minutes.do(check_servers)

# Run scheduler
while True:
    schedule.run_pending()
    time.sleep(60)
```

**IT Example: Automated Task Scheduler**:

```python
import schedule
import time
from datetime import datetime

class TaskScheduler:
    """Schedule and run IT tasks"""
    
    def __init__(self):
        self.tasks = []
    
    def add_daily_task(self, task_func, time_str, task_name):
        """Add daily task"""
        schedule.every().day.at(time_str).do(self._run_task, task_func, task_name)
        self.tasks.append({"name": task_name, "schedule": f"Daily at {time_str}"})
    
    def add_interval_task(self, task_func, minutes, task_name):
        """Add task that runs every N minutes"""
        schedule.every(minutes).minutes.do(self._run_task, task_func, task_name)
        self.tasks.append({"name": task_name, "schedule": f"Every {minutes} minutes"})
    
    def _run_task(self, task_func, task_name):
        """Run task with logging"""
        print(f"[{datetime.now()}] Running task: {task_name}")
        try:
            task_func()
            print(f"[{datetime.now()}] Task completed: {task_name}")
        except Exception as e:
            print(f"[{datetime.now()}] Task failed: {task_name} - {e}")
    
    def list_tasks(self):
        """List all scheduled tasks"""
        print("Scheduled Tasks:")
        for task in self.tasks:
            print(f"  - {task['name']}: {task['schedule']}")
    
    def run(self):
        """Run scheduler"""
        print("Task scheduler started...")
        self.list_tasks()
        while True:
            schedule.run_pending()
            time.sleep(60)

# Usage
def backup():
    print("Performing backup...")

def monitor():
    print("Monitoring servers...")

scheduler = TaskScheduler()
scheduler.add_daily_task(backup, "02:00", "Database Backup")
scheduler.add_interval_task(monitor, 15, "Server Monitoring")
# scheduler.run()  # Uncomment to start scheduler
```

### Section Summary

- ✅ Socket programming for network communication
- ✅ HTTP requests with requests library
- ✅ SSH connections with paramiko
- ✅ Network device automation with netmiko
- ✅ Email automation with smtplib
- ✅ DNS operations
- ✅ System commands with subprocess
- ✅ Process management with psutil
- ✅ File system operations
- ✅ Environment variables
- ✅ Task scheduling and cron jobs
- ✅ Complete automation examples

**Key IT Applications**:
- Network monitoring and scanning
- System health monitoring
- Service availability checks
- Resource management
- Automated maintenance tasks
- Configuration management
- Remote server management
- Network device configuration
- Alert systems

**Next**: We'll learn how to work with APIs and web services!

---

<a name="section-16-apis"></a>
## Section 16: Working with APIs and Web Services
**Estimated Time: 2-3 hours**

### Introduction to APIs

**What is an API?**
API stands for Application Programming Interface. Think of it as a menu in a restaurant - it shows you what dishes (data/services) are available and how to order them, but you don't need to know how the kitchen (server) prepares them.

**Why APIs Matter in IT**:
- **Integration**: Connect different systems and services
- **Automation**: Automate tasks across multiple platforms
- **Monitoring**: Check service health and status
- **Data Collection**: Gather information from various sources
- **Configuration**: Manage systems remotely

**Types of APIs**:
- **REST APIs**: Most common, uses HTTP methods
- **GraphQL**: Flexible data querying
- **SOAP**: Older, XML-based (less common now)

### REST API Basics

**HTTP Methods**:
- **GET**: Retrieve data (read-only)
- **POST**: Create new data
- **PUT**: Update existing data (full update)
- **PATCH**: Update existing data (partial update)
- **DELETE**: Remove data

**REST API Example**:

```python
import requests

# GET request - retrieve data
response = requests.get("https://api.github.com/users/octocat")
user_data = response.json()
print(f"User: {user_data['login']}")
print(f"Followers: {user_data['followers']}")

# POST request - create data
new_data = {
    "name": "New Server",
    "status": "online",
    "ip": "192.168.1.100"
}
response = requests.post("https://api.example.com/servers", json=new_data)
print(f"Created server: {response.json()}")

# PUT request - update data
update_data = {"status": "offline"}
response = requests.put("https://api.example.com/servers/1", json=update_data)

# DELETE request - remove data
response = requests.delete("https://api.example.com/servers/1")
```

### API Authentication

**API Key Authentication**:

```python
import requests

# API key in header
api_key = "your-api-key-here"
headers = {
    "X-API-Key": api_key
}

response = requests.get(
    "https://api.example.com/data",
    headers=headers
)
```

**Bearer Token Authentication**:

```python
import requests

# Bearer token in Authorization header
token = "your-bearer-token-here"
headers = {
    "Authorization": f"Bearer {token}"
}

response = requests.get(
    "https://api.example.com/protected",
    headers=headers
)
```

**Basic Authentication**:

```python
import requests
from requests.auth import HTTPBasicAuth

# Basic auth (username and password)
response = requests.get(
    "https://api.example.com/data",
    auth=HTTPBasicAuth("username", "password")
)

# Or simpler:
response = requests.get(
    "https://api.example.com/data",
    auth=("username", "password")
)
```

**IT Example: API Client Class**:

```python
import requests
from typing import Optional, Dict, Any

class APIClient:
    """Generic API client for IT operations"""
    
    def __init__(self, base_url: str, api_key: Optional[str] = None):
        self.base_url = base_url.rstrip('/')
        self.api_key = api_key
        self.session = requests.Session()
        
        if api_key:
            self.session.headers.update({
                "X-API-Key": api_key
            })
    
    def get(self, endpoint: str, params: Optional[Dict] = None) -> Dict[Any, Any]:
        """GET request"""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        response = self.session.get(url, params=params)
        response.raise_for_status()  # Raise exception for bad status codes
        return response.json()
    
    def post(self, endpoint: str, data: Dict[Any, Any]) -> Dict[Any, Any]:
        """POST request"""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        response = self.session.post(url, json=data)
        response.raise_for_status()
        return response.json()
    
    def put(self, endpoint: str, data: Dict[Any, Any]) -> Dict[Any, Any]:
        """PUT request"""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        response = self.session.put(url, json=data)
        response.raise_for_status()
        return response.json()
    
    def delete(self, endpoint: str) -> bool:
        """DELETE request"""
        url = f"{self.base_url}/{endpoint.lstrip('/')}"
        response = self.session.delete(url)
        response.raise_for_status()
        return response.status_code == 204

# Usage
client = APIClient("https://api.example.com", api_key="your-key")
servers = client.get("/servers")
new_server = client.post("/servers", {"name": "web-03", "ip": "192.168.1.3"})
```

### Handling API Responses

**Response Status Codes**:

```python
import requests

response = requests.get("https://api.example.com/data")

# Check status code
if response.status_code == 200:
    print("Success!")
elif response.status_code == 404:
    print("Not found")
elif response.status_code == 401:
    print("Unauthorized")
elif response.status_code == 500:
    print("Server error")

# Or use raise_for_status()
try:
    response.raise_for_status()  # Raises exception for 4xx/5xx
    data = response.json()
except requests.exceptions.HTTPError as e:
    print(f"HTTP Error: {e}")
```

**Error Handling**:

```python
import requests
from requests.exceptions import RequestException, Timeout, ConnectionError

def safe_api_call(url, timeout=5):
    """Make API call with proper error handling"""
    try:
        response = requests.get(url, timeout=timeout)
        response.raise_for_status()
        return response.json()
    except Timeout:
        print(f"Request to {url} timed out")
        return None
    except ConnectionError:
        print(f"Could not connect to {url}")
        return None
    except requests.exceptions.HTTPError as e:
        print(f"HTTP error: {e}")
        return None
    except RequestException as e:
        print(f"Request failed: {e}")
        return None

# Use it
data = safe_api_call("https://api.example.com/data")
```

### Pagination

**Handling Paginated Responses**:

```python
import requests

def get_all_pages(base_url, params=None):
    """Get all pages from a paginated API"""
    all_data = []
    page = 1
    
    while True:
        if params is None:
            params = {}
        params['page'] = page
        
        response = requests.get(base_url, params=params)
        response.raise_for_status()
        data = response.json()
        
        # Adjust based on API structure
        items = data.get('results', data.get('data', []))
        all_data.extend(items)
        
        # Check if there are more pages
        if not data.get('has_next', False):
            break
        
        page += 1
    
    return all_data

# Get all servers from paginated API
all_servers = get_all_pages("https://api.example.com/servers")
print(f"Total servers: {len(all_servers)}")
```

### Rate Limiting

**Handling Rate Limits**:

```python
import requests
import time

class RateLimitedClient:
    """API client that respects rate limits"""
    
    def __init__(self, base_url, requests_per_second=10):
        self.base_url = base_url
        self.min_interval = 1.0 / requests_per_second
        self.last_request_time = 0
        self.session = requests.Session()
    
    def _wait_if_needed(self):
        """Wait if needed to respect rate limit"""
        current_time = time.time()
        time_since_last = current_time - self.last_request_time
        
        if time_since_last < self.min_interval:
            sleep_time = self.min_interval - time_since_last
            time.sleep(sleep_time)
        
        self.last_request_time = time.time()
    
    def get(self, endpoint):
        """GET request with rate limiting"""
        self._wait_if_needed()
        url = f"{self.base_url}/{endpoint}"
        return self.session.get(url)

# Use rate-limited client
client = RateLimitedClient("https://api.example.com", requests_per_second=5)
for i in range(10):
    response = client.get(f"/data/{i}")
    print(f"Request {i+1} completed")
```

### IT Example: Service Health Monitor

```python
import requests
import time
from datetime import datetime
from typing import List, Dict

class ServiceHealthMonitor:
    """Monitor health of multiple services via API"""
    
    def __init__(self):
        self.services = []
        self.results = []
    
    def add_service(self, name: str, health_endpoint: str, api_key: str = None):
        """Add a service to monitor"""
        self.services.append({
            "name": name,
            "endpoint": health_endpoint,
            "api_key": api_key
        })
    
    def check_service(self, service: Dict) -> Dict:
        """Check a single service"""
        headers = {}
        if service.get("api_key"):
            headers["X-API-Key"] = service["api_key"]
        
        try:
            start_time = time.time()
            response = requests.get(
                service["endpoint"],
                headers=headers,
                timeout=5
            )
            response_time = time.time() - start_time
            
            return {
                "name": service["name"],
                "status": "healthy" if response.status_code == 200 else "unhealthy",
                "status_code": response.status_code,
                "response_time": response_time,
                "timestamp": datetime.now().isoformat()
            }
        except Exception as e:
            return {
                "name": service["name"],
                "status": "down",
                "error": str(e),
                "timestamp": datetime.now().isoformat()
            }
    
    def check_all(self):
        """Check all services"""
        print("Checking service health...")
        print("=" * 60)
        
        for service in self.services:
            result = self.check_service(service)
            self.results.append(result)
            
            status_icon = "✓" if result["status"] == "healthy" else "✗"
            print(f"{status_icon} {result['name']}: {result['status']}")
            if "response_time" in result:
                print(f"   Response time: {result['response_time']:.3f}s")
        
        print("=" * 60)
        return self.results

# Usage
monitor = ServiceHealthMonitor()
monitor.add_service("API Service", "https://api.example.com/health")
monitor.add_service("Database", "https://db.example.com/health", api_key="key123")
monitor.check_all()
```

### Practice Exercises

**Exercise 1: API Client**
```python
# Create an API client that:
# - Handles authentication
# - Implements retry logic
# - Logs all requests
# - Handles errors gracefully
```

**Exercise 2: Service Monitor**
```python
# Create a service monitor that:
# - Checks multiple services
# - Stores results in a file
# - Sends alerts for failures
# - Generates reports
```

**Exercise 3: Data Collector**
```python
# Create a script that:
# - Fetches data from an API
# - Handles pagination
# - Saves data to JSON file
# - Respects rate limits
```

### Webhooks

**What are Webhooks?**
Webhooks are HTTP callbacks - a way for an application to provide real-time information to another application. Think of it like a doorbell: when something happens, it "rings" your application.

**Receiving Webhooks with Flask**:

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/webhook', methods=['POST'])
def webhook_handler():
    """Handle incoming webhook"""
    data = request.json
    
    # Process webhook data
    event_type = data.get('event')
    payload = data.get('data')
    
    if event_type == 'server.down':
        print(f"Alert: Server {payload['server']} is down!")
        # Send notification, log event, etc.
    
    return jsonify({"status": "received"}), 200

if __name__ == '__main__':
    app.run(port=5000)
```

**IT Example: Webhook Receiver**:

```python
from flask import Flask, request, jsonify
import logging

app = Flask(__name__)
logging.basicConfig(level=logging.INFO)

class WebhookHandler:
    """Handle various webhook events"""
    
    def __init__(self):
        self.events = []
    
    def handle_server_event(self, event_data):
        """Handle server-related events"""
        server_name = event_data.get('server')
        status = event_data.get('status')
        logging.info(f"Server {server_name} status: {status}")
        self.events.append(event_data)
    
    def handle_alert_event(self, event_data):
        """Handle alert events"""
        alert_level = event_data.get('level')
        message = event_data.get('message')
        logging.warning(f"Alert [{alert_level}]: {message}")
        self.events.append(event_data)

handler = WebhookHandler()

@app.route('/webhook', methods=['POST'])
def webhook():
    """Receive and process webhooks"""
    data = request.json
    event_type = data.get('type')
    
    if event_type == 'server':
        handler.handle_server_event(data)
    elif event_type == 'alert':
        handler.handle_alert_event(data)
    
    return jsonify({"status": "ok"}), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### Web Scraping with BeautifulSoup

**Installing BeautifulSoup**:
```bash
pip install beautifulsoup4 requests
```

**Basic Web Scraping**:

```python
from bs4 import BeautifulSoup
import requests

def scrape_website(url):
    """Scrape content from website"""
    response = requests.get(url)
    soup = BeautifulSoup(response.content, 'html.parser')
    
    # Find all links
    links = soup.find_all('a')
    for link in links:
        print(link.get('href'))
    
    # Find specific elements
    titles = soup.find_all('h1')
    for title in titles:
        print(title.text)

# Usage
scrape_website("https://example.com")
```

**IT Example: Scraping Server Status Page**:

```python
from bs4 import BeautifulSoup
import requests
from typing import List, Dict

class StatusPageScraper:
    """Scrape server status from status page"""
    
    def __init__(self, status_url):
        self.status_url = status_url
    
    def get_server_status(self) -> List[Dict]:
        """Get server status from status page"""
        response = requests.get(self.status_url)
        soup = BeautifulSoup(response.content, 'html.parser')
        
        servers = []
        # Find server status elements (adjust selectors based on actual page)
        status_items = soup.find_all('div', class_='server-status')
        
        for item in status_items:
            name = item.find('span', class_='server-name').text
            status = item.find('span', class_='status').text
            servers.append({"name": name, "status": status})
        
        return servers

# Usage
scraper = StatusPageScraper("https://status.example.com")
servers = scraper.get_server_status()
for server in servers:
    print(f"{server['name']}: {server['status']}")
```

### Working with XML

**Parsing XML**:

```python
import xml.etree.ElementTree as ET

# Parse XML from string
xml_string = """
<servers>
    <server name="web-01" status="online">
        <ip>192.168.1.1</ip>
        <port>80</port>
    </server>
    <server name="db-01" status="offline">
        <ip>192.168.1.10</ip>
        <port>3306</port>
    </server>
</servers>
"""

root = ET.fromstring(xml_string)

# Access elements
for server in root.findall('server'):
    name = server.get('name')
    status = server.get('status')
    ip = server.find('ip').text
    port = server.find('port').text
    print(f"{name}: {status} - {ip}:{port}")
```

**Creating XML**:

```python
import xml.etree.ElementTree as ET

def create_server_xml(servers):
    """Create XML from server data"""
    root = ET.Element("servers")
    
    for server in servers:
        server_elem = ET.SubElement(root, "server")
        server_elem.set("name", server["name"])
        server_elem.set("status", server["status"])
        
        ip_elem = ET.SubElement(server_elem, "ip")
        ip_elem.text = server["ip"]
        
        port_elem = ET.SubElement(server_elem, "port")
        port_elem.text = str(server["port"])
    
    return ET.tostring(root, encoding='unicode')

# Usage
servers = [
    {"name": "web-01", "status": "online", "ip": "192.168.1.1", "port": 80},
    {"name": "db-01", "status": "offline", "ip": "192.168.1.10", "port": 3306}
]

xml_output = create_server_xml(servers)
print(xml_output)
```

### Building REST APIs with Flask

**Basic Flask REST API**:

```python
from flask import Flask, jsonify, request
from datetime import datetime

app = Flask(__name__)

# In-memory storage (use database in production)
servers = {}

@app.route('/api/servers', methods=['GET'])
def get_servers():
    """Get all servers"""
    return jsonify(list(servers.values()))

@app.route('/api/servers', methods=['POST'])
def create_server():
    """Create a new server"""
    data = request.json
    
    server = {
        "name": data["name"],
        "ip": data["ip"],
        "port": data.get("port", 80),
        "status": "offline",
        "created_at": datetime.now().isoformat()
    }
    
    servers[data["name"]] = server
    return jsonify(server), 201

@app.route('/api/servers/<name>', methods=['GET'])
def get_server(name):
    """Get specific server"""
    if name not in servers:
        return jsonify({"error": "Server not found"}), 404
    return jsonify(servers[name])

@app.route('/api/servers/<name>', methods=['PUT'])
def update_server(name):
    """Update server"""
    if name not in servers:
        return jsonify({"error": "Server not found"}), 404
    
    data = request.json
    servers[name].update(data)
    servers[name]["updated_at"] = datetime.now().isoformat()
    
    return jsonify(servers[name])

@app.route('/api/servers/<name>', methods=['DELETE'])
def delete_server(name):
    """Delete server"""
    if name not in servers:
        return jsonify({"error": "Server not found"}), 404
    
    del servers[name]
    return jsonify({"message": "Server deleted"}), 204

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

### OpenAPI/Swagger Documentation

**Adding Swagger to Flask**:

```python
# Install: pip install flask-swagger-ui

from flask import Flask
from flask_swagger_ui import get_swaggerui_blueprint

app = Flask(__name__)

# Swagger configuration
SWAGGER_URL = '/api/docs'
API_URL = '/static/swagger.json'

swaggerui_blueprint = get_swaggerui_blueprint(
    SWAGGER_URL,
    API_URL,
    config={'app_name': "Server Management API"}
)

app.register_blueprint(swaggerui_blueprint, url_prefix=SWAGGER_URL)

# Your API routes here...

if __name__ == '__main__':
    app.run(debug=True)
```

### Section Summary

- ✅ REST API concepts and HTTP methods
- ✅ API authentication (keys, tokens, basic auth)
- ✅ Handling API responses and errors
- ✅ Pagination handling
- ✅ Rate limiting
- ✅ Webhooks for real-time notifications
- ✅ Web scraping with BeautifulSoup
- ✅ Working with XML
- ✅ Building REST APIs with Flask
- ✅ OpenAPI/Swagger documentation
- ✅ Complete API client examples

**Key IT Applications**:
- Service health monitoring
- Configuration management via APIs
- Data collection and integration
- Automated system management
- Cloud service integration
- Real-time event handling
- Web data extraction
- API development

**Next**: We'll learn database operations with Python!

---

<a name="section-17-databases"></a>
## Section 17: Database Operations with Python
**Estimated Time: 2-3 hours**

> **💾 Related Reading**: For database concepts and SQL basics, see the [Databases: SQL vs NoSQL](Databases:-SQL-vs-NoSQL,-indexing,-normalization,-transactions.) guide.

### Introduction to Databases in Python

Databases are essential in IT for storing and managing data. Python makes working with databases easy with various libraries and tools.

**Why Databases Matter in IT**:
- **Data Storage**: Store configuration, logs, user data
- **Monitoring**: Track system metrics and events
- **Reporting**: Generate reports from stored data
- **Automation**: Store automation state and results

**Types of Databases**:
- **SQLite**: File-based, perfect for small applications
- **MySQL/MariaDB**: Popular open-source database
- **PostgreSQL**: Advanced open-source database
- **NoSQL**: MongoDB, Redis (for specific use cases)

### SQLite: Simple File-Based Database

**SQLite** is perfect for learning and small applications. It stores everything in a single file - no server needed!

**Basic SQLite Operations**:

```python
import sqlite3

# Connect to database (creates if doesn't exist)
conn = sqlite3.connect("servers.db")
cursor = conn.cursor()

# Create table
cursor.execute("""
    CREATE TABLE IF NOT EXISTS servers (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        ip TEXT NOT NULL,
        port INTEGER,
        status TEXT
    )
""")

# Insert data
cursor.execute("""
    INSERT INTO servers (name, ip, port, status)
    VALUES (?, ?, ?, ?)
""", ("web-01", "192.168.1.1", 80, "online"))

# Commit changes
conn.commit()

# Query data
cursor.execute("SELECT * FROM servers")
rows = cursor.fetchall()
for row in rows:
    print(row)

# Close connection
conn.close()
```

**IT Example: Server Inventory Database**:

```python
import sqlite3
from datetime import datetime

class ServerDatabase:
    """Database manager for server inventory"""
    
    def __init__(self, db_file="servers.db"):
        self.db_file = db_file
        self.init_database()
    
    def init_database(self):
        """Initialize database with tables"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS servers (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT UNIQUE NOT NULL,
                ip TEXT NOT NULL,
                port INTEGER,
                status TEXT,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)
        
        conn.commit()
        conn.close()
    
    def add_server(self, name, ip, port=80, status="offline"):
        """Add a new server"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        
        try:
            cursor.execute("""
                INSERT INTO servers (name, ip, port, status)
                VALUES (?, ?, ?, ?)
            """, (name, ip, port, status))
            conn.commit()
            return True
        except sqlite3.IntegrityError:
            return False  # Server name already exists
        finally:
            conn.close()
    
    def get_all_servers(self):
        """Get all servers"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        
        cursor.execute("SELECT * FROM servers")
        rows = cursor.fetchall()
        
        conn.close()
        return rows
    
    def update_server_status(self, name, status):
        """Update server status"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        
        cursor.execute("""
            UPDATE servers 
            SET status = ?, updated_at = CURRENT_TIMESTAMP
            WHERE name = ?
        """, (status, name))
        
        conn.commit()
        conn.close()
    
    def get_online_servers(self):
        """Get all online servers"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        
        cursor.execute("SELECT * FROM servers WHERE status = 'online'")
        rows = cursor.fetchall()
        
        conn.close()
        return rows

# Usage
db = ServerDatabase()
db.add_server("web-01", "192.168.1.1", 80, "online")
db.add_server("db-01", "192.168.1.10", 3306, "online")

servers = db.get_all_servers()
print("All servers:")
for server in servers:
    print(f"  {server[1]} ({server[2]}:{server[3]}) - {server[4]}")
```

### MySQL/MariaDB Operations

**Installing MySQL Connector**:
```bash
pip install mysql-connector-python
# or
pip install pymysql
```

**Basic MySQL Operations**:

```python
import mysql.connector
from mysql.connector import Error

def connect_to_mysql(host, database, user, password):
    """Connect to MySQL database"""
    try:
        connection = mysql.connector.connect(
            host=host,
            database=database,
            user=user,
            password=password
        )
        return connection
    except Error as e:
        print(f"Error connecting to MySQL: {e}")
        return None

def execute_query(connection, query, params=None):
    """Execute a query"""
    cursor = connection.cursor()
    try:
        if params:
            cursor.execute(query, params)
        else:
            cursor.execute(query)
        
        # For SELECT queries
        if query.strip().upper().startswith('SELECT'):
            return cursor.fetchall()
        else:
            connection.commit()
            return cursor.rowcount
    except Error as e:
        print(f"Error executing query: {e}")
        return None
    finally:
        cursor.close()

# Usage
conn = connect_to_mysql("localhost", "it_db", "admin", "password")
if conn:
    # Insert data
    execute_query(conn, """
        INSERT INTO servers (name, ip, port)
        VALUES (%s, %s, %s)
    """, ("web-01", "192.168.1.1", 80))
    
    # Query data
    results = execute_query(conn, "SELECT * FROM servers")
    for row in results:
        print(row)
    
    conn.close()
```

### PostgreSQL Operations

**Installing PostgreSQL Connector**:
```bash
pip install psycopg2-binary
```

**Basic PostgreSQL Operations**:

```python
import psycopg2
from psycopg2 import sql

def connect_to_postgres(host, database, user, password, port=5432):
    """Connect to PostgreSQL database"""
    try:
        connection = psycopg2.connect(
            host=host,
            database=database,
            user=user,
            password=password,
            port=port
        )
        return connection
    except psycopg2.Error as e:
        print(f"Error connecting to PostgreSQL: {e}")
        return None

# Usage similar to MySQL
conn = connect_to_postgres("localhost", "it_db", "admin", "password")
if conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM servers")
    rows = cursor.fetchall()
    conn.close()
```

### Database Best Practices

**Using Context Managers**:

```python
import sqlite3
from contextlib import contextmanager

@contextmanager
def get_db_connection(db_file):
    """Context manager for database connections"""
    conn = sqlite3.connect(db_file)
    try:
        yield conn
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        conn.close()

# Use it
with get_db_connection("servers.db") as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM servers")
    rows = cursor.fetchall()
# Connection automatically closed
```

**Prepared Statements (Prevent SQL Injection)**:

```python
import sqlite3

# ❌ BAD - Vulnerable to SQL injection
name = "web-01'; DROP TABLE servers; --"
cursor.execute(f"SELECT * FROM servers WHERE name = '{name}'")

# ✅ GOOD - Safe with parameters
name = "web-01'; DROP TABLE servers; --"
cursor.execute("SELECT * FROM servers WHERE name = ?", (name,))
# The malicious code is treated as data, not SQL
```

**Connection Pooling** (for production):

```python
from mysql.connector import pooling

# Create connection pool
config = {
    'user': 'admin',
    'password': 'password',
    'host': 'localhost',
    'database': 'it_db',
    'pool_name': 'mypool',
    'pool_size': 5
}

pool = pooling.MySQLConnectionPool(**config)

# Get connection from pool
conn = pool.get_connection()
cursor = conn.cursor()
cursor.execute("SELECT * FROM servers")
conn.close()  # Returns connection to pool
```

### Practice Exercises

**Exercise 1: Log Database**
```python
# Create a database to store log entries:
# - Timestamp
# - Log level (INFO, WARNING, ERROR)
# - Message
# - Source (server name)
# - Add functions to query by level, date range, source
```

**Exercise 2: Monitoring Database**
```python
# Create a database to store monitoring data:
# - Server metrics (CPU, memory, disk)
# - Timestamps
# - Add functions to:
#   - Store metrics
#   - Query average metrics
#   - Find peak usage times
```

**Exercise 3: Configuration Database**
```python
# Create a database for server configurations:
# - Server settings
# - Version history
# - Add functions to:
#   - Store configurations
#   - Retrieve latest config
#   - Compare configurations
```

### ORM Basics with SQLAlchemy

**Installing SQLAlchemy**:
```bash
pip install sqlalchemy
```

**Basic SQLAlchemy Setup**:

```python
from sqlalchemy import create_engine, Column, Integer, String
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

Base = declarative_base()

class Server(Base):
    __tablename__ = 'servers'
    
    id = Column(Integer, primary_key=True)
    name = Column(String(50), unique=True, nullable=False)
    ip = Column(String(15), nullable=False)
    port = Column(Integer, default=80)
    status = Column(String(20), default='offline')

# Create engine
engine = create_engine('sqlite:///servers.db')
Base.metadata.create_all(engine)

# Create session
Session = sessionmaker(bind=engine)
session = Session()

# Create server
new_server = Server(name="web-01", ip="192.168.1.1", port=80, status="online")
session.add(new_server)
session.commit()

# Query servers
servers = session.query(Server).all()
for server in servers:
    print(f"{server.name}: {server.ip}:{server.port}")

session.close()
```

**IT Example: Server Management with ORM**:

```python
from sqlalchemy import create_engine, Column, Integer, String, DateTime
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from datetime import datetime

Base = declarative_base()

class Server(Base):
    __tablename__ = 'servers'
    
    id = Column(Integer, primary_key=True)
    name = Column(String(50), unique=True, nullable=False)
    ip = Column(String(15), nullable=False)
    port = Column(Integer, default=80)
    status = Column(String(20), default='offline')
    created_at = Column(DateTime, default=datetime.now)
    updated_at = Column(DateTime, onupdate=datetime.now)

class ServerManager:
    """Manage servers using ORM"""
    
    def __init__(self, database_url='sqlite:///servers.db'):
        self.engine = create_engine(database_url)
        Base.metadata.create_all(self.engine)
        Session = sessionmaker(bind=self.engine)
        self.session = Session()
    
    def add_server(self, name, ip, port=80):
        """Add a new server"""
        server = Server(name=name, ip=ip, port=port)
        self.session.add(server)
        self.session.commit()
        return server
    
    def get_server(self, name):
        """Get server by name"""
        return self.session.query(Server).filter_by(name=name).first()
    
    def update_status(self, name, status):
        """Update server status"""
        server = self.get_server(name)
        if server:
            server.status = status
            server.updated_at = datetime.now()
            self.session.commit()
            return True
        return False
    
    def get_online_servers(self):
        """Get all online servers"""
        return self.session.query(Server).filter_by(status='online').all()
    
    def close(self):
        """Close session"""
        self.session.close()

# Usage
manager = ServerManager()
manager.add_server("web-01", "192.168.1.1", 80)
manager.update_status("web-01", "online")
online_servers = manager.get_online_servers()
manager.close()
```

### NoSQL Databases

**MongoDB with pymongo**:

```python
# Install: pip install pymongo

from pymongo import MongoClient
from datetime import datetime

# Connect to MongoDB
client = MongoClient('mongodb://localhost:27017/')
db = client['it_database']
servers_collection = db['servers']

# Insert document
server = {
    "name": "web-01",
    "ip": "192.168.1.1",
    "port": 80,
    "status": "online",
    "created_at": datetime.now()
}
servers_collection.insert_one(server)

# Query documents
online_servers = servers_collection.find({"status": "online"})
for server in online_servers:
    print(f"{server['name']}: {server['ip']}")

# Update document
servers_collection.update_one(
    {"name": "web-01"},
    {"$set": {"status": "offline"}}
)
```

**Redis for Caching**:

```python
# Install: pip install redis

import redis
import json

# Connect to Redis
r = redis.Redis(host='localhost', port=6379, db=0)

# Store server status
server_status = {
    "name": "web-01",
    "status": "online",
    "cpu": 45.5,
    "memory": 62.3
}
r.set("server:web-01", json.dumps(server_status), ex=3600)  # Expire in 1 hour

# Retrieve server status
cached = r.get("server:web-01")
if cached:
    status = json.loads(cached)
    print(f"{status['name']}: {status['status']}")

# Cache with expiration
r.setex("server:web-02", 300, json.dumps({"status": "online"}))  # 5 minutes
```

**IT Example: Caching System**:

```python
import redis
import json
import time

class CacheManager:
    """Manage caching with Redis"""
    
    def __init__(self, host='localhost', port=6379):
        self.redis = redis.Redis(host=host, port=port, db=0)
    
    def cache_server_status(self, server_name, status, ttl=300):
        """Cache server status"""
        key = f"server:{server_name}"
        self.redis.setex(key, ttl, json.dumps(status))
    
    def get_cached_status(self, server_name):
        """Get cached server status"""
        key = f"server:{server_name}"
        cached = self.redis.get(key)
        if cached:
            return json.loads(cached)
        return None
    
    def invalidate_cache(self, server_name):
        """Remove from cache"""
        key = f"server:{server_name}"
        self.redis.delete(key)

# Usage
cache = CacheManager()
cache.cache_server_status("web-01", {"status": "online", "cpu": 45}, ttl=600)
status = cache.get_cached_status("web-01")
print(status)
```

### Database Migrations

**Using Alembic (SQLAlchemy migrations)**:

```python
# Install: pip install alembic

# Initialize Alembic
# alembic init alembic

# Create migration
# alembic revision --autogenerate -m "Add servers table"

# Apply migrations
# alembic upgrade head

# Rollback
# alembic downgrade -1
```

**IT Example: Migration Script**:

```python
from sqlalchemy import create_engine, text

def run_migration(connection_string, migration_sql):
    """Run database migration"""
    engine = create_engine(connection_string)
    
    with engine.connect() as conn:
        # Run migration SQL
        conn.execute(text(migration_sql))
        conn.commit()
        print("Migration completed successfully")

# Example migration
migration_sql = """
ALTER TABLE servers ADD COLUMN last_checked TIMESTAMP;
CREATE INDEX idx_status ON servers(status);
"""

# run_migration('sqlite:///servers.db', migration_sql)
```

### Query Optimization

**Using Indexes**:

```python
from sqlalchemy import Index

# Create index for faster queries
Index('idx_server_status', Server.status)
Index('idx_server_ip', Server.ip)

# Query with index
online_servers = session.query(Server).filter(Server.status == 'online').all()
```

**Connection Pooling (Detailed)**:

```python
from sqlalchemy import create_engine, pool

# Configure connection pool
engine = create_engine(
    'mysql://user:password@localhost/db',
    pool_size=10,  # Number of connections to maintain
    max_overflow=20,  # Maximum overflow connections
    pool_pre_ping=True,  # Verify connections before using
    pool_recycle=3600  # Recycle connections after 1 hour
)
```

### Section Summary

- ✅ SQLite for simple databases
- ✅ MySQL/MariaDB operations
- ✅ PostgreSQL operations
- ✅ ORM basics with SQLAlchemy
- ✅ NoSQL databases (MongoDB, Redis)
- ✅ Database connection pooling
- ✅ Database migrations
- ✅ Query optimization
- ✅ Database best practices
- ✅ Connection management
- ✅ SQL injection prevention

**Key IT Applications**:
- Server inventory management
- Log storage and analysis
- Monitoring data storage
- Configuration management
- Audit trails

**Next**: We'll learn security and best practices!

---

<a name="section-18-security"></a>
## Section 18: Security and Best Practices
**Estimated Time: 2-3 hours**

### Introduction to Security in Python

Security is critical in IT. A single vulnerability can compromise entire systems. This section teaches you how to write secure Python code and protect your applications.

**Why Security Matters**:
- **Data Protection**: Protect sensitive information
- **System Integrity**: Prevent unauthorized access
- **Compliance**: Meet security regulations
- **Trust**: Build reliable, secure systems

### Input Validation and Sanitization

**Why Validate Input?**
Never trust user input! Always validate and sanitize data from external sources.

```python
import re

def validate_ip_address(ip_string):
    """Validate IP address format"""
    pattern = r'^(\d{1,3}\.){3}\d{1,3}$'
    if not re.match(pattern, ip_string):
        return False
    
    # Check each octet is 0-255
    parts = ip_string.split('.')
    for part in parts:
        num = int(part)
        if not 0 <= num <= 255:
            return False
    
    return True

def validate_port(port_string):
    """Validate port number"""
    try:
        port = int(port_string)
        return 1 <= port <= 65535
    except ValueError:
        return False

# Use validation
user_input = input("Enter IP address: ")
if validate_ip_address(user_input):
    print(f"Valid IP: {user_input}")
else:
    print("Invalid IP address!")
```

**Sanitizing Input**:

```python
import html

def sanitize_html(user_input):
    """Escape HTML to prevent XSS"""
    return html.escape(user_input)

# User input that could be malicious
user_input = "<script>alert('XSS')</script>"
safe_input = sanitize_html(user_input)
print(safe_input)  # &lt;script&gt;alert('XSS')&lt;/script&gt;
```

### Password Security

**Hashing Passwords**:

```python
import hashlib
import secrets

def hash_password(password, salt=None):
    """Hash a password with salt"""
    if salt is None:
        salt = secrets.token_hex(16)  # Generate random salt
    
    # Combine password and salt
    combined = password + salt
    
    # Hash using SHA-256
    hash_obj = hashlib.sha256(combined.encode())
    password_hash = hash_obj.hexdigest()
    
    return password_hash, salt

def verify_password(password, password_hash, salt):
    """Verify a password against stored hash"""
    computed_hash, _ = hash_password(password, salt)
    return computed_hash == password_hash

# Store password
password = "my_secret_password"
stored_hash, stored_salt = hash_password(password)
print(f"Hash: {stored_hash}")
print(f"Salt: {stored_salt}")

# Verify password
is_valid = verify_password("my_secret_password", stored_hash, stored_salt)
print(f"Password valid: {is_valid}")
```

**Using bcrypt (Better Option)**:

```python
# Install: pip install bcrypt
import bcrypt

def hash_password_bcrypt(password):
    """Hash password using bcrypt"""
    # Generate salt and hash
    salt = bcrypt.gensalt()
    hashed = bcrypt.hashpw(password.encode('utf-8'), salt)
    return hashed.decode('utf-8')

def verify_password_bcrypt(password, hashed):
    """Verify password using bcrypt"""
    return bcrypt.checkpw(
        password.encode('utf-8'),
        hashed.encode('utf-8')
    )

# Usage
password = "my_secret_password"
hashed = hash_password_bcrypt(password)
print(f"Hashed: {hashed}")

is_valid = verify_password_bcrypt("my_secret_password", hashed)
print(f"Valid: {is_valid}")
```

### SQL Injection Prevention

**Always Use Parameterized Queries**:

```python
import sqlite3

# ❌ BAD - Vulnerable to SQL injection
def bad_query(user_input):
    conn = sqlite3.connect("db.db")
    cursor = conn.cursor()
    # DANGEROUS!
    cursor.execute(f"SELECT * FROM users WHERE name = '{user_input}'")
    return cursor.fetchall()

# ✅ GOOD - Safe with parameters
def safe_query(user_input):
    conn = sqlite3.connect("db.db")
    cursor = conn.cursor()
    # Safe - user_input is treated as data
    cursor.execute("SELECT * FROM users WHERE name = ?", (user_input,))
    return cursor.fetchall()

# Even if user_input contains: "admin'; DROP TABLE users; --"
# The safe version treats it as data, not SQL
```

### Secure File Operations

**Safe File Path Handling**:

```python
import os
from pathlib import Path

def safe_file_read(filename, base_directory="/safe/path"):
    """Safely read a file, preventing directory traversal"""
    # Resolve to absolute path
    file_path = Path(base_directory) / filename
    resolved = file_path.resolve()
    
    # Ensure it's still within base directory
    base_path = Path(base_directory).resolve()
    
    try:
        resolved.relative_to(base_path)
    except ValueError:
        raise ValueError("Invalid file path - directory traversal detected")
    
    # Now safe to read
    with open(resolved, 'r') as f:
        return f.read()

# Prevents attacks like: "../../../etc/passwd"
```

### Environment Variables for Secrets

**Never Hardcode Secrets**:

```python
import os

# ❌ BAD - Secrets in code
DATABASE_PASSWORD = "my_secret_password_123"
API_KEY = "sk-1234567890"

# ✅ GOOD - Secrets from environment
DATABASE_PASSWORD = os.getenv("DB_PASSWORD")
API_KEY = os.getenv("API_KEY")

if not DATABASE_PASSWORD:
    raise ValueError("DB_PASSWORD environment variable not set")
```

**Using .env Files** (with python-dotenv):

```python
# Install: pip install python-dotenv

from dotenv import load_dotenv
import os

# Load variables from .env file
load_dotenv()

# Now access securely
db_password = os.getenv("DB_PASSWORD")
api_key = os.getenv("API_KEY")
```

### Secure API Communication

**Using HTTPS**:

```python
import requests

# Always use HTTPS for sensitive data
response = requests.get("https://api.example.com/data", verify=True)

# For self-signed certificates (development only!)
# response = requests.get("https://api.example.com/data", verify=False)
# ⚠️ WARNING: Only use verify=False in development!
```

**Secure Headers**:

```python
import requests

# Include security headers
headers = {
    "Authorization": "Bearer your-token",
    "Content-Type": "application/json",
    "User-Agent": "MyApp/1.0"
}

response = requests.get(
    "https://api.example.com/data",
    headers=headers,
    timeout=10  # Prevent hanging requests
)
```

### Logging Security Events

```python
import logging
from datetime import datetime

# Setup security logging
security_logger = logging.getLogger('security')
security_logger.setLevel(logging.WARNING)

handler = logging.FileHandler('security.log')
formatter = logging.Formatter(
    '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
handler.setFormatter(formatter)
security_logger.addHandler(handler)

def log_security_event(event_type, details):
    """Log security-related events"""
    security_logger.warning(
        f"{event_type}: {details} at {datetime.now().isoformat()}"
    )

# Log failed login attempts
log_security_event("FAILED_LOGIN", "User: admin, IP: 192.168.1.100")
log_security_event("UNAUTHORIZED_ACCESS", "Endpoint: /admin/config")
```

### Security Best Practices Checklist

**Code Security**:
- ✅ Validate all input
- ✅ Use parameterized queries
- ✅ Hash passwords properly
- ✅ Store secrets in environment variables
- ✅ Use HTTPS for network communication
- ✅ Keep dependencies updated
- ✅ Handle errors without exposing details
- ✅ Log security events
- ✅ Use least privilege principle
- ✅ Regular security audits

**IT Example: Secure Configuration Manager**:

```python
import os
import hashlib
import secrets
from pathlib import Path

class SecureConfig:
    """Secure configuration manager"""
    
    def __init__(self, config_file=".env"):
        self.config_file = Path(config_file)
        self.load_config()
    
    def load_config(self):
        """Load configuration from environment"""
        if not self.config_file.exists():
            raise FileNotFoundError("Configuration file not found")
        
        # Load from .env file
        from dotenv import load_dotenv
        load_dotenv(self.config_file)
    
    def get_secret(self, key, required=True):
        """Get secret from environment"""
        value = os.getenv(key)
        if required and not value:
            raise ValueError(f"Required secret {key} not found")
        return value
    
    def validate_config(self):
        """Validate all required configuration"""
        required_keys = ["DB_PASSWORD", "API_KEY", "SECRET_KEY"]
        for key in required_keys:
            if not os.getenv(key):
                raise ValueError(f"Missing required configuration: {key}")
        return True

# Usage
try:
    config = SecureConfig()
    config.validate_config()
    
    db_password = config.get_secret("DB_PASSWORD")
    api_key = config.get_secret("API_KEY")
    
    print("Configuration loaded securely")
except Exception as e:
    print(f"Configuration error: {e}")
```

### Practice Exercises

**Exercise 1: Input Validator**
```python
# Create a comprehensive input validator that:
# - Validates IP addresses
# - Validates email addresses
# - Validates URLs
# - Sanitizes HTML
# - Prevents SQL injection patterns
```

**Exercise 2: Secure Password Manager**
```python
# Create a password manager that:
# - Hashes passwords with salt
# - Stores passwords securely
# - Verifies passwords
# - Implements password strength requirements
```

**Exercise 3: Security Logger**
```python
# Create a security logging system that:
# - Logs failed login attempts
# - Logs unauthorized access
# - Logs configuration changes
# - Alerts on suspicious activity
```

### XSS Prevention (Cross-Site Scripting)

**What is XSS?**
XSS attacks inject malicious scripts into web pages. Always sanitize user input!

**Preventing XSS**:

```python
import html
from markupsafe import Markup

def sanitize_user_input(user_input):
    """Sanitize user input to prevent XSS"""
    # Escape HTML characters
    safe_input = html.escape(user_input)
    return safe_input

# User input that could be malicious
user_input = "<script>alert('XSS')</script>"
safe_input = sanitize_user_input(user_input)
print(safe_input)  # &lt;script&gt;alert('XSS')&lt;/script&gt;

# Using markupsafe
from markupsafe import escape
safe = escape(user_input)
```

**IT Example: Safe HTML Rendering**:

```python
import html
from flask import Flask, render_template_string

app = Flask(__name__)

@app.route('/user/<username>')
def show_user(username):
    """Safely display username"""
    # Escape to prevent XSS
    safe_username = html.escape(username)
    template = f"<h1>User: {safe_username}</h1>"
    return render_template_string(template)
```

### Encryption with cryptography Library

**Installing cryptography**:
```bash
pip install cryptography
```

**Symmetric Encryption**:

```python
from cryptography.fernet import Fernet

# Generate key
key = Fernet.generate_key()
cipher = Fernet(key)

# Encrypt data
message = b"Sensitive server configuration"
encrypted = cipher.encrypt(message)
print(f"Encrypted: {encrypted}")

# Decrypt data
decrypted = cipher.decrypt(encrypted)
print(f"Decrypted: {decrypted.decode()}")
```

**IT Example: Encrypted Configuration Storage**:

```python
from cryptography.fernet import Fernet
import json
import os

class EncryptedConfig:
    """Store configuration encrypted"""
    
    def __init__(self, key_file=".key"):
        if os.path.exists(key_file):
            with open(key_file, 'rb') as f:
                self.key = f.read()
        else:
            self.key = Fernet.generate_key()
            with open(key_file, 'wb') as f:
                f.write(self.key)
        
        self.cipher = Fernet(self.key)
    
    def save_config(self, config_file, data):
        """Save encrypted configuration"""
        json_data = json.dumps(data).encode()
        encrypted = self.cipher.encrypt(json_data)
        
        with open(config_file, 'wb') as f:
            f.write(encrypted)
    
    def load_config(self, config_file):
        """Load and decrypt configuration"""
        with open(config_file, 'rb') as f:
            encrypted = f.read()
        
        decrypted = self.cipher.decrypt(encrypted)
        return json.loads(decrypted.decode())

# Usage
config = EncryptedConfig()
config.save_config("config.enc", {"db_password": "secret123", "api_key": "key456"})
loaded = config.load_config("config.enc")
print(loaded)
```

### SSL/TLS Certificates

**Verifying SSL Certificates**:

```python
import ssl
import socket
from datetime import datetime

def check_ssl_certificate(hostname, port=443):
    """Check SSL certificate validity"""
    context = ssl.create_default_context()
    
    try:
        with socket.create_connection((hostname, port), timeout=5) as sock:
            with context.wrap_socket(sock, server_hostname=hostname) as ssock:
                cert = ssock.getpeercert()
                
                # Check expiration
                not_after = datetime.strptime(cert['notAfter'], '%b %d %H:%M:%S %Y %Z')
                days_until_expiry = (not_after - datetime.now()).days
                
                return {
                    "valid": True,
                    "subject": cert['subject'],
                    "issuer": cert['issuer'],
                    "expires": cert['notAfter'],
                    "days_until_expiry": days_until_expiry
                }
    except Exception as e:
        return {"valid": False, "error": str(e)}

# Usage
cert_info = check_ssl_certificate("google.com")
print(f"Certificate expires in {cert_info['days_until_expiry']} days")
```

**IT Example: Certificate Monitor**:

```python
import ssl
import socket
from datetime import datetime
from typing import List, Dict

class CertificateMonitor:
    """Monitor SSL certificate expiration"""
    
    def __init__(self):
        self.servers = []
    
    def add_server(self, hostname, port=443):
        """Add server to monitor"""
        self.servers.append({"hostname": hostname, "port": port})
    
    def check_certificate(self, hostname, port=443) -> Dict:
        """Check certificate for a server"""
        context = ssl.create_default_context()
        
        try:
            with socket.create_connection((hostname, port), timeout=5) as sock:
                with context.wrap_socket(sock, server_hostname=hostname) as ssock:
                    cert = ssock.getpeercert()
                    not_after = datetime.strptime(cert['notAfter'], '%b %d %H:%M:%S %Y %Z')
                    days_left = (not_after - datetime.now()).days
                    
                    return {
                        "hostname": hostname,
                        "valid": True,
                        "expires": cert['notAfter'],
                        "days_until_expiry": days_left,
                        "warning": days_left < 30
                    }
        except Exception as e:
            return {"hostname": hostname, "valid": False, "error": str(e)}
    
    def check_all(self) -> List[Dict]:
        """Check all servers"""
        results = []
        for server in self.servers:
            result = self.check_certificate(server["hostname"], server["port"])
            results.append(result)
            
            if result.get("warning"):
                print(f"⚠️  WARNING: {result['hostname']} certificate expires in {result['days_until_expiry']} days!")
        
        return results

# Usage
monitor = CertificateMonitor()
monitor.add_server("google.com")
monitor.add_server("github.com")
results = monitor.check_all()
```

### Vulnerability Scanning

**Using safety for Dependency Scanning**:

```python
# Install: pip install safety

# Run from command line:
# safety check

# Or programmatically:
import subprocess

def check_dependencies():
    """Check dependencies for vulnerabilities"""
    result = subprocess.run(
        ["safety", "check", "--json"],
        capture_output=True,
        text=True
    )
    
    if result.returncode == 0:
        print("No vulnerabilities found")
        return True
    else:
        print("Vulnerabilities found:")
        print(result.stdout)
        return False

# check_dependencies()
```

**IT Example: Security Scanner**:

```python
import subprocess
import json
from typing import List, Dict

class SecurityScanner:
    """Scan for security vulnerabilities"""
    
    def scan_dependencies(self) -> List[Dict]:
        """Scan Python dependencies"""
        try:
            result = subprocess.run(
                ["safety", "check", "--json"],
                capture_output=True,
                text=True
            )
            
            if result.returncode == 0:
                return []
            
            vulnerabilities = json.loads(result.stdout)
            return vulnerabilities
        except Exception as e:
            print(f"Scan failed: {e}")
            return []
    
    def generate_report(self):
        """Generate security report"""
        vulns = self.scan_dependencies()
        
        if not vulns:
            print("✅ No vulnerabilities found")
            return
        
        print("⚠️  VULNERABILITIES FOUND:")
        for vuln in vulns:
            print(f"  Package: {vuln.get('package')}")
            print(f"  Vulnerability: {vuln.get('vulnerability')}")
            print(f"  Installed: {vuln.get('installed_version')}")
            print(f"  Fixed in: {vuln.get('fixed_versions')}")
            print()

# Usage
scanner = SecurityScanner()
scanner.generate_report()
```

### Code Review Checklist

**Security Code Review Checklist**:

```python
"""
Security Code Review Checklist
===============================

1. Input Validation
   □ All user input is validated
   □ Input length limits enforced
   □ Type checking performed
   □ Special characters sanitized

2. Authentication & Authorization
   □ Passwords are hashed (not plaintext)
   □ Session management is secure
   □ Access control is implemented
   □ Privilege escalation prevented

3. SQL Injection Prevention
   □ Parameterized queries used
   □ No string concatenation in SQL
   □ ORM used where possible
   □ Input sanitized before queries

4. XSS Prevention
   □ User input is escaped
   □ HTML sanitization performed
   □ Content Security Policy set
   □ No inline scripts with user data

5. Secrets Management
   □ No hardcoded passwords
   □ Secrets in environment variables
   □ .env files in .gitignore
   □ Secrets encrypted at rest

6. Error Handling
   □ No sensitive data in error messages
   □ Errors logged securely
   □ Generic error messages to users
   □ Stack traces not exposed

7. Dependencies
   □ Dependencies are up to date
   □ Known vulnerabilities checked
   □ Only trusted packages used
   □ Requirements.txt pinned

8. File Operations
   □ Path traversal prevented
   □ File permissions checked
   □ Uploads validated
   □ File types restricted

9. Network Security
   □ HTTPS used for sensitive data
   □ SSL certificates validated
   □ Timeouts set on connections
   □ Rate limiting implemented

10. Logging
    □ No sensitive data in logs
    □ Logs are secured
    □ Log rotation configured
    □ Security events logged
"""
```

### Dependency Security Management

**Checking for Vulnerabilities**:

```python
import subprocess
import json

def check_package_security(package_name):
    """Check if package has known vulnerabilities"""
    try:
        result = subprocess.run(
            ["safety", "check", "--json"],
            capture_output=True,
            text=True
        )
        
        if result.returncode == 0:
            return {"secure": True, "vulnerabilities": []}
        
        vulnerabilities = json.loads(result.stdout)
        package_vulns = [v for v in vulnerabilities if v.get('package') == package_name]
        
        return {
            "secure": len(package_vulns) == 0,
            "vulnerabilities": package_vulns
        }
    except Exception as e:
        return {"error": str(e)}

# Usage
result = check_package_security("requests")
if not result.get("secure"):
    print("⚠️  Vulnerabilities found!")
    for vuln in result["vulnerabilities"]:
        print(f"  {vuln['vulnerability']}")
```

**IT Example: Dependency Security Manager**:

```python
import subprocess
import json
from typing import List, Dict

class DependencySecurityManager:
    """Manage dependency security"""
    
    def __init__(self, requirements_file="requirements.txt"):
        self.requirements_file = requirements_file
    
    def scan_all(self) -> Dict:
        """Scan all dependencies"""
        try:
            result = subprocess.run(
                ["safety", "check", "--file", self.requirements_file, "--json"],
                capture_output=True,
                text=True
            )
            
            if result.returncode == 0:
                return {"secure": True, "vulnerabilities": []}
            
            return {
                "secure": False,
                "vulnerabilities": json.loads(result.stdout)
            }
        except Exception as e:
            return {"error": str(e)}
    
    def update_vulnerable_packages(self):
        """Suggest updates for vulnerable packages"""
        scan_result = self.scan_all()
        
        if scan_result.get("secure"):
            print("✅ All packages are secure")
            return
        
        print("⚠️  Vulnerable packages found:")
        for vuln in scan_result["vulnerabilities"]:
            package = vuln.get("package")
            fixed_versions = vuln.get("fixed_versions", [])
            print(f"  {package}: Update to {fixed_versions}")

# Usage
manager = DependencySecurityManager()
manager.update_vulnerable_packages()
```

### Section Summary

- ✅ Input validation and sanitization
- ✅ Password hashing and security
- ✅ SQL injection prevention
- ✅ XSS prevention
- ✅ Encryption with cryptography library
- ✅ SSL/TLS certificate management
- ✅ Vulnerability scanning
- ✅ Code review checklist
- ✅ Dependency security management
- ✅ Secure file operations
- ✅ Environment variables for secrets
- ✅ Secure API communication
- ✅ Security logging
- ✅ Security best practices

**Key IT Applications**:
- Secure configuration management
- Authentication systems
- Access control
- Security monitoring
- Vulnerability prevention

**Next**: Complete function reference!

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

**Next**: We'll learn asynchronous programming!

---

<a name="section-22-async"></a>
## Section 22: Asynchronous Programming
**Estimated Time: 2-3 hours**

### Introduction to Asynchronous Programming

**What is Asynchronous Programming?**
Asynchronous programming allows your code to do multiple things at the same time without waiting for each one to finish. Think of it like a restaurant server who can take multiple orders while food is cooking, instead of waiting for one order to be completely done before taking the next.

**Why Async Matters in IT**:
- **Network Operations**: Check multiple servers simultaneously
- **API Calls**: Make multiple API requests at once
- **File Operations**: Process multiple files concurrently
- **Database Queries**: Execute multiple queries in parallel
- **Performance**: Much faster than doing things one at a time

### Async/Await Basics

**Basic Async Function**:

```python
import asyncio

async def check_server(server_name):
    """Async function to check a server"""
    print(f"Checking {server_name}...")
    await asyncio.sleep(1)  # Simulate network delay
    print(f"{server_name} is online")
    return f"{server_name}: online"

# Run async function
async def main():
    result = await check_server("web-01")
    print(result)

# Execute
asyncio.run(main())
```

**Running Multiple Tasks Concurrently**:

```python
import asyncio
import aiohttp
import time

async def check_server_async(session, server):
    """Check a single server asynchronously"""
    try:
        start = time.time()
        async with session.get(f"http://{server}", timeout=2) as response:
            duration = time.time() - start
            return {"server": server, "status": "online", "time": duration}
    except:
        duration = time.time() - start
        return {"server": server, "status": "offline", "time": duration}

async def check_servers_async(servers):
    """Check multiple servers concurrently"""
    async with aiohttp.ClientSession() as session:
        tasks = [check_server_async(session, server) for server in servers]
        results = await asyncio.gather(*tasks)
    return results

# This takes: ~2 seconds total (all servers checked at once!)
# Much faster than synchronous version
```

**IT Example: Concurrent Server Monitoring**:

```python
import asyncio
import aiohttp
from datetime import datetime

class AsyncServerMonitor:
    """Monitor multiple servers concurrently"""
    
    def __init__(self):
        self.servers = []
    
    def add_server(self, name, url):
        self.servers.append({"name": name, "url": url})
    
    async def check_server(self, session, server):
        """Check a single server"""
        try:
            start = datetime.now()
            async with session.get(server["url"], timeout=5) as response:
                duration = (datetime.now() - start).total_seconds()
                return {
                    "name": server["name"],
                    "status": "online" if response.status == 200 else "error",
                    "response_time": duration,
                    "status_code": response.status
                }
        except asyncio.TimeoutError:
            return {
                "name": server["name"],
                "status": "timeout",
                "response_time": None
            }
        except Exception as e:
            return {
                "name": server["name"],
                "status": "error",
                "error": str(e)
            }
    
    async def monitor_all(self):
        """Monitor all servers concurrently"""
        print("Starting concurrent server monitoring...")
        start_time = datetime.now()
        
        async with aiohttp.ClientSession() as session:
            tasks = [self.check_server(session, server) for server in self.servers]
            results = await asyncio.gather(*tasks)
        
        duration = (datetime.now() - start_time).total_seconds()
        
        print(f"\nMonitoring completed in {duration:.2f} seconds")
        print("=" * 60)
        for result in results:
            status_icon = "✓" if result["status"] == "online" else "✗"
            print(f"{status_icon} {result['name']}: {result['status']}")
            if "response_time" in result and result["response_time"]:
                print(f"   Response time: {result['response_time']:.3f}s")
        
        return results

# Usage
async def main():
    monitor = AsyncServerMonitor()
    monitor.add_server("Google", "https://google.com")
    monitor.add_server("GitHub", "https://github.com")
    monitor.add_server("Example", "https://example.com")
    
    results = await monitor.monitor_all()

# Run it
# asyncio.run(main())
```

### Section Summary

- ✅ Async/await syntax
- ✅ Concurrent task execution
- ✅ Async context managers
- ✅ Performance benefits

**Key IT Applications**:
- Concurrent server monitoring
- Parallel API calls
- Concurrent file processing
- Network operations
- Database query optimization

**Next**: We'll learn testing and quality assurance!

---

<a name="section-23-testing"></a>
## Section 23: Testing and Quality Assurance
**Estimated Time: 2-3 hours**

### Introduction to Testing

**Why Test Your Code?**
Testing ensures your code works correctly and doesn't break when you make changes. In IT, bugs can cause system outages, data loss, or security breaches. Testing prevents these problems.

**Types of Testing**:
- **Unit Tests**: Test individual functions
- **Integration Tests**: Test how components work together
- **Functional Tests**: Test complete features
- **Performance Tests**: Test speed and efficiency

### Unit Testing with unittest

**Basic Unit Test**:

```python
import unittest

def add_numbers(a, b):
    """Add two numbers"""
    return a + b

class TestMathFunctions(unittest.TestCase):
    """Test cases for math functions"""
    
    def test_add_positive_numbers(self):
        """Test adding positive numbers"""
        result = add_numbers(2, 3)
        self.assertEqual(result, 5)
    
    def test_add_negative_numbers(self):
        """Test adding negative numbers"""
        result = add_numbers(-2, -3)
        self.assertEqual(result, -5)

# Run tests
if __name__ == '__main__':
    unittest.main()
```

**IT Example: Testing Server Functions**:

```python
import unittest

class ServerManager:
    """Server management class"""
    
    def __init__(self):
        self.servers = {}
    
    def add_server(self, name, ip, port=80):
        """Add a server"""
        if name in self.servers:
            raise ValueError(f"Server {name} already exists")
        self.servers[name] = {"ip": ip, "port": port, "status": "offline"}
        return True
    
    def get_server(self, name):
        """Get server information"""
        if name not in self.servers:
            raise KeyError(f"Server {name} not found")
        return self.servers[name]

class TestServerManager(unittest.TestCase):
    """Test cases for ServerManager"""
    
    def setUp(self):
        """Set up test fixtures"""
        self.manager = ServerManager()
        self.manager.add_server("web-01", "192.168.1.1", 80)
    
    def test_add_server(self):
        """Test adding a server"""
        result = self.manager.add_server("web-02", "192.168.1.2")
        self.assertTrue(result)
        self.assertIn("web-02", self.manager.servers)
    
    def test_get_server(self):
        """Test getting server information"""
        server = self.manager.get_server("web-01")
        self.assertEqual(server["ip"], "192.168.1.1")

if __name__ == '__main__':
    unittest.main()
```

### Testing with pytest

**Installing pytest**:
```bash
pip install pytest
```

**pytest Basics**:

```python
# test_server.py
def test_add_server():
    """Test adding a server"""
    manager = ServerManager()
    result = manager.add_server("web-01", "192.168.1.1")
    assert result == True
    assert "web-01" in manager.servers

# Run with: pytest test_server.py
```

### Section Summary

- ✅ Unit testing with unittest
- ✅ Testing with pytest
- ✅ Test fixtures
- ✅ Mocking and patching
- ✅ Test coverage

**Key IT Applications**:
- Testing automation scripts
- Validating configuration management
- Testing API integrations
- Ensuring code reliability
- Preventing production bugs

**Next**: We'll learn performance optimization!

---

<a name="section-24-performance"></a>
## Section 24: Performance Optimization
**Estimated Time: 2-3 hours**

### Introduction to Performance

**Why Performance Matters in IT**:
- **User Experience**: Faster responses = better experience
- **Resource Usage**: Efficient code uses less CPU/memory
- **Scalability**: Optimized code handles more load
- **Cost**: Better performance = lower infrastructure costs

### Profiling Code

**Using cProfile**:

```python
import cProfile
import pstats

def slow_function():
    """Function that does some work"""
    total = 0
    for i in range(1000000):
        total += i * 2
    return total

# Profile the function
profiler = cProfile.Profile()
profiler.enable()
result = slow_function()
profiler.disable()

# Print statistics
stats = pstats.Stats(profiler)
stats.sort_stats('cumulative')
stats.print_stats(10)  # Top 10 functions
```

### Optimization Techniques

**1. Use List Comprehensions**:

```python
# Slow
result = []
for i in range(1000):
    result.append(i * 2)

# Fast
result = [i * 2 for i in range(1000)]
```

**2. Use Generators for Large Data**:

```python
# Slow - loads everything into memory
def process_files_slow(files):
    data = []
    for file in files:
        with open(file) as f:
            data.append(f.read())
    return data

# Fast - processes one at a time
def process_files_fast(files):
    for file in files:
        with open(file) as f:
            yield f.read()
```

**3. Cache Results**:

```python
from functools import lru_cache

@lru_cache(maxsize=128)
def expensive_calculation(n):
    """Expensive calculation that we want to cache"""
    total = 0
    for i in range(n):
        total += i ** 2
    return total

# First call - computes
result1 = expensive_calculation(1000)

# Second call - uses cache (much faster!)
result2 = expensive_calculation(1000)
```

### Section Summary

- ✅ Code profiling
- ✅ Optimization techniques
- ✅ Memory optimization
- ✅ Performance best practices
- ✅ Measuring improvements

**Key IT Applications**:
- Optimizing monitoring scripts
- Improving data processing
- Reducing resource usage
- Scaling applications
- Cost optimization

**Next**: We'll learn advanced data structures!

---

<a name="section-25-data-structures"></a>
## Section 25: Advanced Data Structures and Algorithms
**Estimated Time: 2-3 hours**

### Collections Module

**deque (Double-Ended Queue)**:

```python
from collections import deque

# Create deque
queue = deque(["server1", "server2", "server3"])

# Add to left (beginning)
queue.appendleft("server0")

# Add to right (end)
queue.append("server4")

# Remove from left
first = queue.popleft()

# Remove from right
last = queue.pop()

# IT Example: Task queue
task_queue = deque()
task_queue.append("backup_db")
task_queue.append("check_servers")

# Process tasks
while task_queue:
    task = task_queue.popleft()
    print(f"Processing: {task}")
```

**Counter**:

```python
from collections import Counter

# Count occurrences
log_entries = ["ERROR", "INFO", "ERROR", "WARNING", "ERROR", "INFO"]
counts = Counter(log_entries)
print(counts)
# Counter({'ERROR': 3, 'INFO': 2, 'WARNING': 1})

# Most common
print(counts.most_common(2))
# [('ERROR', 3), ('INFO', 2)]

# IT Example: Count server statuses
server_statuses = ["online", "offline", "online", "online", "offline"]
status_counts = Counter(server_statuses)
print(f"Online: {status_counts['online']}")
print(f"Offline: {status_counts['offline']}")
```

**defaultdict**:

```python
from collections import defaultdict

# Regular dict - need to check if key exists
servers_by_type = {}
if "web" not in servers_by_type:
    servers_by_type["web"] = []
servers_by_type["web"].append("web-01")

# defaultdict - automatically creates list
servers_by_type = defaultdict(list)
servers_by_type["web"].append("web-01")  # No check needed!
servers_by_type["db"].append("db-01")

print(dict(servers_by_type))
# {'web': ['web-01'], 'db': ['db-01']}
```

### Algorithm Complexity (Big O)

**Understanding Big O**:

```python
# O(1) - Constant time
def get_first_item(items):
    return items[0]  # Always takes same time

# O(n) - Linear time
def find_item(items, target):
    for item in items:  # May need to check all items
        if item == target:
            return item
    return None

# O(n²) - Quadratic time
def find_duplicates(items):
    duplicates = []
    for i in range(len(items)):  # Nested loops!
        for j in range(i+1, len(items)):
            if items[i] == items[j]:
                duplicates.append(items[i])
    return duplicates
```

### Section Summary

- ✅ Collections module (deque, Counter, defaultdict, OrderedDict)
- ✅ Algorithm complexity (Big O)
- ✅ Efficient data structures
- ✅ Performance considerations

**Key IT Applications**:
- Efficient data processing
- Fast lookups
- Task queues
- Data aggregation
- Performance optimization

**Next**: We'll learn regular expressions!

---

<a name="section-26-regex"></a>
## Section 26: Regular Expressions
**Estimated Time: 2-3 hours**

### Introduction to Regular Expressions

**What are Regular Expressions?**
Regular expressions (regex) are patterns used to match and manipulate text. Think of them as a super-powered search tool that can find complex patterns in text.

**Why Regex Matters in IT**:
- **Log Parsing**: Extract information from log files
- **Data Validation**: Validate IP addresses, emails, etc.
- **Text Processing**: Find and replace patterns
- **Configuration Parsing**: Extract settings from config files

### Basic Regex Patterns

**Simple Patterns**:

```python
import re

# Find pattern in text
text = "Server web-01 is online"
match = re.search(r"web-\d+", text)
if match:
    print(f"Found: {match.group()}")  # "web-01"

# Common patterns
pattern = r"\d+"  # One or more digits
pattern = r"[a-z]+"  # One or more lowercase letters
pattern = r"\w+"  # Word characters (letters, digits, underscore)
pattern = r"\s+"  # Whitespace
pattern = r"."  # Any character (except newline)
```

**IT Example: Extract IP Addresses**:

```python
import re

log_text = """
Server 192.168.1.1 responded in 50ms
Connection to 10.0.0.5 failed
Ping 172.16.0.1 successful
"""

# Find all IP addresses
ip_pattern = r"\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b"
ips = re.findall(ip_pattern, log_text)
print(f"Found IPs: {ips}")
# ['192.168.1.1', '10.0.0.5', '172.16.0.1']
```

**IT Example: Parse Log Entries**:

```python
import re
from datetime import datetime

log_line = "2024-01-15 10:30:45 ERROR Database connection failed"

# Extract components
pattern = r"(\d{4}-\d{2}-\d{2}) (\d{2}:\d{2}:\d{2}) (\w+) (.+)"
match = re.match(pattern, log_line)

if match:
    date = match.group(1)
    time = match.group(2)
    level = match.group(3)
    message = match.group(4)
    
    print(f"Date: {date}")
    print(f"Time: {time}")
    print(f"Level: {level}")
    print(f"Message: {message}")
```

### Advanced Regex Patterns

**Groups and Captures**:

```python
import re

# Named groups
pattern = r"(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})"
text = "2024-01-15"
match = re.match(pattern, text)

if match:
    print(f"Year: {match.group('year')}")
    print(f"Month: {match.group('month')}")
    print(f"Day: {match.group('day')}")
```

**Search and Replace**:

```python
import re

# Simple replace
text = "Server web-01 is online"
new_text = re.sub(r"web-\d+", "web-02", text)
print(new_text)  # "Server web-02 is online"

# Replace with function
def replace_server(match):
    server_num = int(match.group(1))
    return f"server-{server_num + 1}"

text = "web-01, web-02, web-03"
new_text = re.sub(r"web-(\d+)", replace_server, text)
print(new_text)  # "server-2, server-3, server-4"
```

**IT Example: Validate Configuration**:

```python
import re

def validate_ip(ip_string):
    """Validate IP address with regex"""
    pattern = r"^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$"
    return bool(re.match(pattern, ip_string))

def validate_email(email):
    """Validate email address"""
    pattern = r"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"
    return bool(re.match(pattern, email))

def validate_port(port_string):
    """Validate port number"""
    pattern = r"^(?:[1-9]\d{0,3}|[1-5]\d{4}|6[0-4]\d{3}|65[0-4]\d{2}|655[0-2]\d|6553[0-5])$"
    return bool(re.match(pattern, port_string))

# Test validations
print(validate_ip("192.168.1.1"))  # True
print(validate_ip("999.999.999.999"))  # False
print(validate_email("admin@example.com"))  # True
print(validate_port("8080"))  # True
print(validate_port("70000"))  # False
```

### Section Summary

- ✅ Basic regex patterns
- ✅ Advanced patterns (groups, lookahead, lookbehind)
- ✅ Search and replace
- ✅ Text validation
- ✅ Log parsing

**Key IT Applications**:
- Log file parsing
- Data validation
- Text processing
- Configuration parsing
- Security sanitization

**Next**: We'll learn working with dates and times!

---

<a name="section-27-datetime"></a>
## Section 27: Working with Dates and Times
**Estimated Time: 2-3 hours**

### Introduction to Date/Time in Python

**Why Dates and Times Matter in IT**:
- **Logging**: Timestamp all events
- **Scheduling**: Schedule tasks and backups
- **Monitoring**: Track metrics over time
- **Reporting**: Generate time-based reports
- **Auditing**: Track when changes occurred

### datetime Module

**Basic Date/Time Operations**:

```python
from datetime import datetime, date, time, timedelta

# Current date and time
now = datetime.now()
print(f"Now: {now}")

# Specific date/time
dt = datetime(2024, 1, 15, 10, 30, 45)
print(f"Specific: {dt}")

# Date only
today = date.today()
print(f"Today: {today}")

# Time only
current_time = datetime.now().time()
print(f"Time: {current_time}")
```

**Formatting Dates**:

```python
from datetime import datetime

now = datetime.now()

# Format as string
formatted = now.strftime("%Y-%m-%d %H:%M:%S")
print(formatted)  # "2024-01-15 10:30:45"

# Common formats
print(now.strftime("%Y-%m-%d"))  # "2024-01-15"
print(now.strftime("%H:%M:%S"))  # "10:30:45"
print(now.strftime("%A, %B %d, %Y"))  # "Monday, January 15, 2024"

# Parse string to datetime
date_string = "2024-01-15 10:30:45"
parsed = datetime.strptime(date_string, "%Y-%m-%d %H:%M:%S")
print(parsed)
```

**Time Calculations**:

```python
from datetime import datetime, timedelta

now = datetime.now()

# Add time
future = now + timedelta(days=7)
print(f"In 7 days: {future}")

# Subtract time
past = now - timedelta(hours=24)
print(f"24 hours ago: {past}")

# Time difference
dt1 = datetime(2024, 1, 15, 10, 0, 0)
dt2 = datetime(2024, 1, 15, 11, 30, 0)
difference = dt2 - dt1
print(f"Difference: {difference}")  # 1:30:00
print(f"Total seconds: {difference.total_seconds()}")  # 5400.0
```

**IT Example: Log Timestamping**:

```python
from datetime import datetime

class TimestampedLogger:
    """Logger that adds timestamps"""
    
    def __init__(self, log_file="app.log"):
        self.log_file = log_file
    
    def log(self, level, message):
        """Log message with timestamp"""
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        log_entry = f"[{timestamp}] [{level}] {message}\n"
        
        with open(self.log_file, "a") as f:
            f.write(log_entry)
    
    def info(self, message):
        self.log("INFO", message)
    
    def error(self, message):
        self.log("ERROR", message)

# Usage
logger = TimestampedLogger()
logger.info("Server started")
logger.error("Connection failed")
```

**IT Example: Backup Scheduler**:

```python
from datetime import datetime, timedelta

class BackupScheduler:
    """Schedule backups based on time"""
    
    def __init__(self):
        self.last_backup = None
        self.backup_interval = timedelta(hours=24)
    
    def should_backup(self):
        """Check if backup is needed"""
        if self.last_backup is None:
            return True
        
        time_since_backup = datetime.now() - self.last_backup
        return time_since_backup >= self.backup_interval
    
    def do_backup(self):
        """Perform backup"""
        if self.should_backup():
            print(f"Backing up at {datetime.now()}")
            self.last_backup = datetime.now()
            return True
        else:
            time_until_next = self.backup_interval - (datetime.now() - self.last_backup)
            print(f"Next backup in {time_until_next}")
            return False

# Usage
scheduler = BackupScheduler()
scheduler.do_backup()
```

### Timezone Handling

**Working with Timezones**:

```python
from datetime import datetime
import pytz

# Install: pip install pytz

# UTC time
utc_now = datetime.now(pytz.UTC)
print(f"UTC: {utc_now}")

# Convert to timezone
eastern = pytz.timezone('US/Eastern')
eastern_time = utc_now.astimezone(eastern)
print(f"Eastern: {eastern_time}")
```

### Section Summary

- ✅ datetime module basics
- ✅ Date/time formatting
- ✅ Time calculations
- ✅ Timezone handling
- ✅ IT applications

**Key IT Applications**:
- Log timestamping
- Task scheduling
- Time-based monitoring
- Report generation
- Audit trails

**Next**: We'll learn advanced logging and monitoring!

---

<a name="section-28-logging"></a>
## Section 28: Logging and Monitoring
**Estimated Time: 2-3 hours**

### Advanced Logging

**Logging Module Deep Dive**:

```python
import logging
from logging.handlers import RotatingFileHandler

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('app.log'),
        logging.StreamHandler()  # Also print to console
    ]
)

logger = logging.getLogger(__name__)

# Different log levels
logger.debug("Debug message")
logger.info("Info message")
logger.warning("Warning message")
logger.error("Error message")
logger.critical("Critical message")
```

**Log Rotation**:

```python
import logging
from logging.handlers import RotatingFileHandler

# Rotate when file reaches 10MB, keep 5 backup files
handler = RotatingFileHandler(
    'app.log',
    maxBytes=10*1024*1024,  # 10MB
    backupCount=5
)

logger = logging.getLogger()
logger.addHandler(handler)
logger.setLevel(logging.INFO)

# Logs will rotate automatically
```

**Structured Logging**:

```python
import logging
import json

class StructuredFormatter(logging.Formatter):
    """Format logs as JSON"""
    
    def format(self, record):
        log_data = {
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "module": record.module,
            "function": record.funcName
        }
        
        if record.exc_info:
            log_data["exception"] = self.formatException(record.exc_info)
        
        return json.dumps(log_data)

# Use structured logging
handler = logging.StreamHandler()
handler.setFormatter(StructuredFormatter())
logger = logging.getLogger()
logger.addHandler(handler)
logger.setLevel(logging.INFO)

logger.info("Server started", extra={"server": "web-01", "port": 80})
```

**IT Example: Comprehensive Logger**:

```python
import logging
import sys
from logging.handlers import RotatingFileHandler
from datetime import datetime

class ITLogger:
    """Comprehensive logging system for IT operations"""
    
    def __init__(self, name, log_file="it_operations.log"):
        self.logger = logging.getLogger(name)
        self.logger.setLevel(logging.DEBUG)
        
        # File handler with rotation
        file_handler = RotatingFileHandler(
            log_file,
            maxBytes=10*1024*1024,  # 10MB
            backupCount=5
        )
        file_handler.setLevel(logging.DEBUG)
        
        # Console handler
        console_handler = logging.StreamHandler(sys.stdout)
        console_handler.setLevel(logging.INFO)
        
        # Formatter
        formatter = logging.Formatter(
            '%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            datefmt='%Y-%m-%d %H:%M:%S'
        )
        
        file_handler.setFormatter(formatter)
        console_handler.setFormatter(formatter)
        
        self.logger.addHandler(file_handler)
        self.logger.addHandler(console_handler)
    
    def log_operation(self, operation, details):
        """Log an IT operation"""
        self.logger.info(f"{operation}: {details}")
    
    def log_error(self, operation, error):
        """Log an error"""
        self.logger.error(f"{operation} failed: {error}", exc_info=True)
    
    def log_security_event(self, event_type, details):
        """Log security events"""
        self.logger.warning(f"SECURITY - {event_type}: {details}")

# Usage
logger = ITLogger("ServerManager")
logger.log_operation("Server Start", "web-01 started successfully")
logger.log_error("Backup", "Failed to connect to database")
logger.log_security_event("Failed Login", "User: admin, IP: 192.168.1.100")
```

### Monitoring Metrics

**Basic Metrics Collection**:

```python
import time
from collections import defaultdict
from datetime import datetime, timedelta

class MetricsCollector:
    """Collect and track system metrics"""
    
    def __init__(self):
        self.metrics = defaultdict(list)
    
    def record_metric(self, name, value, timestamp=None):
        """Record a metric"""
        if timestamp is None:
            timestamp = datetime.now()
        
        self.metrics[name].append({
            "value": value,
            "timestamp": timestamp
        })
    
    def get_average(self, metric_name, minutes=60):
        """Get average value for last N minutes"""
        cutoff = datetime.now() - timedelta(minutes=minutes)
        recent = [
            m["value"] for m in self.metrics[metric_name]
            if m["timestamp"] >= cutoff
        ]
        return sum(recent) / len(recent) if recent else 0
    
    def get_max(self, metric_name, minutes=60):
        """Get maximum value"""
        cutoff = datetime.now() - timedelta(minutes=minutes)
        recent = [
            m["value"] for m in self.metrics[metric_name]
            if m["timestamp"] >= cutoff
        ]
        return max(recent) if recent else 0

# Usage
collector = MetricsCollector()
collector.record_metric("cpu_usage", 45.5)
collector.record_metric("cpu_usage", 50.2)
collector.record_metric("cpu_usage", 48.7)

avg_cpu = collector.get_average("cpu_usage")
print(f"Average CPU: {avg_cpu:.1f}%")
```

### Section Summary

- ✅ Advanced logging configuration
- ✅ Log rotation
- ✅ Structured logging
- ✅ Metrics collection
- ✅ Monitoring systems

**Key IT Applications**:
- Application logging
- System monitoring
- Performance tracking
- Security event logging
- Audit trails

**Next**: We'll learn configuration management!

---

<a name="section-29-config"></a>
## Section 29: Configuration Management
**Estimated Time: 2-3 hours**

### Introduction to Configuration Management

**Why Configuration Management Matters**:
- **Flexibility**: Change behavior without changing code
- **Environment-Specific**: Different configs for dev/prod
- **Security**: Store secrets separately
- **Maintainability**: Centralize settings

### ConfigParser (INI Files)

**Reading INI Configuration**:

```python
import configparser

# Create config
config = configparser.ConfigParser()
config.read('config.ini')

# Access values
db_host = config.get('database', 'host')
db_port = config.getint('database', 'port')
debug = config.getboolean('app', 'debug')

# Example config.ini:
# [database]
# host = localhost
# port = 3306
# name = mydb
#
# [app]
# debug = True
# log_level = INFO
```

**Writing Configuration**:

```python
import configparser

config = configparser.ConfigParser()

config['database'] = {
    'host': 'localhost',
    'port': '3306',
    'name': 'mydb'
}

config['app'] = {
    'debug': 'True',
    'log_level': 'INFO'
}

with open('config.ini', 'w') as f:
    config.write(f)
```

### YAML Configuration

**Installing PyYAML**:
```bash
pip install pyyaml
```

**Working with YAML**:

```python
import yaml

# Read YAML
with open('config.yaml', 'r') as f:
    config = yaml.safe_load(f)

# Access nested values
db_host = config['database']['host']
db_port = config['database']['port']

# Example config.yaml:
# database:
#   host: localhost
#   port: 3306
#   name: mydb
# app:
#   debug: true
#   log_level: INFO

# Write YAML
config = {
    'database': {
        'host': 'localhost',
        'port': 3306
    },
    'app': {
        'debug': True
    }
}

with open('config.yaml', 'w') as f:
    yaml.dump(config, f, default_flow_style=False)
```

**IT Example: Server Configuration Manager**:

```python
import yaml
from pathlib import Path

class ServerConfigManager:
    """Manage server configurations"""
    
    def __init__(self, config_file="servers.yaml"):
        self.config_file = Path(config_file)
        self.config = self.load_config()
    
    def load_config(self):
        """Load configuration from YAML"""
        if not self.config_file.exists():
            return {}
        
        with open(self.config_file, 'r') as f:
            return yaml.safe_load(f) or {}
    
    def save_config(self):
        """Save configuration to YAML"""
        with open(self.config_file, 'w') as f:
            yaml.dump(self.config, f, default_flow_style=False)
    
    def get_server_config(self, server_name):
        """Get configuration for a server"""
        return self.config.get('servers', {}).get(server_name, {})
    
    def add_server(self, name, ip, port=80, services=None):
        """Add server configuration"""
        if 'servers' not in self.config:
            self.config['servers'] = {}
        
        self.config['servers'][name] = {
            'ip': ip,
            'port': port,
            'services': services or []
        }
        self.save_config()

# Usage
manager = ServerConfigManager()
manager.add_server("web-01", "192.168.1.1", 80, ["http", "https"])
web_config = manager.get_server_config("web-01")
print(web_config)
```

### Environment-Based Configuration

**Configuration from Environment**:

```python
import os
from typing import Optional

class Config:
    """Configuration from environment variables"""
    
    def __init__(self):
        # Database
        self.db_host = os.getenv("DB_HOST", "localhost")
        self.db_port = int(os.getenv("DB_PORT", "3306"))
        self.db_name = os.getenv("DB_NAME", "mydb")
        self.db_user = os.getenv("DB_USER", "admin")
        self.db_password = os.getenv("DB_PASSWORD", "")
        
        # Application
        self.debug = os.getenv("DEBUG", "False").lower() == "true"
        self.log_level = os.getenv("LOG_LEVEL", "INFO")
        
        # API
        self.api_key = os.getenv("API_KEY")
        self.api_timeout = int(os.getenv("API_TIMEOUT", "30"))
    
    def validate(self):
        """Validate required configuration"""
        required = ["DB_PASSWORD", "API_KEY"]
        missing = [key for key in required if not os.getenv(key)]
        
        if missing:
            raise ValueError(f"Missing required environment variables: {missing}")
        
        return True

# Usage
config = Config()
config.validate()
print(f"Database: {config.db_host}:{config.db_port}")
```

### Secrets Management

**Using python-dotenv for Secrets**:

```python
# Install: pip install python-dotenv

from dotenv import load_dotenv
import os

# Load from .env file
load_dotenv()

# Access secrets
db_password = os.getenv("DB_PASSWORD")
api_key = os.getenv("API_KEY")

# .env file (never commit this!):
# DB_PASSWORD=secret_password_123
# API_KEY=sk-1234567890
# DEBUG=True
```

### Section Summary

- ✅ ConfigParser for INI files
- ✅ YAML configuration
- ✅ Environment-based configuration
- ✅ Secrets management
- ✅ Configuration validation

**Key IT Applications**:
- Server configuration
- Application settings
- Environment management
- Secrets handling
- Deployment configuration

**Next**: We'll learn package management!

---

<a name="section-30-packages"></a>
## Section 30: Package Management and Distribution
**Estimated Time: 2-3 hours**

### Advanced pip Usage

**pip Commands**:

```bash
# Install package
pip install requests

# Install specific version
pip install requests==2.31.0

# Install from requirements file
pip install -r requirements.txt

# Upgrade package
pip install --upgrade requests

# Uninstall package
pip uninstall requests

# List installed packages
pip list

# Show package info
pip show requests

# Freeze current packages
pip freeze > requirements.txt
```

**requirements.txt**:

```txt
# requirements.txt
requests==2.31.0
psutil==5.9.5
aiohttp==3.9.0
pytest==7.4.3
python-dotenv==1.0.0
```

### Virtual Environments (Comprehensive)

**Creating Virtual Environments**:

```bash
# Create virtual environment
python -m venv myproject_env

# Activate (Windows)
myproject_env\Scripts\activate

# Activate (Linux/macOS)
source myproject_env/bin/activate

# Deactivate
deactivate
```

**Virtual Environment Best Practices**:

```python
# Always use virtual environments for projects
# 1. Create venv
# 2. Activate it
# 3. Install packages
# 4. Freeze requirements
# 5. Commit requirements.txt (not venv folder!)
```

### Creating Your Own Packages

**Package Structure**:

```
my_package/
    __init__.py
    server_utils.py
    network_utils.py
    setup.py
    README.md
```

**setup.py**:

```python
from setuptools import setup, find_packages

setup(
    name="it-utils",
    version="1.0.0",
    description="IT utilities package",
    author="Your Name",
    packages=find_packages(),
    install_requires=[
        "requests>=2.31.0",
        "psutil>=5.9.0"
    ],
    python_requires=">=3.8"
)
```

**Installing Your Package**:

```bash
# Install in development mode
pip install -e .

# Or install normally
pip install .
```

### Section Summary

- ✅ Advanced pip usage
- ✅ Virtual environments
- ✅ requirements.txt
- ✅ Creating packages
- ✅ Package distribution

**Key IT Applications**:
- Dependency management
- Project isolation
- Package distribution
- Version control
- Deployment preparation

**Next**: We'll learn web development basics!

---

<a name="section-31-web"></a>
## Section 31: Web Development Basics
**Estimated Time: 2-3 hours**

### Introduction to Web Development

**Why Web Development in IT?**
- **Dashboards**: Create monitoring dashboards
- **APIs**: Build REST APIs for automation
- **Tools**: Create web-based IT tools
- **Reports**: Generate web-based reports

### Flask Basics

**Installing Flask**:
```bash
pip install flask
```

**Basic Flask Application**:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.route('/')
def home():
    return "IT Management System"

@app.route('/api/servers', methods=['GET'])
def get_servers():
    """Get list of servers"""
    servers = [
        {"name": "web-01", "status": "online"},
        {"name": "db-01", "status": "online"}
    ]
    return jsonify(servers)

@app.route('/api/servers/<server_name>', methods=['GET'])
def get_server(server_name):
    """Get specific server"""
    server = {"name": server_name, "status": "online"}
    return jsonify(server)

@app.route('/api/servers', methods=['POST'])
def add_server():
    """Add a new server"""
    data = request.json
    # Process server data
    return jsonify({"message": "Server added", "server": data}), 201

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

**IT Example: Server Management API**:

```python
from flask import Flask, jsonify, request
from datetime import datetime

app = Flask(__name__)

# In-memory storage (use database in production)
servers = {}

@app.route('/api/servers', methods=['GET'])
def list_servers():
    """List all servers"""
    return jsonify(list(servers.values()))

@app.route('/api/servers', methods=['POST'])
def create_server():
    """Create a new server"""
    data = request.json
    
    server = {
        "name": data["name"],
        "ip": data["ip"],
        "port": data.get("port", 80),
        "status": "offline",
        "created_at": datetime.now().isoformat()
    }
    
    servers[data["name"]] = server
    return jsonify(server), 201

@app.route('/api/servers/<name>', methods=['GET'])
def get_server(name):
    """Get server by name"""
    if name not in servers:
        return jsonify({"error": "Server not found"}), 404
    return jsonify(servers[name])

@app.route('/api/servers/<name>/status', methods=['PUT'])
def update_status(name):
    """Update server status"""
    if name not in servers:
        return jsonify({"error": "Server not found"}), 404
    
    data = request.json
    servers[name]["status"] = data["status"]
    servers[name]["updated_at"] = datetime.now().isoformat()
    
    return jsonify(servers[name])

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### Section Summary

- ✅ Flask basics
- ✅ REST API creation
- ✅ Request handling
- ✅ JSON responses
- ✅ Web development for IT

**Key IT Applications**:
- Monitoring dashboards
- REST APIs
- Web-based tools
- Configuration interfaces
- Reporting systems

**Next**: We'll learn data processing!

---

<a name="section-32-data"></a>
## Section 32: Data Processing and Analysis
**Estimated Time: 2-3 hours**

### Working with CSV (Advanced)

**Advanced CSV Processing**:

```python
import csv
from collections import defaultdict

def analyze_server_logs(csv_file):
    """Analyze server logs from CSV"""
    errors_by_server = defaultdict(int)
    total_requests = 0
    
    with open(csv_file, 'r') as f:
        reader = csv.DictReader(f)
        for row in reader:
            total_requests += 1
            if row['status'] == 'ERROR':
                errors_by_server[row['server']] += 1
    
    print(f"Total requests: {total_requests}")
    print("\nErrors by server:")
    for server, count in errors_by_server.items():
        print(f"  {server}: {count}")
```

### Working with Excel

**Installing openpyxl**:
```bash
pip install openpyxl
```

**Reading Excel Files**:

```python
from openpyxl import load_workbook

# Load workbook
wb = load_workbook('servers.xlsx')
ws = wb.active

# Read data
servers = []
for row in ws.iter_rows(min_row=2, values_only=True):  # Skip header
    servers.append({
        "name": row[0],
        "ip": row[1],
        "port": row[2],
        "status": row[3]
    })

print(f"Loaded {len(servers)} servers")
```

**Writing Excel Files**:

```python
from openpyxl import Workbook

# Create workbook
wb = Workbook()
ws = wb.active

# Add headers
ws.append(["Name", "IP", "Port", "Status"])

# Add data
servers = [
    ["web-01", "192.168.1.1", 80, "online"],
    ["web-02", "192.168.1.2", 80, "online"],
    ["db-01", "192.168.1.10", 3306, "offline"]
]

for server in servers:
    ws.append(server)

# Save
wb.save('servers.xlsx')
```

### Data Visualization (Basic)

**Installing matplotlib**:
```bash
pip install matplotlib
```

**Basic Charts**:

```python
import matplotlib.pyplot as plt

# CPU usage over time
hours = list(range(24))
cpu_usage = [45, 50, 48, 52, 55, 60, 65, 70, 68, 65, 60, 55, 50, 48, 45, 50, 55, 60, 65, 70, 68, 65, 60, 55]

plt.plot(hours, cpu_usage)
plt.xlabel('Hour of Day')
plt.ylabel('CPU Usage (%)')
plt.title('CPU Usage Over 24 Hours')
plt.grid(True)
plt.show()
```

### Section Summary

- ✅ Advanced CSV processing
- ✅ Excel file operations
- ✅ Data visualization
- ✅ Report generation
- ✅ Data analysis

**Key IT Applications**:
- Log analysis
- Report generation
- Data visualization
- Metrics analysis
- Trend analysis

**Next**: We'll learn cloud integration!

---

<a name="section-33-cloud"></a>
## Section 33: Cloud Integration
**Estimated Time: 2-3 hours**

> **☁️ Related Reading**: For cloud platform concepts, see the [Cloud Platforms: AWS, Azure, GCP](Cloud-Platforms:-AWS,-Azure,-GCP-‐-Compute,-Storage,-IAM,-Billing) guide.

### Introduction to Cloud SDKs

**Why Cloud Integration Matters**:
- **Automation**: Automate cloud resource management
- **Monitoring**: Monitor cloud services
- **Deployment**: Deploy applications to cloud
- **Cost Management**: Track and optimize costs

### AWS SDK (boto3)

**Installing boto3**:
```bash
pip install boto3
```

**Basic AWS Operations**:

```python
import boto3

# Create S3 client
s3 = boto3.client('s3',
    aws_access_key_id='your-key',
    aws_secret_access_key='your-secret',
    region_name='us-east-1'
)

# List buckets
buckets = s3.list_buckets()
for bucket in buckets['Buckets']:
    print(f"Bucket: {bucket['Name']}")

# Upload file
s3.upload_file('backup.db', 'my-bucket', 'backups/backup.db')

# Download file
s3.download_file('my-bucket', 'backups/backup.db', 'local_backup.db')
```

**IT Example: Automated Backup to S3**:

```python
import boto3
from datetime import datetime
import os

class S3BackupManager:
    """Manage backups to AWS S3"""
    
    def __init__(self, bucket_name, aws_key, aws_secret):
        self.bucket_name = bucket_name
        self.s3 = boto3.client('s3',
            aws_access_key_id=aws_key,
            aws_secret_access_key=aws_secret
        )
    
    def backup_file(self, local_file, remote_path=None):
        """Backup a file to S3"""
        if remote_path is None:
            timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
            filename = os.path.basename(local_file)
            remote_path = f"backups/{timestamp}/{filename}"
        
        try:
            self.s3.upload_file(local_file, self.bucket_name, remote_path)
            print(f"✓ Backed up {local_file} to s3://{self.bucket_name}/{remote_path}")
            return True
        except Exception as e:
            print(f"✗ Backup failed: {e}")
            return False
    
    def list_backups(self, prefix="backups/"):
        """List all backups"""
        try:
            response = self.s3.list_objects_v2(
                Bucket=self.bucket_name,
                Prefix=prefix
            )
            
            if 'Contents' in response:
                for obj in response['Contents']:
                    print(f"  {obj['Key']} ({obj['Size']} bytes)")
            return True
        except Exception as e:
            print(f"Error listing backups: {e}")
            return False

# Usage
backup_manager = S3BackupManager(
    "my-backup-bucket",
    "your-aws-key",
    "your-aws-secret"
)
backup_manager.backup_file("database.db")
backup_manager.list_backups()
```

### Azure SDK

**Installing Azure SDK**:
```bash
pip install azure-storage-blob
```

**Basic Azure Operations**:

```python
from azure.storage.blob import BlobServiceClient

# Connect to Azure Storage
connection_string = "your-connection-string"
blob_service = BlobServiceClient.from_connection_string(connection_string)

# List containers
containers = blob_service.list_containers()
for container in containers:
    print(f"Container: {container.name}")

# Upload blob
blob_client = blob_service.get_blob_client(
    container="backups",
    blob="backup.db"
)
with open("backup.db", "rb") as data:
    blob_client.upload_blob(data)
```

### GCP SDK

**Installing GCP SDK**:
```bash
pip install google-cloud-storage
```

**Basic GCP Operations**:

```python
from google.cloud import storage

# Create client
client = storage.Client()

# List buckets
buckets = client.list_buckets()
for bucket in buckets:
    print(f"Bucket: {bucket.name}")

# Upload file
bucket = client.bucket("my-bucket")
blob = bucket.blob("backups/backup.db")
blob.upload_from_filename("backup.db")
```

### Section Summary

- ✅ AWS SDK (boto3)
- ✅ Azure SDK
- ✅ GCP SDK
- ✅ Cloud storage operations
- ✅ Cloud automation

**Key IT Applications**:
- Cloud backups
- Resource management
- Cost monitoring
- Deployment automation
- Cloud monitoring

**Next**: We'll learn DevOps automation!

---

<a name="section-34-devops"></a>
## Section 34: DevOps Automation
**Estimated Time: 2-3 hours**

> **🔧 Related Reading**: For CI/CD concepts, see the [GitHub & CI/CD](GitHub-&-CI-CD-Complete-Beginner's-to-Advanced) guide. For Infrastructure as Code, see [Infrastructure as Code (IaC)](Infrastructure-as-Code-(IaC)).

### Introduction to DevOps Automation

**What is DevOps?**
DevOps combines development and operations to automate software delivery and infrastructure management.

**Why DevOps Automation Matters**:
- **Speed**: Deploy faster
- **Reliability**: Fewer errors
- **Consistency**: Same process every time
- **Scalability**: Handle growth easily

### Docker Basics

**Installing Docker Python SDK**:
```bash
pip install docker
```

**Basic Docker Operations**:

```python
import docker

# Connect to Docker
client = docker.from_env()

# List containers
containers = client.containers.list()
for container in containers:
    print(f"Container: {container.name} - Status: {container.status}")

# Run a container
container = client.containers.run(
    "nginx:latest",
    detach=True,
    ports={'80/tcp': 8080},
    name="my-nginx"
)

# Stop container
container.stop()

# Remove container
container.remove()
```

**IT Example: Container Management**:

```python
import docker
from datetime import datetime

class ContainerManager:
    """Manage Docker containers"""
    
    def __init__(self):
        self.client = docker.from_env()
    
    def list_containers(self, all_containers=False):
        """List all containers"""
        containers = self.client.containers.list(all=all_containers)
        return [
            {
                "name": c.name,
                "status": c.status,
                "image": c.image.tags[0] if c.image.tags else "unknown"
            }
            for c in containers
        ]
    
    def start_container(self, container_name):
        """Start a container"""
        try:
            container = self.client.containers.get(container_name)
            container.start()
            return True, f"Container {container_name} started"
        except docker.errors.NotFound:
            return False, f"Container {container_name} not found"
    
    def stop_container(self, container_name):
        """Stop a container"""
        try:
            container = self.client.containers.get(container_name)
            container.stop()
            return True, f"Container {container_name} stopped"
        except docker.errors.NotFound:
            return False, f"Container {container_name} not found"

# Usage
manager = ContainerManager()
containers = manager.list_containers()
for container in containers:
    print(f"{container['name']}: {container['status']}")
```

### CI/CD Integration

**GitHub Actions Example** (YAML):

```yaml
# .github/workflows/python-app.yml
name: Python Application

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.11'
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
    - name: Run tests
      run: |
        pytest
```

### Deployment Scripts

**IT Example: Deployment Automation**:

```python
import subprocess
import os
from pathlib import Path

class DeploymentManager:
    """Automate application deployment"""
    
    def __init__(self, project_path):
        self.project_path = Path(project_path)
    
    def deploy(self, environment="production"):
        """Deploy application"""
        print(f"Deploying to {environment}...")
        
        # 1. Run tests
        print("Running tests...")
        result = subprocess.run(["pytest"], cwd=self.project_path)
        if result.returncode != 0:
            print("✗ Tests failed - deployment aborted")
            return False
        
        # 2. Build
        print("Building application...")
        # Build steps here
        
        # 3. Deploy
        print(f"Deploying to {environment}...")
        # Deployment steps here
        
        print("✓ Deployment complete")
        return True

# Usage
deployer = DeploymentManager(".")
deployer.deploy("production")
```

### Section Summary

- ✅ Docker basics
- ✅ Container management
- ✅ CI/CD integration
- ✅ Deployment automation
- ✅ DevOps practices

**Key IT Applications**:
- Container orchestration
- Automated deployments
- CI/CD pipelines
- Infrastructure automation
- Monitoring integration

**Next**: Advanced IT projects!

---

<a name="section-35-projects"></a>
## Section 35: Advanced IT Projects
**Estimated Time: 2-3 hours**

### Project 1: Complete Server Monitoring System

```python
# complete_monitoring_system.py
import asyncio
import aiohttp
import sqlite3
import json
from datetime import datetime
from typing import List, Dict

class CompleteMonitoringSystem:
    """Complete server monitoring system"""
    
    def __init__(self, db_file="monitoring.db"):
        self.db_file = db_file
        self.servers = []
        self.init_database()
    
    def init_database(self):
        """Initialize monitoring database"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS servers (
                id INTEGER PRIMARY KEY,
                name TEXT UNIQUE,
                url TEXT,
                created_at TIMESTAMP
            )
        """)
        
        cursor.execute("""
            CREATE TABLE IF NOT EXISTS checks (
                id INTEGER PRIMARY KEY,
                server_id INTEGER,
                status TEXT,
                response_time REAL,
                timestamp TIMESTAMP,
                FOREIGN KEY (server_id) REFERENCES servers(id)
            )
        """)
        
        conn.commit()
        conn.close()
    
    def add_server(self, name, url):
        """Add server to monitor"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        
        try:
            cursor.execute("""
                INSERT INTO servers (name, url, created_at)
                VALUES (?, ?, ?)
            """, (name, url, datetime.now()))
            conn.commit()
            return True
        except sqlite3.IntegrityError:
            return False
        finally:
            conn.close()
    
    async def check_server(self, session, server_id, url):
        """Check a single server"""
        try:
            start = datetime.now()
            async with session.get(url, timeout=5) as response:
                duration = (datetime.now() - start).total_seconds()
                status = "online" if response.status == 200 else "error"
                
                # Store check result
                conn = sqlite3.connect(self.db_file)
                cursor = conn.cursor()
                cursor.execute("""
                    INSERT INTO checks (server_id, status, response_time, timestamp)
                    VALUES (?, ?, ?, ?)
                """, (server_id, status, duration, datetime.now()))
                conn.commit()
                conn.close()
                
                return {"server_id": server_id, "status": status, "time": duration}
        except Exception as e:
            conn = sqlite3.connect(self.db_file)
            cursor = conn.cursor()
            cursor.execute("""
                INSERT INTO checks (server_id, status, response_time, timestamp)
                VALUES (?, ?, ?, ?)
            """, (server_id, "error", None, datetime.now()))
            conn.commit()
            conn.close()
            return {"server_id": server_id, "status": "error", "error": str(e)}
    
    async def check_all_servers(self):
        """Check all servers concurrently"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        cursor.execute("SELECT id, name, url FROM servers")
        servers = cursor.fetchall()
        conn.close()
        
        async with aiohttp.ClientSession() as session:
            tasks = [
                self.check_server(session, server_id, url)
                for server_id, name, url in servers
            ]
            results = await asyncio.gather(*tasks)
        
        return results
    
    def generate_report(self, hours=24):
        """Generate monitoring report"""
        conn = sqlite3.connect(self.db_file)
        cursor = conn.cursor()
        
        cutoff = datetime.now().timestamp() - (hours * 3600)
        
        cursor.execute("""
            SELECT s.name, c.status, COUNT(*) as count
            FROM checks c
            JOIN servers s ON c.server_id = s.id
            WHERE c.timestamp > ?
            GROUP BY s.name, c.status
        """, (cutoff,))
        
        results = cursor.fetchall()
        conn.close()
        
        print("=" * 60)
        print(f"MONITORING REPORT (Last {hours} hours)")
        print("=" * 60)
        
        for name, status, count in results:
            print(f"{name}: {status} - {count} checks")
        
        return results

# Usage
async def main():
    monitor = CompleteMonitoringSystem()
    monitor.add_server("Google", "https://google.com")
    monitor.add_server("GitHub", "https://github.com")
    
    # Check all servers
    results = await monitor.check_all_servers()
    
    # Generate report
    monitor.generate_report()

# asyncio.run(main())
```

### Project 2: Automated Backup System

```python
# automated_backup_system.py
import os
import shutil
import tarfile
from datetime import datetime
from pathlib import Path

class AutomatedBackupSystem:
    """Automated backup system"""
    
    def __init__(self, backup_dir="/backups"):
        self.backup_dir = Path(backup_dir)
        self.backup_dir.mkdir(exist_ok=True)
    
    def backup_directory(self, source_dir, backup_name=None):
        """Backup a directory"""
        source = Path(source_dir)
        if not source.exists():
            raise FileNotFoundError(f"Source directory not found: {source_dir}")
        
        if backup_name is None:
            timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
            backup_name = f"{source.name}_{timestamp}"
        
        backup_path = self.backup_dir / f"{backup_name}.tar.gz"
        
        # Create tar archive
        with tarfile.open(backup_path, "w:gz") as tar:
            tar.add(source, arcname=source.name)
        
        print(f"✓ Backed up {source_dir} to {backup_path}")
        return backup_path
    
    def cleanup_old_backups(self, days_to_keep=7):
        """Remove backups older than specified days"""
        cutoff = datetime.now().timestamp() - (days_to_keep * 86400)
        deleted = 0
        
        for backup_file in self.backup_dir.glob("*.tar.gz"):
            if backup_file.stat().st_mtime < cutoff:
                backup_file.unlink()
                deleted += 1
                print(f"Deleted old backup: {backup_file.name}")
        
        print(f"Cleaned up {deleted} old backups")
        return deleted

# Usage
backup_system = AutomatedBackupSystem()
backup_system.backup_directory("/var/www")
backup_system.cleanup_old_backups(days_to_keep=7)
```

### Project 3: Configuration Management Tool

```python
# config_management_tool.py
import yaml
import json
from pathlib import Path
from typing import Dict, Any

class ConfigurationManager:
    """Comprehensive configuration management"""
    
    def __init__(self, config_dir="configs"):
        self.config_dir = Path(config_dir)
        self.config_dir.mkdir(exist_ok=True)
    
    def load_config(self, name: str, format: str = "yaml") -> Dict[str, Any]:
        """Load configuration file"""
        if format == "yaml":
            file_path = self.config_dir / f"{name}.yaml"
            with open(file_path, 'r') as f:
                return yaml.safe_load(f)
        elif format == "json":
            file_path = self.config_dir / f"{name}.json"
            with open(file_path, 'r') as f:
                return json.load(f)
    
    def save_config(self, name: str, config: Dict[str, Any], format: str = "yaml"):
        """Save configuration file"""
        if format == "yaml":
            file_path = self.config_dir / f"{name}.yaml"
            with open(file_path, 'w') as f:
                yaml.dump(config, f, default_flow_style=False)
        elif format == "json":
            file_path = self.config_dir / f"{name}.json"
            with open(file_path, 'w') as f:
                json.dump(config, f, indent=2)
    
    def validate_config(self, config: Dict[str, Any], required_keys: list) -> bool:
        """Validate configuration has required keys"""
        missing = [key for key in required_keys if key not in config]
        if missing:
            raise ValueError(f"Missing required keys: {missing}")
        return True

# Usage
manager = ConfigurationManager()
server_config = {
    "name": "web-01",
    "ip": "192.168.1.1",
    "port": 80,
    "services": ["http", "https"]
}
manager.save_config("web-01", server_config)
loaded = manager.load_config("web-01")
```

### Practice Exercises

**Exercise 1: Build Complete System**
```python
# Build a complete IT management system with:
# - Server monitoring
# - Configuration management
# - Automated backups
# - Logging
# - Reporting
```

**Exercise 2: Integration Project**
```python
# Create a project that integrates:
# - Multiple APIs
# - Database operations
# - File processing
# - Cloud storage
# - Web interface
```

### Section Summary

- ✅ Complete monitoring systems
- ✅ Automated backup systems
- ✅ Configuration management
- ✅ Integration projects
- ✅ Production-ready code

**Key IT Applications**:
- Enterprise monitoring
- Automated operations
- Configuration management
- System integration
- Production deployments

**Next**: We'll learn about troubleshooting common issues!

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
## Section 19: Complete Function Reference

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
