# Docker로 Jenkins 설치하기

## 왜 Docker를 사용하나요?

- **간편한 설치**: 복잡한 설정 없이 한 줄의 명령어로 설치
- **격리된 환경**: 시스템에 영향을 주지 않음
- **쉬운 삭제**: 컨테이너만 삭제하면 깔끔하게 제거
- **버전 관리**: 여러 버전의 Jenkins를 쉽게 테스트 가능

## 사전 준비

### Docker 설치 확인

```bash
# Docker 버전 확인
docker --version

# Docker가 실행 중인지 확인
docker ps
```

Docker가 설치되어 있지 않다면:
- macOS: [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/)
- Windows: [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
- Linux: [Docker Engine](https://docs.docker.com/engine/install/)

## Jenkins 설치 및 실행

### 1단계: Jenkins 컨테이너 실행

```bash
# Jenkins 컨테이너 실행 (LTS 버전)
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
```

**명령어 설명**:
- `-d`: 백그라운드에서 실행
- `--name jenkins`: 컨테이너 이름을 "jenkins"로 설정
- `-p 8080:8080`: 웹 UI 포트 (브라우저 접속용)
- `-p 50000:50000`: Agent 연결 포트
- `-v jenkins_home:/var/jenkins_home`: 데이터 영구 저장 (볼륨)
- `jenkins/jenkins:lts`: Jenkins LTS(Long Term Support) 이미지

### 2단계: Jenkins 실행 확인

```bash
# 컨테이너가 실행 중인지 확인
docker ps

# Jenkins 로그 확인
docker logs jenkins

# 실시간 로그 보기
docker logs -f jenkins
```

### 3단계: 초기 관리자 비밀번호 확인

```bash
# 초기 비밀번호 출력
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

출력 예시:
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
```

이 비밀번호를 복사해두세요!

## Jenkins 웹 UI 접속

### 1단계: 브라우저에서 접속

```
http://localhost:8080
```

### 2단계: 초기 비밀번호 입력

앞에서 복사한 비밀번호를 입력합니다.

### 3단계: 플러그인 설치 선택

**"Install suggested plugins"** 선택 (권장)

이 옵션은 다음 플러그인들을 자동으로 설치합니다:
- Git
- GitHub
- Pipeline
- Credentials
- Docker
- 기타 필수 플러그인

설치 시간: 약 5-10분

### 4단계: 관리자 계정 생성

- Username: `admin` (원하는 이름)
- Password: 강력한 비밀번호 설정
- Full name: 본인 이름
- Email: 이메일 주소

### 5단계: Jenkins URL 확인

기본값 `http://localhost:8080` 유지하고 **Save and Finish**

## Jenkins 컨테이너 관리

### 컨테이너 중지

```bash
docker stop jenkins
```

### 컨테이너 시작

```bash
docker start jenkins
```

### 컨테이너 재시작

```bash
docker restart jenkins
```

### 컨테이너 삭제 (주의!)

```bash
# 컨테이너만 삭제 (데이터는 유지)
docker rm jenkins

# 컨테이너와 볼륨 모두 삭제
docker rm jenkins
docker volume rm jenkins_home
```

## 볼륨 관리

### 볼륨 확인

```bash
# 볼륨 목록
docker volume ls

# 볼륨 상세 정보
docker volume inspect jenkins_home
```

### 볼륨 백업

```bash
# 볼륨 백업
docker run --rm \
  -v jenkins_home:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/jenkins-backup.tar.gz -C /data .
```

### 볼륨 복원

```bash
# 볼륨 복원
docker run --rm \
  -v jenkins_home:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/jenkins-backup.tar.gz -C /data
```

## 문제 해결

### 포트가 이미 사용 중입니다

```bash
# 8080 포트를 사용하는 프로세스 확인
lsof -i :8080

# 다른 포트로 실행 (예: 9090)
docker run -d \
  --name jenkins \
  -p 9090:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts

# 접속: http://localhost:9090
```

### Jenkins가 시작되지 않습니다

```bash
# 로그 확인
docker logs jenkins

# 컨테이너 재시작
docker restart jenkins

# 컨테이너 삭제 후 재생성
docker rm -f jenkins
# 위의 docker run 명령어 다시 실행
```

### 초기 비밀번호를 찾을 수 없습니다

```bash
# 컨테이너 내부로 접속
docker exec -it jenkins bash

# 비밀번호 파일 확인
cat /var/jenkins_home/secrets/initialAdminPassword

# 나가기
exit
```

## 다음 단계

Jenkins 설치가 완료되었습니다! 

다음은 [플러그인 관리](../plugins/01-plugin-management.md)를 학습하세요.

## 참고 자료

- [Jenkins Docker 공식 이미지](https://hub.docker.com/r/jenkins/jenkins)
- [Jenkins 공식 문서](https://www.jenkins.io/doc/)
