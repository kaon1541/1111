# 배포 문제 해결

## 🔴 현재 상황

로그에서 확인된 문제:
```
⚠️  Include D1 API: ENABLED
✅ Setting up D1 database...
✅ Creating D1 database: c9208ea4-068a-4e75-a267-a68da239962b-db
❌ Database exists but could not retrieve ID
```

## 🔍 원인

**외부 Python 배포 스크립트**가 실행되고 있습니다.

- 위치: `/tmp/tmp.Z7EfIKpBg9`
- 타입: Cloudflare Workers for Platform 자동 배포
- 파일: `code.zip` 사용
- 문제: D1 API가 강제로 ENABLED 상태

이 스크립트는:
1. `code.zip` 압축 해제
2. D1 데이터베이스 자동 생성 시도
3. DB ID 조회 실패
4. 배포 중단

## ✅ 해결 방법

### 방법 1: 환경 변수로 비활성화

배포 시 다음 환경 변수를 설정하세요:

```bash
export SKIP_D1_SETUP=true
export D1_API_ENABLED=false
export USE_EXISTING_D1_BINDINGS=true

# 그 다음 배포
wrangler deploy
```

### 방법 2: 플랫폼 설정 파일 확인

다음 파일들을 배포 루트에 추가했습니다:

- `cloudflare-deploy.json` - D1 비활성화 설정
- `.platform-config.json` - 플랫폼 레벨 설정
- `deployment-config.yaml` - 배포 설정
- `NO_D1_SETUP` - 마커 파일 (D1 건너뛰기)
- `.env.deploy` - 환경 변수

### 방법 3: 플랫폼 관리자에게 문의

만약 위 방법들이 작동하지 않으면:

1. **Cloudflare Workers for Platform 관리자**에게 연락
2. **Python 배포 스크립트 수정 요청**:
   ```
   - Include D1 API를 DISABLED로 변경
   - D1 자동 생성 로직 제거
   - 기존 바인딩만 사용하도록 설정
   ```

### 방법 4: 직접 wrangler 사용

플랫폼 스크립트를 우회하고 직접 배포:

```bash
# 1. 로컬에서 직접 배포
cd /path/to/project
wrangler deploy --no-bundle

# 2. 또는 wrangler.toml만 사용
wrangler deploy --config wrangler.toml
```

## 🎯 권장 조치

### 즉시 조치:

1. **배포 스크립트 확인**
   ```bash
   # 현재 사용 중인 배포 명령이 무엇인지 확인
   # Python 스크립트가 어디서 실행되는지 파악
   ```

2. **환경 변수 설정**
   ```bash
   # CI/CD 또는 플랫폼 설정에서:
   SKIP_D1_SETUP=true
   D1_API_ENABLED=false
   ```

3. **플랫폼 관리자 문의**
   ```
   제목: D1 자동 설정 비활성화 요청
   내용: Workers for Platform 배포 시 D1 생성 단계를 건너뛰고
         기존 wrangler.toml의 바인딩만 사용하도록 설정해주세요.
   ```

### 장기 조치:

- **직접 wrangler 배포**로 전환
- **Workers for Platform** 대신 **Cloudflare Pages** 사용 검토
- 또는 **GitHub Actions**로 자체 배포 파이프라인 구축

## 🔧 디버깅

### Python 스크립트 찾기:

```bash
# 배포 환경에서 실행:
find /tmp -name "*.py" -type f 2>/dev/null
cat /tmp/tmp.*/deploy.py  # 또는 setup.py
```

### 환경 변수 확인:

```bash
env | grep -i d1
env | grep -i cloudflare
```

### wrangler.toml 검증:

```bash
wrangler whoami
wrangler deployments list
```

## 📞 지원 요청 템플릿

```
안녕하세요,

Cloudflare Workers for Platform 배포 시 D1 자동 생성 문제가 발생합니다.

로그:
- Include D1 API: ENABLED
- Setting up D1 database...
- Creating D1 database: xxx
- Database exists but could not retrieve ID

요청사항:
1. D1 자동 생성을 비활성화해주세요
2. wrangler.toml의 기존 database_id만 사용하도록 설정해주세요
3. 또는 SKIP_D1_SETUP=true 환경 변수를 지원해주세요

감사합니다.
```

## 🎯 다음 단계

1. 위 방법들 시도
2. 안 되면 플랫폼 관리자 문의
3. 최종적으로 wrangler 직접 배포로 전환

---

**이 문제는 프로젝트 코드가 아닌 배포 플랫폼의 자동화 스크립트 때문입니다.**
