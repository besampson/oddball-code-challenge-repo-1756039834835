# oddball-code-challenge-repo-1756039834835

# Coding Challenge

## Problem Description
You are tasked with implementing a simple CI/CD pipeline using GitHub Actions that automatically builds, tests, and deploys a sample application to an AWS environment. You will also need to create the necessary infrastructure using Terraform and write an Ansible playbook to configure the application on the server.

The application is a basic web service built with Flask, a Python web framework. Your goal is to ensure that the application can be built, tested, and deployed seamlessly to AWS using the provided starter files. 

## Requirements
1. **CI/CD Pipeline**: Create a GitHub Actions workflow that:
   - Triggers on push and pull request events.
   - Builds the application.
   - Runs tests.
   - Deploys the application to an AWS ECS instance.

2. **Infrastructure as Code**: Use Terraform to define and provision the necessary infrastructure, which includes:
   - An ECS cluster
   - A load balancer
   - An RDS instance

3. **Configuration Management**: Write an Ansible playbook that:
   - Installs the necessary dependencies for the Flask application.
   - Deploys the application code to the ECS instance.

4. **Documentation**: Provide clear documentation on how to set up and run the CI/CD pipeline and infrastructure.

## Technical Specifications
- The application code is provided in the `app.py` file.
- The starter Terraform configuration is in the `infrastructure.tf` file.
- The starter Ansible playbook is in the `deploy.yml` file.
- The tests should be defined in the `test_app.py` file.
- You will need to use GitHub for version control and create a GitHub Actions workflow file named `.github/workflows/ci-cd.yml`.

### Starter Files
#### app.py
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello, World!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

#### infrastructure.tf
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecs_cluster" "main" {
  name = "my-cluster"
}

resource "aws_rds_instance" "db" {
  identifier = "mydb"
  engine = "mysql"
  instance_class = "db.t2.micro"
  allocated_storage = 20
  username = "admin"
  password = "password"
  db_name = "mydb"
}
```

#### deploy.yml
```yaml
---
- name: Deploy Flask Application
  hosts: aws_instance
  tasks:
    - name: Install dependencies
      apt:
        name: python3-pip
        state: present

    - name: Copy application files
      copy:
        src: ./app.py
        dest: /home/ubuntu/app.py

    - name: Start Flask application
      command: python3 /home/ubuntu/app.py
```

#### test_app.py
```python
import unittest
from app import app

class FlaskTestCase(unittest.TestCase):

    def setUp(self):
        self.app = app.test_client()

    def test_home(self):
        rv = self.app.get('/')
        assert rv.data == b'Hello, World!'

if __name__ == '__main__':
    unittest.main()
```

#### .github/workflows/ci-cd.yml
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Python
      uses: actions/setup-python@v2
      with:
        python-version: '3.8'

    - name: Install dependencies
      run: |
        pip install Flask
        pip install -r requirements.txt

    - name: Run tests
      run: |
        python -m unittest discover

    - name: Deploy to AWS
      run: |
        echo "Deploying to AWS..."
```

## Evaluation Criteria
- **Functionality**: The CI/CD pipeline should work as intended, successfully building, testing, and deploying the application.
- **Code Quality**: The code should be well-organized, readable, and follow best practices.
- **Infrastructure**: The Terraform configuration should correctly provision the required AWS resources.
- **Documentation**: Clear and concise documentation is essential for understanding the setup and usage of the pipeline.
- **Bug Identification**: Ability to identify and resolve bugs in the provided starter files.

## Submission Instructions
1. Fork the provided repository.
2. Implement the required features and fixes in your forked repo.
3. Create a README.md file that includes setup instructions and any relevant information.
4. Once complete, submit a pull request to the original repository with your changes.
5. Ensure your code is pushed to the main branch of your fork before submitting the pull request.