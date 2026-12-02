# 2026.09.09 - Next.js 2주차

## 프로젝트 생성

Next.js 프로젝트는 직접 필요한 파일과 패키지를 구성할 수도 있지만, 보통 `create-next-app`을 이용하면 편리하게 생성할 수 있다.

```bash
pnpm create next-app@latest
```

자동 생성 방식을 사용하면 TypeScript, ESLint, App Router, Tailwind CSS, import alias 등의 설정을 프로젝트 생성 과정에서 선택할 수 있다.

## 기본 실행 명령어

`package.json`에 등록된 스크립트를 이용해 프로젝트를 실행하거나 빌드할 수 있다.

```bash
pnpm dev      # 개발 서버 실행
pnpm build    # 배포용 빌드
pnpm start    # 빌드된 프로젝트 실행
```

개발 서버를 실행한 뒤 브라우저에서 `localhost:3000`으로 접속하면 결과를 확인할 수 있다.

## 프로젝트 구조

Next.js의 App Router는 폴더와 파일 구조를 기준으로 URL 경로를 구성한다.

* `app/page.tsx` : 기본 페이지
* `app/layout.tsx` : 공통 레이아웃
* `public/` : 이미지 등의 정적 파일
* `package.json` : 패키지와 실행 스크립트 관리
* `tsconfig.json` : TypeScript 설정
* `eslint.config.mjs` : ESLint 설정

## 동적 라우팅

폴더 이름에 대괄호를 사용하면 URL의 일부를 동적으로 처리할 수 있다.

```text
[slug]       → 하나의 경로 처리
[...slug]    → 여러 단계의 하위 경로 처리
[[...slug]]  → 기본 경로를 포함한 여러 하위 경로 처리
```

예를 들어 `app/posts/[slug]/page.tsx`가 있다면 `/posts/1`, `/posts/react`처럼 값이 달라지는 주소를 하나의 페이지에서 처리할 수 있다.

## 기타 정리

`dependencies`에는 실제 프로그램 실행에 필요한 패키지를, `devDependencies`에는 TypeScript나 ESLint처럼 개발 과정에서 필요한 패키지를 주로 등록한다.

또한 최신 프로젝트에서는 import 경로를 간단하게 작성하기 위해 `tsconfig.json`의 `paths`를 이용해 `@/*`와 같은 별칭을 설정할 수 있다.


---


# 3주차 Next.js

## Folder & File Conventions

- `(folder)` : URL에 영향 없이 파일 정리
- `_folder` : 라우팅에서 제외되는 비공개 폴더
- `page.js` : 실제 페이지로 접근하기 위해 필요

---

## Routing

- `@folder` : 여러 UI를 동시에 보여주는 슬롯
- **Intercepting Route** : 현재 화면에서 다른 경로를 모달처럼 표시

---

## 주요 파일

- `layout.js` : 공통 레이아웃
- `template.js` : 이동 시 새로 생성
- `loading.js` : 로딩 화면
- `error.js` : 에러 화면
- `not-found.js` : 404 화면

---

## Open Graph

SNS에 링크를 공유할 때  
제목, 이미지 등의 **미리보기**를 보여주는 프로토콜.

---

# 4주차 Next.js

- `Link` 컴포넌트의 `href`를 사용하여 페이지 이동
- 폴더 구조를 이용해 중첩된 라우트 구성 가능
- `[slug]`를 이용하여 게시글 같은 동적 라우팅 구현
- `params`를 통해 동적 URL의 값을 가져올 수 있음
- `searchParams`를 사용하여 검색, 필터 등의 URL 값 처리


-----------

# 5주차 Next.js

- React와 Next.js의 라우팅 방식 차이 학습
- `App Router`를 이용한 파일 기반 라우팅 구조 이해
- `Server Rendering`과 `Prefetching`을 통한 페이지 로딩 최적화
- `Streaming`으로 준비된 콘텐츠부터 빠르게 표시
- `<Link>`와 `loading.tsx`를 활용한 자연스러운 페이지 전환

-----------

# 6주차 Next.js

- `async` : 비동기 데이터 처리 및 API 연동에 사용
- `generateStaticParams` : 동적 페이지를 빌드 시 미리 생성
- `loading.tsx` : 페이지 이동 중 로딩 화면 표시
- `useLinkStatus` : 페이지 이동 중 로딩 상태 확인
- `prefetch={false}` : 불필요한 프리페칭 방지
- `Hydration` : 서버 HTML에 JavaScript를 연결해 상호작용 가능

-----------

