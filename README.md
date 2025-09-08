# oddball-code-challenge-repo-1757289831574-bergman-devops

# Coding Challenge

## Problem Description
Hello Josh! In this challenge, you will be tasked with creating a simple CI/CD pipeline using GitHub Actions. As a budding DevOps Engineer, you will be working with some starter files that set the groundwork for a deployment process. Your goal is to identify and fix the issues in these files, implement a complete CI/CD pipeline that builds a Docker image, runs tests, and deploys the container to an AWS ECS environment. 

This challenge is aimed at assessing your skills in automation, CI/CD, and your understanding of containerization with Docker, all of which are crucial for the DevOps role at Oddball.

## Requirements
- Fix the bugs present in the provided starter code files.
- Create a GitHub Actions workflow that:
  - Builds a Docker image
  - Runs unit tests
  - Deploys the Docker container to AWS ECS
- Document your workflow and any changes you made to the starter files.
- Make sure your solution adheres to best practices for CI/CD.

## Technical Specifications
1. **Starter Files**:
    - `Dockerfile`: A file that contains a set of instructions to build a Docker image.
    - `test_script.sh`: A shell script to run unit tests.
    - `.github/workflows/ci-cd.yml`: The GitHub Actions workflow file.

2. **Environment**:
    - Use AWS credentials that you will configure for deployment. (You can use mock credentials for this challenge.)
    - Ensure that you have Docker installed locally to test your Dockerfile.

3. **Tools**:
    - GitHub for version control
    - GitHub Actions for CI/CD
    - Docker for containerization

## Evaluation Criteria
- **Functionality**: Does the pipeline build, test, and deploy successfully?
- **Code Quality**: Is the code well-structured, readable, and maintainable?
- **Documentation**: Are the changes and workflow clearly documented?
- **Bug Fixes**: Were the bugs identified and resolved correctly?

## Submission Instructions
1. Fork the provided repository.
2. Make your changes and commit them.
3. Create a pull request with a description of the changes you made and any challenges you faced.
4. Ensure your CI/CD pipeline is functional and passes all tests.

---

### Starter Files

#### Dockerfile
```dockerfile
# Start with a base image
FROM node:14

# Set the working directory
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the application code
COPY . .

# Expose the application port
EXPOSE 3000

# Command to run the application
CMD ["node", "server.js"]
```

#### test_script.sh
```bash
#!/bin/bash
# Simple test script
echo "Running unit tests..."
npm test
if [ $? -ne 0 ]; then
  echo "Tests failed!"
  exit 1
fi
echo "All tests passed!"
```

#### .github/workflows/ci-cd.yml
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Build Docker image
        run: |
          docker build -t my-app .

      - name: Run tests
        run: |
          ./test_script.sh

      - name: Deploy to AWS ECS
        run: |
          # (Mock deployment command)
          echo "Deploying to AWS ECS..."
```

Good luck, Josh! We are excited to see your solution and how you approach this DevOps challenge!