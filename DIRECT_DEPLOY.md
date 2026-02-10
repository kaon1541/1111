# 직접 배포 가이드 (플랫폼 우회)

## 🎯 목표

**Cloudflare Workers for Platform의 자동 D1 설정을 우회**하고 직접 배포합니다.

## 🚀 방법 1: 로컬에서 직접 배포

### 전제 조건:
```bash
npm install -g wrangler
wrangler login
```

### 배포 단계:

```bash
# 1. 프로젝트 디렉토리로 이동
cd /path/to/supportree

# 2. wrangler.toml의 database_id 확인/수정
# database_id = "실제-DB-ID"

# 3. 직접 배포 (Python 스크립트 우회)
wrangler deploy --no-bundle

# 4. 성공 확인
wrangler deployments list
```

## 🚀 방법 2: GitHub Actions로 자체 배포

### .github/workflows/direct-deploy.yml

```yaml
name: Direct Deploy (Bypass Platform)

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install Wrangler
        run: npm install -g wrangler
      
      - name: Deploy Worker (Bypass Python Script)
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
        run: |
          wrangler deploy \
            --no-bundle \
            --compatibility-date=2024-01-01
```

### GitHub Secrets 설정:

1. GitHub 저장소 → Settings → Secrets and variables → Actions
2. New repository secret:
   - `CLOUDFLARE_API_TOKEN`: Cloudflare API 토큰
   - `CLOUDFLARE_ACCOUNT_ID`: Account ID (선택사항)

## 🚀 방법 3: Docker로 격리 배포

### Dockerfile

```dockerfile
FROM node:18-alpine

RUN npm install -g wrangler

WORKDIR /app
COPY . .

CMD ["wrangler", "deploy", "--no-bundle"]
```

### 배포:

```bash
# Docker 이미지 빌드
docker build -t supportree-deploy .

# 배포 실행
docker run --rm \
  -e CLOUDFLARE_API_TOKEN=$CLOUDFLARE_API_TOKEN \
  supportree-deploy
```

## 🚀 방법 4: wrangler.toml만 사용

### 최소 설정으로 배포:

```bash
# wrangler.toml만 사용 (다른 설정 무시)
wrangler deploy \
  --config wrangler.toml \
  --no-bundle \
  --env production
```

## 🔍 문제 해결

### 문제: "Python script still running"

**해결:**
```bash
# 환경 변수로 강제 비활성화
export SKIP_D1_SETUP=true
export D1_API_ENABLED=false
wrangler deploy
```

### 문제: "Permission denied"

**해결:**
```bash
# API 토큰 권한 확인
wrangler whoami

# 재로그인
wrangler logout
wrangler login
```

### 문제: "Worker not found"

**해결:**
```bash
# Worker 생성 (처음 한 번만)
wrangler init supportree

# 배포
wrangler deploy
```

## 📊 배포 검증

```bash
# 1. 배포 목록 확인
wrangler deployments list

# 2. Worker URL 확인
wrangler deployments view

# 3. 로그 확인
wrangler tail

# 4. 테스트
curl https://supportree.your-subdomain.workers.dev/
```

## 🎯 추천 방법

**우선순위:**

1. **로컬 직접 배포** (가장 빠름)
   ```bash
   wrangler deploy --no-bundle
   ```

2. **GitHub Actions** (자동화)
   - 위 워크플로우 파일 추가
   - Secrets 설정
   - Push 시 자동 배포

3. **Docker** (격리 환경 필요 시)
   - CI/CD 파이프라인 구축
   - 재현 가능한 환경

## 💡 핵심 포인트

### ✅ 해야 할 것:
- wrangler CLI 직접 사용
- database_id를 wrangler.toml에 고정
- Python 스크립트 우회

### ❌ 하지 말아야 할 것:
- Workers for Platform 자동 배포 사용
- D1 API 호출
- code.zip 방식 배포

## 🆘 긴급 배포

지금 당장 배포해야 한다면:

```bash
# 1. 터미널 열기
cd /path/to/supportree

# 2. 환경 변수 설정
export SKIP_D1_SETUP=true
export D1_API_ENABLED=false

# 3. 즉시 배포
wrangler deploy --no-bundle --force

# 4. 확인
curl https://your-worker.workers.dev/
```

끝!

---

**이 방법을 사용하면 Python 배포 스크립트를 완전히 우회할 수 있습니다.**
