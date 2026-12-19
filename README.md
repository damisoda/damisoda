<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
    <img width="100%" alt="Daeheum Cho, Applied AI Engineer. Making AI Beneficial. Define, Select, Build, Verify." src="assets/hero-light.png">
  </picture>
</p>

**AI와 소프트웨어를 통해 실제 문제를 해결하는 엔지니어입니다.**

미국문화를 공부하며 AI 개발을 시작했습니다. 업무 자동화 도구를 만들고 대규모 데이터를 분석했으며, 모델 학습부터 AI 제품 출시와 운영까지 경험했습니다. 문제에 맞는 기술을 선택하고 기준선과 실제 동작으로 효과를 검증합니다.

<p>
  <a href="https://damisoda.github.io/portfolio.pdf"><img width="78" height="28" src="assets/link-portfolio.svg" alt="Portfolio (PDF)"></a>
  <a href="https://damisoda.github.io/resume.pdf"><img width="72" height="28" src="assets/link-resume.svg" alt="Resume (PDF)"></a>
  <a href="mailto:jodaeheum800@gmail.com"><img width="74" height="28" src="assets/link-contact.svg" alt="Contact by email"></a>
</p>

## Experience

**샤이닝라이언 (LearnCraft)**<br>
<sub>AI Development Intern — Mar–Apr 2026</sub>

강의 녹음 기반 학습 서비스에서 AI 문항 생성과 평가 파이프라인을 개발했습니다.

- 난이도별 출제를 설계하고, JSON 파싱이나 Pydantic 검증에 실패하면 오류 정보를 반영해 한 번 재시도하도록 구현했습니다.
- Python과 SQL 답안을 Judge0로 실행하고 기대 출력과 비교해 채점했습니다.

`LLM` `Pydantic` `Judge0`

