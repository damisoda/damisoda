<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
    <img width="100%" alt="Applied AI Engineer · Daeheum Cho. · Making AI Beneficial. · Define, Select, Build, Verify." src="assets/hero-light.png">
  </picture>
</p>

**AI와 소프트웨어를 통해 실제 문제를 해결하는 엔지니어입니다.**

미국문화를 공부하며 AI 개발을 시작했습니다. 업무 자동화 도구를 만들고 대규모 데이터를 분석했으며, 모델 학습부터 AI 제품 출시·운영까지 경험했습니다. 문제에 맞는 기술을 선택하고 기준선과 실제 동작으로 효과를 검증합니다.

서강대학교 · 미국문화 / 인공지능 연계전공

<p>
  <a href="https://damisoda.github.io/portfolio.pdf"><img width="78" height="28" src="assets/link-portfolio.svg" alt="Portfolio (PDF)"></a>
  <a href="https://damisoda.github.io/resume.pdf"><img width="72" height="28" src="assets/link-resume.svg" alt="Resume (PDF)"></a>
  <a href="mailto:jodaeheum800@gmail.com"><img width="74" height="28" src="assets/link-contact.svg" alt="Contact by email"></a>
</p>

## Experience

**샤이닝라이언 · LearnCraft**<br>
AI Development Intern · 2026.03.09–2026.04.03

멋쟁이사자처럼 로켓단 인턴십 19기로 강의 녹음 기반 학습 서비스에 참여했습니다. 난이도별 퀴즈 출제를 설계하고, JSON 및 Pydantic 검증에 실패한 응답은 오류 정보를 넣어 한 번 교정하도록 했습니다. Python·SQL 답안은 Judge0 실행 결과와 기대 출력을 비교해 채점했습니다.

