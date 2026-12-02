<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Enjoy 프론트엔드 AI 작업 가이드

이 문서는 AI 도구가 Enjoy 프론트엔드에서 작업할 때 따라야 할 기본 규칙을 정의합니다.

## 1. 작업 전 확인 순서

1. 루트 `AGENTS.md`
2. `README.md`
3. 공유된 `PROJECT_CONTEXT`
4. 공유된 `PROJECT_STATUS`
5. 공유된 `DECISIONS`
6. 작업과 관련된 요구사항·API 명세
7. 실제 코드와 설정 파일

문서가 저장소에 없으면 공유된 위치를 확인합니다.
찾지 못한 내용은 추측하지 않고 확인이 필요한 항목으로 구분합니다.

문서와 코드가 다르면 차이를 확인하고, 실행 환경과 구현 상태는 실제 코드·설정 파일을 기준으로 판단합니다.

## 2. 기술 기준

- Next.js App Router
- React
- TypeScript
- Tailwind CSS
- npm
- ESLint

정확한 버전은 `package.json`, `package-lock.json`를 확인합니다.
Next.js 관련 코드를 작성하기 전에 설치된 버전의 문서를 확인합니다.

새 라이브러리나 개발 도구는 팀 합의 없이 추가하지 않습니다.
기존 프로젝트의 설정을 가져올 때는 Enjoy에 필요한 항목인지 먼저 확인합니다.

## 3. 현재 개발 단계

- 프론트 프로젝트의 기본 구성을 준비한 단계입니다.
- 공통 API 파일의 위치는 `src/lib/api.ts`입니다.
- 공통 API 코드는 현재 역할 설명만 작성되어 있습니다.
- 실제 API 요청·인증·토큰 갱신은 별도 구현 대상입니다.
- 백엔드 연결이 검증되지 않았다면 연결 완료로 보고하지 않습니다.

이 항목은 개발 진행에 맞춰 갱신합니다.

## 4. 폴더 작성 기준

기존 폴더 구조를 유지합니다.

- `src/app`: 페이지, 레이아웃, 라우팅
- `src/features`: 기능별 컴포넌트, 훅, API 호출, 타입, 보조 함수
- `src/lib`: 공통 API 클라이언트, 인증·쿠키 처리 도구, 외부 SDK 설정

특정 기능에서만 사용하는 코드는 해당 기능 폴더에 둡니다.

기능별 하위 폴더 예시:

    src/features/기능명/
    ├── components/
    ├── hooks/
    ├── services/
    ├── types/
    └── utils/

모든 폴더를 미리 만들지 않고 필요한 경우에만 추가합니다.
새 최상위 공통 폴더가 필요하면 팀원과 먼저 논의합니다.

`lib`는 공통 요청 도구를 정의하는 곳이고, 기능별 `services`는 그 도구로 실제 API를 호출하는 곳입니다.

Next.js의 Route Group은 URL에서 그룹 이름을 생략하는 기능입니다.
인증이나 접근 권한을 제한하는 기능으로 사용하지 않습니다.

## 5. 코드 작성 규칙

- 기존 컴포넌트, 훅, 타입, API 호출 방식을 먼저 확인합니다.
- 같은 역할의 코드를 중복해서 만들지 않습니다.
- 요청받은 범위 밖의 코드를 임의로 수정하지 않습니다.
- 기능 개발과 대규모 리팩터링을 한 작업에 섞지 않습니다.
- 참조 여부를 확인하지 않고 코드를 삭제하지 않습니다.
- 공통 코드 변경 전 사용 위치와 영향을 확인합니다.
- 주석에는 역할이나 구현 이유를 작성합니다.
- 사용하지 않는 코드와 디버깅 로그를 제거합니다.

### 네이밍

- 변수·함수: `camelCase`
- 컴포넌트·타입: `PascalCase`
- 컴포넌트 파일: `PascalCase.tsx`
- 커스텀 훅: `use`로 시작하는 camelCase
- 공통 상수: `UPPER_SNAKE_CASE`

`page.tsx`, `layout.tsx` 등 Next.js 지정 파일은 해당 이름을 유지합니다.

### React·TypeScript

- 함수형 컴포넌트와 화살표 함수를 기본으로 사용합니다.
- `var` 대신 `const`, `let`을 사용합니다.
- Props와 API 요청·응답 타입을 정의합니다.
- `any`와 불필요한 타입 단언을 지양합니다.
- 타입 오류를 숨기기 위해 검사 설정을 완화하지 않습니다.
- 클라이언트 상태, 이벤트, 브라우저 API가 필요한 경우에만 `"use client"`를 사용합니다.
- 복잡한 기능 로직은 페이지에서 분리합니다.
- 반복되는 상태 로직은 커스텀 훅으로 분리합니다.

## 6. 스타일과 사용성

