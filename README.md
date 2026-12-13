# YourConnect — AI 기반 채용공고 추천·헤드헌팅 플랫폼

> 여러 채용 사이트의 공고를 한곳에 모아 검색·추천하고, 관심 공고를 즐겨찾기·스크랩으로 관리하는 커리어 플랫폼.
> **2025 캡스톤 / 교내 창업경진대회 우수상 🏆**

흩어진 채용 공고를 일일이 찾아다니는 번거로움을 줄이고자, 주요 채용 사이트를 크롤링해 한 화면에서 검색·필터링하고
관심 직무 기반으로 공고를 추천하는 서비스입니다. 비동기 크롤링과 이메일 알림으로 새로운 공고를 놓치지 않도록 돕습니다.

## 👤 역할 분담

| 영역 | 담당 |
|---|---|
| 프론트엔드 (React 화면) | poro832 |
| 백엔드 · 크롤링 (Django REST API, Celery) | HyeRyeong125|

---

## ✨ 주요 기능

- **채용공고 통합 검색** — Saramin, GroupBy 등 채용 사이트를 크롤링해 한곳에서 검색
- **직무별 필터링·추천** — 관심 직무 기반으로 공고를 필터링하고 추천
- **즐겨찾기 / 스크랩 / 최근 본 공고** — 관심 공고를 저장하고 다시 보기
- **비동기 크롤링** — Celery + Redis로 공고 수집을 백그라운드에서 처리
- **이메일 알림** — 관심 공고·추천 결과를 이메일로 발송
- **화면** — 로그인·회원가입, 프로필·프로필 설정, 멘토링(멘토 목록·채팅), 스펙, AI 면접, 헤드헌팅

---

## 🏗️ 아키텍처

```
[React 18 (SPA)]
       │  REST API
       ▼
[Django REST Framework]
       │
       ├──────────────┐
       ▼              ▼
[SQLite]      [Celery + Redis]
                      │
                      ▼
            [크롤러 (BeautifulSoup4)]
              Saramin · GroupBy …
```

- **프론트엔드**: React SPA가 Django REST API와 통신
- **백엔드**: Django/DRF가 API·인증·데이터 제공
- **비동기 처리**: 공고 크롤링·이메일 발송을 Celery 워커(Redis 브로커)로 분리해 응답성 확보

---

## 🛠️ 기술 스택

| 구분 | 기술 |
|---|---|
| **Frontend** | React 18, JavaScript/JSX, CSS |
| **Backend** | Django 5.2.9, Django REST Framework |
| **Async / Queue** | Celery, Redis |
| **Crawling** | BeautifulSoup4 |
| **Database** | SQLite |
| **Email** | Django Email (SMTP) |

---

## 🚀 실행 방법

### 빠른 시작 (Windows)
프로젝트 폴더에서 **`start_all.bat`** 실행 → Redis · Celery 워커 · Django 서버가 한 번에 구동됩니다.
약 30초 후 브라우저에서 **http://127.0.0.1:8000** 접속.

### 수동 실행 (단계별)
```bash
# 1) Redis 서버
redis-server

# 2) Celery 워커
celery -A career_platform worker -l info --pool=solo

# 3) Django 개발 서버
python manage.py runserver
```
접속: **http://127.0.0.1:8000**

> 환경변수는 `.env`로 관리합니다. (`.env`는 비밀키·이메일 계정 등 민감정보를 담으므로 저장소에 커밋하지 마세요.)
> 이메일 설정은 [`EMAIL_SETUP_GUIDE.md`](EMAIL_SETUP_GUIDE.md) 참고.

---

## 📁 프로젝트 구조

```
career_platform/     Django 프로젝트 설정 (settings, celery)
core/                메인 앱 (모델·API·크롤러·이메일)
src/ · public/       React 프론트엔드
crawl_results/       크롤링 결과
manage.py            Django 엔트리포인트
start_all.bat        Redis·Celery·Django 일괄 실행
```

---

## 🏆 성과

- **교내 창업경진대회 우수상** (2025)

---

> 🎓 2025 캡스톤 팀 프로젝트 — *2025-CAPSTONEpj*