[LearnCraft](https://github.com/LearnCraftOrg/LearnCraft) · [출제·교정 PR](https://github.com/LearnCraftOrg/LearnCraft/pull/3) · [실행 채점 PR](https://github.com/LearnCraftOrg/LearnCraft/pull/10)

## Engineering Approach

- **Problem Definition** — Our-year에서 팀원들의 실제 캡처를 대조해 OCR 결과 중 어떤 텍스트가 정리를 방해하는지 먼저 확인했습니다.
- **Technology Selection** — 커리어 저금통은 거래의 맥락을 해석하는 데 로컬 모델을 쓰고, 금액 계산은 코드로 처리했습니다.
- **Evaluation & Validation** — 돌아오길에서 상수 기준선도 만점인 평가를 정정하고, 커리어 저금통은 자동 결정 오답이 생기면 CI가 실패하도록 했습니다.
- **Delivery & Automation** — Our-year에서 분석 작업을 워커로 분리하고 App Store 출시와 업데이트를 진행했습니다. 협업에서는 Jira·PR과 인수인계 스킬로 작업 흐름을 정리했습니다.

## Awards & Activities

- **수상** · 하나 청년 금융인재 양성 프로젝트 우수상 / 서강대 INSIGHT 1차 인사이콘 1위 (2026)
- **결선 진출** · 인공지능 루키대회 국내 AI 트랙 1차 결선 (2026)
- **활동** · 서강대 INSIGHT 15기 교육팀에서 군집화 강의, LLM 스터디 개최, 심화 세션 팀장 / 업스테이지 MABC 2026 참가

## Selected Projects

<table width="100%">
<tbody>
<tr>
<td width="50%" valign="top">
<p><sub>01 / AI PRODUCT &amp; MACHINE LEARNING</sub></p>
<h3>올해 우리는 — Our-year</h3>
<p><sub>INSIGHT 4인 팀장 · App Store 출시</sub></p>
<p>친구와 흩어진 사진을 연결하고, 저장한 캡처를 다시 활용하는 iOS 앱입니다.</p>
<p>OCR 잡음을 분석하고 데이터 구축·MegaLoc LoRA 학습·CPU 분석 워커 통합을 맡았습니다.</p>
<p><strong>29.1% → 56.0%</strong> · 미학습 ETH3D 120–180° 구간의 동일 장소 판정 정답률 (기본 모델 대비).</p>
<p><code>PyTorch</code> <code>MegaLoc</code> <code>FastAPI</code> <code>Expo</code></p>
<p><a href="https://github.com/Rewind-Us/Our-year"><img width="54" height="28" src="assets/link-repo.svg" alt="올해 우리는 — Our-year repository"></a> <a href="https://apps.apple.com/kr/app/id6845486393"><img width="85" height="28" src="assets/link-app-store.svg" alt="Our-year on the App Store"></a></p>
</td>
<td width="50%" valign="top">
<p><sub>02 / AGENT ENGINEERING &amp; AX</sub></p>
<h3>DQA — Design QA Agent</h3>
<p><sub>개인 프로젝트 · Alpha</sub></p>
<p>AI로 구현한 화면의 디자인과 동작을 브라우저에서 독립적으로 검사합니다.</p>
<p>코드가 검사·판정하고 모델이 수정안을 만들도록 분리했습니다. 격리 사본 재검증과 MCP 실행 연동을 구현했습니다.</p>
<p><strong>15건 → 31건 해결</strong> · 돌아오길 7개 화면·44개 결함, 로컬 Qwen3.5 4B로 도구 버전 1회 비교.</p>
<p><code>Playwright</code> <code>Ollama</code> <code>MCP</code></p>
<p><a href="https://github.com/damisoda/design-qa-agent"><img width="54" height="28" src="assets/link-repo.svg" alt="DQA — Design QA Agent repository"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<p><sub>03 / APPLIED AI &amp; AI SYSTEMS</sub></p>
<h3>돌아오길</h3>
<p><sub>6인 팀 · 개발 팀장</sub></p>
<p>보호자의 설명과 시민 제보를 반영해 실종 치매 어르신의 수색 구역을 개인화합니다.</p>
<p>보호자 정보 해석 모델을 학습·서빙하고 보행·확률 계산을 코드로 분리했습니다. 알림 정책 비교와 평가기 개선을 맡았습니다.</p>
<p><strong>포함률 52.78% → 63.00%</strong> · 면적 6.19㎢ → 5.77㎢ (합성 인물 39명, 설정별 2,808판정).</p>
<p><code>K-EXAONE</code> <code>vLLM</code> <code>FastAPI</code> <code>H3</code></p>
<p><a href="https://github.com/Donghaeng-AI-ROOKIE/Come-back-home"><img width="54" height="28" src="assets/link-repo.svg" alt="돌아오길 repository"></a></p>
</td>
<td width="50%" valign="top">
<p><sub>04 / AI AUTOMATION &amp; DECISION SYSTEMS</sub></p>
<h3>커리어 저금통</h3>
<p><sub>4인 팀 · 개발 1인 · 금융 서비스 데모</sub></p>
<p>수입이 불규칙한 긱워커의 거래를 분류하고 입금액 배분을 돕습니다.</p>
<p>규칙과 로컬 LLM을 결합해 거래를 판정하고 금액 계산과 원장 반영을 분리했습니다. 원장 반영에는 사용자 승인을 연결했습니다.</p>
<p><strong>자동 분류 비율 68% → 88%</strong> · 골든셋 50건, 자동 결정 오답 0건, 사용자 확인 6건.</p>
<p><code>EXAONE</code> <code>Ollama</code> <code>FastAPI</code> <code>SQLite</code></p>
<p><a href="https://github.com/Geek-Sogang/Career-Piggybank"><img width="54" height="28" src="assets/link-repo.svg" alt="커리어 저금통 repository"></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<p><sub>05 / DATA ENGINEERING &amp; KNOWLEDGE SYSTEMS</sub></p>
<h3>Dev-Hive</h3>
<p><sub>INSIGHT 4인 팀 · 팀 리드</sub></p>
<p>여러 플랫폼의 AI 학습 자료를 주제와 선행관계로 묶어 학습 순서를 추천합니다.</p>
<p>임베딩 기반 2패스 편입 구조를 설계하고, 노드별 동적 임계값을 직접 구현했습니다.</p>
<p><strong>첫 단계 미편입 717건 → 534건</strong> · 콘텐츠 902건을 발행일 순으로 넣은 오프라인 실험.</p>
<p><code>Python</code> <code>pgvector</code> <code>FastAPI</code> <code>GraphRAG</code></p>
<p><a href="https://github.com/damisoda/Dev-Hive"><img width="54" height="28" src="assets/link-repo.svg" alt="Dev-Hive repository"></a></p>
</td>
<td width="50%" valign="top">
<p><sub>06 / BUSINESS ANALYTICS</sub></p>
<h3>InsightStay</h3>
<p><sub>INSIGHT 팀 프로젝트 · 1차 인사이콘 1위</sub></p>
<p>지역마다 가격과 운영 조건이 다른 숙소를 비교해 수익 개선 전략을 제안했습니다.</p>
<p>전처리와 상대가격 지표 설계, KMeans 군집화를 맡았습니다. 유형별 운영 전략은 팀과 함께 제안했습니다.</p>
<p><strong>숙소 약 59만 건 분석</strong> · 5개 숙소 유형을 도출해 유형별 개선안을 제안했습니다.</p>
<p><code>Python</code> <code>pandas</code> <code>scikit-learn</code></p>
</td>
</tr>
</tbody>
</table>

## Additional Work

**[ToTTo Table-to-Text Generation](https://github.com/damisoda/ToTTo-project)** · 행·열 관계를 반영한 T5 입력 임베딩과 TAPEX용 표 직렬화 실험.
