# 🥗 오늘의 식단

> Flutter와 Firebase로 만든 **건강 레시피(식단) 공유 · 찜하기 · AI 식단 코치** 모바일 앱

## 프로젝트 소개

**오늘의 식단**은 사용자가 건강한 식단과 레시피를 공유하고, 마음에 드는 레시피를 찜하고, AI 코치에게 식단 상담을 받을 수 있는 Flutter 앱입니다.

Flutter의 UI 구성과 Provider 상태 관리, Firebase Authentication · Cloud Firestore · Storage 연동을 중심으로 실제 서비스 형태의 앱 구조를 목표로 개발했습니다.

## 프로젝트 목표

- Flutter를 이용한 모바일 앱 UI/UX 구현
- Firebase Authentication을 통한 사용자 인증 (이메일 / Google 로그인)
- Cloud Firestore를 활용한 실시간 데이터 관리
- Provider 기반 상태 관리 패턴 적용
- 정렬, 필터링, 검색, 찜하기 등 사용자 인터랙션 기능 구현
- 생성형 AI(Gemini) API를 연동한 맞춤형 식단 코치 구현

## 주요 기능

### 사용자 인증
- 이메일 / 비밀번호 회원가입 및 로그인
- Google 계정 로그인
- 로그인 시 Firestore에 사용자 문서 자동 생성 (이름, 이메일, 상태 메시지, 찜 목록)

### 레시피(식단) 게시글
- 레시피 목록을 GridView 카드 형태로 표시 (이미지, 메뉴 이름, 조리 시간)
- **메뉴 추가**: 메뉴 이름, 조리 시간(시간/분), 메인·서브·기타 재료, 설명, 사진 업로드
- **음식 옵션 태그**: 디저트 · 가볍게 먹는 식사 · 든든한 식사 · 고단백
- 레시피 상세 페이지, 작성한 레시피 수정

### 검색
- 메뉴 이름 또는 **재료**로 레시피 검색

### 정렬 및 필터링
- 최신순 / 좋아요순 / 조리시간 짧은순 / 조리시간 긴순
- 디저트 태그 필터

### 찜(Wishlist)
- 레시피 찜 / 해제, 하트 아이콘 표시
- 사용자별 찜 목록 페이지

### AI 코치
- **Google Gemini (gemini-2.5-flash)** 기반 식단·요리 상담 챗봇
- 처음 사용할 때 프로필 설정: 목표(다이어트, 체중 유지, 전반적인 건강 관리 등), 좋아하는 음식, 피하는 음식
- 설정한 프로필을 반영해 맞춤형으로 답변
- "저녁 메뉴 추천해줘", "당 적은 디저트" 같은 추천 질문 버튼 제공
- 대화 내용을 Firestore에 저장
- 대화 시작 전 화면에 Lottie 애니메이션 표시

### 프로필
- 사용자 프로필과 상태 메시지 조회
- 내가 작성한 레시피 목록

## 기술 스택

### Frontend
- **Flutter** / **Dart**
- Material Design 3
- Lottie 애니메이션, flutter_native_splash, flutter_launcher_icons

### State Management
- **Provider**: `WishlistProvider`, `UserProvider`, `LoginProvider`, `DropDownProvider`

### Backend (Firebase)
- **Firebase Authentication**: 이메일/비밀번호, Google Sign-In
- **Cloud Firestore**: 사용자 정보, 레시피, 찜 목록, AI 코치 프로필·대화 저장
- **Firebase Storage**: 레시피 이미지 업로드

### AI
- **Google Gemini API** (`gemini-2.5-flash`)

### 기타
- `flutter_dotenv`로 API 키 관리 (`.env`)
- Firebase CLI / FlutterFire CLI

## 폴더 구조

```
lib/
├── main.dart                 # 앱 진입점, 로그인 후 홈 · 레시피 목록 · 정렬/필터
├── app.dart
├── login.dart                # 로그인 화면
├── signup_page.dart          # 회원가입
├── services/auth_service.dart
├── home.dart
├── product_add_page.dart     # 레시피 추가
├── edit_product_page.dart    # 레시피 수정
├── product_detail_page.dart  # 레시피 상세
├── searchpage.dart           # 검색
├── wishlist_page.dart        # 찜 목록
├── profile_page.dart         # 프로필
├── detail_profile_page.dart
├── ai_coach_page.dart        # AI 코치 (Gemini)
├── *_provider.dart           # Provider 상태 관리
└── firebase_options.dart     # FlutterFire 설정
```

## 실행 방법

1. Flutter SDK 설치 (Dart 3.0 이상)
2. 패키지 설치
   ```bash
   flutter pub get
   ```
3. Firebase 연결
   ```bash
   flutterfire configure
   ```
   Firebase 콘솔에서 Authentication(이메일, Google), Firestore, Storage를 활성화합니다.
4. 프로젝트 루트에 `.env` 파일 생성
   ```
   GEMINI_API_KEY=발급받은_API_키
   ```
5. 실행
   ```bash
   flutter run
   ```

## 배운 점 / 느낀 점

- Flutter의 위젯 구조와 상태 관리 흐름을 실제 앱에 적용해 볼 수 있었다.
- Firebase Authentication과 Firestore를 연동하면서 비동기 처리의 중요성을 이해할 수 있었다.
- Provider를 사용한 상태 관리로 UI와 로직을 분리하는 경험을 했다.
- 단순한 기능 구현을 넘어 서비스 구조를 고려한 앱 설계의 중요성을 느꼈다.
