# 서포트리 (Supportree) - 카드매출 선지급 솔루션

## ⚠️ 중요: 배포 플랫폼 선택

### 🚫 **젠스파크/Cloudflare Workers 배포 사용 금지**

**이 프로젝트는 젠스파크의 Cloudflare Workers 배포를 지원하지 않습니다.**

계속해서 다음 오류가 발생합니다:
```
❌ Database exists but could not retrieve ID
❌ Deployment failed with exit code: 1
```

**원인**: 플랫폼이 자동으로 D1 데이터베이스를 생성하려고 시도하지만, 이 프로젝트는 데이터베이스가 필요 없는 순수 정적 웹사이트입니다.

### ✅ **대신 이것들을 사용하세요**

- ✅ **GitHub Pages** (가장 추천)
- ✅ **Netlify**
- ✅ **Vercel**
- ✅ 일반 웹 호스팅

---

## 📋 프로젝트 개요
자영업자를 위한 카드매출 기반 할인매매 서비스 **순수 정적 웹사이트**입니다.

---

## ✨ 주요 특징

### **순수 정적 웹사이트**
- ✅ **데이터베이스 불필요**: 모든 콘텐츠가 HTML에 직접 포함
- ✅ **인증 시스템 없음**: 로그인/회원가입 기능 제거
- ✅ **즉시 배포 가능**: 어떤 호스팅 서비스에서도 바로 사용 가능
- ✅ **유지보수 간편**: 서버 관리 불필요

---

## 🎨 페이지 구성

### **1. 메인 페이지 (index.html)**
- 히어로 섹션
- 3단계 프로세스 애니메이션
- 7단계 원형 흐름 (Sticky Scroll)
- 실시간 승인 현황
- 서비스 강점
- 신뢰 지표
- 고객 후기
- **자주 묻는 질문 (FAQ)** ⭐ 새로 추가
- CTA (상담 신청)

### **2. 블로그 (blog.html)**
- 정적 블로그 카드 3개
- 반응형 그리드 레이아웃
- 호버 애니메이션

### **3. 공지사항 (notices.html)**
- 정적 공지사항 4개
- 타임라인 스타일 디자인
- 배지 시스템 (공지/이벤트/업데이트/안내)

---

## 🚀 네비게이션 구조

```
┌─────────────────────────────────────┐
│  Supportree 로고                     │
│                                      │
│  [서포트리 소개] [커뮤니티] [고객지원]│
└─────────────────────────────────────┘

서포트리 소개 → index.html (메인 페이지)
커뮤니티 → blog.html (블로그)
고객지원 → notices.html (공지사항)
```

---

## 📁 파일 구조

```
/
├── index.html          # 메인 페이지 (FAQ 포함)
├── blog.html           # 블로그 (정적)
├── notices.html        # 공지사항 (정적)
├── style.css           # 전체 스타일
├── script.js           # JavaScript (애니메이션, FAQ 아코디언)
├── loading.css         # 로딩 화면 스타일
└── README.md           # 이 문서
```

---

## 🎯 주요 기능

### **1. 로딩 화면**
- 흰색 로고 + 게이지 바
- 'Supportree' 글자별 애니메이션
- 한글 서브타이틀
- 실시간 진행률 표시

### **2. 3단계 프로세스**
- 카드형 애니메이션
- 활성화 상태 전환
- 금액 표시 색상 변경 (비활성: 회색 / 활성: 흰색)

### **3. 7단계 원형 흐름**
- Sticky Scroll 방식
- 원형 레이아웃
- 모바일 대응 (Intersection Observer)

### **4. FAQ 아코디언**
- 6개 FAQ 항목
- 클릭 시 열림/닫힘
- Q&A 아이콘 디자인

---

## 🌐 배포 방법

### ⚠️ **중요: Cloudflare Workers 배포 오류 해결**

**"Database exists but could not retrieve ID" 오류가 발생하나요?**

➡️ **이 프로젝트는 데이터베이스가 필요 없습니다!**

플랫폼이 자동으로 D1 생성을 시도하지만, 이는 **완전히 불필요**합니다.

**해결 방법**:
1. ❌ Cloudflare Workers 배포 **사용하지 마세요**
2. ✅ 아래의 정적 호스팅 서비스를 사용하세요

---

### **방법 1: GitHub Pages (가장 추천)** ⭐

```bash
# 1. GitHub 저장소 생성 후
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin [저장소 URL]
git push -u origin main

# 2. GitHub 웹사이트에서
# Settings → Pages → Source: main 브랜치 → Save

# 3. 완료!
# https://[username].github.io/[repository] 접속
```

