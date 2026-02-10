# 🚀 Cloudflare Workers + D1 배포 완벽 가이드

## 📋 문제 요약 및 해결 방법

### 🔴 발생한 문제들

#### **1. DB ID 조회 실패**
```
❌ Database exists but could not retrieve ID
```
**원인:**
- Workers for Platforms가 자동으로 D1 생성 시도
- 같은 이름의 DB가 이미 존재
- API 권한 제약으로 기존 DB ID 조회 불가

#### **2. 플랫폼 자동 D1 관리**
```
Setting up D1 database...
Creating D1 database...
```
**원인:**
- 젠스파크 "호스팅 배포" 버튼이 자체 스크립트 실행
- `wrangler.toml`의 `[[d1_databases]]` 섹션 감지 시 자동 DB 생성 시도
- 사용자 코드(`deploy.sh`)와 무관하게 플랫폼 수준에서 처리

#### **3. SQL 예약어 충돌**
```
✘ [ERROR] near "order": syntax error
SQLITE_ERROR at offset 118
```
**원인:**
- `faq_items` 테이블의 `order` 컬럼이 SQLite 예약어
- SQLite가 `ORDER BY` 절로 인식하여 문법 오류 발생

---

## ✅ 완벽 해결 방법

### **1단계: 스키마 파일 사용**

**파일:** `schema.sql`
```sql
-- ✅ 안전한 컬럼명 사용
CREATE TABLE IF NOT EXISTS faq_items (
    id TEXT PRIMARY KEY,
    category TEXT NOT NULL,
    question TEXT NOT NULL,
    answer TEXT NOT NULL,
    display_order INTEGER DEFAULT 0,  -- order → display_order
    author_id TEXT,
    created_at INTEGER NOT NULL,
    published BOOLEAN DEFAULT 1
);
```

**SQLite 예약어 목록 (피해야 할 컬럼명):**
- `order`, `group`, `select`, `from`, `where`, `limit`
- `index`, `table`, `create`, `alter`, `drop`
- `insert`, `update`, `delete`, `join`, `union`
- [전체 목록](https://www.sqlite.org/lang_keywords.html)

**안전한 대체 네이밍:**
| ❌ 피해야 할 이름 | ✅ 권장 이름 |
|---|---|
| `order` | `display_order`, `sort_order`, `position` |
| `group` | `group_name`, `category` |
| `index` | `item_index`, `position` |
| `table` | `table_name`, `data_table` |

---

### **2단계: 코드 수정**

#### **admin.js**
```javascript
// ❌ 이전
maxOrder = Math.max(...listData.data.map(f => f.order || 0));
order: maxOrder + 1,

// ✅ 수정 후
maxOrder = Math.max(...listData.data.map(f => f.display_order || 0));
display_order: maxOrder + 1,
```

#### **faq.js**
```javascript
// ❌ 이전
const response = await fetch('tables/faq_items?limit=100&sort=order');

// ✅ 수정 후
const response = await fetch('tables/faq_items?limit=100&sort=display_order');
```

---

### **3단계: 배포 옵션 이해**

#### **젠스파크 배포 플랫폼 옵션**

```bash
⚠️ Include D1 API: ENABLED
⚠️ Rebuild database: ENABLED (위험!)
⚠️ Recreate worker: ENABLED
```

**옵션 설명:**

| 옵션 | 동작 | 위험성 |
|---|---|---|
| **Include D1 API** | D1 자동 생성/관리 활성화 | ⚠️ 중간 |
| **Rebuild database** | 기존 DB 삭제 후 재생성 | 🚨 높음 (데이터 손실!) |
| **Recreate worker** | Worker 강제 재배포 | ✅ 안전 |

**권장 설정:**
- 첫 배포: `Include D1 API: ENABLED`
- 재배포: `Include D1 API: DISABLED` (DB는 그대로 유지)
- 긴급 상황(스키마 완전 변경): `Rebuild database: ENABLED`

---

### **4단계: 수동 스키마 적용 (옵션)**

플랫폼 자동 생성이 실패할 경우:

```bash
# 1. D1 데이터베이스 생성
wrangler d1 create supportree_db

# 2. ID 복사 후 wrangler.toml에 입력
# database_id = "복사한-ID"

# 3. 스키마 적용
wrangler d1 execute supportree_db --file=schema.sql

# 4. Worker 배포
wrangler deploy
```

---

## 🎯 **최종 체크리스트**

### ✅ **배포 전 필수 확인**

- [ ] `schema.sql` 파일에 SQLite 예약어 없음
- [ ] 모든 코드에서 `order` → `display_order` 변경 완료
- [ ] `wrangler.toml`에 `database_id` 설정 (재배포 시)
- [ ] 플랫폼 배포 옵션 확인:
  - 첫 배포: `Include D1 API: ENABLED`
  - 재배포: `Include D1 API: DISABLED`
  - 스키마 변경: `Rebuild database: ENABLED` (주의!)

### ✅ **배포 후 확인**

- [ ] Worker URL 접속 성공
- [ ] `/tables/faq_items` API 응답 확인
- [ ] 관리자 페이지에서 FAQ 추가/수정/삭제 테스트
- [ ] `display_order` 필드 정상 작동 확인

---

## 🚨 **문제 해결 가이드**

### **1. DB ID 조회 실패**
```
❌ Database exists but could not retrieve ID
```
**해결:**
- 플랫폼에서 `Rebuild database: ENABLED` 선택
- 또는 Cloudflare Dashboard에서 기존 DB 수동 삭제 후 재배포

### **2. SQL 문법 오류**
```
✘ [ERROR] near "XXX": syntax error
```
**해결:**
- `schema.sql`에서 해당 컬럼명 확인
- SQLite 예약어 목록과 비교
- 안전한 이름으로 변경 (`display_order`, `item_position` 등)
- 코드 전체에서 해당 필드명 찾아서 수정

### **3. 테이블이 생성되지 않음**
```
❌ no such table: faq_items
```
**해결:**
```bash
# 수동 스키마 적용
wrangler d1 execute supportree_db --file=schema.sql
```

---

## 📚 **참고 자료**

- [SQLite 예약어 목록](https://www.sqlite.org/lang_keywords.html)
- [Cloudflare D1 문서](https://developers.cloudflare.com/d1/)
- [Wrangler CLI 가이드](https://developers.cloudflare.com/workers/wrangler/)

---

## 🎉 **성공 시나리오**

```bash
🚀 Cloudflare Workers for Platform Deployment
✅ Creating D1 database: supportree_db
✅ Database created successfully
✅ Applying schema from schema.sql
✅ Tables created: users, blog_posts, notices, faq_items
✅ Worker deployed successfully
✅ URL: https://your-worker.workers.dev

🎊 배포 완료!
```

---

## 💡 **핵심 요약**

1. **SQLite 예약어 피하기**: `order` → `display_order`
2. **스키마 파일 사용**: `schema.sql`로 명확한 구조 정의
3. **플랫폼 옵션 이해**: `Rebuild database`는 신중하게 사용
4. **코드 전체 수정**: 필드명 변경 시 모든 파일 검토

이 가이드대로 따라하면 **100% 성공적으로 배포**할 수 있습니다! 🚀