# 7주차 Next.js

- `Server Component` : 서버에서 데이터 처리 및 보안 정보 관리
- `Client Component` : 상태 관리, 이벤트 처리 및 브라우저 기능 사용
- `Optimistic Update` : 서버 응답 전에 UI를 먼저 변경하고 오류 시 복구
- `RSC Payload` : 서버 컴포넌트의 렌더링 결과를 클라이언트에 전달
- `Hydration` : 정적 HTML에 JavaScript를 연결해 상호작용 가능하게 처리
- `"use client"` : 클라이언트 컴포넌트의 경계를 지정하는 지시문

---

# 9주차 Next.js

- `Server Component`에서 `Client Component`로 props를 이용해 데이터 전달 가능
- `getPost` : 게시글 ID를 이용해 데이터 조회
- `params` : 동적 URL에서 게시글 ID를 가져오는 역할
- `await` : 비동기 데이터를 처리하고 게시글 정보 불러오기
- `<LikeButton likes={post.likes} />` : 좋아요 수를 클라이언트 컴포넌트에 전달
- `"use client"` : 클라이언트 컴포넌트를 지정하여 상태 관리 및 이벤트 처리 가능

---

# 10주차 Next.js

- `Interleaving` : Server Component와 Client Component를 섞어서 사용하는 패턴
- `Server Component` : 서버에서 데이터를 가져오고 렌더링한 UI를 전달
- `Client Component` : state를 이용해 모달 표시 및 사용자 이벤트 처리
- `children` : Client Component 내부에 Server Component를 중첩하여 전달
- `RSC Payload` : 서버에서 렌더링된 컴포넌트 정보와 렌더링 위치에 대한 참조 포함

---

# 11주차 Next.js

- `Context Provider` : 하위 컴포넌트에 상태와 함수를 공유하는 기능
- `createContext` : 컴포넌트 간 데이터를 공유하기 위한 Context 객체 생성
- `ThemeContext.Provider` : 현재 theme 상태와 toggleTheme 함수를 하위 컴포넌트에 전달
- `toggleTheme` : 삼항 연산자를 이용해 라이트 모드와 다크 모드 전환
- `useContext` : Context에서 theme과 toggleTheme을 가져와 사용
- `data-theme` : CSS 속성 선택자를 이용해 테마별 배경색과 글자색 적용

---

# 12주차 Next.js

- `Context Provider` : 하위 컴포넌트에 상태와 함수를 공유하는 기능
- `createContext` : 컴포넌트 간 데이터를 공유하기 위한 Context 객체 생성
- `ThemeContext.Provider` : 현재 theme 상태와 toggleTheme 함수를 하위 컴포넌트에 전달
- `toggleTheme` : 삼항 연산자를 이용해 라이트 모드와 다크 모드 전환
- `useContext` : Context에서 theme과 toggleTheme을 가져와 사용
- `data-theme` : CSS 속성 선택자를 이용해 테마별 배경색과 글자색 적용

---

# 13주차 Next.js

- `fetch()` : HTTP 요청을 보내는 함수로 기본적으로 GET 방식 사용
- `Promise` : 비동기 작업의 결과를 처리하며 resolve와 reject를 통해 성공 및 실패 처리
- `resolve`, `reject` : Promise 내부에서 자동으로 전달되는 성공 및 실패 처리 함수
- `.then()` : Promise가 성공적으로 처리되면 콜백 함수를 실행
- `res.ok`, `res.status` : HTTP 응답의 성공 여부와 상태 코드 확인
- `res.json()` : 응답 본문을 JSON으로 파싱하여 JavaScript 데이터로 변환
- `예외 처리` : HTTP 404, 500 오류 및 JSON 파싱 오류는 별도로 처리해야 함

---

# 14주차 Next.js

- `Streaming` : 데이터가 준비된 부분부터 순차적으로 화면에 표시하는 방식
- `loading.tsx` : 데이터 로딩 중 표시할 UI를 구성하며 page.tsx와 같은 디렉토리에 생성
- `Suspense` : 컴포넌트 단위로 로딩 화면을 설정하고 세분화된 스트리밍 구현
- `next/font/google` : Google Fonts를 가져와 프로젝트에 적용
- `snake_case` : 여러 단어로 구성된 Google Fonts 이름을 언더바로 연결하여 사용
- `Deploying` : Node.js 서버, Docker 컨테이너, 정적 내보내기 등을 이용한 배포
- `build`, `start` : package.json의 스크립트를 이용해 배포용 프로젝트를 빌드하고 실행

---
