# K-FinCheck

> 종목 화면 하나에 실시간 시세와 공시·실적을 모으고, 조회한 자료로만 출처와 함께 답하는 AI 대화 서비스

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka">
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB">
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API">
</p>

- 진행 기간: 2026.10 – 2026.11
- 참여 인원: 4명

## 문제와 목적

시세, 재무, 공시를 확인하려면 여러 서비스를 오가야 하고, 긴 사업보고서는 초보 투자자에게 부담이 됩니다. 이 프로젝트는 한국투자증권(KIS) 실시간 체결과 OpenDART 공시·실적, 정부 공식 정책 자료를 종목 화면 하나에 모으고, 질문하면 조회한 자료를 근거로 출처와 함께 답하는 것을 목표로 했습니다.

## 시스템 구조

<p align="center">
  <img src="docs/images/system-architecture.png" alt="K-FinCheck 시스템 구조" width="100%">
</p>

<table align="center">
  <thead>
    <tr><th width="160">구성 요소</th><th width="500">역할</th><th width="540">기술</th></tr>
  </thead>
  <tbody>
    <tr><td>사용자 화면</td><td>시세·차트, 종목 정보, 정책 동향, AI 대화</td><td>Next.js, React, WebSocket</td></tr>
    <tr><td>서비스 서버</td><td>시세 수신·전달, 조회 API, 회원·대화 관리</td><td>Java 21, Spring Boot, MyBatis</td></tr>
    <tr><td>메시지·DB</td><td>실시간 시세 전달과 데이터 저장</td><td>Apache Kafka, MariaDB</td></tr>
    <tr><td>AI 서버</td><td>질문 해석, 자료 기반 답변, 정책 관련도 판정</td><td>Python, FastAPI, OpenAI API</td></tr>
    <tr><td>외부 자료</td><td>시세, 공시·재무, 산업·정책 자료</td><td>KIS Open API, OpenDART, 산업통상부, 정책브리핑</td></tr>
  </tbody>
</table>

## 핵심 기능

**실시간 시세·차트**
- KIS 실시간 체결로 현재가를 갱신하고, 캔들·이동평균·거래량 차트를 표시합니다.
- 체결은 Kafka로 전달하고, 확정된 시세를 WebSocket으로 화면에 보냅니다.

**AI 대화**
- 종목 옆 패널에서 질문하면 시세·공시·실적 자료 중 필요한 것을 조회해 답합니다.
- 실적은 표로 정리하고 OpenDART 출처를 함께 표시합니다.

**증권사 목표주가**
- 최근 3개월 증권사별 목표주가 의견과 평균·최고·최저를 보여 줍니다.

**공시·정책 동향**
- 산업·정책 동향과 최신 기사를 종목과의 관련도, 출처와 함께 보여 줍니다.

## 화면

<table align="center">
  <thead>
    <tr><th width="1200">시세·차트와 AI 대화</th></tr>
  </thead>
  <tbody>
    <tr><td align="center"><img src="docs/images/screen-chart-ai.png" alt="시세 차트와 AI 대화 화면" width="100%"></td></tr>
  </tbody>
</table>

<table align="center">
  <thead>
    <tr><th width="600">증권사 목표주가</th><th width="600">공시·정책 동향</th></tr>
  </thead>
  <tbody>
    <tr><td align="center"><img src="docs/images/screen-target-price.png" alt="증권사 목표주가 화면" width="100%"></td><td align="center"><img src="docs/images/screen-policy.png" alt="공시·정책 동향 화면" width="100%"></td></tr>
  </tbody>
</table>

## 검증 결과

자동 회귀 테스트와 실제 API 시나리오로 시세, 데이터 정확성, AI 답변을 검증했습니다(팀 결과보고서 기준, 211건 중 205건 통과).

