# Jenkins Cheatsheet

## 자주 사용하는 Pipeline 문법

### 기본 구조

```groovy
pipeline {
    agent any
    stages {
        stage('Stage Name') {
            steps {
                // 작업
            }
        }
    }
}
```

### Shell 명령어 실행

```groovy
steps {
    sh 'echo "Hello"'
    sh '''
        echo "Multi-line"
        echo "commands"
    '''
}
```

### 환경 변수

```groovy
environment {
    VAR_NAME = 'value'
    CREDS = credentials('credential-id')
}
```

### 파라미터

```groovy
parameters {
    string(name: 'NAME', defaultValue: 'default')
    choice(name: 'ENV', choices: ['dev', 'prod'])
    booleanParam(name: 'FLAG', defaultValue: true)
}
```

### 조건부 실행

```groovy
when {
    branch 'main'
    environment name: 'VAR', value: 'value'
    expression { params.ENV == 'prod' }
}
```

### Post 액션

```groovy
post {
    always { }
    success { }
    failure { }
    cleanup { }
}
```

## 유용한 환경 변수

```
${BUILD_NUMBER}       - 빌드 번호
${JOB_NAME}          - Job 이름
${BUILD_URL}         - 빌드 URL
${WORKSPACE}         - 워크스페이스 경로
${GIT_BRANCH}        - Git 브랜치
${GIT_COMMIT}        - Git 커밋 해시
${JENKINS_URL}       - Jenkins URL
```

## Docker 관련

### Docker 이미지 빌드

```groovy
steps {
    sh 'docker build -t myapp:${BUILD_NUMBER} .'
}
```

### Docker Agent 사용

```groovy
agent {
    docker {
        image 'node:18'
        args '-v /tmp:/tmp'
    }
}
```

### Docker 명령어

```bash
# 이미지 빌드
docker build -t image:tag .

# 컨테이너 실행
docker run -d -p 8080:8080 image:tag

# 이미지 푸시
docker push registry/image:tag

# 정리
docker system prune -f
```

## Git 관련

### Git Checkout

```groovy
steps {
    git branch: 'main', url: 'https://github.com/user/repo.git'
}
```

### Git 명령어

```bash
# 브랜치 확인
git branch

# 커밋 해시
git rev-parse HEAD

# 태그 생성
git tag v1.0.0
git push origin v1.0.0
```

## Kubernetes 관련

### kubectl 명령어

```bash
# 배포
kubectl apply -f deployment.yaml

# 상태 확인
kubectl get pods
kubectl get deployments
kubectl get services

# 롤아웃 상태
kubectl rollout status deployment/myapp

# 롤백
kubectl rollout undo deployment/myapp

# 로그 확인
kubectl logs -f pod-name

# Pod 삭제
kubectl delete pod pod-name
```

## 파일 작업

### 파일 읽기/쓰기

```groovy
steps {
    // 파일 읽기
    script {
        def content = readFile('file.txt')
        echo content
    }
    
    // 파일 쓰기
    writeFile file: 'output.txt', text: 'content'
}
```

### 파일 존재 확인

```groovy
steps {
    script {
        if (fileExists('file.txt')) {
            echo 'File exists'
        }
    }
}
```

## 에러 처리

### Try-Catch

```groovy
steps {
    script {
        try {
            sh 'command-that-might-fail'
        } catch (Exception e) {
            echo "Error: ${e.getMessage()}"
            currentBuild.result = 'FAILURE'
        }
    }
}
```

### 빌드 상태 설정

```groovy
steps {
    script {
        currentBuild.result = 'SUCCESS'
        currentBuild.description = 'Build description'
    }
}
```

## 병렬 실행

```groovy
stage('Parallel Stage') {
    parallel {
        stage('Task 1') {
            steps {
                sh 'task1.sh'
            }
        }
        stage('Task 2') {
            steps {
                sh 'task2.sh'
            }
        }
    }
}
```

## Credentials 사용

```groovy
environment {
    // Username/Password
    CREDS = credentials('credential-id')
    // CREDS_USR, CREDS_PSW로 자동 분리
    
    // Secret Text
    API_KEY = credentials('api-key-id')
    
    // SSH Key
    SSH_KEY = credentials('ssh-key-id')
}
```

## 타임아웃 설정

```groovy
options {
    timeout(time: 1, unit: 'HOURS')
    timestamps()
    buildDiscarder(logRotator(numToKeepStr: '10'))
}
```

## 입력 대기

```groovy
stage('Approval') {
    steps {
        input message: 'Deploy to production?', ok: 'Deploy'
    }
}
```

## 아티팩트 보관

```groovy
post {
    success {
        archiveArtifacts artifacts: 'build/**/*.jar', fingerprint: true
    }
}
```

## 워크스페이스 정리

```groovy
post {
    always {
        cleanWs()  // 워크스페이스 정리
    }
}
```

## 알림

### Slack 알림

```groovy
post {
    success {
        slackSend(
            color: 'good',
            message: "Build ${env.BUILD_NUMBER} succeeded"
        )
    }
}
```

### 이메일 알림

```groovy
post {
    failure {
        emailext(
            subject: "Build Failed: ${env.JOB_NAME}",
            body: "Build ${env.BUILD_NUMBER} failed",
            to: 'team@example.com'
        )
    }
}
```

## 유용한 팁

### 1. 빌드 번호를 태그로 사용

```groovy
environment {
    IMAGE_TAG = "${BUILD_NUMBER}"
}
```

### 2. Git 커밋 해시 사용

```groovy
environment {
    GIT_SHORT_COMMIT = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
}
```

### 3. 조건부 Stage 실행

```groovy
when {
    anyOf {
        branch 'main'
        branch 'develop'
    }
}
```

### 4. 재시도

```groovy
steps {
    retry(3) {
        sh 'flaky-command.sh'
    }
}
```

### 5. 스크립트 블록 사용

```groovy
steps {
    script {
        def version = readFile('version.txt').trim()
        echo "Version: ${version}"
    }
}
```