[Repository](https://github.com/LearnCraftOrg/LearnCraft) / [출제 및 교정 PR](https://github.com/LearnCraftOrg/LearnCraft/pull/3) / [실행 채점 PR](https://github.com/LearnCraftOrg/LearnCraft/pull/10)

## Engineering

**Agentic Engineering**<br>
Claude Code 스킬과 작업 규칙으로 Jira 확인, PR 작성, 배포와 인수인계를 표준화했습니다. 에이전트 실험의 실패 사례를 분석해 작업 지시를 보완하고, 보고된 조건과 실제 실행 환경을 대조하는 점검을 추가했습니다.

**Applied AI & Systems**<br>
사진의 장소 인식에는 모델 학습을, 수색 확률과 예산 계산에는 결정론적 코드를 사용했습니다. 문제에 맞게 선택한 기술을 데이터 파이프라인과 서비스로 연결했습니다.

**Evaluation & Reliability**<br>
기준선과 골든셋으로 결과를 비교합니다. 커리어 저금통에서는 자동 분류에 오답이 생기면 CI가 실패하도록 테스트를 연결했습니다.

`Claude Code` `Agent Skills` `GitHub Actions` `Jira`

## Recognition (2026)

**우수상** — 하나 청년 금융인재 양성 프로젝트<br>
**1위** — 서강대학교 INSIGHT 1차 인사이콘<br>
**1차 결선 진출** — 인공지능 루키대회 국내 AI 트랙

## Selected Projects

<table width="100%">
<tbody>
<tr>
<td width="50%" valign="top">
<sub>01 / AI PRODUCT &amp; ML</sub>
<h3>올해 우리는 — Our-year</h3>
<p><sub>INSIGHT 4인 팀장 (App Store 출시)</sub></p>
<p>친구와 함께한 순간을 찾아 정리하는 연말 회고 iOS 앱입니다.</p>
<p>캡처 OCR 잡음을 분석하고, 장소 인식용 학습 데이터 구축, MegaLoc LoRA 학습, CPU 워커 통합을 맡았습니다.</p>
<p><strong>29.1% → 56.0%</strong><br><sub>미학습 ETH3D 120–180° 구간의 동일 장소 판정 정답률 (기본 모델 대비).</sub></p>
<p><code>PyTorch</code> <code>FastAPI</code></p>
<p><a href="https://github.com/Rewind-Us/Our-year"><img width="54" height="28" src="assets/link-repo.svg" alt="올해 우리는 — Our-year repository"></a> <a href="https://apps.apple.com/kr/app/id6845486393"><img width="85" height="28" src="assets/link-app-store.svg" alt="Our-year on the App Store"></a></p>
</td>
<td width="50%" valign="top">
<sub>02 / AGENTS &amp; AX</sub>
<h3>DQA — Design QA Agent</h3>
<p><sub>개인 프로젝트 (Alpha)</sub></p>
<p>AI가 만든 화면의 디자인과 동작을 브라우저에서 검수하는 도구입니다.</p>
<p>검사와 판정은 코드에, 수정안 생성은 모델에 맡겼습니다. 격리 사본 재검증과 MCP 연동을 구현했습니다.</p>
<p><strong>15건 → 31건 해결</strong><br><sub>돌아오길 7개 화면의 결함 44건, 로컬 Qwen3.5 4B로 도구 버전 1회 비교. 실행 시간 207분 → 81분, 회귀 0건.</sub></p>
<p><code>Playwright</code> <code>MCP</code></p>
<p><a href="https://github.com/damisoda/design-qa-agent"><img width="54" height="28" src="assets/link-repo.svg" alt="DQA — Design QA Agent repository"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>03 / APPLIED AI SYSTEMS</sub>
<h3>돌아오길</h3>
<p><sub>6인 팀의 개발 팀장</sub></p>
<p>보호자 정보와 시민 제보로 실종 치매 어르신의 수색을 돕는 서비스입니다.</p>
<p>해석 모델을 학습해 서빙하고, 보행 시뮬레이션과 확률 계산은 코드로 분리했습니다. 알림 정책 비교와 평가기 개선을 맡았습니다.</p>
<p><strong>포함률 52.78% → 63.00%</strong><br><sub>면적 6.19㎢ → 5.77㎢ (합성 인물 39명, 설정별 2,808판정).</sub></p>
<p><code>K-EXAONE</code> <code>vLLM</code></p>
<p><a href="https://github.com/Donghaeng-AI-ROOKIE/Come-back-home"><img width="54" height="28" src="assets/link-repo.svg" alt="돌아오길 repository"></a></p>
</td>
<td width="50%" valign="top">
<sub>04 / AI AUTOMATION</sub>
<h3>커리어 저금통</h3>
<p><sub>4인 팀에서 개발 담당 1인 (금융 서비스 데모)</sub></p>
<p>수입이 불규칙한 긱워커의 입금 배분을 돕는 생활금융 데모입니다.</p>
<p>규칙과 로컬 LLM으로 거래를 분류하고, 금액 계산을 분리했습니다. 원장에는 승인한 제안만 반영하도록 구현했습니다.</p>
<p><strong>자동 분류 비율 68% → 88%</strong><br><sub>골든셋 50건, 자동 결정 오답 0건, 사용자 확인 6건.</sub></p>
<p><code>EXAONE</code> <code>SQLite</code></p>
<p><a href="https://github.com/Geek-Sogang/Career-Piggybank"><img width="54" height="28" src="assets/link-repo.svg" alt="커리어 저금통 repository"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>05 / DATA ENGINEERING</sub>
<h3>Dev-Hive</h3>
<p><sub>INSIGHT 4인 팀 리드</sub></p>
<p>여러 플랫폼의 AI 학습 콘텐츠를 주제와 선행관계로 묶어 학습 순서를 추천합니다.</p>
<p>2패스 편입 구조를 설계하고 노드별 동적 임계값을 직접 구현했습니다.</p>
<p><strong>첫 단계 미편입 717건 → 534건</strong><br><sub>콘텐츠 902건을 발행일 순으로 넣은 오프라인 실험.</sub></p>
<p><code>pgvector</code> <code>GraphRAG</code></p>
<p><a href="https://github.com/damisoda/Dev-Hive"><img width="54" height="28" src="assets/link-repo.svg" alt="Dev-Hive repository"></a></p>
</td>
<td width="50%" valign="top">
<sub>06 / BUSINESS ANALYTICS</sub>
<h3>InsightStay</h3>
<p><sub>INSIGHT 팀 프로젝트 (1차 인사이콘 1위)</sub></p>
<p>숙박 플랫폼의 수익 개선 전략을 도출하는 분석 프로젝트입니다.</p>
<p>전처리와 상대가격 지표 설계, KMeans 군집화를 맡았습니다. 유형별 운영 전략은 팀과 함께 제안했습니다.</p>
<p><strong>숙소 약 59만 건 분석</strong><br><sub>숙소 5개 유형을 도출해 유형별 개선안을 제안했습니다.</sub></p>
<p><code>Python</code> <code>pandas</code></p>
</td>
</tr>
</tbody>
</table>

## Additional Work

- **[Paper-Digest](https://github.com/damisoda/Paper-Digest)** — 논문 수집과 로컬 LLM 요약을 자동화하고, 요약 속 수치를 원문과 대조해 확인되지 않은 값에 경고를 표시.
- **[LOVELOP](https://github.com/khai-likelion/agent-sim)** — 생성형 에이전트 160명으로 망원동 매장 721곳의 전략 적용 전후 방문 패턴을 비교한 팀 시뮬레이션.
- **[Paw Patrol Network](https://github.com/koreamax/TECH4GOOD_OH)** — 보도 파손 탐지 해커톤 데모에서 산책 영상에 탐지 결과를 표시하고 알림과 신고 흐름을 구현.
- **[갓생스코어 데모](https://github.com/Geek-Sogang/godscore-demo)** — 긱워커 대안신용평가 프로토타입의 점수 산출 로직과 FastAPI 백엔드 연동을 구현.
- **[ToTTo Table-to-Text Generation](https://github.com/damisoda/ToTTo-project)** — 행과 열의 관계를 반영한 T5 입력 임베딩과 TAPEX용 표 직렬화 실험.

## Education & Activities

- **서강대학교** — 미국문화 전공 / 인공지능 연계전공<br>
  <sub>2022.03–2028.02 (졸업 예정)</sub>
- **서강대학교 INSIGHT 15기 교육팀**<br>
  <sub>2026.03–현재</sub>
- **멋쟁이사자처럼 AI NLP 3기**<br>
  <sub>2025.12–2026.02</sub>
- **하나 청년 금융인재 양성 프로젝트**<br>
  <sub>2026.05–2026.07</sub>
- **업스테이지 MABC** 참가<br>
  <sub>2026</sub>