<table align="center">
  <thead>
    <tr><th width="300">구분</th><th width="150">통과</th><th width="150">실패</th><th width="150">오류</th><th width="150">차단</th><th width="150">검토</th><th width="150">전체</th></tr>
  </thead>
  <tbody>
    <tr><td>Java 회귀</td><td align="center">55</td><td align="center">0</td><td align="center">4</td><td align="center">0</td><td align="center">0</td><td align="center">59</td></tr>
    <tr><td>AI 회귀</td><td align="center">107</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">107</td></tr>
    <tr><td>금융 원천 대조</td><td align="center">32</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">32</td></tr>
    <tr><td>실제 AI 요청</td><td align="center">8</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">1</td><td align="center">9</td></tr>
    <tr><td>화면 재접속</td><td align="center">2</td><td align="center">0</td><td align="center">0</td><td align="center">1</td><td align="center">0</td><td align="center">3</td></tr>
    <tr><td>Outbox 재발행</td><td align="center">1</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">0</td><td align="center">1</td></tr>
    <tr><td><b>전체</b></td><td align="center"><b>205</b></td><td align="center">0</td><td align="center">4</td><td align="center">1</td><td align="center">1</td><td align="center"><b>211</b></td></tr>
  </tbody>
</table>

- 금융 원천 대조: 8개 종목 × 4개 영역, 세부 값 167개가 원천 자료와 일치했습니다.
- 오류 4건은 테스트 환경 초기화 문제(실적 DB 2건, Kafka 2건), 차단 1건은 장외 시간, 검토 1건은 AI 답변 근거의 사람 검토입니다.

## 실행 방법

### 요구 환경

- Java 21, Maven
- Node.js
- Python 3
- MariaDB
- KIS Open API, OpenDART, OpenAI API 키

### 설정

실제 키와 비밀번호는 Git에 포함하지 않습니다. 아래 예시 파일을 복사해 본인 값을 넣습니다.

- `backend/src/main/resources/application-local.example.yml` → `application-local.yml`
- `ai_server/.env.example` → `.env`

DB 구조는 `database/schema.sql`과 `database/migrations/`에 있습니다.

### 실행

```powershell
# 서비스 서버(개발용 내장 Kafka 포함)
.\start-realtime.ps1

# AI 서버
cd ai_server
pip install -r requirements.txt
.\start-ai.ps1

# 사용자 화면
cd stock_dashboard
npm ci
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 엽니다. Docker Kafka를 쓰는 방법은 [실시간 시세 실행 가이드](docs/실시간_시세_실행_가이드.md)에 있습니다.

### 테스트

서비스 서버 테스트 일부는 실제 MariaDB를 사용합니다. 개발용 DB와 섞이지 않도록 테스트용 DB를 따로 만들고 `DB_URL`·`DB_USERNAME`·`DB_PASSWORD`로 지정하세요. `KisApiClientIntegrationTest`는 실제 KIS 서버를 호출하므로 키가 있을 때만 실행합니다.

```powershell
# 서비스 서버
cd backend
mvn test '-Dtest=!KisApiClientIntegrationTest'

# AI 서버
cd ai_server
python -m unittest discover -s tests

# 사용자 화면
cd stock_dashboard
node --test tests/*.test.mjs
```

## 제한 사항과 출처

- 시세·공시·정책 자료는 각 제공처의 이용 조건을 따르며, 화면에는 출처를 함께 표시합니다.
- 투자 판단이나 금융 자문을 제공하지 않으며 수익을 보장하지 않습니다.
- 장시간 부하는 검증하지 않았습니다.
- 휴장일은 2026·2027년 날짜 목록으로 판정하고 단위 테스트로 확인합니다. 다음 해 목록은 거래소 공지를 보고 추가해야 하며, 새해 첫 거래일처럼 개장이 10시로 늦춰지는 날은 구분하지 않습니다.
- `docs/screens/`의 화면설계서는 이전 버전이며, 현재 화면과 다를 수 있습니다.
- 개발 과정과 설계 판단은 [개발 진행 및 수정 기록](docs/개발_진행_및_수정_기록.md)에 정리했습니다.
