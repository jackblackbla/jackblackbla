<p align="center">
  <img src="assets/terminal.svg" width="600" alt="터미널 화면: 이건우. 회사의 반복 업무를 시스템으로 바꿉니다. 패밀리 오피스는 투자 성과 보고서가 2주에서 3시간으로, 마케팅 대행사는 시트 30개와 카톡방 100개를 시스템 하나로, 구독 서비스는 고객사 구독 매출이 월 3,800만 원까지.">
</p>

<p align="center">
  엑셀, 카톡, DM에 흩어진 업무를 직원이 매일 쓰는 시스템으로 바꾸고, 배포한 뒤에도 직접 운영합니다.
</p>

## 고객사 사례

**패밀리 오피스** (운용자산 약 300억 원), 2025년부터

```diff
- 성과 보고서 준비에 약 2주
+ 데이터 수집 자동화, 사내 MCP 서버
+ 같은 보고서 준비에 약 3시간
```

**식당 마케팅 대행사**, 2026년 9월부터

```diff
- 고객 기록이 시트 30여 개, CRM,
- 카톡방 100개, 인스타 6계정에 흩어짐
+ DM, 카톡, 견적, 입금, 통화를
+ 시스템 하나에서 관리
+ AE가 ChatGPT로 대화와 일정 조회
+ (최근 30일 중 20일 사용)
```

**투자 구독 서비스** (고객사 소유), 2024년부터

```diff
- 엑셀과 현금으로 구독 판매
+ 정기 결제, 회원 관리, 텔레그램 봇
+ 회원이 스스로 가입하고 갱신
+ 구독 매출 최고 월 3,800만 원
```

**거래소 페이백 서비스**, 2026년 9월부터

```diff
- 거래소 7곳, 수수료 자료 형식 7가지
+ 장부 하나로 모아 매일 자동 지급
+ 지급 전 잔액 확인, 보류 시 알림
```

**투자자 실시간 3D 라운지**, 같은 고객사의 후속 계약, 2026년 11월

```diff
+ 시세를 보며 예측 게임을 하는 공간
+ 검수 68개 중 64개를 3일 만에 통과
```

## 직접 운영하는 서비스: [bullga.ai](https://bullga.ai)

상장사 약 2,534곳의 재무제표와 공시를 투자자와 AI 에이전트가 함께 읽는 서비스입니다. 숫자 하나가 틀리면 서비스 전체를 믿을 수 없게 되므로, 데이터 품질을 검사 수치로 관리합니다.

```diff
- 합계가 안 맞는 재무 항목 60,545개
+ 4,268개로 줄임 (−92.9%)
- 대차가 안 맞는 재무제표 27,710건
+ 325건으로 줄임 (−98.8%)
```

AI 에이전트에 바로 연결할 수 있습니다([문서](https://github.com/jackblackbla/bullga-mcp)).

```bash
claude mcp add --transport http bullga https://mcp.bullga.ai/mcp
```

## 기술 스택

<img src="https://skillicons.dev/icons?i=py,ts,django,nextjs,react,nodejs,postgres,mysql,redis,docker,aws,cloudflare,threejs&perline=13" alt="Python, TypeScript, Django, Next.js, React, Node.js, PostgreSQL, MySQL, Redis, Docker, AWS, Cloudflare, Three.js">

그 밖에 Celery, MCP 서버, LLM 에이전트, LLM 판정 파이프라인, RAG, whisper.cpp를 씁니다.

## 선정과 특허

- 금융위원회 D-테스트베드 2026 선정 (전국 약 25팀, 공시 검증 시스템)
- 핀테크와 주식 매매 방법 특허 출원 2건

## AI 사용량

<a href="https://tokscale.ai/u/jackblackbla">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://tokscale.ai/api/embed/jackblackbla/svg?view=3d&theme=dark&compact=1&v=1779663901">
    <img src="https://tokscale.ai/api/embed/jackblackbla/svg?view=3d&theme=light&compact=1&v=1779663901" alt="Tokscale AI 사용량">
  </picture>
</a>