- Tailwind CSS와 기존 공통 스타일을 사용합니다.
- 기존 색상, 글꼴, 간격 기준을 우선합니다.
- 새로운 스타일 라이브러리는 팀 합의 없이 추가하지 않습니다.
- 로딩, 빈 데이터, 오류 상태를 구분합니다.
- 모바일과 데스크톱 화면을 확인합니다.
- 입력 요소에 label을 제공합니다.
- 아이콘 버튼에는 접근 가능한 이름을 제공합니다.
- 제출 중에는 중복 요청을 방지합니다.

## 7. API 연동

- 백엔드 기본 주소는 `NEXT_PUBLIC_API_URL`에서 읽습니다.
- 공통 API 요청 도구를 사용하도록 구성합니다.
- 실제 API 명세와 응답을 확인한 뒤 타입을 정의합니다.
- 확인하지 않은 필드명, 오류 코드, 인증 방식을 추측하지 않습니다.
- 성공 응답에서 `data`를 추출하는 방식은 백엔드 계약을 확인한 뒤 적용합니다.
- 토큰 전달·갱신, 쿠키, CORS는 백엔드 담당자와 맞춥니다.
- 페어링·알고가의 인증 코드를 그대로 복사하지 않습니다.
- API 오류를 빈 배열이나 `null`로 바꿔 숨기지 않습니다.
- 프론트와 백엔드의 변경이 함께 필요하면 관련 내용을 공유합니다.

## 8. 환경변수와 보안

- 개인 설정은 `.env.local`에서 관리합니다.
- 공유 가능한 설정 예시는 `.env.example`에 작성합니다.
- 개인 환경변수 파일과 비밀값은 Git에 올리지 않습니다.
- `NEXT_PUBLIC_` 변수는 브라우저에 공개된다는 점을 전제로 사용합니다.
- DB 비밀번호, API 비밀키, 서버 전용 토큰을 공개 변수에 넣지 않습니다.
- 비밀번호, 토큰, 인증 쿠키, 개인정보를 로그·문서·PR에 작성하지 않습니다.
- 민감한 환경변수의 실제 값을 확인 목적으로 출력하지 않습니다.
- 환경변수 변경 후 개발 서버 재실행이 필요한지 확인합니다.

## 9. Git 작업

- 작업 전 현재 브랜치와 `git status`를 확인합니다.
- 사용자의 기존 변경사항을 보존합니다.
- 최신 코드를 받기 전에 로컬 변경사항과 팀의 기준 브랜치를 확인합니다.
- 브랜치·커밋·PR 형식은 README와 팀에서 확정한 규칙을 따릅니다.
- 명시적인 요청 없이 commit, push, PR 생성, merge를 수행하지 않습니다.
- 사용자 요청 없이 강제 push, 브랜치 삭제, 변경사항 초기화를 수행하지 않습니다.
- 커밋 전 변경 내용과 비밀값 포함 여부를 확인합니다.

## 10. 검증

변경 내용에 맞는 검증을 실행합니다.

- `npm run lint`
- `npm run typecheck`
- `npm run build`

화면이나 동작을 변경하면 개발 서버에서 관련 화면을 확인합니다.
API를 연동하면 실제 요청·응답과 오류 상황을 확인합니다.

- 실행하지 않은 검증을 통과했다고 기록하지 않습니다.
- 실패 원인을 숨기기 위해 검사 규칙을 끄지 않습니다.
- 더미 데이터 확인과 실제 API 연결 확인을 구분합니다.
- 기존 오류와 이번 변경으로 발생한 오류를 구분합니다.

## 11. 작업 완료 보고

작업 완료 시 다음을 간결하게 보고합니다.

- 변경한 내용과 목적
- 주요 수정 파일
- 실행한 검증과 결과
- 실패하거나 실행하지 못한 검증
- 실제 화면·API에서 확인하지 못한 사항
- 남은 작업

공유된 상태 문서가 있으면 작업 결과와 미검증 사항을 갱신합니다.
새 채팅이나 다른 작업자에게 넘길 때는 현재 상태, 관련 파일, 다음 작업을 기록합니다.

한 사람이 담당 기능의 프론트엔드와 백엔드를 함께 맡는 협업 원칙을 유지합니다.
## Enjoy 팀 컨벤션
작업 전 docs/DEVELOPMENT_CONVENTION.md를 읽고 적용한다. 기존 Next.js 자동 생성 지침은 유지한다. 이슈→develop 기준 작업 브랜치→develop PR 흐름, [TYPE] 커밋 형식을 따른다. 프론트 포트3000. Jest·Playwright는 미설치이므로 실행 가능한 테스트로 간주하지 않는다. 작업 후 실제 변경·검증·미완료를 보고한다.

## Enjoy 확정 API 계약

작업 전에 docs/COMMON_API_CONTRACT.md를 읽는다. 성공 code·오류 errorCode, fieldErrors 기본[], 필요한 details만 제공, 초기200/201/202와 빈 데이터200+null, page0·20개 고정, UTC/KST, 사람1명 승인·Squash 기준을 적용한다. 계약 확정과 구현 완료를 구분한다. Next.js 자동 생성 지침은 유지한다.
