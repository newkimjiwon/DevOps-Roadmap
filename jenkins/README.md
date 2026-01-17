# Jenkins 학습 로드맵

## 학습 목표

Jenkins를 단계별로 학습하여 실무에서 사용 가능한 CI/CD 파이프라인을 구축할 수 있습니다.

## 디렉토리 구조

```
jenkins/
├── README.md                    # 이 파일
├── level-1-basics/             # Level 1: 기초 다지기
│   ├── README.md
│   ├── installation/           # 설치 가이드
│   ├── plugins/               # 플러그인 관리
│   └── credentials/           # Credentials 관리
├── level-2-pipeline/           # Level 2: Pipeline as Code
│   ├── README.md
│   ├── declarative/           # Declarative Pipeline
│   ├── stages/                # Stages & Steps
│   └── environment/           # 환경 변수
├── level-3-docker-aws/         # Level 3: Docker & AWS 통합
│   ├── README.md
│   ├── docker-in-jenkins/     # Docker 통합
│   ├── agents/                # Agent 활용
│   └── aws-integration/       # AWS CLI 연동
├── level-4-kubernetes/         # Level 4: Kubernetes 기반 확장
│   ├── README.md
│   ├── jenkins-on-k8s/        # Jenkins on Kubernetes
│   ├── pod-agents/            # Kubernetes Pod Agent
│   └── gitops/                # GitOps 연계
└── projects/                   # 실습 프로젝트
    ├── project-1-python-test/
    ├── project-2-docker-ecr/
    └── project-3-k8s-deploy/
```

## 학습 로드맵

### Level 1: 기초 다지기 (1-2주)

**목표**: Jenkins 설치 및 기본 개념 이해

- [ ] Docker 컨테이너로 Jenkins 실행 (볼륨 연결)
- [ ] 필수 플러그인 설치 및 관리
- [ ] Credentials 안전하게 관리하기

**학습 자료**: [level-1-basics/](./level-1-basics/)

**실습**: Jenkins 설치 및 첫 Job 생성

---

### Level 2: Pipeline as Code (2-3주)

**목표**: Jenkinsfile로 파이프라인 작성

- [ ] Declarative Pipeline 문법 익히기
- [ ] Stages & Steps 구성 (Checkout → Build → Test → Deploy)
- [ ] 환경 변수와 Secret 활용

**학습 자료**: [level-2-pipeline/](./level-2-pipeline/)

**실습 프로젝트**: Python FastAPI 앱 Unit Test 자동화

---

### Level 3: Docker & AWS 통합 (3-4주)

**목표**: 실무 환경 구축

- [ ] Jenkins에서 Docker 이미지 빌드
- [ ] Docker Registry(ECR)에 푸시
- [ ] Agent(Slave) 노드 활용
- [ ] AWS CLI로 S3/EC2 제어

**학습 자료**: [level-3-docker-aws/](./level-3-docker-aws/)

**실습 프로젝트**: Docker 이미지 빌드 → ECR 푸시 → EC2 배포

---

### Level 4: Kubernetes 기반 확장 (4-6주)

**목표**: 고급 배포 전략

- [ ] Kubernetes에 Jenkins 설치 (Helm)
- [ ] 동적 Pod Agent 활용
- [ ] 무중단 배포 (Rolling Update)
- [ ] GitOps (ArgoCD 연계)

**학습 자료**: [level-4-kubernetes/](./level-4-kubernetes/)

**실습 프로젝트**: K8s 클러스터 무중단 배포 파이프라인

---

## 실습 프로젝트

### Project 1: Python FastAPI Unit Test (Level 1-2)
- GitHub에 코드 푸시 시 자동으로 Unit Test 실행
- 테스트 결과 리포트 생성

### Project 2: Docker ECR 배포 (Level 3)
- 코드 수정 → Docker 이미지 빌드 → ECR 푸시 → EC2 업데이트
- 완전 자동화된 배포 파이프라인

### Project 3: Kubernetes 무중단 배포 (Level 4)
- Jenkins → K8s Rolling Update
- Health Check 및 자동 롤백

---

## 현재 진행 상황

| Level | 주제 | 시작일 | 완료일 | 상태 |
|-------|------|--------|--------|------|
| 1 | 기초 다지기 | | | [ ] |
| 2 | Pipeline as Code | | | [ ] |
| 3 | Docker & AWS | | | [ ] |
| 4 | Kubernetes | | | [ ] |

---

## 빠른 시작 (macOS)

```bash
# 1. Jenkins 설치
brew install jenkins-lts

# 2. Jenkins 시작
brew services start jenkins-lts

# 3. 브라우저 접속
open http://localhost:8080

# 4. 초기 비밀번호 확인
cat ~/.jenkins/secrets/initialAdminPassword
```

**5분이면 Jenkins를 시작할 수 있습니다!**

상세 가이드: [macOS 빠른 시작](./level-1-basics/installation/00-quick-start-macos.md)

---

## 시작하기

**지금 바로 시작**: [Level 1 - 기초 다지기](./level-1-basics/README.md)

---

## 참고 자료

- [Jenkins 공식 문서](https://www.jenkins.io/doc/)
- [Pipeline 문법](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Docker 공식 문서](https://docs.docker.com/)
- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
