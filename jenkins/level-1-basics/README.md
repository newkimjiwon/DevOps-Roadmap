# Level 1: 기초 다지기

## 학습 목표

Jenkins의 기본 개념을 이해하고, Docker로 Jenkins를 설치하여 첫 Job을 실행할 수 있습니다.

## 학습 체크리스트

- [ ] Docker로 Jenkins 설치 및 실행
- [ ] 초기 설정 완료 (관리자 계정 생성)
- [ ] 필수 플러그인 설치
- [ ] Credentials 생성 및 관리
- [ ] 첫 번째 Freestyle Job 생성
- [ ] 첫 번째 Pipeline Job 생성

## 학습 순서

### 1단계: Jenkins 설치 (5분)
[installation/](./installation/)

**macOS 사용자 (권장)**: Homebrew로 간단하게 설치

```bash
brew install jenkins-lts
brew services start jenkins-lts
```

**Docker 사용자**: Docker Compose로 설치 (선택사항)

**핵심 포인트**:
- 포트: 8080 (웹 UI)
- 초기 관리자 비밀번호 확인
- 플러그인 설치

### 2단계: 플러그인 관리 (30분)
[plugins/](./plugins/)

Jenkins의 핵심인 플러그인을 이해하고 설치합니다.

**필수 플러그인**:
- Git Plugin
- GitHub Plugin
- Docker Plugin
- Credentials Binding Plugin
- Pipeline Plugin

### 3단계: Credentials 관리 (30분)
[credentials/](./credentials/)

GitHub Token, AWS Access Key 등을 안전하게 관리하는 방법을 배웁니다.

**Credentials 종류**:
- Username with password
- Secret text
- SSH Username with private key
- Secret file

### 4단계: 첫 Job 생성 (1시간)
[first-job/](./first-job/)

Freestyle Project와 Pipeline Project를 직접 만들어봅니다.

**실습**:
1. Hello World Freestyle Job
2. Hello World Pipeline Job
3. Git 연동 Job

## 예상 학습 시간

**총 3-4시간** (실습 포함)

## 다음 단계

Level 1을 완료하면 [Level 2: Pipeline as Code](../level-2-pipeline/)로 이동하세요.

## 문제 해결

### Jenkins가 실행되지 않아요
- Docker가 실행 중인지 확인: `docker ps`
- 포트가 이미 사용 중인지 확인: `lsof -i :8080`

### 초기 비밀번호를 찾을 수 없어요
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### 플러그인 설치가 실패해요
- Jenkins 재시작 후 다시 시도
- 네트워크 연결 확인
