<img src="assets/busan-night.svg" width="100%" alt="Eddie Eom · 부산 야경과 설비 모니터, 흰 강아지 — Systems, Automation, AI">

<p align="center"><strong>엄유준 · Yoojun Eom</strong></p>
<p align="center"><a href="PORTFOLIO.md">Portfolio ↗</a>　 ·　 <a href="#projects">Projects</a>　 ·　 <a href="#ai-lab">AI Lab</a>　 ·　 <a href="#field-notes">Field Notes</a></p>

### 제품 하나가 화면의 숫자 1이 되기까지, 어떤 기록이 남을까?

공장에서 설비를 운전할 때는 다음 공정에 넘길 수량과 전산 기록을 맞춰 봤습니다. 대학에서 생산 관리 화면을 만들고 나서는 제품 하나를 골라 설비 신호, 서버 로그, DB에 남은 기록을 따라가 봤습니다.

<a href="https://github.com/EddieEom/MES-System"><img src="assets/mes-flow.svg" width="100%" alt="가상 프레스 생산 이벤트 수집 경로 · Gemini → MQTT → Gateway → API → SQL Server"></a>

요즘은 설비와 IT 인프라 운영에 관심이 있습니다. 개인 작업에서는 AI에 일을 맡길 때 **어떤 정보를 주고, 어느 단계에서 직접 확인할지** 실험합니다.

<p align="center">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring" />
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT" />
</p>

## Projects

<details>
<summary><strong>Project index</strong>　분야별 저장소와 사용 가이드 보기</summary>

