# Kubernetes (K8s) 학습 자료

## 개요

Kubernetes는 컨테이너화된 애플리케이션의 배포, 확장 및 관리를 자동화하는 오픈소스 플랫폼입니다.

## 학습 목표

- [ ] Kubernetes 아키텍처 이해
- [ ] Pod, Deployment, Service 개념
- [ ] ConfigMap과 Secret 관리
- [ ] Persistent Volume 사용
- [ ] Ingress와 네트워킹
- [ ] Helm 차트 작성 및 관리
- [ ] 모니터링 및 로깅
- [ ] 보안 및 RBAC
- [ ] Auto Scaling (HPA, VPA)
- [ ] StatefulSet과 DaemonSet

## 디렉토리 구조

```
kubernetes/
├── manifests/          # K8s 매니페스트 파일
│   ├── deployments/   # Deployment 예제
│   ├── services/      # Service 예제
│   ├── configmaps/    # ConfigMap 예제
│   └── ingress/       # Ingress 예제
├── helm/              # Helm 차트
├── operators/         # Custom Operators
├── monitoring/        # Prometheus, Grafana 설정
├── security/          # RBAC, NetworkPolicy
└── docs/             # 학습 노트
```

## 주요 개념

### 1. 핵심 리소스

#### Pod
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

#### Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

#### Service
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: LoadBalancer
```

### 2. 설정 관리

#### ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://db:5432"
  log_level: "info"
```

#### Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=  # base64 encoded
```

### 3. 스토리지

#### PersistentVolumeClaim
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

### 4. 네트워킹

#### Ingress
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-service
            port:
              number: 80
```

## Best Practices

1. **리소스 제한**: CPU/Memory requests와 limits 설정
2. **Health Checks**: Liveness와 Readiness Probe 구성
3. **레이블 전략**: 일관된 레이블링 규칙 적용
4. **네임스페이스**: 환경별 네임스페이스 분리
5. **보안**: RBAC, Pod Security Policy 적용
6. **모니터링**: Prometheus, Grafana 통합
7. **백업**: etcd 백업 전략 수립

## 실습 예제

### 예제 1: 간단한 웹 애플리케이션 배포
- Deployment로 애플리케이션 배포
- Service로 노출
- ConfigMap으로 설정 주입

### 예제 2: Stateful 애플리케이션
- StatefulSet으로 데이터베이스 배포
- PersistentVolume 사용
- Headless Service 구성

### 예제 3: Ingress를 통한 라우팅
- Nginx Ingress Controller 설치
- 도메인 기반 라우팅
- TLS/SSL 인증서 적용

### 예제 4: Auto Scaling
- HPA (Horizontal Pod Autoscaler) 설정
- 메트릭 기반 스케일링
- 부하 테스트

## 유용한 kubectl 명령어

```bash
# Pod 목록 조회
kubectl get pods

# Deployment 생성
kubectl apply -f deployment.yaml

# 로그 확인
kubectl logs <pod-name>

# Pod 내부 접속
kubectl exec -it <pod-name> -- /bin/bash

# 리소스 상태 확인
kubectl describe pod <pod-name>

# 네임스페이스별 조회
kubectl get all -n <namespace>

# 포트 포워딩
kubectl port-forward <pod-name> 8080:80

# 리소스 삭제
kubectl delete -f deployment.yaml
```

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Helm 공식 문서](https://helm.sh/docs/)
- [CNCF Landscape](https://landscape.cncf.io/)
