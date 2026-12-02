<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Enjoy 팀 컨벤션
작업 전 docs/DEVELOPMENT_CONVENTION.md를 읽고 적용한다. 기존 Next.js 자동 생성 지침은 유지한다. 이슈→develop 기준 작업 브랜치→develop PR 흐름, [TYPE] 커밋 형식을 따른다. 프론트 포트3000. Jest·Playwright는 미설치이므로 실행 가능한 테스트로 간주하지 않는다. 작업 후 실제 변경·검증·미완료를 보고한다.

## Enjoy 확정 API 계약

작업 전에 docs/COMMON_API_CONTRACT.md를 읽는다. 성공 code·오류 errorCode, fieldErrors 기본[], 필요한 details만 제공, 초기200/201/202와 빈 데이터200+null, page0·20개 고정, UTC/KST, 사람1명 승인·Squash 기준을 적용한다. 계약 확정과 구현 완료를 구분한다. Next.js 자동 생성 지침은 유지한다.
