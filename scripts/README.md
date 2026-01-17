# 자동화 스크립트

## 개요

인프라 관리 및 운영을 위한 유용한 스크립트 모음입니다.

## 스크립트 카테고리

### 배포 스크립트
- `deploy.sh`: 애플리케이션 배포 자동화
- `rollback.sh`: 이전 버전으로 롤백
- `blue-green-deploy.sh`: Blue-Green 배포

### 백업 스크립트
- `backup-db.sh`: 데이터베이스 백업
- `backup-volumes.sh`: 볼륨 백업

### 모니터링 스크립트
- `health-check.sh`: 서비스 헬스 체크
- `log-analyzer.sh`: 로그 분석

### 유틸리티
- `cleanup.sh`: 리소스 정리
- `setup-env.sh`: 환경 설정

## 사용 방법

각 스크립트는 독립적으로 실행 가능하며, 필요한 경우 환경 변수를 설정해야 합니다.

```bash
# 실행 권한 부여
chmod +x script.sh

# 스크립트 실행
./script.sh
```
