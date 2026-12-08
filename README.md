# 임이삭 — Side Projects

백엔드 개발자 · Kotlin/Spring · TypeScript · Swift · Linux 운영 자동화
아이디어를 서비스로 만들고, 직접 운영까지 하는 개인 프로젝트 모음입니다.
소스 저장소는 비공개이며, 이 저장소에는 구조·설계 결정·결과만 정리했습니다. 코드 리뷰가 필요하면 요청 시 일부를 공유합니다.

| 프로젝트 | 핵심 스택 | 규모·상태 |
|---|---|---|
| [1. 설렘판 — 스키장 운영현황](#1-설렘판--국내-스키장-운영현황-플랫폼) | Kotlin · Spring Boot 4 · Next.js 16 · Cloudflare | Kotlin 약 9,100줄 · ADR 12건 · 커밋 123 |
| [2. 청약·공공임대 자격판정](#2-청약공공임대-자격판정--공고-알림) | TypeScript · SQLite · Expo | 커밋 697 · PR 209 · 테스트 파일 88 · 매일 운영 중 |
| [3. AI 에이전트 운영 플랫폼](#3-ai-에이전트-운영-플랫폼-셀프호스팅) | Linux · systemd · Slack · OpenClaw | 에이전트 4개 · 정기 작업 10개 상시 운영 |
| [4. 홈서버 원격 부팅·접속 구성](#4-홈서버-원격-부팅접속-구성) | Bash · systemd · WireGuard/Tailscale · ufw | 단계별 스크립트 + 롤백 |
| [5. ClaudeNotify](#5-claudenotify--공개) | Swift · macOS | 공개 · DMG 배포 · 7개 언어 |

---

## 1. 설렘판 — 국내 스키장 운영현황 플랫폼
> 2026.11 ~ 진행 중 · 개인 프로젝트 · 출시 준비 중 (자체 도메인·메일 수신 구성 완료)

국내 스키장의 개장·폐장, 슬로프/리프트 주간·야간 운영, 공식 웹캠, 날씨·접근도로 상황을 **출처와 갱신 시각**과 함께 보여주는 모바일 중심 서비스.

### 아키텍처
```
[공식 출처 (검증된 곳만)]           [registry: contracts/resorts.json]
        │ HTTP (timeout · size · host rate limit · Retry-After)
        ▼
backend/collector (Kotlin)  ResortCollector.collect() → Success | Failure (예외 대신 결과 타입)
        ▼
backend/service (Spring Boot, one-shot batch)
  · last-good 상태 병합 (실패 시 이전 값 보존 + STALE 표시)
  · 집계·신선도 계산 → JSON Schema 검증 → 원자적 발행 (실패 시 이전 공개본 유지)
        ▼
v1/status.json (Cloudflare R2, 마지막 정상본)  ← 선택형 REST `serve` (동일 payload)
        ▼
web (Next.js static export, Cloudflare Pages) — 클라이언트에서 신선도 판정
```

### 구현 포인트
- **Gradle 멀티모듈** `domain`(계약 모델·port·규칙, Spring 비의존) / `collector` / `service` — 의존 방향을 한쪽으로 고정한 헥사고날 구조
- **외부 API 수집기**: 기상청 초단기실황(격자 좌표 변환·발표시각 계산), 한국도로공사·ITS 실시간 교통, 월간 호출 예산 관리
- **Polite HTTP client**: 호스트별 rate limit, Retry-After 준수, User-Agent 정책, 출처별 접근 허용 정책
- **Contract-first**: 공개 JSON 계약(JSON Schema · OpenAPI)을 먼저 정의하고 백엔드·웹·QA가 같은 fixture로 검증 (정상 fixture + 의도된 반례 거부 테스트)
- **장애 내성**: 출처 하나가 실패해도 전체 발행은 계속, 이전 정상값을 STALE로 표시. 검증에 실패한 결과는 절대 공개본을 덮지 않음
- **운영 자동화**: 매시간 실제 기상청 데이터로 미리보기 환경 갱신 — main HEAD가 바뀌면 jar를 자동 재빌드한 뒤 수집 → 계약 검사 → 교체. 서비스 문의 메일은 Cloudflare Email Routing 로그(GraphQL API)를 2시간마다 확인해 새 메일만 알림
- **설계 기록**: ADR 12건 (정적 우선 배포, 날짜·상태 매핑, 비용 상한, 광고·분석 비활성 등)
- **개발 방식**: 수집·백엔드·웹·DevOps·QA를 AI 에이전트 세션 5개로 분리하고, 게이트(G0 설계 → G1 시제품 → G2 통합 → G3~G5)마다 독립 QA 검수 후 통합. 요구사항·설계 결정·리뷰·통합은 직접 수행

**Stack**: Kotlin 2.4 · Spring Boot 4.2 · JDK 21 · Gradle 9 · Jsoup · MockK · Next.js 16 · React 19 · TypeScript · Tailwind 4 · ajv · Playwright · Docker Compose · Cloudflare Pages/R2/Email Routing

---

## 2. 청약·공공임대 자격판정 & 공고 알림
> 2026.11 ~ 진행 중 · 개인 프로젝트 · 매일 아침 자동 실행 중

내 조건(소득·자산·무주택 등)으로 서울·경기 청약·공공임대 공고의 지원 자격을 자동 판정하고, 새 공고·일정 변경을 알려주는 도구와 모바일 앱.

### 구현 포인트
- **다중 원천 수집 파이프라인**: 청약홈·LH(공공데이터포털 API), SH·GH(게시판 HTML), 임대 공고 PDF·XLSX 파싱 → 원천 간 중복 제거·정정공고 대체 관계 추적
- **규칙 엔진**: 자격 조건을 YAML 규칙 80개로 분리하고 공고일 기준으로 판정 — 정책이 바뀌면 코드가 아니라 규칙만 갱신. 연도별 소득 기준표 분리
- **수집 건강도 모니터링**: 원천별 조회 건수를 기록해 평소 대비 0건 지속·급감 시 자동 경고 (조용한 실패 방지)
- **운영**: systemd 타이머 정기 실행·정적 사이트 발행, 매일 Slack·ntfy 공고 알림, 매주 자동 품질 리포트
- **모바일 앱(Expo)**: 앱용 공개 데이터 번들을 zod 스키마로 검증, 개인 프로필·토큰은 번들에서 제외하도록 경계 설계 (테스트로 import 경계 검증)
- **GitHub flow**: 기능 브랜치 → 테스트 → 독립 리뷰 → `--no-ff` 머지 (머지된 PR 209건, 약 3주)
- **규모**: 서버 TypeScript 약 16,700줄 · 모바일 약 15,700줄 · 테스트 파일 88개

**Stack**: Node 24 · TypeScript · SQLite(Drizzle) · zod · YAML · vitest · React Native(Expo 58) · systemd

---

## 3. AI 에이전트 운영 플랫폼 (셀프호스팅)
> 2026.10 ~ 운영 중 · 개인 Ubuntu 서버

오픈소스 에이전트 게이트웨이(OpenClaw)를 개인 서버에 직접 구축해, 프로젝트별 AI 에이전트를 Slack 채널에 붙여 **24시간 돌아가는 개인 개발·운영 조직**처럼 쓰고 있습니다.

### 구성
```
Slack (프로젝트·역할별 채널)
   │  Socket Mode
   ▼
Gateway (Ubuntu, systemd user service)
   ├─ agent: main          개인 비서 · 정기 리포트
   ├─ agent: ski-status    설렘판 — lead / collector / backend / web / devops / qa 채널
   ├─ agent: realestate    청약 — 설계 / 리뷰 / QA / 일일 알림 채널
   └─ agent: remote-boot   서버 원격 부팅·장애 진단
        │
        ├─ 에이전트별 격리 워크스페이스 (지침·메모리·스크립트, git 관리)
        ├─ 스케줄러: 정기 작업 10개 (cron / every / one-shot)
        └─ 헤드리스·헤드풀 브라우저 (Xvfb + Chrome, systemd 유닛)
```

### 구현 포인트
- **에이전트 분리 설계**: 프로젝트마다 워크스페이스·지침·기억을 분리하고, 채널 단위로 역할(수집·백엔드·웹·QA 등)을 나눠 작업 충돌을 방지
- **정기 작업 운영**: 설렘판 날씨 미리보기(매시간), 문의 메일 감시(2시간), 청약 공고 알림(매일), 품질 리포트(매주), 진행 점검(게이트 일정), 인증 실패 감시(10분) — 실패 시에만 알림, 정상일 때는 조용히
- **신뢰성**: 게이트웨이 재시작에도 살아남도록 브라우저·디스플레이를 systemd transient 유닛으로 분리, 설정 변경 전 자동 백업·last-good 보관
- **보안 경계**: 시크릿은 환경 파일·보호 저장소로 분리하고 스크립트가 키 값을 출력하지 않도록 작성, 외부 노출 없이 Tailscale 사설망에서만 원격 접속
- **사람의 승인 지점 명시**: 외부 발송·배포·push 등 되돌리기 어려운 작업은 에이전트가 승인 요청 후 진행하도록 운영 규칙화

**Stack**: Ubuntu · systemd · Node 24 · Slack API · Tailscale · Xvfb/Chrome CDP · Bash · jq

---

## 4. 홈서버 원격 부팅·접속 구성
> 2026.11 · 개인 프로젝트

외부에서 집 PC를 켜고(Wake-on-LAN) 안전하게 접속하기 위한 설정을 **단계별 스크립트 + 롤백** 형태로 정리.

- **단계별 적용 스크립트**: SSH 설치·WOL 활성화·GRUB 기본 부팅 설정·방화벽(ufw) LAN 허용 → SSH 비밀번호 인증 비활성화 + VPN 대역만 허용
- **잠김 방지 가드**: authorized_keys에 키가 없으면 하드닝을 중단, 모든 단계는 실행 전 설정을 타임스탬프 백업하고 전용 롤백 스크립트 제공
- **종료 시 검은 화면 장애 진단**: GRUB `quiet splash` 제거 + `systemd-shutdown` 훅으로 마지막 단계 커널 로그 레벨·장치별 종료 메시지(initcall_debug)를 남겨 멈춘 지점 추적
- **네트워크**: 공유기 DHCP 고정·WOL·DDNS·WireGuard 체크리스트, SSH 포트포워딩 금지 원칙 → 최종적으로 Tailscale 사설망으로 단순화

**Stack**: Bash (`set -euo pipefail`) · systemd · GRUB · ufw · OpenSSH · WireGuard/Tailscale

---

## 5. ClaudeNotify — 공개
https://github.com/isaac9711/claude-notify

Claude Code 작업 완료·입력 대기 시 macOS 알림을 띄우고, 클릭하면 해당 터미널/에디터의 **정확한 창·탭**으로 이동하는 메뉴바 앱.

- iTerm · VS Code · Cursor · Terminal 창·탭 단위 포커스 이동 (SkyLight API)
- 훅 자동 설치 마법사, Sparkle 자동 업데이트, 7개 언어, DMG 배포

**Stack**: Swift · UNUserNotificationCenter · SkyLight · Sparkle

---

## 공통으로 지키는 원칙
- **계약 먼저**: 데이터 형식(JSON Schema·zod)을 먼저 고정하고 모든 구성요소가 같은 fixture로 검증
- **조용한 실패 금지**: 수집 0건·급감, 검증 실패, 인증 만료를 자동 감지해 알림
- **마지막 정상본 유지**: 실패한 결과가 공개본을 덮지 않도록 원자적 발행
- **되돌릴 수 있게**: 시스템 설정은 백업·롤백 스크립트와 함께, 설계 결정은 ADR로 기록
- **AI 협업의 경계**: 구현은 AI 에이전트와 함께, 요구사항·설계 결정·리뷰·통합 판단은 직접

Contact: GitHub [@isaac9711](https://github.com/isaac9711) · isaac9711@naver.com
