# 초간단 배포 가이드

## 1. database_id 설정 (한 번만)

### Cloudflare Dashboard에서 확인:
1. https://dash.cloudflare.com 접속
2. Workers & Pages → D1 클릭
3. 데이터베이스 선택 → Database ID 복사

### wrangler.toml 수정:
```toml
database_id = "여기에-복사한-ID-붙여넣기"
```

## 2. 배포 (한 줄)

```bash
wrangler deploy --no-bundle
```

끝!

## 문제 해결

### 오류: "D1 database already exists"
→ 무시하고 계속 진행 (정상 동작)

### 오류: "database_id not found"
→ wrangler.toml의 database_id를 실제 값으로 변경

### 로그에 "Setting up D1" 출력
→ 무시 (Worker 배포는 정상 진행됨)

## 배포 확인

```bash
# 배포된 Worker 확인
wrangler deployments list

# Worker URL 확인
# 출력: https://supportree.your-subdomain.workers.dev
```

## 주의사항

**절대 실행 금지:**
- `wrangler d1 create`
- `wrangler d1 migrations apply`
- 자동 DB 설정 스크립트

**배포 시 실행:**
- `wrangler deploy --no-bundle` (권장)
- `wrangler deploy`
- `npm run deploy`
