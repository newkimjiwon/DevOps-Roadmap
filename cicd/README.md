# CI/CD 정책 및 전략

## 개요

CI/CD(Continuous Integration/Continuous Deployment)는 소프트웨어 개발 주기를 자동화하고 가속화하는 방법론입니다.

## 학습 목표

- [ ] CI/CD 개념과 원칙 이해
- [ ] 파이프라인 설계 및 구현
- [ ] 브랜치 전략 수립
- [ ] 테스트 자동화 통합
- [ ] 배포 전략 (Blue-Green, Canary, Rolling)
- [ ] GitOps 방법론
- [ ] 보안 스캔 통합 (SAST, DAST)
- [ ] 아티팩트 관리

## 디렉토리 구조

```
cicd/
├── policies/           # CI/CD 정책 문서
├── workflows/          # GitHub Actions 워크플로우
├── pipelines/          # 다양한 CI/CD 파이프라인
│   ├── jenkins/       # Jenkins 파이프라인
│   ├── gitlab/        # GitLab CI/CD
│   └── github/        # GitHub Actions
├── strategies/         # 배포 전략 예제
├── security/          # 보안 스캔 설정
└── docs/              # 학습 노트
```

## CI/CD 파이프라인 단계

### 1. 전형적인 CI 파이프라인

```
Source → Build → Test → Security Scan → Artifact
```

1. **Source**: 코드 체크아웃
2. **Build**: 컴파일 및 빌드
3. **Test**: 단위 테스트, 통합 테스트
4. **Security Scan**: 보안 취약점 스캔
5. **Artifact**: 빌드 결과물 저장

### 2. 전형적인 CD 파이프라인

```
Artifact → Deploy to Dev → Test → Deploy to Staging → Test → Deploy to Production
```

1. **Dev 배포**: 개발 환경 자동 배포
2. **Staging 배포**: 스테이징 환경 배포 및 검증
3. **Production 배포**: 프로덕션 배포 (승인 필요)

## 주요 개념

### 1. GitHub Actions 예제

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests
      run: npm test
    
    - name: Build
      run: npm run build
    
    - name: Security scan
      run: npm audit
    
    - name: Build Docker image
      run: docker build -t myapp:${{ github.sha }} .
    
    - name: Push to registry
      run: |
        echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
        docker push myapp:${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
    - name: Deploy to Kubernetes
      run: |
        kubectl set image deployment/myapp myapp=myapp:${{ github.sha }}
```

### 2. GitLab CI/CD 예제

```yaml
stages:
  - build
  - test
  - security
  - deploy

variables:
  DOCKER_DRIVER: overlay2

build:
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

test:
  stage: test
  script:
    - npm install
    - npm test

security_scan:
  stage: security
  script:
    - trivy image $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

deploy_production:
  stage: deploy
  script:
    - kubectl set image deployment/myapp myapp=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  only:
    - main
  when: manual
```

## 배포 전략

### 1. Rolling Deployment (점진적 배포)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

**장점**: 다운타임 없음, 점진적 업데이트
**단점**: 롤백이 느림

### 2. Blue-Green Deployment

```bash
# Blue 환경 (현재 운영)
kubectl apply -f blue-deployment.yaml

# Green 환경 (새 버전)
kubectl apply -f green-deployment.yaml

# 트래픽 전환
kubectl patch service myapp -p '{"spec":{"selector":{"version":"green"}}}'

# 롤백 (필요시)
kubectl patch service myapp -p '{"spec":{"selector":{"version":"blue"}}}'
```

**장점**: 빠른 롤백, 안전한 배포
**단점**: 리소스 2배 필요

### 3. Canary Deployment

```yaml
# 기존 버전 (90%)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-stable
spec:
  replicas: 9

---
# 새 버전 (10%)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-canary
spec:
  replicas: 1
```

**장점**: 위험 최소화, 점진적 검증
**단점**: 복잡한 모니터링 필요

## CI/CD 정책 체크리스트

### 코드 품질
- [ ] 코드 리뷰 필수
- [ ] 린트 검사 통과
- [ ] 테스트 커버리지 80% 이상
- [ ] 정적 분석 도구 사용

### 보안
- [ ] 의존성 취약점 스캔
- [ ] 시크릿 스캔 (하드코딩된 비밀번호 검사)
- [ ] 컨테이너 이미지 스캔
- [ ] SAST/DAST 도구 통합

### 배포
- [ ] 자동화된 배포 프로세스
- [ ] 환경별 설정 분리
- [ ] 롤백 계획 수립
- [ ] 배포 승인 프로세스 (프로덕션)

### 모니터링
- [ ] 배포 후 헬스 체크
- [ ] 메트릭 수집 및 알림
- [ ] 로그 집계
- [ ] 성능 모니터링

## 보안 통합

### 1. Trivy (컨테이너 스캔)

```yaml
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: 'myapp:latest'
    format: 'sarif'
    output: 'trivy-results.sarif'
```

### 2. SonarQube (코드 품질)

```yaml
- name: SonarQube Scan
  uses: sonarsource/sonarqube-scan-action@master
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

### 3. Git Secrets (시크릿 스캔)

```bash
git secrets --scan
```

## 브랜치 전략

### Git Flow

```
main (프로덕션)
  ↑
release/* (릴리스 준비)
  ↑
develop (개발)
  ↑
feature/* (기능 개발)
```

### Trunk-Based Development

```
main (항상 배포 가능)
  ↑
short-lived feature branches (1-2일)
```

## Best Practices

1. **작은 단위로 자주 배포**: 위험 감소, 빠른 피드백
2. **자동화 우선**: 수동 작업 최소화
3. **환경 일관성**: Dev, Staging, Prod 환경 동일하게 유지
4. **빠른 피드백**: 파이프라인 실행 시간 최소화 (10분 이내)
5. **실패 시 빌드 중단**: 테스트 실패 시 즉시 중단
6. **보안 통합**: 모든 단계에서 보안 검사
7. **모니터링**: 배포 후 자동 모니터링 및 알림
8. **문서화**: 파이프라인 및 정책 문서화

## 실습 예제

### 예제 1: Node.js 애플리케이션 CI/CD
- GitHub Actions로 빌드 및 테스트
- Docker 이미지 생성 및 푸시
- Kubernetes에 배포

### 예제 2: Multi-stage 파이프라인
- 개발 환경 자동 배포
- 스테이징 환경 배포 및 테스트
- 프로덕션 수동 승인 후 배포

### 예제 3: GitOps with ArgoCD
- Git을 Single Source of Truth로 사용
- 자동 동기화 설정
- 롤백 및 히스토리 관리

## 참고 자료

- [GitHub Actions 문서](https://docs.github.com/en/actions)
- [GitLab CI/CD 문서](https://docs.gitlab.com/ee/ci/)
- [Jenkins 문서](https://www.jenkins.io/doc/)
- [ArgoCD 문서](https://argo-cd.readthedocs.io/)
- [The Twelve-Factor App](https://12factor.net/)
