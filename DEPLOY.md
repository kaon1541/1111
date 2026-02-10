# Cloudflare Workers 배포 가이드

## ⚠️ 중요: D1 로직 완전 제거됨

이 배포 방식은 **Worker 코드만 배포**합니다.
D1 데이터베이스는 **절대 생성/수정/조회하지 않습니다**.

## 🎯 배포 전 필수 설정

### 1. wrangler.toml의 database_id 설정

배포 전에 `wrangler.toml`의 `database_id`를 **실제 값으로 한 번만** 변경하세요.

## 📋 1단계: 기존 D1 데이터베이스 ID 확인

### 방법 1: Cloudflare Dashboard 사용
1. [Cloudflare Dashboard](https://dash.cloudflare.com) 접속
2. **Workers & Pages** → **D1** 메뉴로 이동
3. 기존 데이터베이스 이름 확인 (예: `supportree_db`)
4. 데이터베이스 클릭 → **Database ID** 복사

### 방법 2: wrangler CLI 사용
```bash
# Cloudflare 로그인
wrangler login

# D1 데이터베이스 목록 조회
wrangler d1 list

# 출력 예시:
# ┌─────────────────────────────────────┬──────────────┬─────────────┐
# │ Database ID                         │ Name         │ Created At  │
# ├─────────────────────────────────────┼──────────────┼─────────────┤
# │ xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx│ supportree_db│ 2024-01-01  │
# └─────────────────────────────────────┴──────────────┴─────────────┘
```

## 📝 2단계: wrangler.toml 수정

`wrangler.toml` 파일을 열고 `database_id`를 실제 값으로 변경하세요:

```toml
[[d1_databases]]
binding = "DB"
database_name = "supportree_db"
database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"  # ⬅️ 여기를 실제 ID로 변경
```

### ❌ 잘못된 예시:
```toml
database_id = "YOUR_EXISTING_DATABASE_ID"  # 이대로 두면 배포 실패!
```

### ✅ 올바른 예시:
```toml
database_id = "a1b2c3d4-e5f6-7890-abcd-ef1234567890"  # 실제 UUID 형식
```

## 🚀 배포 방법

### 최소 배포 (권장)
```bash
# Worker만 배포 (D1 건드리지 않음)
wrangler deploy --no-bundle
```

### 또는 스크립트 사용
```bash
chmod +x deploy.sh
./deploy.sh
```

### GitHub Actions
- `main` 브랜치 푸시 시 자동 배포
- 또는 Actions 탭에서 "Manual Deploy" 수동 실행

## ⚠️ 중요: D1 관련 명령 금지

아래 명령들은 **절대 실행하지 마세요**:
```bash
# ❌ 금지
wrangler d1 create
wrangler d1 migrations apply
wrangler d1 execute
wrangler d1 info

# ✅ 허용
wrangler deploy --no-bundle
wrangler deploy
```

## 🔍 4단계: 배포 확인

### 배포 성공 시 출력 예시:
```
✅ 배포 완료!

📌 배포 정보:
  - D1 Database ID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
  - 기존 DB를 그대로 사용했습니다
  - 스키마 변경이 필요한 경우 Cloudflare Dashboard에서 수동으로 수행하세요

🌐 웹사이트를 확인하세요!
```

### 웹사이트 접속:
```
https://supportree.your-subdomain.workers.dev
```

## ❌ 배포 실패 시 해결방법

### 오류 1: "database_id를 찾을 수 없습니다"
```
❌ 오류: wrangler.toml의 database_id를 실제 값으로 변경해주세요!
```

**해결:**
1. `wrangler d1 list` 명령으로 database_id 확인
2. `wrangler.toml`에 실제 ID 입력
3. 다시 배포

### 오류 2: "D1 database already exists"
```
Error: D1 database already exists but could not retrieve ID
```

**원인:**
- 배포 스크립트가 DB를 생성하려고 시도함
- 이미 존재하는 DB를 재사용해야 함

**해결:**
- ✅ 이 가이드의 배포 방법 사용 (DB 생성 단계 없음)
- ✅ `deploy.sh` 또는 `wrangler deploy` 직접 사용
- ❌ 자동 DB 생성 스크립트 사용 금지

### 오류 3: "CLOUDFLARE_API_TOKEN not found"
```
Error: Authentication error
```

**해결:**
1. Cloudflare Dashboard → My Profile → API Tokens
2. "Edit Cloudflare Workers" 권한으로 토큰 생성
3. GitHub Secrets에 `CLOUDFLARE_API_TOKEN` 추가

## 📊 D1 데이터베이스 관리

### 스키마 확인
```bash
wrangler d1 execute supportree_db --command "SELECT name FROM sqlite_master WHERE type='table';"
```

### 데이터 조회
```bash
wrangler d1 execute supportree_db --command "SELECT * FROM users LIMIT 10;"
```

### 스키마 변경 (필요한 경우)
```bash
# SQL 파일 실행
wrangler d1 execute supportree_db --file=schema.sql

# 또는 직접 명령 실행
wrangler d1 execute supportree_db --command "ALTER TABLE users ADD COLUMN email TEXT;"
```

## ⚠️ 주의사항

### ❌ 하지 말아야 할 것:
1. **`wrangler d1 create` 명령 실행하지 마세요**
   - 이미 DB가 존재하므로 오류 발생
   
2. **자동 DB 생성 스크립트 사용하지 마세요**
   - 배포 스크립트에 DB 생성 로직 포함 금지
   
3. **database_id를 임의로 변경하지 마세요**
   - 기존 데이터를 잃을 수 있음

### ✅ 해야 할 것:
1. **`wrangler.toml`의 database_id를 실제 값으로 설정**
   - 배포 전 필수!
   
2. **기존 D1 DB를 재사용**
   - 데이터 보존
   
3. **스키마는 수동으로 관리**
   - Cloudflare Dashboard 또는 wrangler CLI 사용

## 📚 추가 리소스

- [Cloudflare D1 문서](https://developers.cloudflare.com/d1/)
- [Wrangler CLI 가이드](https://developers.cloudflare.com/workers/wrangler/)
- [Cloudflare Workers 문서](https://developers.cloudflare.com/workers/)

## 🆘 도움이 필요한 경우

1. `wrangler.toml`의 `database_id` 확인
2. `wrangler d1 list` 명령으로 DB 존재 확인
3. `deploy.sh` 스크립트 실행 결과 확인
4. 오류 메시지를 자세히 읽고 위 해결방법 참조

---

**최종 업데이트**: 2026-02-10  
**버전**: 1.0.0  
**상태**: ✅ 배포 안정성 개선 완료
