# Monitoring & Logging 학습 자료

## 개요

시스템 모니터링과 로깅은 안정적인 서비스 운영을 위한 필수 요소입니다.

## 학습 목표

- [ ] Prometheus 메트릭 수집
- [ ] Grafana 대시보드 구성
- [ ] ELK Stack (Elasticsearch, Logstash, Kibana)
- [ ] 알림 설정 (AlertManager, Slack)
- [ ] 분산 추적 (Jaeger, Zipkin)
- [ ] 로그 집계 및 분석

## 디렉토리 구조

```
monitoring/
├── prometheus/        # Prometheus 설정
├── grafana/          # Grafana 대시보드
├── elk/              # ELK Stack 설정
├── alerting/         # 알림 규칙
└── docs/            # 학습 노트
```

## 주요 개념

### 1. Prometheus 설정

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

### 2. Grafana 대시보드

- CPU, Memory, Disk 사용률
- 네트워크 트래픽
- 애플리케이션 메트릭
- 에러율 및 응답 시간

### 3. Alert 규칙

```yaml
groups:
  - name: example
    rules:
      - alert: HighCPUUsage
        expr: cpu_usage > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected"
```

## Best Practices

1. **메트릭 표준화**: 일관된 네이밍 규칙
2. **적절한 보존 기간**: 스토리지 비용 고려
3. **알림 피로도 방지**: 중요한 알림만 설정
4. **대시보드 구성**: 역할별 대시보드 분리

## 참고 자료

- [Prometheus 문서](https://prometheus.io/docs/)
- [Grafana 문서](https://grafana.com/docs/)
