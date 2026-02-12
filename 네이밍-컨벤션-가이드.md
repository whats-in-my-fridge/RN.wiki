# RN 네이밍 컨벤션 가이드
---

## 1. 목적 & 적용 범위
React Native 프로젝트에서 **이름만 보고 역할이 추론**될 수 있도록 네이밍을 통일합니다.

- **기본 전제**: TypeScript 사용 (`.ts`, `.tsx`)
- **적용 대상**: 폴더/파일명, 컴포넌트/훅/타입, 변수/함수, 리소스(이미지)

---

## 2. 공통 규칙
- **역할 표기는 경로로 한다**: 역할 접미사를 파일명에 과도하게 붙이지 않는다.
- **레이어 이름은 고정**: `app / pages / widgets / features / entities / shared`
- **슬라이스 네이밍**:
  - `entities/*`: 단수 `kebab-case` (예: `entities/user`, `entities/post`)
  - `features/*`: 액션 중심 `kebab-case` (예: `features/sign-in`, `features/toggle-like`)
  - `pages/*`: 라우트/페이지 단위 `kebab-case` (예: `pages/user-profile`, `pages/settings`)

---

## 3. 디렉토리 네이밍
- **구조**: FSD(Feature-Sliced Design) 레이어 기반으로 구성한다.
- **기본 레이어 폴더(그룹)**: `lowercase`
  - 예: `app`, `pages`, `widgets`, `features`, `entities`, `shared`
- **슬라이스(도메인/기능) 폴더**: `kebab-case`
  - 예: `features/sign-in/`, `entities/user/`, `pages/user-profile/`
- **세그먼트**: `lowercase`
  - 예: `ui`, `model`, `api`, `lib`, `config`

예시 구조:
- `src/app/` (앱 초기화/프로바이더/전역 설정)
- `src/pages/` (페이지 단위. 라우팅 단위와 1:1 또는 근접)
- `src/widgets/` (페이지를 구성하는 큰 블록)
- `src/features/` (사용자 액션 중심 기능. 예: 로그인, 좋아요, 검색)
- `src/entities/` (도메인 엔티티. 예: user, post)
- `src/shared/` (공용 UI/유틸/타입/자산)

`shared/` 내부:
- `src/shared/ui/` (공용 컴포넌트)
- `src/shared/lib/` (유틸/헬퍼)
- `src/shared/api/` (API 클라이언트/베이스)
- `src/shared/config/` (환경/상수/테마)
- `src/shared/assets/` (이미지/폰트)
- `src/shared/types/` (공용 타입)

---

## 4. 파일 네이밍
### 4.1 React 컴포넌트 파일
- **UI 컴포넌트**:
  - 폴더: `PascalCase/`
  - 엔트리: `PascalCase.tsx`
  - 선택: `index.ts`, `PascalCase.styles.ts`, `PascalCase.test.tsx`
  - 예: `src/shared/ui/Button/Button.tsx`, `src/shared/ui/Button/Button.styles.ts`, `src/shared/ui/Button/index.ts`
- **단일 파일 컴포넌트**: `PascalCase.tsx`
  - 예: `Button.tsx`, `UserAvatar.tsx`

### 4.2 Page(페이지) 파일
- **페이지 컴포넌트 파일명**: `PascalCasePage.tsx`
  - 예: `HomePage.tsx`, `SignInPage.tsx`
- **페이지 스타일**: `PascalCasePage.styles.ts`

### 4.3 Expo Router 라우트 파일 (파일 기반 라우팅)
- **라우트 파일**: `kebab-case.tsx` 또는 `index.tsx`
  - 예: `app/(auth)/sign-in.tsx`, `app/(tabs)/home/index.tsx`
- **동적 라우트**: `[id].tsx`, `[...slug].tsx`
  - 예: `app/(tabs)/feed/[id].tsx`
- **레이아웃 파일**: `_layout.tsx` (이름 고정)

