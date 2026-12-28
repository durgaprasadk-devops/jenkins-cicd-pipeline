# Jenkins CI/CD Pipeline

Sample Jenkins declarative pipeline project by **Durga Prasad K** (DevOps Lead, Hyderabad).

## Pipeline stages

1. Checkout source from GitHub
2. Build and unit test
3. Static analysis / quality gate
4. Build and scan Docker image
5. Push image to Amazon ECR
6. Deploy to Amazon EKS with Helm / kubectl
7. Smoke test and notifications

## Sample Jenkinsfile outline

```groovy
pipeline {
  agent any
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build & Test') { steps { sh 'make test' } }
    stage('Docker Build') { steps { sh 'docker build -t app:${BUILD_NUMBER} .' } }
    stage('Deploy to EKS') { steps { sh 'helm upgrade --install app ./helm' } }
  }
}
```

> Sample/portfolio repository — configure Jenkins credentials, ECR registry, and EKS cluster details before use. Never commit secrets.

## Author

- GitHub: https://github.com/durgaprasadk-devops
- LinkedIn: https://www.linkedin.com/in/durga-prasad-04406a20a
