# Docker 학습 자료

## 개요

Docker는 애플리케이션을 컨테이너로 패키징하고 실행하는 플랫폼입니다.

## 학습 목표

- [ ] Docker 기본 개념 및 아키텍처
- [ ] Dockerfile 작성 및 최적화
- [ ] 멀티스테이지 빌드
- [ ] Docker Compose 활용
- [ ] 이미지 최적화 및 보안
- [ ] 네트워킹 및 볼륨 관리
- [ ] Docker Registry 사용

## 디렉토리 구조

```
docker/
├── dockerfiles/        # Dockerfile 예제
│   ├── nodejs/
│   ├── python/
│   ├── java/
│   └── go/
├── compose/           # Docker Compose 파일
├── scripts/           # Docker 관련 스크립트
└── docs/             # 학습 노트
```

## 주요 개념

### 1. Dockerfile 기본

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

### 2. 멀티스테이지 빌드

```dockerfile
# Build stage
FROM node:18 AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine

WORKDIR /app

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

### 3. Docker Compose

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgres://db:5432/myapp
    depends_on:
      - db
    networks:
      - app-network

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - app-network

volumes:
  db-data:

networks:
  app-network:
    driver: bridge
```

## Best Practices

1. **작은 베이스 이미지**: Alpine 이미지 사용
2. **레이어 최적화**: 자주 변경되지 않는 명령어를 먼저 배치
3. **.dockerignore**: 불필요한 파일 제외
4. **멀티스테이지**: 빌드 도구를 최종 이미지에서 제외
5. **보안**: 루트 사용자 지양, 취약점 스캔
6. **헬스체크**: HEALTHCHECK 명령어 사용

## 유용한 Docker 명령어

```bash
# 이미지 빌드
docker build -t myapp:latest .

# 컨테이너 실행
docker run -d -p 3000:3000 --name myapp myapp:latest

# 로그 확인
docker logs -f myapp

# 컨테이너 접속
docker exec -it myapp /bin/sh

# 이미지 목록
docker images

# 컨테이너 목록
docker ps -a

# 정리
docker system prune -a

# Docker Compose
docker-compose up -d
docker-compose down
docker-compose logs -f
```

## 참고 자료

- [Docker 공식 문서](https://docs.docker.com/)
- [Dockerfile Best Practices](https://docs.docker.com/develop/dev-best-practices/)
