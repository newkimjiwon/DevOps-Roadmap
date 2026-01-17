# macOS에서 Jenkins 빠르게 시작하기

## 가장 간단한 방법: Homebrew 설치

Docker 없이 바로 Jenkins를 설치하고 실행할 수 있습니다.

### 1단계: Jenkins 설치 (1분)

```bash
# Homebrew로 Jenkins 설치
brew install jenkins-lts
```

### 2단계: Jenkins 실행 (10초)

```bash
# Jenkins 시작
brew services start jenkins-lts

# 또는 포그라운드에서 실행 (로그 확인용)
jenkins-lts
```

### 3단계: 브라우저 접속

```
http://localhost:8080
```

### 4단계: 초기 비밀번호 확인

```bash
# 초기 관리자 비밀번호 출력
cat ~/.jenkins/secrets/initialAdminPassword
```

비밀번호를 복사해서 브라우저에 입력하세요.

### 5단계: 플러그인 설치

**"Install suggested plugins"** 선택 (5-10분 소요)

### 6단계: 관리자 계정 생성

- Username: `admin`
- Password: 원하는 비밀번호
- 나머지는 기본값으로 진행

## 첫 번째 Job: Python Print 출력하기

### 1. New Item 클릭

Dashboard → **New Item**

### 2. Job 생성

- 이름: `hello-python`
- **Freestyle project** 선택
- OK 클릭

### 3. Build Steps 추가

1. **Build Steps** 섹션으로 스크롤
2. **Add build step** → **Execute shell** 선택
3. 다음 코드 입력:

```bash
python3 -c "print('Hello from Jenkins!')"
python3 -c "print('Jenkins is working!')"
python3 -c "print('Build number: ${BUILD_NUMBER}')"
```

### 4. 저장 및 실행

1. **Save** 클릭
2. **Build Now** 클릭

### 5. 결과 확인

1. 왼쪽 **Build History**에서 `#1` 클릭
2. **Console Output** 클릭
3. Python print 결과 확인!

출력 예시:
```
Started by user admin
Running as SYSTEM
Building in workspace /Users/username/.jenkins/workspace/hello-python
[hello-python] $ /bin/sh -xe /var/folders/.../execute.sh
+ python3 -c 'print('\''Hello from Jenkins!'\'')'
Hello from Jenkins!
+ python3 -c 'print('\''Jenkins is working!'\'')'
Jenkins is working!
+ python3 -c 'print('\''Build number: 1'\'')'
Build number: 1
Finished: SUCCESS
```

## 더 재미있는 예제

### Python 스크립트 실행

```bash
# Build Steps에 입력
cat > hello.py << 'EOF'
import datetime

print("=" * 50)
print("Jenkins Build Report")
print("=" * 50)
print(f"Build Number: ${BUILD_NUMBER}")
print(f"Time: {datetime.datetime.now()}")
print(f"Status: SUCCESS")
print("=" * 50)
EOF

python3 hello.py
```

### 간단한 계산

```bash
python3 << 'EOF'
# 간단한 계산
a = 10
b = 20
print(f"{a} + {b} = {a + b}")
print(f"{a} * {b} = {a * b}")

# 리스트 출력
fruits = ["apple", "banana", "orange"]
for fruit in fruits:
    print(f"- {fruit}")
EOF
```

## Jenkins 관리 명령어

### 시작/중지/재시작

```bash
# 시작
brew services start jenkins-lts

# 중지
brew services stop jenkins-lts

# 재시작
brew services restart jenkins-lts

# 상태 확인
brew services list
```

### Jenkins 삭제

```bash
# Jenkins 중지
brew services stop jenkins-lts

# Jenkins 삭제
brew uninstall jenkins-lts

# 데이터 삭제 (선택사항)
rm -rf ~/.jenkins
```

## Jenkins 파일 위치

```bash
# Jenkins 홈 디렉토리
~/.jenkins/

# Job 설정 및 빌드 결과
~/.jenkins/jobs/

# 플러그인
~/.jenkins/plugins/

# 초기 비밀번호
~/.jenkins/secrets/initialAdminPassword
```

## 문제 해결

### 포트가 이미 사용 중입니다

```bash
# 8080 포트 사용 프로세스 확인
lsof -i :8080

# 다른 포트로 실행 (예: 9090)
# /usr/local/opt/jenkins-lts/homebrew.mxcl.jenkins-lts.plist 파일 수정
# 또는 환경 변수 설정
export JENKINS_PORT=9090
brew services restart jenkins-lts
```

### Python이 없다고 나옵니다

```bash
# Python 설치 확인
python3 --version

# Python 설치 (필요시)
brew install python3
```

### Jenkins가 시작되지 않습니다

```bash
# 로그 확인
tail -f /usr/local/var/log/jenkins-lts/jenkins.log

# 재시작
brew services restart jenkins-lts
```

## 다음 단계

간단한 Python print가 성공했다면:

1. **Pipeline으로 업그레이드**: [첫 Pipeline 만들기](./03-first-pipeline.md)
2. **Git 연동**: GitHub 저장소에서 코드 가져오기
3. **실제 프로젝트**: Python 테스트 자동화

## 요약

```bash
# 설치
brew install jenkins-lts

# 시작
brew services start jenkins-lts

# 접속
open http://localhost:8080

# 초기 비밀번호
cat ~/.jenkins/secrets/initialAdminPassword

# Job 생성 → Execute shell → python3 -c "print('Hello')"
```

5분이면 Jenkins에서 Python 코드를 실행할 수 있습니다!
