# DevOps & Infrastructure Engineering Roadmap

DevOps와 Infrastructure Engineering 관련 내용들을 정리하고 있습니다. 많은 관심 부탁드립니다!

## 학습 주제

### CI/CD & Automation
- **Jenkins**: 파이프라인 구성, 플러그인 관리, 자동화 전략
- **GitHub Actions**: 워크플로우 설계, 자동화 배포
- **GitLab CI/CD**: 파이프라인 최적화
- **ArgoCD**: GitOps 기반 배포 자동화

### Container Orchestration
- **Kubernetes (K8s)**: 클러스터 관리, 배포 전략, 서비스 메시
- **Docker**: 컨테이너화, 이미지 최적화, 멀티스테이지 빌드
- **Helm**: 차트 관리, 패키지 배포

### Infrastructure as Code (IaC)
- **Terraform**: 인프라 프로비저닝, 모듈 설계
- **Ansible**: 구성 관리, 자동화 플레이북
- **CloudFormation**: AWS 리소스 관리

### Monitoring & Logging
- **Prometheus**: 메트릭 수집, 알림 설정
- **Grafana**: 대시보드 구성, 시각화
- **ELK Stack**: 로그 수집 및 분석
- **Datadog**: 통합 모니터링

### Cloud Platforms
- **AWS**: EC2, ECS, EKS, Lambda, S3, RDS
- **GCP**: GKE, Cloud Run, Cloud Functions
- **Azure**: AKS, Azure DevOps

### Security & Compliance
- **보안 정책**: DevSecOps, 컨테이너 보안
- **시크릿 관리**: Vault, AWS Secrets Manager
- **컴플라이언스**: 보안 스캔, 취약점 관리

### Networking
- **로드 밸런싱**: Nginx, HAProxy, AWS ELB
- **서비스 메시**: Istio, Linkerd
- **DNS 관리**: Route53, CloudFlare

## 디렉토리 구조

```
Infra/
├── jenkins/          # Jenkins 파이프라인 및 설정
├── kubernetes/       # K8s 매니페스트, Helm 차트
├── cicd/            # CI/CD 정책 및 워크플로우
├── terraform/       # IaC 코드 및 모듈
├── docker/          # Dockerfile 및 컨테이너 설정
├── monitoring/      # 모니터링 설정 및 대시보드
├── scripts/         # 자동화 스크립트
├── docs/            # 학습 노트 및 문서
└── examples/        # 실습 예제 및 샘플 코드
```

## 학습 로드맵

1. **기초 단계**: Docker, Linux, Git, 네트워킹 기초
2. **중급 단계**: Kubernetes, Jenkins, CI/CD 파이프라인
3. **고급 단계**: IaC, 모니터링, 보안, 멀티 클라우드
4. **전문가 단계**: 아키텍처 설계, 성능 최적화, SRE

## 시작하기

각 디렉토리에는 해당 주제에 대한 상세한 README와 실습 예제가 포함되어 있습니다.

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Jenkins 공식 문서](https://www.jenkins.io/doc/)
- [AWS 공식 문서](https://docs.aws.amazon.com/)
- [DevOps Roadmap](https://roadmap.sh/devops)