### 4.4 Hook 파일
- **훅 파일명**: `useXxx.ts`
  - 예: `useAuth.ts`, `useDebounce.ts`
- **위치**:
  - feature/entity 내부 상태/로직 훅: `*/model/useXxx.ts`
  - 완전 공용 훅: `src/shared/lib/hooks/useXxx.ts` (또는 `src/shared/lib/useXxx.ts`)

### 4.5 Navigation/Layout 파일
- **네비게이션 구성 파일**: `app/**/_layout.tsx`

### 4.6 유틸/API/모델/타입 파일 (FSD 세그먼트 기준)
- **유틸/헬퍼(`lib`)**: `camelCase.ts`
  - 예: `formatDate.ts`, `createQueryString.ts`
- **API(`api`)**:
  - 파일명: `camelCaseApi.ts`
  - 예: `signInApi.ts`, `userApi.ts`
- **모델(`model`)**: 최소 단위로 역할 접미사를 사용한다.
  - 예: `auth.types.ts`, `auth.constants.ts`, `auth.selectors.ts`
- **타입**:
  - 공용 타입: `src/shared/types/*.ts`
  - 슬라이스 내부 타입: `*/model/*.types.ts`

---

## 5. 코드 네이밍
### 5.1 컴포넌트/타입/인터페이스
- **컴포넌트/클래스/타입/인터페이스**: `PascalCase`
  - 예: `UserProfile`, `AuthState`, `SignInFormValues`
- **Props 타입**: `XxxProps`
  - 예: `ButtonProps`, `UserAvatarProps`
- **Ref 타입(필요 시)**: `XxxRef`
  - 예: `BottomSheetRef`
- **인터페이스 접두사 `I`는 사용하지 않음** (예: `IUser` 금지 → `User`)

### 5.2 변수/상수
- **일반 변수**: `camelCase`
  - 예: `userId`, `profileImageUrl`
- **불리언**: `is/has/should/can/did`로 시작
  - 예: `isLoading`, `hasError`, `shouldRefresh`, `canSubmit`
- **상수**: `SCREAMING_SNAKE_CASE`
  - 예: `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT_MS`

### 5.3 함수
- **일반 함수**: `camelCase` + 동사로 시작
  - 예: `getUser()`, `fetchUser()`, `createSession()`, `updateProfile()`
- **이벤트 핸들러**:
  - 내부 함수: `handleXxx` (예: `handlePress`, `handleSubmit`)
  - props 콜백: `onXxx` (예: `onPress`, `onChangeText`, `onSubmit`)

---

## 6. 스타일 네이밍
### 6.1 스타일 객체/변수명
- **StyleSheet 객체**: `styles`
- **단일 스타일 변수(선택)**: `containerStyle`, `titleTextStyle` 등 의미 기반

### 6.2 스타일 키(StyleSheet 내부)
- **키 이름**: `camelCase`
  - 예: `container`, `titleText`, `primaryButton`

---

## 7. Assets(이미지/아이콘) 네이밍
- **파일명**: `kebab-case`
  - 예: `icon-back.png`, `img-empty-state.png`, `logo-app.png`
- **배율 리소스(iOS/Android)**: 플랫폼 규칙을 따르되, **기본 이름은 동일**하게 유지

---

## 8. 테스트 네이밍 (사용 시)
- **컴포넌트 테스트**: `PascalCase.test.tsx`
- **유틸 테스트**: `camelCase.test.ts`

---

## 9. 빠른 예시
- `src/shared/ui/Button/Button.tsx`
- `src/pages/sign-in/ui/SignInPage.tsx`
- `src/features/sign-in/model/useSignIn.ts`
- `src/features/sign-in/api/signInApi.ts`
- `src/entities/user/model/user.types.ts`
- `src/shared/lib/formatDate.ts`
- `src/shared/assets/icon-back.png`
- `app/(auth)/sign-in.tsx`
- `app/(tabs)/feed/[id].tsx`
