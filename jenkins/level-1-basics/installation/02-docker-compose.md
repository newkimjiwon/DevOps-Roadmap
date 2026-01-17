# Docker Compose로 Jenkins 실행하기

## Docker Compose란?

Docker Compose는 여러 컨테이너를 정의하고 실행하는 도구입니다. YAML 파일로 설정을 관리하여 더 편리합니다.

## 장점

- **설정 파일 관리**: `docker-compose.yml` 파일로 모든 설정 관리
- **간편한 실행**: `docker-compose up` 한 줄로 실행
- **재현 가능**: 같은 설정을 다른 환경에서도 동일하게 실행
- **버전 관리**: Git으로 설정 파일 관리 가능

## 사전 준비

### Docker Compose 설치 확인

```bash
docker-compose --version
```

Docker Desktop을 설치했다면 Docker Compose도 함께 설치되어 있습니다.

## 실행 방법

### 1단계: docker-compose.yml 파일 확인

현재 디렉토리의 `docker-compose.yml` 파일을 확인하세요.

```yaml
version: '3.8'

services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
    networks:
      - jenkins

volumes:
  jenkins_home:

networks:
  jenkins:
```

### 2단계: Jenkins 실행

```bash
# Jenkins 시작 (백그라운드)
docker-compose up -d

# 로그 확인
docker-compose logs -f
```

### 3단계: 초기 비밀번호 확인

```bash
docker-compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### 4단계: 브라우저 접속

```
http://localhost:8080
```

## Docker Compose 명령어

### 시작

```bash
# 백그라운드에서 시작
docker-compose up -d

# 포그라운드에서 시작 (로그 실시간 확인)
docker-compose up
```

### 중지

```bash
# 컨테이너 중지
docker-compose stop

# 컨테이너 중지 및 삭제
docker-compose down

# 컨테이너, 볼륨 모두 삭제 (주의!)
docker-compose down -v
```

### 재시작

```bash
docker-compose restart
```

### 로그 확인

```bash
# 전체 로그
docker-compose logs

# 실시간 로그
docker-compose logs -f

# 마지막 100줄
docker-compose logs --tail=100
```

### 상태 확인

```bash
# 실행 중인 서비스 확인
docker-compose ps

# 상세 정보
docker-compose ps -a
```

## 설정 커스터마이징

### 포트 변경

```yaml
services:
  jenkins:
    ports:
      - "9090:8080"  # 9090 포트로 변경
      - "50000:50000"
```

### 환경 변수 추가

```yaml
services:
  jenkins:
    environment:
      - JAVA_OPTS=-Xmx2048m -Xms1024m  # 메모리 설정
      - TZ=Asia/Seoul  # 타임존 설정
```

### 호스트 디렉토리 마운트

```yaml
services:
  jenkins:
    volumes:
      - jenkins_home:/var/jenkins_home
      - ./jenkins-data:/var/jenkins_data  # 로컬 디렉토리 마운트
```

## Docker-in-Docker 설정

Jenkins에서 Docker 명령어를 사용하려면:

```yaml
services:
  jenkins:
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock  # Docker 소켓 마운트
    user: root  # root 권한 필요
```

**주의**: 보안상 프로덕션 환경에서는 권장하지 않습니다.

## 실전 예제: 완전한 설정

```yaml
version: '3.8'

services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins
    restart: unless-stopped
    user: root
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - JAVA_OPTS=-Xmx2048m -Xms1024m
      - TZ=Asia/Seoul
    networks:
      - jenkins

volumes:
  jenkins_home:
    driver: local

networks:
  jenkins:
    driver: bridge
```

## 문제 해결

### 포트 충돌

```bash
# 포트 사용 확인
lsof -i :8080

# docker-compose.yml에서 포트 변경
ports:
  - "9090:8080"
```

### 권한 문제

```bash
# Jenkins 컨테이너에 root 권한 부여
services:
  jenkins:
    user: root
```

### 볼륨 권한 문제

```bash
# 볼륨 권한 확인
docker-compose exec jenkins ls -la /var/jenkins_home

# 권한 수정
docker-compose exec jenkins chown -R jenkins:jenkins /var/jenkins_home
```

## 다음 단계

Docker Compose로 Jenkins를 실행했다면, 이제 [플러그인 관리](../plugins/01-plugin-management.md)를 학습하세요.

## 참고 자료

- [Docker Compose 공식 문서](https://docs.docker.com/compose/)
- [Jenkins Docker 이미지](https://hub.docker.com/r/jenkins/jenkins)
