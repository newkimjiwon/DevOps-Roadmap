# Jenkins 설치 가이드

## 설치 방법 선택

### macOS 사용자 (권장)

**Homebrew로 간단하게 설치**

가장 빠르고 간단한 방법입니다. 5분이면 완료됩니다.

[macOS 빠른 시작 가이드](./00-quick-start-macos.md)

```bash
brew install jenkins-lts
brew services start jenkins-lts
open http://localhost:8080
```

---

### Docker 사용자 (선택사항)

Docker를 사용하면 환경을 격리하고 여러 버전을 쉽게 관리할 수 있습니다.

#### 방법 1: Docker 명령어
[Docker 설치 가이드](./01-docker-installation.md)

```bash
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

#### 방법 2: Docker Compose (권장)
[Docker Compose 가이드](./02-docker-compose.md)

```bash
docker-compose up -d
```

---

## 어떤 방법을 선택해야 하나요?

### Homebrew 추천 대상
- macOS 사용자
- 빠르게 시작하고 싶은 경우
- 로컬 개발 환경
- Jenkins를 처음 배우는 경우

### Docker 추천 대상
- 여러 Jenkins 버전을 테스트하고 싶은 경우
- 환경을 완전히 격리하고 싶은 경우
- 팀과 동일한 환경을 공유하고 싶은 경우
- 나중에 Kubernetes로 확장할 계획

---

## 설치 후 다음 단계

1. 브라우저에서 `http://localhost:8080` 접속
2. 초기 비밀번호 입력
3. 플러그인 설치 ("Install suggested plugins" 선택)
4. 관리자 계정 생성
5. [첫 Job 만들기](../first-job/)

---

## 문제 해결

### 포트 8080이 이미 사용 중입니다

**Homebrew**:
```bash
# 포트 확인
lsof -i :8080

# Jenkins 설정 파일 수정 필요
# /usr/local/opt/jenkins-lts/homebrew.mxcl.jenkins-lts.plist
```

**Docker**:
```bash
# 다른 포트로 실행 (예: 9090)
docker run -d --name jenkins -p 9090:8080 -p 50000:50000 jenkins/jenkins:lts
```

### Jenkins가 시작되지 않습니다

**Homebrew**:
```bash
# 상태 확인
brew services list

# 재시작
brew services restart jenkins-lts

# 로그 확인
tail -f /usr/local/var/log/jenkins-lts/jenkins.log
```

**Docker**:
```bash
# 로그 확인
docker logs jenkins

# 재시작
docker restart jenkins
```
