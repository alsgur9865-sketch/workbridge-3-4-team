# WorkBridge

> 의뢰인과 프리랜서를 연결하고, 프로젝트 등록부터 계약·납품·리뷰까지의 흐름을 지원하는 양면형 외주 프로젝트 플랫폼 MVP.

- **서비스 데모:** https://workbridge-3-4-team.vercel.app/
- **소스 코드:** https://github.com/alsgur9865-sketch/workbridge-3-4-team
- **프로젝트 형태:** 팀 프로젝트

## 프로젝트 개요

WorkBridge는 프로젝트를 의뢰하려는 클라이언트와 작업을 수행하려는 프리랜서를 연결합니다. 단순한 구인 게시판을 넘어 프로젝트 등록, 지원자 관리, 조건 협의, 계약, 결제 확인, 결과물 제출, 리뷰와 알림까지 이어지는 거래 흐름을 하나의 웹 애플리케이션으로 구현하는 것을 목표로 합니다.

## 주요 기능

1. **계정 및 프로필** — 회원가입·로그인, Google OAuth, 사용자 역할(CLIENT / FREELANCER) 및 프리랜서 프로필 관리
2. **프로젝트 탐색** — 프로젝트 등록·수정·삭제, 검색·카테고리·기술·예산·마감일 필터, 북마크 및 프리랜서 추천
3. **지원 및 조건 협의** — 프로젝트 지원, 지원자 상태 관리, 금액 제안 및 협의
4. **계약 및 결제 흐름** — 계약 생성과 서명 상태, Toss Payments 테스트 결제 연동 및 결제 상태 관리
5. **납품 및 정산 상태** — 결과물 제출·검토·승인, 승인 후 내부 정산 상태 갱신
6. **알림 및 리뷰** — 지원·계약·결제·납품 관련 알림, 읽음 처리, 프로젝트 종료 후 상호 리뷰
7. **AI 견적 분석** — 프로젝트 설명과 조건을 바탕으로 OpenAI API가 예상 금액 범위, 산정 요인, 가정을 구조화된 결과로 제공

## 본인 기여

팀 프로젝트에서 GitHub에 기록된 본인 커밋을 기준으로 다음 영역에 참여했습니다.

- **AI 견적 결과 전달 흐름:** 분석 결과를 새 프로젝트 등록 화면으로 전달하고 제목·설명·카테고리·예산·필요 기술을 자동 입력하는 기능 및 관련 테스트
- **알림 기능:** 알림 API와 알림 센터 UI, 읽음·안 읽음 상태 및 읽음 처리 흐름 구현
- **결제 기능:** Toss Payments 결제 준비·확인 API와 프론트엔드 결제 흐름 구현에 참여
- **정산 상태 처리:** 납품 승인 및 프로젝트 완료 조건을 확인해 내부 결제 상태를 RELEASED로 변경하는 처리와 테스트
- **안정성 개선:** AI 가격 분석 요청의 클라이언트 타임아웃을 30초로 연장

> 결제 관련 표현의 범위를 구분합니다. 저장소의 정산 기능은 납품 승인 후 WorkBridge 내부 결제 레코드 상태를 갱신하는 MVP 기능입니다. 실제 계좌 송금이나 Toss를 통한 실정산을 수행한다고 설명하지 않습니다. 결제 연동은 테스트 환경 기준입니다.

## 기술 스택

| 영역 | 기술 |
|---|---|
| Frontend | React, Vite, TypeScript, React Router, Tailwind CSS |
| 상태·데이터 관리 | TanStack Query, Zustand, Axios |
| 폼·검증 | React Hook Form, Zod |
| Backend | Node.js, Express, TypeScript |
| 인증·API | JWT, bcrypt, Google OAuth, Swagger / OpenAPI |
| Database | PostgreSQL, Prisma ORM |
| 외부 서비스 | OpenAI API, Toss Payments Sandbox, Supabase Storage |
| 배포 | Vercel, Render, Supabase |
| 테스트·품질 | Vitest, Supertest, ESLint, Prettier, TypeScript typecheck |

## 구조

- **frontend/** — React 기반 단일 페이지 애플리케이션과 사용자 기능
- **backend/** — Express REST API, 인증·비즈니스 로직·데이터 접근 계층
- **packages/shared/** — 프론트엔드와 백엔드가 공유하는 타입 및 스키마
- **docs/** — 설치 가이드, API 명세, ERD 등 프로젝트 문서

프론트엔드는 API를 통해 백엔드와 통신하며, 백엔드는 Prisma를 통해 PostgreSQL 데이터에 접근합니다. 입력 스키마 검증과 인증 미들웨어를 API 계층에 적용하고, 테스트 코드로 주요 라우트와 서비스 흐름을 검증합니다.

## 로컬 실행

요구 환경은 저장소의 package 설정 기준으로 Node.js 24 및 npm 11입니다.

1. 저장소를 복제하고 의존성을 설치합니다.
2. 제공된 환경변수 예시를 참고해 backend 환경변수를 설정합니다.
3. PostgreSQL 연결 정보를 지정하고 Prisma 마이그레이션 및 시드 작업을 실행합니다.
4. 루트에서 개발 서버를 실행합니다.

자세한 절차와 환경변수 목록은 저장소의 **docs/SETUP.md**를 확인하세요.

## 검증 명령

- `npm run typecheck` — TypeScript 타입 검사
- `npm run lint` — ESLint 검사
- `npm test` — 워크스페이스 테스트 실행
- `npm run build` — 공유 패키지·백엔드·프론트엔드 빌드

## 프로젝트에서 보여주는 역량

- React와 TypeScript 기반 프론트엔드 기능 구현
- Express REST API와 PostgreSQL 데이터 모델 연동
- JWT 인증 및 역할 기반 접근 제어
- 외부 AI·결제·파일 저장 API 연동
- 팀 개발에서의 기능 단위 구현, 테스트, 통합 및 배포 경험