### **방법 2: Netlify (초간편)**

1. [Netlify](https://www.netlify.com) 접속
2. 드래그 앤 드롭으로 폴더 업로드
3. 자동 배포 완료!
4. `netlify.toml` 설정 자동 적용

### **방법 3: Vercel (빠른 속도)**

1. [Vercel](https://vercel.com) 접속
2. Import Git Repository
3. 자동 배포 완료!
4. `vercel.json` 설정 자동 적용

### **방법 4: 일반 웹 호스팅**

FTP로 다음 파일만 업로드:
- `index.html`, `blog.html`, `notices.html`
- `style.css`, `script.js`, `loading.css`

---

### 🚫 **사용하지 마세요**

❌ **Cloudflare Workers**
❌ **D1 Database**
❌ **"Include D1 API" 옵션**

**이 프로젝트는 100% 정적 웹사이트입니다!**

---

## 🛠️ 커스터마이징 가이드

### **FAQ 수정 (index.html)**

FAQ 섹션에서 직접 수정:

```html
<div class="faq-item">
    <button class="faq-question">
        <span class="faq-icon">Q</span>
        <span class="faq-text">질문 내용</span>
        <svg class="faq-arrow">...</svg>
    </button>
    <div class="faq-answer">
        <span class="faq-icon-answer">A</span>
        <p>답변 내용</p>
    </div>
</div>
```

### **블로그 추가 (blog.html)**

블로그 카드 복사 후 내용 수정:

```html
<div class="blog-card">
    <div class="blog-image"></div>
    <div class="blog-content">
        <div class="blog-date">날짜</div>
        <h3 class="blog-title">제목</h3>
        <p class="blog-excerpt">내용 요약</p>
        <a href="#" class="blog-link">자세히 보기 →</a>
    </div>
</div>
```

### **공지사항 추가 (notices.html)**

공지사항 카드 복사 후 내용 수정:

```html
<div class="notice-card">
    <div class="notice-header">
        <span class="notice-badge">📢 공지</span>
        <span class="notice-date">날짜</span>
    </div>
    <h3 class="notice-title">제목</h3>
    <div class="notice-content">
        <p>내용</p>
    </div>
</div>
```

---

## 🎨 디자인 특징

### **컬러 팔레트**
- Primary Blue: `#0066FF`
- Accent Blue: `#00D4FF`
- Dark: `#1A1A1A`
- Gray: `#666666`
- Light BG: `#f8f9fa`

### **폰트**
- Primary: `'Pretendard', -apple-system, sans-serif`
- Monospace: `'Courier New', monospace` (금액 표시)

### **반응형 브레이크포인트**
- Desktop: `> 768px`
- Mobile: `≤ 768px`

---

## 📞 고객센터 정보

- **전화**: 1660-1241
- **이메일**: supportree1660@naver.com
- **카카오채널**: [바로가기](https://pf.kakao.com/_Ecxhxon/chat)
- **운영시간**: 평일 9:00 ~ 18:00

---

## 📄 라이센스

© 2024 Supportree. All rights reserved.

**회사 정보**:
- 주소: 부산광역시 해운대구 아랫반송로 90번길 25-7, 3층(반송동)
- 사업자번호: 152-81-04214
- 대표자: 이동근

---

## 🔄 업데이트 내역

### v2.0.0 (2024-02-10) - 대대적 단순화
- ✅ **DB 기능 완전 제거**: 순수 정적 웹사이트로 전환
- ✅ **인증 시스템 제거**: 로그인/회원가입 기능 삭제
- ✅ **FAQ 통합**: index.html에 직접 포함
- ✅ **네비게이션 단순화**: 3개 메뉴로 축소
- ✅ **정적 페이지 전환**: 블로그/공지사항 정적 HTML
- ✅ **3단계 금액 색상**: 활성화 시 흰색으로 변경

### v1.0.0 (2024-02-09)
- 초기 버전 (DB 포함)

---

## 💡 추천 사용 사례

✅ **GitHub Pages**: 무료, 간편
✅ **Netlify**: 자동 배포, HTTPS 무료
✅ **Vercel**: 빠른 속도, CDN
✅ **일반 호스팅**: FTP 업로드만으로 완료

---

**이제 데이터베이스, 서버, 인증 없이 바로 사용할 수 있는 완벽한 정적 웹사이트입니다!** 🚀
