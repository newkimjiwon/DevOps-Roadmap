# Jenkins Pipeline 기초

## Pipeline이란?

Pipeline은 Jenkins에서 CI/CD 프로세스를 코드로 정의하는 방법입니다. "Pipeline as Code" 개념을 구현합니다.

## Pipeline 종류

### 1. Declarative Pipeline (권장)

구조화되고 읽기 쉬운 문법을 제공합니다.

```groovy
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying...'
            }
        }
    }
}
```

### 2. Scripted Pipeline

더 유연하지만 복잡한 Groovy 스크립트 기반입니다.

```groovy
node {
    stage('Build') {
        echo 'Building...'
    }
    stage('Test') {
        echo 'Testing...'
    }
    stage('Deploy') {
        echo 'Deploying...'
    }
}
```

## Declarative Pipeline 구조

### 기본 구조

```groovy
pipeline {
    agent any                    // 어디서 실행할지
    
    environment {                // 환경 변수
        MY_VAR = 'value'
    }
    
    parameters {                 // 파라미터
        string(name: 'PARAM', defaultValue: 'default')
    }
    
    stages {                     // 단계들
        stage('Stage Name') {
            steps {              // 실행할 작업
                echo 'Hello'
            }
        }
    }
    
    post {                       // 후처리
        always {
            echo 'Always run'
        }
    }
}
```

## Agent 설정

### 1. 모든 노드에서 실행

```groovy
pipeline {
    agent any
    // ...
}
```

### 2. 특정 라벨의 노드에서 실행

```groovy
pipeline {
    agent {
        label 'linux'
    }
    // ...
}
```

### 3. Docker 컨테이너에서 실행

```groovy
pipeline {
    agent {
        docker {
            image 'node:18'
        }
    }
    // ...
}
```

### 4. Stage별로 다른 Agent

```groovy
pipeline {
    agent none
    
    stages {
        stage('Build') {
            agent {
                docker { image 'node:18' }
            }
            steps {
                sh 'npm install'
            }
        }
        
        stage('Test') {
            agent {
                docker { image 'node:18' }
            }
            steps {
                sh 'npm test'
            }
        }
    }
}
```

## Environment (환경 변수)

### 전역 환경 변수

```groovy
pipeline {
    agent any
    
    environment {
        APP_NAME = 'myapp'
        VERSION = '1.0.0'
        DOCKER_REGISTRY = 'docker.io'
    }
    
    stages {
        stage('Build') {
            steps {
                echo "Building ${APP_NAME} version ${VERSION}"
            }
        }
    }
}
```

### Stage별 환경 변수

```groovy
pipeline {
    agent any
    
    stages {
        stage('Development') {
            environment {
                ENV = 'dev'
                DB_URL = 'dev-db.example.com'
            }
            steps {
                echo "Deploying to ${ENV}"
                echo "Database: ${DB_URL}"
            }
        }
    }
}
```

### Credentials 사용

```groovy
pipeline {
    agent any
    
    environment {
        DOCKER_CREDS = credentials('docker-hub-credentials')
        // DOCKER_CREDS_USR과 DOCKER_CREDS_PSW로 자동 분리됨
    }
    
    stages {
        stage('Login') {
            steps {
                sh 'echo $DOCKER_CREDS_PSW | docker login -u $DOCKER_CREDS_USR --password-stdin'
            }
        }
    }
}
```

## Parameters (파라미터)

### 다양한 파라미터 타입

```groovy
pipeline {
    agent any
    
    parameters {
        // 문자열
        string(name: 'BRANCH', defaultValue: 'main', description: 'Git branch')
        
        // 선택
        choice(name: 'ENV', choices: ['dev', 'staging', 'prod'], description: 'Environment')
        
        // 불린
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run tests?')
        
        // 텍스트
        text(name: 'DESCRIPTION', defaultValue: '', description: 'Deployment description')
        
        // 비밀번호
        password(name: 'SECRET', defaultValue: '', description: 'Secret value')
    }
    
    stages {
        stage('Use Parameters') {
            steps {
                echo "Branch: ${params.BRANCH}"
                echo "Environment: ${params.ENV}"
                echo "Run Tests: ${params.RUN_TESTS}"
            }
        }
    }
}
```

## When (조건부 실행)

### 브랜치 조건

```groovy
stage('Deploy to Production') {
    when {
        branch 'main'
    }
    steps {
        echo 'Deploying to production'
    }
}
```

### 환경 변수 조건

```groovy
stage('Deploy') {
    when {
        environment name: 'DEPLOY', value: 'true'
    }
    steps {
        echo 'Deploying...'
    }
}
```

### Expression 조건

```groovy
stage('Deploy') {
    when {
        expression { params.ENV == 'production' }
    }
    steps {
        echo 'Deploying to production'
    }
}
```

### 복합 조건

```groovy
stage('Deploy') {
    when {
        allOf {
            branch 'main'
            environment name: 'DEPLOY', value: 'true'
        }
    }
    steps {
        echo 'Deploying...'
    }
}
```

## Post (후처리)

```groovy
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
    
    post {
        always {
            echo 'This always runs'
        }
        
        success {
            echo 'Build succeeded!'
            // Slack 알림, 이메일 등
        }
        
        failure {
            echo 'Build failed!'
            // 실패 알림
        }
        
        unstable {
            echo 'Build is unstable'
        }
        
        changed {
            echo 'Build status changed'
        }
        
        cleanup {
            echo 'Cleanup workspace'
            deleteDir()
        }
    }
}
```

## 실전 예제

### Node.js 애플리케이션 CI/CD

```groovy
pipeline {
    agent {
        docker {
            image 'node:18'
        }
    }
    
    environment {
        APP_NAME = 'my-nodejs-app'
        DOCKER_REGISTRY = 'docker.io/myuser'
    }
    
    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'])
        booleanParam(name: 'RUN_TESTS', defaultValue: true)
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/user/repo.git'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }
        
        stage('Lint') {
            steps {
                sh 'npm run lint'
            }
        }
        
        stage('Test') {
            when {
                expression { params.RUN_TESTS == true }
            }
            steps {
                sh 'npm test'
            }
        }
        
        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
        
        stage('Docker Build') {
            steps {
                script {
                    sh """
                        docker build -t ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} .
                        docker tag ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} ${DOCKER_REGISTRY}/${APP_NAME}:latest
                    """
                }
            }
        }
        
        stage('Deploy') {
            when {
                expression { params.ENVIRONMENT == 'production' }
            }
            steps {
                echo "Deploying to ${params.ENVIRONMENT}"
                // kubectl apply -f k8s/
            }
        }
    }
    
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
        always {
            cleanWs()
        }
    }
}
```

## 다음 단계

- [Docker 통합](./03-docker-integration.md)
- [실전 예제 보기](../pipelines/)

## 참고 자료

- [Pipeline Syntax Reference](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Pipeline Steps Reference](https://www.jenkins.io/doc/pipeline/steps/)
