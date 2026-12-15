<img src="assets/busan-night.svg" width="100%" alt="Eddie Eom · 부산 야경과 설비 모니터, 흰 강아지 — Systems, Automation, AI">

<p align="center"><strong>엄유준 · Yoojun Eom</strong></p>
<p align="center"><a href="PORTFOLIO.md">Portfolio ↗</a>　 ·　 <a href="#projects">Projects</a>　 ·　 <a href="#screens">Screens</a>　 ·　 <a href="#ai-lab">AI Lab</a>　 ·　 <a href="#field-notes">Field Notes</a></p>

### 제품 하나가 화면의 숫자 1이 되기까지, 어떤 기록이 남을까?

공장에서 설비를 운전할 때는 다음 공정에 넘길 수량과 전산 기록을 맞춰 봤습니다. 대학에서 생산 관리 화면을 만들고 나서는 제품 하나를 골라 설비 신호, 서버 로그, DB에 남은 기록을 따라가 봤습니다.

<a href="https://github.com/EddieEom/MES-System"><img src="assets/mes-flow.svg" width="100%" alt="가상 프레스 생산 이벤트 수집 경로 · Gemini → MQTT → Gateway → API → SQL Server"></a>

설비와 IT 인프라 운영에 관심이 있습니다. 현재 **AI 직원들이 함께 일하는 가상 회사를 구축 중입니다.**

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
| AI 회사 구축 중 · 오픈소스 포크 | [Paperclip](https://github.com/EddieEom/paperclip) · [Paperclip Office](https://github.com/EddieEom/paperclip-office) |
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

## Screens

사진을 누르면 원본 크기로 볼 수 있습니다.

<p align="center">
<a href="assets/screenshots/parking-results.jpg"><img src="assets/screenshots/parking-results.jpg" width="45%" alt="부산 공영주차장 검색 결과와 요금 안내"></a>
<a href="https://raw.githubusercontent.com/EddieEom/CRIMAP_INSIGHT/main/docs/screenshots/02-map-and-categories.png"><img src="https://raw.githubusercontent.com/EddieEom/CRIMAP_INSIGHT/main/docs/screenshots/02-map-and-categories.png" width="53%" alt="CRIMAP 지역별 범죄 발생 지도와 유형별 통계"></a>
</p>

**[Busan Parking](https://github.com/EddieEom/Busan_Parking_Website)** · 공영주차장 검색 결과　 /　 **[CRIMAP Insight](https://github.com/EddieEom/CRIMAP_INSIGHT)** · 지역별 범죄 발생 건수

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/Java_Student-Management-System/main/docs/screenshots/erp-courses.webp"><img src="https://raw.githubusercontent.com/EddieEom/Java_Student-Management-System/main/docs/screenshots/erp-courses.webp" width="32%" alt="학사정보시스템 과목 목록과 검색 조건"></a>
<a href="assets/screenshots/video-rental.jpg"><img src="assets/screenshots/video-rental.jpg" width="32%" alt="비디오 대여 프로그램의 관리 화면"></a>
<a href="assets/screenshots/mdi-notepad.jpg"><img src="assets/screenshots/mdi-notepad.jpg" width="32%" alt="메모장 안에서 여러 문서를 동시에 연 화면"></a>
</p>

**[Campus Manager](https://github.com/EddieEom/Java_Student-Management-System)** · 과목 조회　 /　 **[Video Rental](https://github.com/EddieEom/VideoRentalSystem)** · 대여·반납　 /　 **[MDI Notepad](https://github.com/EddieEom/csharp-winforms-mdi-notepad)** · 여러 문서 편집

## Python · Team Projects

<a href="docs/HelloWorld.md"><img src="assets/projects/club.svg" width="49%" alt="HelloWorld 동아리 플랫폼"></a>
<a href="docs/VIPA_README.md"><img src="assets/projects/vipa.svg" width="49%" alt="VIPA 영어 학습 API"></a>

**[HelloWorld](docs/HelloWorld.md)**　동아리 공지와 개인 일정을 한 달력에 모았습니다. FastAPI 서버 구조와 DB 설계를 맡았습니다. [일정 등록과 조회 화면](docs/HelloWorld.md#일정-api-실행-화면)에서 데이터가 어떻게 돌아오는지 볼 수 있습니다.

<p align="center">
<a href="assets/screenshots/club-schedules.png"><img src="assets/screenshots/club-schedules.png" width="49%" alt="HelloWorld 일정 등록·조회·수정·삭제 API"></a>
<a href="assets/screenshots/club-daily.png"><img src="assets/screenshots/club-daily.png" width="49%" alt="동아리 발표 준비 일정을 등록하고 일별 조회한 실제 응답"></a>
</p>

*테스트 계정으로 ‘동아리 발표 준비’를 등록하고 같은 날짜로 조회한 결과입니다.*

**[VIPA](docs/VIPA_README.md)**　레벨 테스트에서 받은 등급이 다음 회화에 어떻게 쓰일까요? [Python 서버](https://github.com/VipaForENG/Vipa_backend)와 DB를 설계하고 팀원이 만든 [Flutter 화면](https://github.com/VipaForENG/Vipa_frontend)에 평가 결과와 맞춤 시나리오를 연결했습니다.

<p align="center">
<a href="assets/screenshots/vipa-test.jpg"><img src="assets/screenshots/vipa-test.jpg" width="21%" alt="VIPA 팀 앱의 영어 레벨 테스트"></a>
<a href="assets/screenshots/vipa-conversation.jpg"><img src="assets/screenshots/vipa-conversation.jpg" width="21%" alt="VIPA 팀 앱의 음성 회화 연습"></a>
<a href="assets/screenshots/vipa-categories.png"><img src="assets/screenshots/vipa-categories.png" width="55%" alt="VIPA 백엔드에서 조회한 회화 상황 카테고리 8개"></a>
</p>

*왼쪽 두 장은 팀 앱의 레벨 테스트와 회화 화면입니다. 오른쪽은 로컬 SQLite에서 공항·은행 등 8개 상황을 조회한 API 응답입니다.*

## AI Lab

<p align="center">
<a href="https://github.com/EddieEom/MindBuilder"><img src="assets/mind.svg" width="49%" alt="MindBuilder · 사용자 기록에서 AI 추천까지"></a>
<a href="https://github.com/EddieEom/paperclip"><img src="assets/agents.svg" width="49%" alt="AI 회사 구축 중 · 역할 분담, 업무 배정, 사람의 승인"></a>
</p>

**[MindBuilder](https://github.com/EddieEom/MindBuilder) · 프로토타입**  
AI가 내게 다음 행동을 추천한다면 어떤 기록을 먼저 읽어야 할까요? 이 질문에서 시작해 사용자 답변을 저장하고, 정해 둔 규칙으로 정리한 뒤 필요한 정보를 언어 모델에 전달하는 앱을 만들었습니다. 일부 화면은 테스트 데이터를 사용합니다.

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/hos.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/hos.png" width="25%" alt="MindBuilder 대시보드 미리보기"></a>
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/growth.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/growth.png" width="25%" alt="성장 기록 미리보기"></a>
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/archive.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/archive.png" width="25%" alt="기록 보관함 미리보기"></a>
</p>

**[Sadie Mobile](https://github.com/EddieEom/Sadie_frontend) · [FastAPI](https://github.com/EddieEom/Sadie-backend)**  
채팅방을 다시 열면 지난 대화를 시간순으로 불러옵니다. Flutter 위젯 테스트에서 로그인 화면과 예시 대화를 촬영했습니다.

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/login.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/login.png" width="23%" alt="Sadie 로그인 화면"></a>
<a href="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/chat.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/chat.png" width="23%" alt="예시 대화 네 건을 불러온 Sadie 채팅방"></a>
<a href="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/chat-api.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/chat-api.png" width="50%" alt="Sadie 대화 및 채팅방 관리 API 목록"></a>
</p>

<details>
<summary>Sadie 서버의 실제 응답 보기</summary>

<a href="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/server-response.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/server-response.png" width="100%" alt="로컬 서버의 GET / 요청에 대한 HTTP 200 응답"></a>

로컬 서버의 기동과 루트 경로 응답을 확인했습니다. 이 테스트에는 계정 인증과 외부 모델 호출이 포함되지 않았습니다.

</details>

### AI Company Lab · 구축 중

**내가 목표를 정하면, AI 직원들이 역할을 나눠 어디까지 일을 진행할 수 있을까?**

이 질문을 시험하기 위해 제 컴퓨터에 가상 사무실을 만들고 있습니다. [Paperclip](https://github.com/EddieEom/paperclip)에서 테스트용 AI 직원들에게 업무를 배정하고, [Paperclip Office](https://github.com/EddieEom/paperclip-office)에서 담당 업무가 어떻게 표시되는지 확인했습니다.

지금은 AI 직원이 직접 처리할 일과 제 승인이 필요한 일을 구분하고, 그 기준대로 실행되는지 테스트하고 있습니다.

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/paperclip/master/doc/assets/pap-3368/desktop-planning-detail.png"><img src="https://raw.githubusercontent.com/EddieEom/paperclip/master/doc/assets/pap-3368/desktop-planning-detail.png" width="49%" alt="Paperclip 원본의 작업 계획 상세 화면"></a>
<a href="https://raw.githubusercontent.com/EddieEom/paperclip-office/main/docs/screenshots/office.png"><img src="https://raw.githubusercontent.com/EddieEom/paperclip-office/main/docs/screenshots/office.png" width="49%" alt="Paperclip Office 원본의 픽셀 사무실 데모"></a>
</p>

*위 두 이미지는 포크한 [Paperclip](https://github.com/paperclipai/paperclip)과 [Paperclip Office](https://github.com/Kshitijm7/paperclip-office) 원본 프로젝트의 공개 데모입니다.*

## Field Notes

<a href="https://github.com/EddieEom/AI-Study-Notes"><img src="assets/notes-wave.svg" width="100%" alt="AI Study Notes · 의식과 자아, 지능과 책임에 관한 글 모음"></a>

> [AI가 이해하는 것처럼 답한다면, 실제로 이해했다고 볼 수 있을까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/consciousness-self-and-responsibility.md)
>
> [AI가 더 나은 AI를 만들게 되면, 누가 기술의 방향을 결정할까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/recursive-self-improvement-and-civilization.md)

<details>
<summary>AI Study Notes · 연구 시차와 활용 시차를 구분한 본문 미리보기</summary>

<a href="https://raw.githubusercontent.com/EddieEom/AI-Study-Notes/main/docs/images/note.png"><img src="https://raw.githubusercontent.com/EddieEom/AI-Study-Notes/main/docs/images/note.png" width="100%" alt="재귀적 자기 개선 노트 첫 절의 본문과 시차 비교표"></a>

</details>

---

[전체 프로젝트와 경력 ↗](PORTFOLIO.md)　 ·　 [VIPA 팀 프로젝트 기여 ↗](docs/VIPA_README.md)

LG이노텍 · CJ제일제당 생산 설비 운전　/　한국폴리텍대학 부산캠퍼스 소프트웨어융합과

틈틈이 춤을 추거나 음악을 만들며 같은 비트를 다르게 타는 방법을 찾아봅니다.
