# Jenkins Learning README

This repository is your personal Jenkins learning space.

## Goal
Learn Jenkins from basics to real CI/CD pipelines by building small projects and practicing every day.

## What You Will Learn
- Jenkins core concepts (controller, agent, job, pipeline)
- Freestyle jobs vs Pipeline jobs
- Jenkinsfile basics (Declarative Pipeline)
- Build, test, and deploy stages
- Plugins and credentials management
- GitHub integration and webhooks
- Basic CI/CD best practices

## Prerequisites
- Basic Git and GitHub knowledge
- Basic command line usage
- A sample app (Java, Node.js, or Python)
- Docker installed (recommended) or Java installed locally

## Setup Options

### Option 1: Run Jenkins with Docker (recommended)
```bash
docker run -d --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```
Then open: `http://localhost:8080`

### Option 2: Local installation
- Download Jenkins LTS
- Install Java (if not already installed)
- Start Jenkins service
- Open `http://localhost:8080`

## 4-Week Learning Plan

### Week 1: Jenkins Fundamentals
- Install Jenkins
- Unlock Jenkins and install suggested plugins
- Create first freestyle job
- Connect Jenkins to GitHub repository
- Trigger a build manually

Checkpoint:
- [ ] Jenkins is running locally
- [ ] First job builds successfully

### Week 2: Pipelines and Jenkinsfile
- Learn Declarative Pipeline syntax
- Create your first `Jenkinsfile`
- Add `Build` and `Test` stages
- Fail a build intentionally and fix it

Checkpoint:
- [ ] Pipeline runs from Jenkinsfile
- [ ] Multi-stage pipeline is visible in Jenkins UI

### Week 3: Automation and Integrations
- Configure webhook trigger from GitHub
- Add email or chat notifications
- Manage credentials safely (no secrets in code)
- Explore useful plugins (Git, Pipeline, Blue Ocean)

Checkpoint:
- [ ] Code push triggers pipeline automatically
- [ ] Notifications work

### Week 4: Real CI/CD Practice
- Add static checks (lint/tests)
- Add artifact packaging (jar, zip, docker image)
- Add simple deploy step (staging/local server)
- Improve pipeline with parallel stages or post actions

Checkpoint:
- [ ] End-to-end CI/CD flow works
- [ ] You can explain each stage confidently

## Suggested Folder Structure
```text
.
├── README.md
├── Jenkinsfile
├── app/
└── notes/
    ├── week-1.md
    ├── week-2.md
    ├── week-3.md
    └── week-4.md
```

## First Jenkinsfile (Starter)
```groovy
pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        echo 'Building application...'
      }
    }

    stage('Test') {
      steps {
        echo 'Running tests...'
      }
    }
  }

  post {
    success {
      echo 'Pipeline completed successfully.'
    }
    failure {
      echo 'Pipeline failed. Check logs.'
    }
  }
}
```

## Practice Tasks
- Task 1: Create one freestyle job and one pipeline job
- Task 2: Trigger builds on every GitHub push
- Task 3: Add one failing test and verify Jenkins catches it
- Task 4: Store a secret token in Jenkins Credentials and use it safely
- Task 5: Add a deploy stage (even if it is a mock deploy)

## Common Beginner Mistakes
- Hardcoding secrets in `Jenkinsfile`
- Installing too many plugins too early
- Not reading build logs when jobs fail
- Mixing agent environment assumptions (tool not installed on agent)

## Recommended Resources
- Jenkins official docs: https://www.jenkins.io/doc/
- Jenkins Pipeline syntax: https://www.jenkins.io/doc/book/pipeline/syntax/
- Jenkins YouTube channel: https://www.youtube.com/@JenkinsCI

## Progress Tracker
- [ ] Week 1 complete
- [ ] Week 2 complete
- [ ] Week 3 complete
- [ ] Week 4 complete

## Next Step
Start with Week 1, Day 1: Install Jenkins and run your first freestyle job.
