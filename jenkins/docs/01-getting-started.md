# Jenkins 시작하기

## Jenkins란?

Jenkins는 소프트웨어 개발에서 지속적 통합(CI)과 지속적 배포(CD)를 자동화하는 오픈소스 도구입니다.

## 주요 특징

1. **오픈소스**: 무료로 사용 가능
2. **확장성**: 1,800개 이상의 플러그인
3. **분산 빌드**: 여러 머신에서 병렬 빌드 가능
4. **다양한 언어 지원**: Java, Python, Node.js, Go 등

## 설치 방법

### 1. Docker로 설치 (권장)

```bash
# Jenkins 컨테이너 실행
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts

# 초기 관리자 비밀번호 확인
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### 2. macOS에서 설치

```bash
# Homebrew로 설치
brew install jenkins-lts

# Jenkins 시작
brew services start jenkins-lts

# Jenkins 중지
brew services stop jenkins-lts
```

### 3. Linux에서 설치

```bash
# Ubuntu/Debian
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins

# CentOS/RHEL
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
sudo yum install jenkins
```

## 초기 설정

### 1. Jenkins 접속

브라우저에서 `http://localhost:8080` 접속

### 2. 초기 비밀번호 입력

Docker: `docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword`
로컬 설치: `/var/lib/jenkins/secrets/initialAdminPassword` 파일 확인

### 3. 플러그인 설치

- **Install suggested plugins** 선택 (권장)
- 또는 필요한 플러그인만 선택 설치

### 4. 관리자 계정 생성

- Username, Password, Email 입력
- Jenkins URL 확인

## 필수 플러그인

### 기본 플러그인
- **Git Plugin**: Git 저장소 연동
- **Pipeline**: 파이프라인 기능
- **Credentials Binding**: 자격 증명 관리
- **Workspace Cleanup**: 워크스페이스 정리

### Docker 관련
- **Docker Plugin**: Docker 통합
- **Docker Pipeline**: Docker 파이프라인 지원

### Kubernetes 관련
- **Kubernetes Plugin**: K8s 클러스터 연동
- **Kubernetes CLI**: kubectl 명령어 실행

### 알림
- **Slack Notification**: Slack 알림
- **Email Extension**: 이메일 알림

## 첫 번째 Job 생성

### 1. Freestyle Project

1. Dashboard → New Item
2. 이름 입력 (예: my-first-job)
3. Freestyle project 선택
4. Build Steps → Execute shell 추가
5. 명령어 입력:
   ```bash
   echo "Hello, Jenkins!"
   date
   ```
6. Save → Build Now

### 2. Pipeline Project

1. Dashboard → New Item
2. 이름 입력 (예: my-first-pipeline)
3. Pipeline 선택
4. Pipeline Script 입력:
   ```groovy
   pipeline {
       agent any
       stages {
           stage('Hello') {
               steps {
                   echo 'Hello, Jenkins Pipeline!'
               }
           }
       }
   }
   ```
5. Save → Build Now

## Jenkins 디렉토리 구조

```
JENKINS_HOME/
├── config.xml              # Jenkins 전역 설정
├── jobs/                   # Job 설정 및 빌드 히스토리
│   └── my-job/
│       ├── config.xml      # Job 설정
│       └── builds/         # 빌드 결과
├── plugins/                # 설치된 플러그인
├── users/                  # 사용자 정보
├── workspace/              # 빌드 워크스페이스
└── secrets/                # 비밀번호 및 키
```

## 유용한 환경 변수

```groovy
// Job 정보
${JOB_NAME}           // Job 이름
${BUILD_NUMBER}       // 빌드 번호
${BUILD_ID}           // 빌드 ID
${BUILD_URL}          // 빌드 URL

// Jenkins 정보
${JENKINS_URL}        // Jenkins URL
${JENKINS_HOME}       // Jenkins 홈 디렉토리

// Git 정보
${GIT_BRANCH}         // Git 브랜치
${GIT_COMMIT}         // Git 커밋 해시

// Workspace
${WORKSPACE}          // 워크스페이스 경로
```

## 다음 단계

1. [Pipeline 작성법](./02-pipeline-basics.md)
2. [Docker 통합](./03-docker-integration.md)
3. [Kubernetes 배포](./04-kubernetes-deployment.md)

## 참고 자료

- [Jenkins 공식 문서](https://www.jenkins.io/doc/)
- [Pipeline 문법](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [플러그인 목록](https://plugins.jenkins.io/)
