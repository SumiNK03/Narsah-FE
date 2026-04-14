
# 육룡이나르샤(Narsah) - 간병인 환자 중개 플랫폼

멋쟁이사자처럼 전국 연합 해커톤 | 간병인과 환자를 연결하는 중개 서비스

---

## 목차

- [개요](#개요)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [프로젝트 구조](#프로젝트-구조)
- [설치 및 실행](#설치-및-실행)
- [주요 페이지 설명](#주요-페이지-설명)
- [백엔드 API 연동](#백엔드-api-연동)
- [팀 구성](#팀-구성)
- [개발 현황](#개발-현황)
- [향후 개선 사항](#향후-개선-사항)

---

## 개요

**육룡이나르샤(Narsah)**는 간병인과 환자를 안전하고 효율적으로 연결하는 중개 플랫폼입니다.

간병이 필요한 환자들과 전문적인 간병 서비스를 제공하는 간병인들을 매칭하여, 신뢰할 수 있는 간병 서비스 경험을 제공합니다.

**프로젝트 기간:** 2024년 (멋쟁이사자처럼 전국 연합 해커톤)  
**상태:** 미완성 (백엔드 API 충돌로 인해 배포 불가)  
**팀명:** 육룡이나르샤

---

## 주요 기능

### 👨‍⚕️ 간병인 기능
- **간병인 구직 게시판** - 환자를 찾아 구인 게시글 작성
- **환자 검색** - 필터링을 통한 환자 정보 조회
- **간병 신청 관리** - 환자의 간병 제안에 응답
- **프로필 관리** - 자격증, 경력, 자기소개 등 정보 등록
- **간병 제안 수신** - 환자로부터 받은 간병 제안 확인

### 🏥 환자 기능
- **간병인 구하기 게시판** - 필요한 간병인을 찾기 위한 게시글 작성
- **간병인 검색 & 필터링** - 자격증, 경력, 지역별 검색
- **간병인 프로필 조회** - 상세 정보 확인 및 간병 신청
- **간병 신청 관리** - 신청한 간병인의 상태 추적
- **사용자 프로필 관리** - 환자 정보 및 의료 정보 등록

### 💬 커뮤니티 기능
- **게시판** - 간병 관련 정보 및 후기 공유
- **댓글 시스템** - 게시글에 대한 의견 교환

---

## 기술 스택

### 프론트엔드 프레임워크 & 라이브러리
- **React** 18.3.1 - UI 라이브러리
- **Vite** 5.3.1 - 빌드 도구 및 개발 서버
- **React Router DOM** 6.25.1 - 클라이언트 라우팅

### 상태관리 & 데이터 통신
- **Axios** 1.7.2 - HTTP 클라이언트
- **React Cookie** 7.2.0 - 쿠키 관리
- **AWS SDK** 2.1668.0 - AWS 서비스 통합 (이미지 업로드 등)

### 스타일링 & UI
- **CSS** - 커스텀 스타일링
- **Pretendard 폰트** - 웹 폰트

### 개발 도구
- **ESLint** 8.57.0 - 코드 품질 관리
- **React Helmet** 6.1.0 - 페이지 메타 정보 관리
- **json-server** 1.0.0-beta.1 - 로컬 개발용 Mock API

---

## 프로젝트 구조

```
Narsah-FE/
├── src/
│   ├── components/                    # React 컴포넌트
│   │   ├── Bar.jsx                    # 네비게이션 바
│   │   ├── Post.jsx                   # 게시글 컴포넌트
│   │   ├── Comment.jsx                # 댓글 컴포넌트
│   │   ├── CommentForm.jsx            # 댓글 작성 폼
│   │   ├── CommentList.jsx            # 댓글 리스트
│   │   ├── JobCard.jsx                # 간병인 카드
│   │   ├── JobCardList.jsx            # 간병인 리스트
│   │   ├── PostList.jsx               # 게시글 리스트 (구인)
│   │   ├── PostListSearch.jsx         # 게시글 리스트 (구직)
│   │   ├── PostForm.jsx               # 게시글 작성 폼
│   │   ├── Patient.jsx                # 환자 상세 정보
│   │   ├── UserProfile.jsx            # 사용자 프로필
│   │   ├── Loading.jsx                # 로딩 스피너
│   │   ├── Search.jsx                 # 검색 통합 컴포넌트
│   │   ├── Filter.jsx                 # 필터링 컴포넌트
│   │   ├── Login_caregiver.jsx        # 간병인 로그인
│   │   ├── Login_patient.jsx          # 환자 로그인
│   │   ├── LoginMenu.jsx              # 로그인 선택 메뉴
│   │   ├── Signup_caregiver.jsx       # 간병인 회원가입
│   │   ├── Signup_patient.jsx         # 환자 회원가입
│   │   ├── SignupMenu.jsx             # 회원가입 선택 메뉴
│   │   └── userMenu/                  # 사용자 메뉴 컴포넌트
│   │       ├── Menu.jsx               # 메뉴 네비게이션
│   │       ├── List.jsx               # 간병 내역 조회 (환자용)
│   │       ├── ReceivedApp.jsx        # 받은 제안 (간병인용)
│   │       ├── SentApp.jsx            # 보낸 신청 (간병인용)
│   │       ├── Profile.jsx            # 프로필 관리
│   │       ├── PasswordChange.jsx     # 비밀번호 변경
│   │       ├── NameChange.jsx         # 닉네임 변경
│   │       ├── Pay.jsx                # 결제수단 관리
│   │       ├── MyComments.jsx         # 내가 쓴 댓글
│   │       ├── MyPosts.jsx            # 내가 쓴 글
│   │       ├── MyReviews.jsx          # 내가 쓴 리뷰
│   │       ├── Recent.jsx             # 최근 간병인
│   │       └── ReceivedReviews.jsx    # 받은 리뷰 (간병인용)
│   │
│   ├── pages/                         # 페이지 컴포넌트
│   │   ├── MainPage.jsx               # 메인 페이지
│   │   ├── JobOpeningPage.jsx         # 간병인 구하기 (환자)
│   │   ├── JobSearchPage.jsx          # 환자 찾기 (간병인)
│   │   ├── JobDetailPage.jsx          # 환자 상세 정보
│   │   ├── PostPage.jsx               # 게시글 상세
│   │   ├── LogInPage.jsx              # 로그인 페이지
│   │   ├── SignUpPage.jsx             # 회원가입 페이지
│   │   ├── UserPage.jsx               # 사용자 마이페이지
│   │   ├── SearchPage.jsx             # 통합 검색 페이지
│   │   ├── NursingApplicationPage.jsx # 간병 신청 페이지
│   │   ├── NursingApplicationAcceptPage.jsx # 간병 신청 수락/거절
│   │   ├── NursingPage.jsx            # 간병인 프로필 보기
│   │   ├── OfferProfilePage.jsx       # 환자 프로필 보기
│   │   ├── NewGuinPostPage.jsx        # 새 간병인 구하기 게시글
│   │   └── NewGujikPostPage.jsx       # 새 환자 찾기 게시글
│   │
│   ├── style/                         # CSS 파일
│   ├── img/                           # 이미지 자산
│   ├── config/                        # 설정 파일
│   │   └── const.js                   # API 기본 URL 설정
│   ├── App.jsx                        # 메인 App 컴포넌트
│   └── main.jsx                       # 진입점
│
├── public/                            # 정적 자산
├── vite.config.js                     # Vite 설정
├── package.json
├── .eslintrc.cjs
└── README.md
```

---

## 설치 및 실행

### 필수 요구사항
- Node.js v16 이상
- npm 또는 yarn
- 백엔드 API 서버

### 설치

```bash
# 저장소 클론
git clone https://github.com/SumiNK03/Narsah-FE.git
cd Narsah-FE

# 의존성 설치
npm install
```

### 환경설정

`src/config/const.js` 파일에서 API 기본 URL 설정:

```javascript
// http://localhost:8080 (로컬 개발)
// http://your-backend-url (배포 서버)
export const baseUrl = "http://localhost:8080";
```

### 개발 서버 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:3000` 접속

### 빌드

```bash
npm run build
```

### 미리보기

```bash
npm run preview
```

### 린트 검사

```bash
npm run lint
```

---

## 주요 페이지 설명

### 🏠 메인 페이지 (MainPage)
- 로그인/회원가입 네비게이션
- 간병인 구하기 & 환자 찾기 버튼
- 검색 기능

### 👷 간병인 구하기 (JobOpeningPage)
- 환자들이 작성한 게시글 조회
- 환자 프로필 상세 조회 가능
- 새 게시글 작성 기능

### 👨‍🏫 환자 찾기 (JobSearchPage)
- 간병인들이 작성한 게시글 조회
- 필터링: 자격증, 소속 여부, 지역
- 간병인 상세 프로필 조회

### 📝 게시글 상세 (PostPage)
- 게시글 내용 확인
- 댓글 작성 및 조회
- 작성자 프로필 클릭으로 이동

### 👤 사용자 페이지 (UserPage)

**환자 메뉴:**
- 환자 프로필 관리
- 간병 내역 조회
- 최근 간병인 정보
- 내가 쓴 리뷰 & 댓글

**간병인 메뉴:**
- 프로필 관리
- 받은 제안 목록
- 보낸 신청 목록
- 받은 리뷰

---

## 백엔드 API 연동

프로젝트는 다음과 같은 API 엔드포인트를 예상합니다:

### 인증
- `POST /api/auth/caregiver/login` - 간병인 로그인
- `POST /api/auth/patient/login` - 환자 로그인
- `POST /api/auth/caregiver/register` - 간병인 회원가입
- `POST /api/auth/patient/register` - 환자 회원가입
- `POST /api/user/logout` - 로그아웃

### 사용자
- `POST /api/user/me` - 현재 로그인 사용자 정보
- `GET /api/user/control` - 사용자 상세 정보

### 게시글 (구인: 간병인 구하기)
- `GET /api/post/guin/list` - 구인 게시글 목록
- `GET /api/post/guin/:id` - 구인 게시글 상세
- `POST /api/post/guin/create` - 구인 게시글 작성
- `DELETE /api/post/guin/delete/:id` - 구인 게시글 삭제

### 게시글 (구직: 환자 찾기)
- `GET /api/post/gujik/list` - 구직 게시글 목록
- `POST /api/post/gujik/create` - 구직 게시글 작성
- `DELETE /api/post/gujik/delete/:id` - 구직 게시글 삭제

### 댓글
- `POST /api/comment` - 댓글 작성
- `DELETE /api/comment/:id` - 댓글 삭제

### 간병 신청 & 제안
- `POST /NursingApplication` - 간병 신청
- `GET /NursingApplication` - 간병 신청 조회
- `PATCH /NursingApplication/:id` - 간병 신청 상태 변경
- `DELETE /NursingApplication/:id` - 간병 신청 거절

### 간병 제안
- `GET /NursingProposal` - 간병 제안 조회
- `POST /NursingProposal` - 간병 제안 생성
- `PATCH /NursingProposal/:id` - 간병 제안 상태 변경

---

## 팀 구성

| 역할 | 담당자 |
|------|--------|
| 프론트엔드 | SumiNK03 |
| 팀명 | 육룡이나르샤 |

---

## 개발 현황

### ✅ 완료된 기능
- 전체 프론트엔드 UI/UX 구현
- 라우팅 및 페이지 네비게이션
- 로그인/회원가입 분기 (간병인/환자)
- 게시글 작성 및 조회
- 간병 신청 및 제안 관리 UI
- 사용자 프로필 관리 페이지
- 댓글 시스템 UI
- 필터링 및 검색 기능

### ⚠️ 미완성 사항
- **백엔드 API 연동**: 백엔드와의 API 통신 충돌로 인해 완전한 배포 불가
  - 데이터 모델 불일치
  - 엔드포인트 응답 형식 차이
  - 인증 메커니즘 불완전
- 이미지 업로드 기능 (AWS S3 연동 미완성)
- 실시간 알림 시스템
- 리뷰 & 평점 시스템
- 결제 시스템

---

## 향후 개선 사항

1. **백엔드 API 완성** - 모든 엔드포인트 정상화
2. **이미지 업로드** - AWS S3 연동 완성
3. **실시간 채팅** - 간병인과 환자 간의 실시간 소통
4. **평점 & 리뷰 시스템** - 간병 서비스 질 관리
5. **결제 시스템** - 간병비 결제 기능
6. **모바일 반응형** - 모바일 UI/UX 최적화
7. **성능 최적화** - 번들 사이즈 최소화, 렌더링 최적화

---

**프로젝트:** 멋쟁이사자처럼 전국 연합 해커톤  
**팀명:** 육룡이나르샤  
**GitHub:** [@SumiNK03](https://github.com/SumiNK03)

