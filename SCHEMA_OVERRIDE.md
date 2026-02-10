# 🚨 스키마 자동 생성 오버라이드 가이드

## 문제 상황

플랫폼이 자동으로 스키마를 생성할 때 `order` 컬럼을 포함시켜 SQLite 예약어 충돌 발생.

```
✅ Generating database schema...
✓ SQL schema generated  ← 이 단계에서 order 포함
✘ [ERROR] near "order": syntax error at offset 118
```

## 해결 방법

### 1. 명시적 스키마 파일 제공

프로젝트 루트에 다음 파일들이 있습니다:

- `init.sql` - 초기 스키마 (display_order 사용)
- `schema.sql` - 백업 스키마
- `migrations/0001_initial_schema.sql` - 마이그레이션

### 2. 설정 파일

- `.d1rc` - D1 설정
- `.gensparkrc` - 젠스파크 플랫폼 설정
- `database.json` - 데이터베이스 메타데이터
- `wrangler.toml` - Cloudflare 설정

### 3. 플랫폼 배포 시 확인사항

배포 전 체크리스트:
- [ ] `init.sql` 파일이 루트에 존재
- [ ] 모든 코드에서 `order` → `display_order` 변경 완료
- [ ] `database.json`에 display_order 명시
- [ ] 플랫폼 옵션: `Rebuild database: ENABLED`

### 4. 수동 스키마 적용 (플랫폼 실패 시)

```bash
# 1. D1 데이터베이스 ID 확인
wrangler d1 list

# 2. 스키마 적용
wrangler d1 execute supportree_db --file=init.sql --remote

# 3. 확인
wrangler d1 execute supportree_db --command="SELECT name FROM sqlite_master WHERE type='table';" --remote
```

### 5. 테이블 구조 확인

```bash
# faq_items 테이블 구조 확인
wrangler d1 execute supportree_db --command="PRAGMA table_info(faq_items);" --remote

# display_order 컬럼이 있어야 함 (order가 아님!)
```

## 최종 확인

배포 성공 시 다음이 표시되어야 합니다:

```
✅ Creating database tables...
✅ Table created: users
✅ Table created: blog_posts
✅ Table created: notices
✅ Table created: faq_items  ← display_order 포함
✅ Indexes created: 8
```

오류가 계속 발생하면:
1. 플랫폼 대시보드에서 기존 D1 DB 완전 삭제
2. `Rebuild database: ENABLED` 옵션으로 재배포
3. 또는 수동으로 `init.sql` 실행