| 분야 | 프로젝트 |
| --- | --- |
| 설비 제어·모니터링 | [Digital Twin MES](https://github.com/EddieEom/MES-System) · [Temperature Monitor](https://github.com/EddieEom/Temperature_ModBus) |
| 공공데이터 | [Busan Parking](https://github.com/EddieEom/Busan_Parking_Website) · [CRIMAP Insight](https://github.com/EddieEom/CRIMAP_INSIGHT) |
| 업무·데스크톱 | [Campus Manager](https://github.com/EddieEom/Java_Student-Management-System) · [Video Rental](https://github.com/EddieEom/VideoRentalSystem) · [MDI Notepad](https://github.com/EddieEom/csharp-winforms-mdi-notepad) |
| Python 팀 프로젝트 | [HelloWorld](docs/HelloWorld.md) · [VIPA API](https://github.com/VipaForENG/Vipa_backend) · [VIPA 앱](https://github.com/VipaForENG/Vipa_frontend) |
| AI 앱과 서버 | [MindBuilder](https://github.com/EddieEom/MindBuilder) · [Sadie Mobile](https://github.com/EddieEom/Sadie_frontend) · [Sadie API](https://github.com/EddieEom/Sadie-backend) |
| 로컬 에이전트 실험 · 포크 | [Paperclip](https://github.com/EddieEom/paperclip) · [Paperclip Office](https://github.com/EddieEom/paperclip-office) |
| 사고 기록 | [AI Study Notes](https://github.com/EddieEom/AI-Study-Notes) |

</details>

<p align="center">
<a href="https://github.com/EddieEom/MES-System"><img src="assets/press.svg" width="49%" alt="Digital Twin MES · 가상 프레스 제어"></a>
<a href="https://github.com/EddieEom/Temperature_ModBus"><img src="assets/sensor.svg" width="49%" alt="Temperature Monitor · 알람 확인 후 19초 뒤 정상 복귀"></a>
</p>

<details>
<summary><strong>Digital Twin MES</strong>　가상 프레스가 같은 지점에서 멈춘 이유</summary>

<a href="https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4"><img src="assets/screenshots/mes-hmi.jpg" width="100%" alt="프레스 생산 관리 화면 · 시연 영상 열기"></a>

제공받은 가상 설비에 HMI, 서버, Gateway, PLC 시뮬레이터를 연결했습니다. 처음엔 PLC 갱신 주기를 바꿔 봤지만 공정은 같은 구간에서 멈췄습니다. MQTT 발행 시간을 재 보니 메시지를 보낼 때마다 외부 프로그램이 끝나기를 기다리고 있었습니다. 발행 프로세스를 재사용하자 같은 조건에서 그 구간을 통과했습니다.

AI에 증상과 로그를 전달하고, 제안받은 수정 코드를 적용한 뒤 직접 다시 실행했습니다. [AI의 기여와 검증 범위](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md#llm-활용과-본인-역할)

2026 교내 캡스톤 경진대회 동상　 [저장소](https://github.com/EddieEom/MES-System) · [시연 영상](https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4) · [MQTT 복구 시험](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md)

</details>

<details>
<summary><strong>Temperature Monitor</strong>　알람 확인과 정상 복귀 사이의 19초</summary>

<a href="https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md"><img src="https://raw.githubusercontent.com/EddieEom/Temperature_ModBus/main/docs/images/monitoring/high-temperature-count.png" width="100%" alt="SIG-5560 실시간 온도 그래프 · 실장비 시험 기록 열기"></a>

작업자가 19번 알람을 확인한 시각은 `16:08:00`, 온도가 복귀 조건을 충족한 시각은 `16:08:19`였습니다. 두 시각을 따로 저장해 작업자의 대응과 장비 상태를 각각 확인할 수 있게 했습니다.

SIG-5560 계측기 한 대에서 고온 알람 세 건의 발생 시각과 온도를 화면, SQL 이력, 카카오톡 수신 메시지에서 대조했습니다.

[저장소](https://github.com/EddieEom/Temperature_ModBus) · [실장비 기록](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md) · [문제 해결 과정](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/troubleshooting.md)

</details>

## Python · Team Projects

<a href="docs/HelloWorld.md"><img src="assets/projects/club.svg" width="49%" alt="HelloWorld 동아리 플랫폼"></a>
<a href="docs/VIPA_README.md"><img src="assets/projects/vipa.svg" width="49%" alt="VIPA 영어 학습 API"></a>

**[HelloWorld](docs/HelloWorld.md)**　동아리 공지와 개인 일정을 한 달력에 모았습니다. FastAPI 서버 구조와 DB 설계를 맡았습니다. [일정 등록과 조회 화면](docs/HelloWorld.md#일정-api-실행-화면)에서 데이터가 어떻게 돌아오는지 볼 수 있습니다.

**[VIPA](docs/VIPA_README.md)**　레벨 테스트에서 받은 등급이 다음 회화에 어떻게 쓰일까요? [Python 서버](https://github.com/VipaForENG/Vipa_backend)와 DB를 설계하고 팀원이 만든 [Flutter 화면](https://github.com/VipaForENG/Vipa_frontend)에 평가 결과와 맞춤 시나리오를 연결했습니다.

## AI Lab

<p align="center">
<a href="https://github.com/EddieEom/MindBuilder"><img src="assets/mind.svg" width="49%" alt="MindBuilder · 사용자 기록에서 AI 추천까지"></a>
<a href="https://github.com/EddieEom/paperclip"><img src="assets/agents.svg" width="49%" alt="로컬 에이전트 실험 · 업무 배정, 검토, 승인"></a>
</p>

**[MindBuilder](https://github.com/EddieEom/MindBuilder) · 프로토타입**  
AI가 내게 다음 행동을 추천한다면 어떤 기록을 먼저 읽어야 할까요? 이 질문에서 시작해 사용자 답변을 저장하고, 정해 둔 규칙으로 정리한 뒤 필요한 정보를 언어 모델에 전달하는 앱을 만들었습니다. 일부 화면은 테스트 데이터를 사용합니다.

**[Local Agents](https://github.com/EddieEom/paperclip) · 실험 중**  
AI가 제안한 일을 실제로 실행하려면 어디서 내 승인을 받아야 할까요? Paperclip과 [Paperclip Office](https://github.com/EddieEom/paperclip-office)를 로컬에서 연결해 업무를 배정하고 실행 권한을 나누는 방식을 실험합니다.

## Field Notes

<a href="https://github.com/EddieEom/AI-Study-Notes"><img src="assets/notes-wave.svg" width="100%" alt="AI Study Notes · 의식과 자아, 지능과 책임에 관한 글 모음"></a>

> [AI가 이해하는 것처럼 답한다면, 실제로 이해했다고 볼 수 있을까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/consciousness-self-and-responsibility.md)
>
> [AI가 더 나은 AI를 만들게 되면, 누가 기술의 방향을 결정할까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/recursive-self-improvement-and-civilization.md)

---

[전체 프로젝트와 경력 ↗](PORTFOLIO.md)　 ·　 [VIPA 팀 프로젝트 기여 ↗](docs/VIPA_README.md)

LG이노텍 · CJ제일제당 생산 설비 운전　/　한국폴리텍대학 부산캠퍼스 소프트웨어융합과

틈틈이 춤을 추거나 음악을 만들며 같은 비트를 다르게 타는 방법을 찾아봅니다.
