# 🌐 순수 정적 웹사이트 - DB 불필요

## ⚠️ 중요 공지

**이 프로젝트는 Cloudflare Workers나 D1 데이터베이스가 필요 없습니다.**

### 왜 배포 오류가 발생하나요?

플랫폼이 자동으로 D1 데이터베이스를 생성하려고 시도하고 있습니다. 하지만 **이 프로젝트는 순수 정적 웹사이트**이므로 데이터베이스가 전혀 필요하지 않습니다.

---

## ✅ 올바른 배포 방법

### **1. GitHub Pages (가장 추천)**

```bash
# 1. GitHub 저장소 생성
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin [저장소 URL]
git push -u origin main

# 2. GitHub 웹사이트에서
Settings → Pages → Source: main 브랜치 선택 → Save

# 3. 완료!
# https://[username].github.io/[repository] 에서 접속 가능
```

### **2. Netlify**

1. [Netlify](https://www.netlify.com) 접속
2. "Add new site" → "Deploy manually"
3. 프로젝트 폴더를 드래그 앤 드롭
4. 자동 배포 완료!

### **3. Vercel**

1. [Vercel](https://vercel.com) 접속
2. "New Project" → "Import Git Repository"
3. GitHub 저장소 선택
4. 자동 배포 완료!

### **4. 일반 웹 호스팅**

FTP로 다음 파일들을 업로드:
- `index.html`
- `blog.html`
- `notices.html`
- `style.css`
- `script.js`
- `loading.css`

---

## 🚫 사용하지 마세요

❌ **Cloudflare Workers**
❌ **D1 Database**
❌ **Backend 서비스**

이 모든 것이 **필요 없습니다!**

---

## 📁 필요한 파일만

```
/
├── index.html       ← 메인 페이지
├── blog.html        ← 블로그
├── notices.html     ← 공지사항
├── style.css        ← 스타일
├── script.js        ← JavaScript
└── loading.css      ← 로딩 화면
```

**이게 전부입니다!**

---

## 🎯 배포 후 확인

1. `index.html` 접속
2. 로딩 화면 확인
3. 네비게이션 작동 확인:
   - [서포트리 소개] → 메인 페이지
   - [커뮤니티] → blog.html
   - [고객지원] → notices.html
4. FAQ 아코디언 작동 확인

---

## 💡 현재 배포 오류 해결

**플랫폼이 D1을 생성하려고 시도하는 경우**:

1. **옵션에서 "Include D1 API" 비활성화**
2. 또는 **다른 호스팅 플랫폼 사용** (GitHub Pages 추천)

---

## 🎉 결론

**이 프로젝트는 100% 정적 웹사이트입니다.**

데이터베이스, 서버, 백엔드가 전혀 필요하지 않습니다.

GitHub Pages, Netlify, Vercel 중 하나를 선택해서 배포하세요!

---

**간단하게 사용하세요!** 🚀
