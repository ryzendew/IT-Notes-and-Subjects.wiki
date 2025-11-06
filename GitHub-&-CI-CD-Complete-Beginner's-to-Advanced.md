# GitHub & CI/CD Complete Beginner's Guide

## Table of Contents
- [What is GitHub?](#what-is-github)
- [Setting Up GitHub](#setting-up-github)
- [Basic Git Commands](#basic-git-commands)
- [Understanding GitHub Repositories](#understanding-github-repositories)
- [Collaboration on GitHub](#collaboration-on-github)
- [Introduction to CI/CD](#introduction-to-cicd)
- [GitHub Actions](#github-actions)
- [Jenkins](#jenkins)
- [GitLab CI](#gitlab-ci)
- [Advanced GitHub Features](#advanced-github-features)
- [Real-World Project Examples](#real-world-project-examples)
- [Troubleshooting Common Issues](#troubleshooting-common-issues)

## What is GitHub?

### Understanding Version Control
Think of GitHub like a "Google Docs for code" but much more powerful. It tracks every change you make to your files and lets multiple people work on the same project without overwriting each other's work.

**Simple Analogy:**
- **Git** = Time machine for your files
- **GitHub** = Cloud storage + collaboration tools for your time-traveling files

### Key Concepts Explained Simply

#### Repository (Repo)
A folder that contains all your project files plus the history of every change.

```
my-website/          ← Repository
├── index.html       ← Your website file
├── style.css        ← Your styling
└── .git/           ← Magic time-travel history (hidden)
```

#### Commit
A saved snapshot of your project at a specific time. Like saving a game - you can always go back to that point.

```
Commit Message: "Added blue button to homepage"
Date: November 5, 2024
Changes: 
- Added button to index.html
- Made button blue in style.css
```

#### Branch
A parallel universe where you can make changes without affecting the main project. When you're happy with your changes, you merge them back.

```
main branch: 🏠 Stable version of your house
└── new-kitchen branch: 🛠️ You're remodeling the kitchen
```

## Setting Up GitHub

### Step 1: Create GitHub Account
1. Go to [github.com](https://github.com)
2. Click "Sign up"
3. Enter email, password, username
4. Verify your email
5. Complete setup questions

### Step 2: Install Git on Your Computer

**Windows:**
1. Download from [git-scm.com](https://git-scm.com/)
2. Run installer
3. Use default options
4. Open Git Bash from Start menu

**Mac:**
```bash
# Open Terminal and install Xcode command line tools
xcode-select --install
```

**Linux (Ubuntu):**
```bash
sudo apt update
sudo apt install git
```

### Step 3: Configure Git with Your Info
```bash
# Tell Git who you are
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

# Make Git easier to use
git config --global init.defaultBranch main
git config --global pull.rebase false
```

### Step 4: Connect to GitHub Securely

**Method 1: Personal Access Token (Recommended for beginners)**
1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Click "Generate new token"
3. Give it a name like "My Laptop"
4. Check "repo" scope
5. Copy the token (treat it like a password!)

**Method 2: SSH Keys (Advanced)**
```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your-email@example.com"

# Copy the public key
cat ~/.ssh/id_ed25519.pub

# Add to GitHub: Settings → SSH and GPG keys → New SSH key
```

## Basic Git Commands

### Your First Git Project

**Scenario:** You're building a simple website

```bash
# 1. Create project folder
mkdir my-first-website
cd my-first-website

# 2. Initialize Git repository
git init

# 3. Create your first file
echo "<h1>Welcome to my site!</h1>" > index.html

# 4. Check what Git sees
git status

# 5. Stage your file (tell Git what to save)
git add index.html

# 6. Create your first commit (save the snapshot)
git commit -m "Create homepage with welcome message"

# 7. Connect to GitHub (create repo on GitHub first)
git remote add origin https://github.com/yourusername/my-first-website.git

# 8. Push to GitHub
git push -u origin main
```

### Essential Git Commands Cheat Sheet

```bash
# Daily workflow commands
git status              # See what files changed
git add .               # Stage all changes
git add filename.txt    # Stage specific file
git commit -m "message" # Save changes with description
git push                # Send changes to GitHub
git pull                # Get latest changes from GitHub

# History & information
git log                 # Show commit history
git log --oneline       # Compact history view
git show commit-id      # See what changed in a commit

# Branch commands
git branch              # List branches
git branch new-feature  # Create new branch
git checkout branch-name # Switch to branch
git checkout -b new-branch # Create and switch to new branch
git merge branch-name   # Combine branches

# Fixing mistakes
git restore filename    # Undo changes in file
git restore --staged filename # Unstage file
git reset --hard HEAD   # Throw away all uncommitted changes (CAREFUL!)
```

### Real Workflow Example: Building a To-Do App

```bash
# Day 1: Set up project
git init
echo "# My To-Do App" > README.md
git add .
git commit -m "Initialize project with README"

# Day 2: Add HTML structure
echo "<!DOCTYPE html>
<html>
<head>
    <title>To-Do App</title>
</head>
<body>
    <h1>My To-Do List</h1>
</body>
</html>" > index.html

git add index.html
git commit -m "Create basic HTML structure"

# Day 3: Add CSS styling
echo "body { font-family: Arial; }
h1 { color: blue; }" > style.css

git add style.css
git commit -m "Add basic styling"

# Day 4: Fix typo in CSS
echo "body { font-family: Arial; }
h1 { color: darkblue; }" > style.css  # Changed blue to darkblue

git add style.css
git commit -m "Improve heading color"

# View your progress
git log --oneline --graph
# Output:
# * a1b2c3d Improve heading color
# * e4f5g6h Add basic styling
# * i7j8k9l Create basic HTML structure
# * m0n1o2p Initialize project with README
```

## Understanding GitHub Repositories

### Creating Your First Repository

**Step-by-Step:**
1. Click "+" icon in top-right → "New repository"
2. Repository name: `my-learning-project`
3. Description: "My first GitHub repository for learning"
4. Public (others can see) or Private (only you)
5. ✅ "Add a README file"
6. ✅ "Add .gitignore" → Choose your language (Python, Node, etc.)
7. Click "Create repository"

### Repository Structure Deep Dive

```
my-project/
├── .github/                  # GitHub-specific configurations
│   └── workflows/           # GitHub Actions automations
├── src/                     # Source code
│   ├── main.py             # Main program file
│   └── utils.py            # Helper functions
├── tests/                   # Test files
│   └── test_main.py        # Tests for main.py
├── docs/                    # Documentation
│   └── installation.md     # Setup instructions
├── .gitignore              # Files Git should ignore
├── README.md               # Project description
├── LICENSE                 # Usage rights
└── requirements.txt        # Dependencies
```

### .gitignore - Why It's Important

**What it does:** Tells Git which files to ignore (like temporary files, passwords, build files)

**Example .gitignore for Python:**
```gitignore
# Python
__pycache__/
*.pyc
*.pyo
.env
venv/

# System files
.DS_Store
Thumbs.db

# IDE files
.vscode/
.idea/
*.swp

# Logs
*.log
```

**Example .gitignore for Node.js:**
```gitignore
# Dependencies
node_modules/
npm-debug.log*

# Environment variables
.env
.env.local

# Build outputs
dist/
build/
```

### README.md - Your Project's Storefront

```markdown
# 🚀 My Awesome Project

![Python Version](https://img.shields.io/badge/python-3.8+-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

A simple to-do list application to help you organize your tasks.

## ✨ Features

- ✅ Add, edit, and delete tasks
- 📱 Responsive design
- 💾 Save tasks locally
- 🎨 Beautiful interface

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/my-awesome-project.git
   cd my-awesome-project
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python src/main.py
   ```

## 🎯 Usage

```python
from todo_app import TodoList

my_list = TodoList()
my_list.add_task("Learn GitHub")
my_list.complete_task("Learn GitHub")
```

## 🤝 Contributing

We love contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.
```

## Collaboration on GitHub

### Issues - Tracking Tasks and Bugs

**Creating Your First Issue:**

1. Go to your repository
2. Click "Issues" tab
3. Click "New issue"
4. Fill in the template:

```markdown
## Describe the Bug
When I click the "Add Task" button with an empty input field, the page crashes.

### Steps to Reproduce
1. Go to the to-do app
2. Don't type anything in the task field
3. Click "Add Task" button
4. See error: "Uncaught TypeError: Cannot read property 'trim' of null"

### Expected Behavior
The app should show a warning message: "Please enter a task"

### Screenshots
![Error Screenshot](https://example.com/screenshot.png)

### Environment
- OS: Windows 11
- Browser: Chrome 98
- App Version: 1.0.0
```

**Issue Labels:**
- `bug` 🐛 - Something isn't working
- `enhancement` ✨ - New feature or improvement
- `documentation` 📚 - Documentation updates
- `good first issue` 🟢 - Good for new contributors

### Pull Requests - Contributing Changes

**Creating a Pull Request Step-by-Step:**

```bash
# 1. Create a branch for your feature
git checkout -b fix-empty-task-crash

# 2. Make your changes
# Edit the JavaScript file to add validation

# 3. Commit your changes
git add .
git commit -m "Add validation for empty task input"

# 4. Push to GitHub
git push origin fix-empty-task-crash
```

**Then on GitHub:**
1. You'll see a yellow banner: "Your recently pushed branches: fix-empty-task-crash"
2. Click "Compare & pull request"
3. Fill in the PR description:

```markdown
## What does this PR do?
Fixes the crash that occurs when clicking "Add Task" with empty input.

## Changes Made
- Added input validation in `app.js`
- Show warning message for empty inputs
- Added test cases for validation

## Testing
- [x] Test with empty input - shows warning
- [x] Test with valid input - adds task normally
- [x] Test with spaces only - shows warning

## Screenshots
**Before:** Page crashes ❌
**After:** Shows friendly warning ✅

## Related Issues
Closes #15  # (links to the issue you created)
```

### Code Reviews - The Collaboration Superpower

**How to Review Code:**
```markdown
## Review Comments

### 👍 Positive Feedback
"Great job adding input validation! The warning message is user-friendly."

### 🔧 Suggestions
- Consider moving the validation logic to a separate function
- Could we add a character limit for very long tasks?

### ❌ Critical Issues
- There's a typo in the warning message: "Plese" should be "Please"
- The test on line 45 is missing a semicolon

### ✅ Approval
LGTM! (Looks Good To Me) - Ready to merge after fixing the typo.
```

### Projects - Organizing Your Work

**Creating a Project Board:**
1. Go to your repository
2. Click "Projects" tab
3. Click "New project"
4. Choose "Basic kanban"
5. Name it "Development Sprint"

**Example Columns:**
```
To Do         → New features and bugs
In Progress   → Currently being worked on
Review        → Code review needed
Done          → Completed and tested
```

**Adding Issues to Project:**
1. Open an issue
2. On the right sidebar, click "Projects"
3. Select your project
4. Choose the column (To Do, In Progress, etc.)

### Wiki - Project Documentation

**Creating Your Wiki:**
1. Go to your repository
2. Click "Wiki" in the top navigation
3. Click "Create the first page"

**Example Wiki Structure:**
```
Home
├── User Guide
│   ├── Installation
│   ├── Basic Usage
│   └── Troubleshooting
├── Developer Guide
│   ├── Setup Development Environment
│   ├── Code Style Guide
│   └── Testing
└── API Documentation
    ├── Endpoints
    └── Examples
```

**Sample Wiki Page (Installation):**
```markdown
# Installation Guide

## Prerequisites
- Python 3.8 or higher
- pip package manager

## Step 1: Clone the Repository
```bash
git clone https://github.com/yourusername/project.git
cd project
```

## Step 2: Set Up Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

## Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

## Step 4: Run the Application
```bash
python main.py
```

## Common Issues
**Issue:** "python not found"
**Solution:** Use `python3` instead of `python`
```

## Introduction to CI/CD

### What is CI/CD? (In Simple Terms)

**CI/CD = Continuous Integration / Continuous Deployment**

Think of it like an automated factory assembly line for your code:

```
Code Changes → 🤖 Automated Tests → 🚀 Automatic Deployment
```

**Continuous Integration (CI):**
- Every time you push code, automatically:
  - ✅ Run tests
  - ✅ Check code quality
  - ✅ Build the application
  - ✅ Report issues

**Continuous Deployment (CD):**
- When tests pass, automatically:
  - 🚀 Deploy to website
  - 🚀 Release new version
  - 🚀 Update documentation

### Why CI/CD Matters

**Without CI/CD:**
```mermaid
graph LR
    A[Write Code] → B[Remember to Run Tests] → C[Manually Deploy] → D[Hope Nothing Breaks]
```

**With CI/CD:**
```mermaid
graph LR
    A[Write Code] → B[🤖 Auto-Test & Deploy] → C[Confidently Release]
```

### Key Benefits
1. **Catch bugs early** - Before they reach users
2. **Deploy faster** - Automation saves time
3. **More reliable** - Consistent process every time
4. **Team confidence** - Know your changes won't break things

## GitHub Actions

### What is GitHub Actions?

GitHub's built-in CI/CD system that runs workflows when events happen in your repository.

**Basic Concept:**
- **Event** (trigger) → **Workflow** (automation) → **Action** (step)

### Your First GitHub Actions Workflow

**Scenario:** Automatically run tests when someone pushes code

1. Create file: `.github/workflows/tests.yml`
2. Add this content:

```yaml
name: Run Tests

on:  # When to run
  push:          # When code is pushed
  pull_request:  # When PR is created/updated

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    # 1. Checkout code
    - name: Checkout repository
      uses: actions/checkout@v4
      
    # 2. Set up Python
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'
        
    # 3. Install dependencies
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        
    # 4. Run tests
    - name: Run tests
      run: |
        python -m pytest tests/
```

### Understanding the YAML Structure

```yaml
name: Run Tests  # Workflow name (shows in GitHub UI)

on:              # Triggers - when to run
  push:          # On any push to any branch
  pull_request:  # On any pull request
  schedule:      # On a schedule
    - cron: '0 2 * * *'  # Daily at 2 AM

jobs:            # What to actually do
  test:          # Job ID (can be anything)
    runs-on: ubuntu-latest  # Where to run
    
    steps:       # Individual tasks
    - name: Step 1
      uses: actions/checkout@v4  # Use pre-built action
      
    - name: Step 2  
      run: echo "Hello World"    # Run shell command
```

### Complete Real-World Example

**File:** `.github/workflows/ci-cd.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    name: Run Tests
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Setup Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'
        
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install pytest pytest-cov
        
    - name: Run tests with coverage
      run: |
        python -m pytest --cov=src tests/ --cov-report=xml
        
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        file: ./coverage.xml

  build:
    name: Build Application
    runs-on: ubuntu-latest
    needs: test  # Wait for test job to complete
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Build package
      run: |
        python setup.py sdist bdist_wheel
        
    - name: Upload build artifacts
      uses: actions/upload-artifact@v3
      with:
        name: python-package
        path: dist/

  deploy:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: build  # Wait for build
    if: github.ref == 'refs/heads/main'  # Only deploy from main branch
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./docs
```

### Common GitHub Actions Examples

**Node.js Application:**
```yaml
name: Node.js CI

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [14.x, 16.x, 18.x]

    steps:
    - uses: actions/checkout@v4
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v4
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
    - run: npm ci
    - run: npm run build
    - run: npm test
```

**Docker Build:**
```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Build Docker image
      run: |
        docker build -t my-app:${{ github.sha }} .
        
    - name: Push to GitHub Registry
      run: |
        echo ${{ secrets.GITHUB_TOKEN }} | docker login ghcr.io -u ${{ github.actor }} --password-stdin
        docker push ghcr.io/username/my-app:${{ github.sha }}
```

## Jenkins

### What is Jenkins?

An open-source automation server that can be set up on your own infrastructure. Think of it as a highly customizable robot butler for your code.

### Jenkins vs GitHub Actions

| Feature | GitHub Actions | Jenkins |
|---------|----------------|---------|
| Setup | Built into GitHub | Install and configure yourself |
| Cost | Free for public repos | Free but needs your own server |
| Customization | Good | Excellent |
| Learning Curve | Easier | Steeper |

### Setting Up Jenkins

**Step 1: Install Jenkins**
```bash
# On Ubuntu
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt update
sudo apt install jenkins

# Start Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

**Step 2: Initial Setup**
1. Open http://localhost:8080
2. Get initial password: `sudo cat /var/lib/jenkins/secrets/initialAdminPassword`
3. Install suggested plugins
4. Create admin user

### Creating Your First Jenkins Pipeline

**Method 1: Jenkinsfile in Your Repository**

Create `Jenkinsfile` in your project root:

```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/yourusername/your-repo.git'
            }
        }
        
        stage('Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }
        
        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
        
        stage('Deploy') {
            steps {
                sh 'npm run deploy'
            }
        }
    }
    
    post {
        always {
            emailext (
                subject: "Build Result: ${currentBuild.currentResult}",
                body: "Project ${env.JOB_NAME} build ${env.BUILD_NUMBER}: ${currentBuild.currentResult}\n\nCheck: ${env.BUILD_URL}",
                to: "team@example.com"
            )
        }
        success {
            slackSend channel: '#deployments', message: "Build Successful: ${env.JOB_NAME} ${env.BUILD_URL}"
        }
        failure {
            slackSend channel: '#alerts', message: "Build Failed: ${env.JOB_NAME} ${env.BUILD_URL}"
        }
    }
}
```

**Method 2: Jenkins Web Interface**

1. Go to Jenkins → New Item
2. Enter name: "My App Pipeline"
3. Select "Pipeline"
4. In Pipeline section:
   - Definition: "Pipeline script from SCM"
   - SCM: "Git"
   - Repository URL: your repo URL
   - Script Path: "Jenkinsfile"

### Advanced Jenkins Example

**Multi-environment Deployment:**
```groovy
pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'ghcr.io'
        IMAGE_NAME = 'my-app'
    }
    
    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}:${env.BUILD_ID}")
                }
            }
        }
        
        stage('Run Tests') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'npm run test:unit'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'npm run test:integration'
                    }
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                sh 'trivy image --exit-code 1 ${IMAGE_NAME}:${env.BUILD_ID}'
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch 'main'
            }
            steps {
                sh "kubectl set image deployment/my-app my-app=${IMAGE_NAME}:${env.BUILD_ID} -n staging"
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
                beforeInput true
            }
            input {
                message "Deploy to production?"
                ok "Deploy"
            }
            steps {
                sh "kubectl set image deployment/my-app my-app=${IMAGE_NAME}:${env.BUILD_ID} -n production"
            }
        }
    }
}
```

### Jenkins with GitHub Integration

**Webhook Setup:**
1. In Jenkins: Configure job → "Build Triggers" → "GitHub hook trigger for GITScm polling"
2. In GitHub: Repository Settings → Webhooks → Add webhook
   - Payload URL: `http://your-jenkins-server/github-webhook/`
   - Content type: `application/json`
   - Which events: "Just the push event"

## GitLab CI

### What is GitLab CI?

GitLab's built-in CI/CD system (similar to GitHub Actions) that uses `.gitlab-ci.yml` files for configuration.

### Your First GitLab CI Pipeline

Create `.gitlab-ci.yml` in your project root:

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - deploy

variables:
  NODE_VERSION: "16"

before_script:
  - apt-get update -qq && apt-get install -y -qq ssh-agent

test:
  stage: test
  image: node:$NODE_VERSION
  script:
    - npm install
    - npm test
  artifacts:
    paths:
      - coverage/
    reports:
      junit: junit.xml

build:
  stage: build
  image: node:$NODE_VERSION
  script:
    - npm run build
  artifacts:
    paths:
      - dist/
  dependencies:
    - test

deploy_staging:
  stage: deploy
  image: alpine:latest
  script:
    - apk add --no-cache rsync openssh
    - mkdir -p ~/.ssh
    - echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
    - rsync -avz dist/ user@staging-server:/var/www/html/
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - main

deploy_production:
  stage: deploy
  image: alpine:latest
  script:
    - apk add --no-cache rsync openssh
    - mkdir -p ~/.ssh
    - echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_rsa
    - chmod 600 ~/.ssh/id_rsa
    - rsync -avz dist/ user@prod-server:/var/www/html/
  environment:
    name: production
    url: https://example.com
  when: manual
  only:
    - main
```

### GitLab CI Concepts

**Stages:** Groups of jobs that run in sequence
**Jobs:** Individual tasks within stages
**Artifacts:** Files to pass between jobs
**Environments:** Deployment targets

### Advanced GitLab CI Example

```yaml
image: docker:20

services:
  - docker:20-dind

variables:
  DOCKER_HOST: tcp://docker:2375
  DOCKER_TLS_CERTDIR: ""
  CONTAINER_TEST_IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG
  CONTAINER_RELEASE_IMAGE: $CI_REGISTRY_IMAGE:latest

stages:
  - test
  - build
  - security
  - deploy

before_script:
  - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY

unit_tests:
  stage: test
  image: node:16-alpine
  script:
    - npm ci
    - npm run test:unit
  artifacts:
    reports:
      junit: reports/junit.xml

integration_tests:
  stage: test
  image: node:16-alpine
  services:
    - postgres:13
    - redis:6
  variables:
    POSTGRES_DB: test_db
    POSTGRES_USER: runner
    POSTGRES_PASSWORD: ""
  script:
    - npm ci
    - npm run test:integration

build:
  stage: build
  script:
    - docker build -t $CONTAINER_TEST_IMAGE .
    - docker push $CONTAINER_TEST_IMAGE

security_scan:
  stage: security
  image:
    name: aquasec/trivy:0.18.3
    entrypoint: [""]
  variables:
    TRIVY_USERNAME: $CI_REGISTRY_USER
    TRIVY_PASSWORD: $CI_REGISTRY_PASSWORD
  script:
    - trivy image --exit-code 0 --severity HIGH,CRITICAL $CONTAINER_TEST_IMAGE
    - trivy image --exit-code 1 --severity CRITICAL $CONTAINER_TEST_IMAGE

deploy_staging:
  stage: deploy
  environment:
    name: staging
    url: https://staging.example.com
  script:
    - docker pull $CONTAINER_TEST_IMAGE
    - docker tag $CONTAINER_TEST_IMAGE $CONTAINER_RELEASE_IMAGE
    - docker push $CONTAINER_RELEASE_IMAGE
    - kubectl set image deployment/my-app my-app=$CONTAINER_RELEASE_IMAGE -n staging
  only:
    - main

deploy_production:
  stage: deploy
  environment:
    name: production
    url: https://example.com
  script:
    - docker pull $CONTAINER_RELEASE_IMAGE
    - kubectl set image deployment/my-app my-app=$CONTAINER_RELEASE_IMAGE -n production
  when: manual
  only:
    - main
```

## Advanced GitHub Features

### GitHub Packages

**Publishing npm Package:**
```yaml
name: Publish Package

on:
  release:
    types: [created]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '16.x'
          registry-url: 'https://npm.pkg.github.com'
      - run: npm ci
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### GitHub Environments

**Using Environments for Deployment:**
```yaml
deploy:
  runs-on: ubuntu-latest
  environment: 
    name: production
    url: https://myapp.com
  steps:
    - name: Deploy to production
      run: ./deploy.sh
```

### Security Scanning

**CodeQL Analysis:**
```yaml
name: "CodeQL"

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '30 1 * * 0'

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest
    
    strategy:
      fail-fast: false
      matrix:
        language: [ 'javascript', 'python' ]
        
    steps:
    - name: Checkout repository
      uses: actions/checkout@v4
      
    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}
        
    - name: Autobuild
      uses: github/codeql-action/autobuild@v2
      
    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
```

## Real-World Project Examples

### Example 1: Simple Website with CI/CD

**Project Structure:**
```
simple-website/
├── .github/workflows/deploy.yml
├── index.html
├── style.css
├── script.js
└── README.md
```

**Workflow:**
```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Pages
        uses: actions/configure-pages@v3
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v2
        with:
          path: '.'
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v2
```

### Example 2: Full-Stack Application

**Backend CI/CD:**
```yaml
name: Backend CI/CD

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test-backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:13
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432
    
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v4
      with:
        python-version: '3.9'
        
    - name: Install dependencies
      run: |
        pip install -r requirements.txt
        pip install pytest pytest-cov
        
    - name: Run tests
      env:
        DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test_db
      run: |
        python -m pytest tests/ --cov=app --cov-report=xml
        
    - name: Build Docker image
      run: |
        docker build -t my-app:${{ github.sha }} .
```

## Troubleshooting Common Issues

### Git Issues

**Problem:** "Permission denied (publickey)"
```bash
# Solution: Set up SSH keys properly
ssh-keygen -t ed25519 -C "your-email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
# Copy public key to GitHub SSH settings
```

**Problem:** "Failed to push some refs"
```bash
# Solution: Pull latest changes first
git pull origin main
# Resolve any conflicts, then push again
git push origin main
```

### GitHub Actions Issues

**Problem:** Workflow not triggering
```yaml
# Check your on: triggers
on:
  push:
    branches: [ main ]  # Make sure branch name matches
  pull_request:
    branches: [ main ]
```

**Problem:** "Secret not found"
```yaml
# Make sure secret is set in repository settings
env:
  MY_SECRET: ${{ secrets.MY_SECRET }}
```

### Jenkins Issues

**Problem:** Pipeline won't start
```groovy
// Check agent specification
pipeline {
    agent any  // or agent { docker { image 'node:16' } }
}
```

**Problem:** Permission errors
```bash
# Fix Jenkins user permissions
sudo usermod -a -G docker jenkins
sudo systemctl restart jenkins
```

### General CI/CD Best Practices

1. **Start Simple** - Basic tests first, then add complexity
2. **Test Locally** - Run pipeline steps manually first
3. **Use Caching** - Speed up your pipelines
4. **Secure Secrets** - Never hardcode passwords
5. **Monitor Everything** - Set up alerts for failures
6. **Document Your Pipeline** - Comment complex steps

---

## Next Steps

1. **Practice** - Create a test repository and experiment
2. **Explore Templates** - GitHub Actions has many starter workflows
3. **Join Communities** - GitHub Community, Jenkins forums, GitLab forums
4. **Build Projects** - Apply these concepts to real projects
5. **Learn Advanced Topics** - Kubernetes deployment, security scanning, performance testing

Remember: The best way to learn is by doing! Start with a simple project and gradually add more CI/CD features as you become comfortable.

# GitHub & CI/CD Mastery: From Beginner to Advanced

## Table of Contents
- [Advanced Git Techniques](#advanced-git-techniques)
- [GitHub Power Features](#github-power-features)
- [Enterprise GitHub](#enterprise-github)
- [Advanced GitHub Actions](#advanced-github-actions)
- [Jenkins Mastery](#jenkins-mastery)
- [GitLab CI Advanced](#gitlab-ci-advanced)
- [CI/CD Architecture](#cicd-architecture)
- [Security & Best Practices](#security--best-practices)
- [Monitoring & Optimization](#monitoring--optimization)
- [Real-World Scenarios](#real-world-scenarios)

## Advanced Git Techniques

### Git History Manipulation

#### Interactive Rebase
```bash
# Rewrite last 3 commits
git rebase -i HEAD~3

# This opens your editor with:
pick a1b2c3d Add user authentication
pick e4f5g6h Fix login bug  
pick i7j8k9l Update documentation

# Change to:
reword a1b2c3d feat: add JWT authentication
fixup e4f5g6h Fix login validation bug
pick i7j8k9l docs: update API documentation
```

#### Squashing Commits
```bash
# Squash multiple commits into one
git rebase -i HEAD~5
# Change all but first "pick" to "squash" or "fixup"

# Alternative: soft reset and recommit
git reset --soft HEAD~3
git commit -m "Complete feature: user management system"
```

#### Stashing Complex Changes
```bash
# Stash with description
git stash push -m "WIP: user profile feature"

# Stash specific files
git stash push src/user-profile.js tests/user-profile.test.js

# List stashes
git stash list

# Apply specific stash
git stash apply stash@{1}

# Create branch from stash
git stash branch new-feature stash@{2}
```

### Advanced Branching Strategies

#### Git Flow
```bash
# Initialize git flow
git flow init

# Feature branches
git flow feature start user-authentication
git flow feature finish user-authentication

# Release branches  
git flow release start 1.2.0
git flow release finish 1.2.0

# Hotfix branches
git flow hotfix start 1.2.1
git flow hotfix finish 1.2.1
```

#### Trunk-Based Development
```bash
# Short-lived feature branches
git checkout -b feat/add-payment-integration
# Develop and test quickly
git checkout main
git merge --no-ff feat/add-payment-integration
git branch -d feat/add-payment-integration

# Feature flags for incomplete features
if (featureFlags.paymentIntegration) {
  processPayment();
}
```

### Advanced Git Hooks

#### Client-Side Hooks
```bash
# .git/hooks/pre-commit
#!/bin/bash
# Run tests before commit
npm test
if [ $? -ne 0 ]; then
  echo "Tests failed! Commit aborted."
  exit 1
fi

# .git/hooks/pre-push
#!/bin/bash  
# Run integration tests before push
npm run test:integration
if [ $? -ne 0 ]; then
  echo "Integration tests failed! Push aborted."
  exit 1
fi
```

#### Server-Side Hooks (GitHub)
Use GitHub Actions for server-side validation:
```yaml
name: Pre-receive Checks

on:
  push:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check commit messages
        run: |
          # Validate commit message format
          git log --oneline -1 | grep -E "^(feat|fix|docs|style|refactor|test|chore): .+"
```

### Git Submodules and Subtrees

#### Git Submodules
```bash
# Add submodule
git submodule add https://github.com/company/shared-components.git

# Clone repository with submodules
git clone --recurse-submodules https://github.com/company/main-project.git

# Update submodules
git submodule update --remote

# Working with submodules
cd shared-components
git checkout main
git pull origin main
cd ..
git add shared-components
git commit -m "Update shared components to latest version"
```

#### Git Subtrees
```bash
# Add subtree
git subtree add --prefix=lib/shared https://github.com/company/shared-components.git main --squash

# Pull changes from subtree
git subtree pull --prefix=lib/shared https://github.com/company/shared-components.git main --squash

# Push changes to subtree
git subtree push --prefix=lib/shared https://github.com/company/shared-components.git feature-branch
```

## GitHub Power Features

### GitHub API Integration

#### REST API Examples
```javascript
// Get repository information
const response = await fetch('https://api.github.com/repos/owner/repo', {
  headers: {
    'Authorization': `token ${process.env.GITHUB_TOKEN}`,
    'Accept': 'application/vnd.github.v3+json'
  }
});

// Create an issue
const issue = await fetch('https://api.github.com/repos/owner/repo/issues', {
  method: 'POST',
  headers: {
    'Authorization': `token ${process.env.GITHUB_TOKEN}`,
    'Accept': 'application/vnd.github.v3+json'
  },
  body: JSON.stringify({
    title: 'Bug: Login page crash',
    body: 'The login page crashes when...',
    labels: ['bug', 'high-priority']
  })
});
```

#### GitHub CLI Advanced Usage
```bash
# Manage issues
gh issue create --title "Feature request" --body "Description" --label enhancement
gh issue list --state open --label bug
gh issue close 123 --comment "Fixed in #456"

# Manage pull requests
gh pr create --base main --head feature-branch --title "Add feature" --body "Description"
gh pr review 123 --approve --body "LGTM!"
gh pr merge 123 --squash --delete-branch

# Manage repositories
gh repo create my-project --private --description "New project"
gh repo fork owner/repo --clone
gh repo view --web
```

### GitHub Pages Advanced

#### Custom Domains with HTTPS
```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          
      - name: Install and build
        run: |
          npm ci
          npm run build
          
      - name: Setup Pages
        uses: actions/configure-pages@v3
        
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v2
        with:
          path: ./dist
          
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v2
```

#### Jekyll with Custom Plugins
```yaml
# _config.yml
title: "My Advanced Site"
description: "A sophisticated GitHub Pages site"
plugins:
  - jekyll-sitemap
  - jekyll-seo-tag
  - jekyll-feed

# Gemfile
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
gem "jekyll-sitemap"
gem "jekyll-seo-tag"
```

### GitHub Advanced Security

#### Code Scanning
```yaml
name: CodeQL Advanced

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 2 * * 0'

jobs:
  analyze:
    name: Analyze
    runs-on: ubuntu-latest
    
    strategy:
      fail-fast: false
      matrix:
        language: [ 'javascript', 'python', 'java' ]
        
    steps:
    - name: Checkout repository
      uses: actions/checkout@v4
      
    - name: Initialize CodeQL
      uses: github/codeql-action/init@v2
      with:
        languages: ${{ matrix.language }}
        queries: security-extended,security-and-quality
        
    - name: Autobuild
      uses: github/codeql-action/autobuild@v2
      
    - name: Perform CodeQL Analysis
      uses: github/codeql-action/analyze@v2
      with:
        category: "/language:${{ matrix.language }}"
```

#### Secret Scanning
```yaml
name: Secret Scanning

on: [push, pull_request]

jobs:
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        
      - name: Detect secrets
        uses: gitleaks/gitleaks-action@v2
        with:
          config-path: .gitleaks.toml
          
      - name: TruffleHog Scan
        uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.base_ref }}
          head: ${{ github.head_ref }}
```

### GitHub Projects Automation

#### Project Automation with Actions
```yaml
name: Project Automation

on:
  issues:
    types: [opened, labeled]
  pull_request:
    types: [opened, closed, ready_for_review]

jobs:
  add-to-project:
    runs-on: ubuntu-latest
    steps:
      - name: Add new issues to project
        if: github.event_name == 'issues' && github.event.action == 'opened'
        uses: actions/add-to-project@v0.5.0
        with:
          project-url: https://github.com/orgs/your-org/projects/1
          github-token: ${{ secrets.PROJECT_TOKEN }}
          
      - name: Move PR to review column
        if: github.event_name == 'pull_request' && github.event.action == 'ready_for_review'
        uses: actions/github-script@v7
        with:
          script: |
            // Advanced project automation logic
            await github.rest.projects.moveCard({
              card_id: context.payload.project_card.id,
              position: 'top',
              column_id: 'REVIEW_COLUMN_ID'
            })
```

## Enterprise GitHub

### GitHub Organizations

#### Team Management
```yaml
# .github/CODEOWNERS
# Global owners
* @org/tech-leads

# Frontend code ownership
/src/frontend/** @org/frontend-team

# Backend code ownership  
/src/backend/** @org/backend-team

# Database changes
/src/migrations/** @org/dba-team @org/backend-team
```

#### Repository Templates
```bash
# Create template repository
# Settings → Template repository → ✅

# Use template
git clone https://github.com/org/template-repo.git new-project
cd new-project
git remote set-url origin https://github.com/org/new-project.git
```

### GitHub Enterprise Server

#### High Availability Setup
```yaml
# github-actions-runner/values.yaml
replicaCount: 3

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80

resources:
  limits:
    cpu: 1000m
    memory: 2Gi
  requests:
    cpu: 500m
    memory: 1Gi
```

#### Backup Strategies
```bash
#!/bin/bash
# backup-github-enterprise.sh

# Backup configuration
ghe-backup-config

# Backup data
ghe-backup

# Verify backup
ghe-backup-verify

# Upload to cloud storage
aws s3 sync /data/github-backups s3://company-github-backups/
```

## Advanced GitHub Actions

### Composite Actions

#### Reusable Build Action
```yaml
# .github/actions/build-node/action.yml
name: 'Node.js Build'
description: 'Build Node.js application with caching'

inputs:
  node-version:
    description: 'Node.js version'
    required: true
    default: '18'
  build-command:
    description: 'Build command'
    required: false
    default: 'npm run build'

runs:
  using: "composite"
  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: 'npm'
        
    - name: Install dependencies
      shell: bash
      run: npm ci
      
    - name: Build application
      shell: bash
      run: ${{ inputs.build-command }}
      
    - name: Upload build artifacts
      uses: actions/upload-artifact@v3
      with:
        name: build-output
        path: dist/
```

#### Using Composite Actions
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/build-node
        with:
          node-version: '18'
          build-command: 'npm run build:production'
```

### Reusable Workflows

#### Shared CI Workflow
```yaml
# .github/workflows/shared-ci.yml
name: Shared CI Pipeline

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      deploy:
        required: false
        type: boolean
        default: false

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16, 18, 20]
    steps:
      - uses: actions/checkout@v4
      - uses: ./.github/actions/build-node
        
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run security scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
          
  deploy:
    if: ${{ inputs.deploy }}
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - name: Deploy to environment
        run: echo "Deploying to ${{ inputs.environment }}"
```

#### Calling Reusable Workflows
```yaml
# In project repository
name: Project CI/CD

on:
  push:
    branches: [main]

jobs:
  call-shared-workflow:
    uses: company/shared-workflows/.github/workflows/shared-ci.yml@main
    with:
      environment: 'production'
      deploy: true
    secrets: inherit
```

### Advanced Caching Strategies

#### Multi-level Caching
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Cache node modules
        uses: actions/cache@v3
        id: npm-cache
        with:
          path: |
            ~/.npm
            node_modules
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-
            
      - name: Cache build outputs
        uses: actions/cache@v3
        with:
          path: |
            dist/
            build/
          key: ${{ runner.os }}-build-${{ github.sha }}
          
      - name: Cache Docker layers
        uses: actions/cache@v3
        with:
          path: /tmp/.buildx-cache
          key: ${{ runner.os }}-docker-${{ hashFiles('**/Dockerfile') }}
          restore-keys: |
            ${{ runner.os }}-docker-
```

### Self-Hosted Runners

#### Auto-scaling Runners
```yaml
# .github/workflows/scale-runners.yml
name: Scale Runners

on:
  workflow_dispatch:
  schedule:
    - cron: '*/5 * * * *'

jobs:
  scale:
    runs-on: ubuntu-latest
    steps:
      - name: Calculate required runners
        id: calculate
        uses: actions/github-script@v7
        with:
          script: |
            const queued = await github.rest.actions.listJobsForWorkflowRun({
              owner: context.repo.owner,
              repo: context.repo.repo,
              run_id: context.runId,
              status: 'queued'
            });
            return queued.data.total_count;
            
      - name: Scale up runners
        if: steps.calculate.outputs.result > 0
        run: |
          # Scale Kubernetes deployment
          kubectl scale deployment github-runner --replicas=5
```

#### Runner Groups and Labels
```yaml
jobs:
  build:
    runs-on: [self-hosted, linux, x64, gpu]
    
  test:
    runs-on: [self-hosted, linux, arm64]
    
  deploy:
    runs-on: [self-hosted, windows, production]
```

## Jenkins Mastery

### Pipeline as Code Advanced

#### Declarative Pipeline with Libraries
```groovy
// Jenkinsfile
@Library('company-shared-lib@main')_

pipeline {
    agent {
        kubernetes {
            label 'jenkins-agent'
            yaml """
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: node
    image: node:18-alpine
    command: ['cat']
    tty: true
    resources:
      limits:
        memory: 1Gi
        cpu: 500m
  - name: docker
    image: docker:20
    command: ['cat']
    tty: true
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
  volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
"""
        }
    }
    
    environment {
        DOCKER_REGISTRY = 'ghcr.io'
        IMAGE_TAG = "${env.BRANCH_NAME}-${env.BUILD_ID}"
    }
    
    stages {
        stage('Build and Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        container('node') {
                            sh 'npm ci'
                            sh 'npm run test:unit'
                        }
                    }
                }
                stage('Integration Tests') {
                    steps {
                        container('node') {
                            sh 'npm run test:integration'
                        }
                    }
                }
            }
            post {
                always {
                    junit 'reports/**/*.xml'
                    publishHTML([
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'coverage',
                        reportFiles: 'index.html',
                        reportName: 'Coverage Report'
                    ])
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                container('node') {
                    sh 'npm audit --audit-level moderate'
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                container('docker') {
                    sh """
                    docker build -t ${DOCKER_REGISTRY}/${env.JOB_NAME}:${IMAGE_TAG} .
                    docker push ${DOCKER_REGISTRY}/${env.JOB_NAME}:${IMAGE_TAG}
                    """
                }
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch 'main'
            }
            steps {
                kubernetesDeploy(
                    configs: 'k8s/staging/**',
                    kubeconfigId: 'k8s-staging-config',
                    enableConfigSubstitution: true
                )
            }
        }
    }
    
    post {
        success {
            slackSend(
                channel: '#deployments',
                message: "SUCCESS: Job ${env.JOB_NAME} - ${env.BUILD_URL}"
            )
        }
        failure {
            slackSend(
                channel: '#alerts',
                message: "FAILED: Job ${env.JOB_NAME} - ${env.BUILD_URL}"
            )
        }
        always {
            cleanWs()
        }
    }
}
```

### Shared Libraries

#### Library Structure
```
vars/
    buildApp.groovy
    deployApp.groovy
    securityScan.groovy
src/
    com/company/
        BuildTools.groovy
        DeploymentTools.groovy
resources/
    deployment-templates/
        staging.yaml
        production.yaml
```

#### Custom Library Functions
```groovy
// vars/buildApp.groovy
def call(Map config) {
    def tools = new com.company.BuildTools()
    
    stage('Build') {
        tools.setupEnvironment(config.nodeVersion)
        tools.installDependencies()
        tools.runTests()
        tools.buildArtifact()
    }
    
    if (config.securityScan) {
        stage('Security Scan') {
            securityScan()
        }
    }
}

// src/com/company/BuildTools.groovy
package com.company

class BuildTools {
    def setupEnvironment(String nodeVersion) {
        sh "nvm use ${nodeVersion}"
    }
    
    def installDependencies() {
        sh 'npm ci --audit=false'
    }
    
    def runTests() {
        sh 'npm run test:ci'
    }
    
    def buildArtifact() {
        sh 'npm run build'
        archiveArtifacts 'dist/**/*'
    }
}
```

### Jenkins Configuration as Code (JCasC)

#### Configuration File
```yaml
# jenkins.yaml
jenkins:
  systemMessage: "Company CI/CD Platform"
  numExecutors: 0
  securityRealm:
    local:
      allowsSignup: false
      users:
      - id: "admin"
        password: "${ADMIN_PASSWORD}"
  
  authorizationStrategy:
    roleBased:
      roles:
        global:
        - name: "admin"
          permissions:
          - "Overall/Administer"
          - "Job/Build"
        - name: "developer"
          permissions:
          - "Job/Build"
          - "Job/Read"
  
unclassified:
  location:
    url: "https://jenkins.company.com"
  
tool:
  nodejs:
    installations:
    - name: "nodejs-18"
      properties:
      - installSource:
          installers:
          - nodeJSInstaller:
              id: "18.17.1"
              npmPackagesRefreshHours: 24
```

### Advanced Jenkins Plugins

#### Pipeline Utility Steps
```groovy
pipeline {
    agent any
    stages {
        stage('Process JSON') {
            steps {
                script {
                    def packageJson = readJSON file: 'package.json'
                    def version = packageJson.version
                    echo "Building version: ${version}"
                    
                    // Write updated version
                    packageJson.version = "${version}-${env.BUILD_NUMBER}"
                    writeJSON file: 'package.json', json: packageJson
                }
            }
        }
        
        stage('YAML Configuration') {
            steps {
                script {
                    def config = readYaml file: 'config.yaml'
                    env.APP_NAME = config.application.name
                    env.APP_ENV = config.environment
                }
            }
        }
    }
}
```

## GitLab CI Advanced

### Complex Pipeline Architectures

#### Parent-Child Pipelines
```yaml
# .gitlab-ci.yml (Parent)
stages:
  - triggers
  - deploy

include:
  - local: '/.gitlab/ci-templates.yml'

trigger-microservices:
  stage: triggers
  parallel:
    matrix:
      - SERVICE: auth-service
        PATH: services/auth
      - SERVICE: user-service  
        PATH: services/user
      - SERVICE: payment-service
        PATH: services/payment
  trigger:
    include: 
      - local: '$PATH/.gitlab-ci.yml'
    strategy: depend

deploy-orchestration:
  stage: deploy
  needs: []
  script:
    - echo "Deploying all services"
    - ./scripts/deploy-orchestration.sh
```

#### Dynamic Child Pipelines
```yaml
generate-pipeline:
  stage: build
  script:
    - |
      cat > dynamic-child.yml << EOF
      deploy-to-region:
        script: echo "Deploying to region"
        parallel:
          matrix:
            - REGION: [us-east-1, us-west-2, eu-west-1]
      EOF
  artifacts:
    paths:
      - dynamic-child.yml

child-pipeline:
  stage: test
  trigger:
    include:
      - artifact: dynamic-child.yml
        job: generate-pipeline
    strategy: depend
```

### Advanced Caching and Artifacts

#### Multi-level Caching
```yaml
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/
    - .yarn/
    - target/
  policy: pull-push

stages:
  - prepare
  - build
  - test

prepare-dependencies:
  stage: prepare
  script:
    - yarn install --frozen-lockfile
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
    policy: push
  only:
    changes:
      - package.json
      - yarn.lock

build:
  stage: build
  script:
    - yarn build
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - dist/
    policy: push
  artifacts:
    paths:
      - dist/
    expire_in: 1 week

test:
  stage: test
  script:
    - yarn test
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
    policy: pull
  dependencies:
    - build
```

### GitLab Container Registry

#### Multi-architecture Builds
```yaml
build-multi-arch:
  stage: build
  image: docker:20
  services:
    - docker:20-dind
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
  script:
    - |
      docker buildx create --use
      docker buildx build \
        --platform linux/amd64,linux/arm64 \
        --tag $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA \
        --tag $CI_REGISTRY_IMAGE:latest \
        --push .
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

#### Security Scanning Pipeline
```yaml
stages:
  - test
  - security
  - deploy

sast:
  stage: security
  include:
    - template: Security/SAST.gitlab-ci.yml

container_scanning:
  stage: security
  image: 
    name: registry.gitlab.com/gitlab-org/security-products/container-scanning:latest
  variables:
    GIT_STRATEGY: none
  allow_failure: true
  script:
    - /container-scanning.sh
  artifacts:
    reports:
      container_scanning: gl-container-scanning-report.json

dependency_scanning:
  stage: security
  include:
    - template: Security/Dependency-Scanning.gitlab-ci.yml

license_scanning:
  stage: security
  include:
    - template: Security/License-Scanning.gitlab-ci.yml
```

### GitLab Pages Advanced

#### Automated Documentation
```yaml
pages:
  stage: deploy
  image: node:18
  script:
    - npm install
    - npm run docs:build
    - mv public docs/
  artifacts:
    paths:
      - public
  only:
    - main
  environment:
    name: pages
    url: https://$CI_PROJECT_NAMESPACE.gitlab.io/$CI_PROJECT_NAME
```

## CI/CD Architecture

### Multi-Environment Deployment

#### Environment-Specific Configurations
```yaml
# .github/workflows/deploy.yml
name: Multi-Environment Deployment

on:
  push:
    branches: [develop, main, release/*]

jobs:
  determine-environment:
    runs-on: ubuntu-latest
    outputs:
      environment: ${{ steps.env.outputs.environment }}
      should-deploy: ${{ steps.env.outputs.should-deploy }}
    steps:
      - name: Determine environment
        id: env
        run: |
          if [[ ${{ github.ref }} == 'refs/heads/develop' ]]; then
            echo "environment=staging" >> $GITHUB_OUTPUT
            echo "should-deploy=true" >> $GITHUB_OUTPUT
          elif [[ ${{ github.ref }} == 'refs/heads/main' ]]; then
            echo "environment=production" >> $GITHUB_OUTPUT
            echo "should-deploy=true" >> $GITHUB_OUTPUT
          else
            echo "environment=test" >> $GITHUB_OUTPUT
            echo "should-deploy=false" >> $GITHUB_OUTPUT
          fi

  deploy:
    needs: determine-environment
    if: needs.determine-environment.outputs.should-deploy == 'true'
    runs-on: ubuntu-latest
    environment: ${{ needs.determine-environment.outputs.environment }}
    strategy:
      matrix:
        region: [us-east-1, us-west-2, eu-central-1]
    steps:
      - name: Deploy to ${{ matrix.region }}
        run: |
          ./deploy.sh \
            --environment ${{ needs.determine-environment.outputs.environment }} \
            --region ${{ matrix.region }}
```

### Blue-Green Deployment

#### Kubernetes Blue-Green
```yaml
# GitHub Actions
- name: Blue-Green Deployment
  run: |
    # Determine current color
    CURRENT_COLOR=$(kubectl get service app-service -o jsonpath='{.spec.selector.color}')
    if [ "$CURRENT_COLOR" = "blue" ]; then
      NEW_COLOR="green"
      OLD_COLOR="blue"
    else
      NEW_COLOR="blue" 
      OLD_COLOR="green"
    fi
    
    # Deploy new version
    kubectl set image deployment/app-$NEW_COLOR app=my-app:${{ github.sha }}
    kubectl rollout status deployment/app-$NEW_COLOR
    
    # Switch service
    kubectl patch service app-service -p "{\"spec\":{\"selector\":{\"color\":\"$NEW_COLOR\"}}}"
    
    # Keep old deployment for rollback
    kubectl scale deployment/app-$OLD_COLOR --replicas=1
```

### Canary Releases

#### Gradual Traffic Shifting
```yaml
- name: Canary Deployment
  run: |
    # Deploy canary version
    kubectl set image deployment/app-canary app=my-app:${{ github.sha }}
    
    # Gradually shift traffic (10% initially)
    kubectl apply -f - <<EOF
    apiVersion: networking.istio.io/v1alpha3
    kind: VirtualService
    metadata:
      name: app-vs
    spec:
      hosts:
      - app.example.com
      http:
      - route:
        - destination:
            host: app-primary
          weight: 90
        - destination:
            host: app-canary  
          weight: 10
    EOF
    
    # Wait and monitor metrics
    sleep 300
    
    # If metrics look good, shift more traffic
    # Continue until 100% traffic to canary
```

## Security & Best Practices

### Secrets Management

#### GitHub Actions Secrets
```yaml
name: Secure Deployment

on:
  release:
    types: [published]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
          
      - name: Login to Docker Registry
        run: |
          echo ${{ secrets.DOCKER_PASSWORD }} | docker login \
            -u ${{ secrets.DOCKER_USERNAME }} \
            --password-stdin
            
      - name: Deploy with sensitive data
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          API_KEYS: ${{ secrets.API_KEYS }}
        run: |
          ./deploy.sh
```

#### HashiCorp Vault Integration
```yaml
- name: Get secrets from Vault
  uses: hashicorp/vault-action@v2
  with:
    url: https://vault.company.com
    token: ${{ secrets.VAULT_TOKEN }}
    secrets: |
      secret/data/ci/database url | DATABASE_URL ;
      secret/data/ci/api keys | API_KEYS
      
- name: Use secrets
  run: |
    echo "Database URL: $DATABASE_URL"
    # Secrets are automatically available as environment variables
```

### Security Scanning

#### Comprehensive Security Pipeline
```yaml
name: Security Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run SAST
        uses: github/codeql-action/analyze@v2
        
  secret-scanning:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Detect secrets
        uses: gitleaks/gitleaks-action@v2
        
  container-scanning:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build container
        run: docker build -t my-app:test .
      - name: Scan container
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: my-app:test
          format: sarif
          output: trivy-results.sarif
          
  dependency-scanning:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Scan dependencies
        run: |
          npm audit --audit-level high
          pip-audit
          bundle audit
```

### Compliance and Governance

#### Policy as Code
```yaml
name: Compliance Check

on:
  pull_request:
    branches: [main]

jobs:
  policy-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check policies
        uses: open-policy-agent/conftest-action@v2
        with:
          files: |
            k8s/**/*.yaml
            docker-compose.yml
          policy: policies/
```

## Monitoring & Optimization

### Pipeline Metrics

#### Custom Dashboards
```yaml
- name: Send metrics to Datadog
  uses: actions/github-script@v7
  with:
    script: |
      const metrics = {
        pipeline_duration: ${{ job.status }} == 'success' ? ${{ job.steps.reduce((total, step) => total + step.duration, 0) }} : 0,
        test_coverage: ${{ steps.test-coverage.outputs.percentage }},
        build_size: ${{ steps.build.outputs.size }},
        deployment_time: ${{ steps.deploy.outputs.duration }}
      }
      
      await fetch('https://api.datadoghq.com/api/v1/series', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'DD-API-KEY': '${{ secrets.DATADOG_API_KEY }}'
        },
        body: JSON.stringify({
          series: [{
            metric: 'ci.pipeline.metrics',
            points: [[Math.floor(Date.now() / 1000), metrics]],
            tags: [
              `repository:${context.repo.owner}/${context.repo.repo}`,
              `branch:${context.ref}`,
              `workflow:${context.workflow}`
            ]
          }]
        })
      })
```

### Performance Optimization

#### Parallel Execution
```yaml
jobs:
  unit-tests:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        test-group: [1, 2, 3, 4, 5]
    steps:
      - uses: actions/checkout@v4
      - name: Run test group ${{ matrix.test-group }}
        run: npm run test:group-${{ matrix.test-group }}
        
  integration-tests:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [chrome, firefox, safari]
        os: [ubuntu-latest, windows-latest, macos-latest]
    steps:
      - uses: actions/checkout@v4
      - name: Run integration tests on ${{ matrix.environment }}
        run: npm run test:integration --browser=${{ matrix.environment }}
```

#### Smart Caching
```yaml
- name: Cache with intelligent key
  uses: actions/cache@v3
  with:
    path: |
      node_modules
      ~/.cache
      .next/cache
    key: ${{ runner.os }}-${{ hashFiles('package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.ts') }}
    restore-keys: |
      ${{ runner.os }}-${{ hashFiles('package-lock.json') }}-
      ${{ runner.os }}-
```

## Real-World Scenarios

### Microservices Deployment
```yaml
name: Microservices Deployment

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      services:
        description: 'Services to deploy'
        required: false
        default: 'all'

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.changes.outputs.services }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v2
        id: changes
        with:
          filters: |
            auth-service:
              - 'services/auth/**'
            user-service:
              - 'services/user/**'
            payment-service:
              - 'services/payment/**'

  deploy-services:
    needs: detect-changes
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: ${{ fromJSON(needs.detect-changes.outputs.services) }}
    steps:
      - name: Deploy ${{ matrix.service }}
        run: |
          cd services/${{ matrix.service }}
          ./deploy.sh
```

### Mobile App CI/CD
```yaml
name: Mobile App Release

on:
  push:
    tags: ['v*']

jobs:
  ios-build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install certificates
        uses: actions/ios-signing@v1
        with:
          certificate-base64: ${{ secrets.IOS_CERTIFICATE }}
          certificate-password: ${{ secrets.IOS_CERTIFICATE_PASSWORD }}
          provisioning-profile-base64: ${{ secrets.IOS_PROVISIONING_PROFILE }}
      - name: Build iOS app
        run: |
          xcodebuild -workspace MyApp.xcworkspace \
            -scheme MyApp \
            -configuration Release \
            -archivePath build/MyApp.xcarchive \
            archive
      - name: Export IPA
        run: |
          xcodebuild -exportArchive \
            -archivePath build/MyApp.xcarchive \
            -exportOptionsPlist ExportOptions.plist \
            -exportPath build
      - name: Upload to TestFlight
        uses: apple-actions/upload-testflight-build@v1
        with:
          app-path: build/MyApp.ipa
          issuer-id: ${{ secrets.APPSTORE_ISSUER_ID }}
          api-key-id: ${{ secrets.APPSTORE_API_KEY_ID }}
          api-private-key: ${{ secrets.APPSTORE_API_PRIVATE_KEY }}

  android-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Android APK
        run: |
          ./gradlew assembleRelease
      - name: Sign APK
        uses: r0adkll/sign-android-release@v1
        with:
          releaseDirectory: app/build/outputs/apk/release
          signingKeyBase64: ${{ secrets.ANDROID_SIGNING_KEY }}
          alias: ${{ secrets.ANDROID_ALIAS }}
          keyStorePassword: ${{ secrets.ANDROID_KEY_STORE_PASSWORD }}
          keyPassword: ${{ secrets.ANDROID_KEY_PASSWORD }}
      - name: Upload to Play Store
        uses: r0adkll/upload-google-play@v1
        with:
          serviceAccountJson: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT }}
          packageName: com.company.myapp
          releaseFiles: app/build/outputs/bundle/release/*.aab
          track: production
```

This comprehensive guide covers advanced CI/CD concepts and implementations across GitHub Actions, Jenkins, and GitLab CI. Each section builds upon the previous knowledge, providing real-world examples and best practices for enterprise-level CI/CD pipelines.