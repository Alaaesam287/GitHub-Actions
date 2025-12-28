# GitHub Actions – Basics

## What is GitHub Actions?
GitHub Actions is GitHub’s built-in CI/CD platform. It allows you to **automate workflows** such as:
- Running tests
- Building projects
- Linting and security checks    
- Deploying applications
These workflows run in response to **events** (push, pull request, schedule, manual trigger, etc.).
---
## Core Concepts (Very Important)

### 1. Workflow
- A **workflow** is an automated process.   
- Defined in a YAML file inside:
    ```
    .github/workflows/
    ```  
- Example file name:   
    ```
    ci.yml
    ```
---
### 2. Event (Trigger)
Defines **when** the workflow runs.
Common events:
- `push`
- `pull_request`
- `workflow_dispatch` (manual run)
- `schedule` (cron jobs)

Example:
```yaml
on:
  push:
    branches: [ main ]
```
---
### 3. Job
- A workflow contains **one or more jobs**.
- Jobs run **in parallel by default**.
- Each job runs on a fresh virtual machine.    
Example:
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```
---
### 4. Runner
- The machine that executes the job.
Common runners:
- `ubuntu-latest`
- `windows-latest` 
- `macos-latest`
You can also use **self-hosted runners**.
---
### 5. Step
- A job is made of **steps**.
- Steps run **sequentially**.
- A step can:
    - Run shell commands
    - Use an existing GitHub Action
Example:
```yaml
steps:
  - run: echo "Hello World"
```
---
### 6. Action
- A reusable unit of code.
- Can be written in JavaScript, Docker, or YAML.
Example (official action):
```yaml
- uses: actions/checkout@v4
```
---
## Environment Variables & Secrets
### Environment Variables
```yaml
env:
  APP_ENV: production
```
### Secrets (Recommended for passwords, tokens)
- Stored in **Repo Settings → Secrets and variables → Actions**
- Used like this:
```yaml
${{ secrets.MY_SECRET }}
```
---
## Basic Workflow Template (Minimal)
```yaml
name: Basic CI Workflow

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Run a command
        run: echo "Hello from GitHub Actions"
```

---
## Slightly More Realistic Template (CI for Any Project)
```yaml
name: CI Pipeline

on:
  push:
  pull_request:

jobs:
  ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up environment
        run: |
          echo "Setting up environment"

      - name: Run tests
        run: |
          echo "Run your tests here"

      - name: Build project
        run: |
          echo "Build step here"
```

---
## Key Notes You Should Remember
- YAML is **indentation-sensitive**
- Each job runs on a **clean VM**
- Steps share the same filesystem inside a job
- Use **actions/checkout** if you want your code
- Secrets are **masked automatically** in logs
---