<img src="assets/busan-night.svg" width="100%" alt="엄유준 · 부산 야경과 설비 모니터, 흰 강아지 — Systems, Automation, AI">

<p align="center"><strong>엄유준 · Yujun Eom</strong></p>
<p align="center"><a href="#projects">대표 작업</a>　·　<a href="#ai-company-lab">AI 회사</a>　·　<a href="#field-notes">연구 노트</a>　·　<a href="#archive">작업 모음</a>　·　<a href="PORTFOLIO.md">이력과 포트폴리오 ↗</a></p>

LG이노텍에서 설비를 운전하던 중 프로그램 로직 오류가 실제 기구부 충돌로 이어지는 것을 경험했습니다. 또 실물 수량과 MES 기록을 대조하다 LOT 누락을 발견해 공정 이관을 보류한 경험도 있습니다. 대학에서는 그때 사용했던 생산 관리 화면과 제어 기능 사용 경험을 토대로 직접 기획하고, 화면의 생산 수량과 DB 기록을 비교했습니다.

**정보처리산업기사 최종합격 (2026.12)** · 한국폴리텍대학 부산캠퍼스 소프트웨어융합과

요즘은 **통신 프로그래밍**을 깊이 공부하고 있습니다. 사이드 프로젝트로는 **AI 직원들이 함께 일하는 가상 회사**를 구축하고 있습니다.

<img src="assets/core-tech.svg" width="100%" alt="C# · .NET, Python, FastAPI, MQTT, Modbus/TCP, SQL Server">

## Projects

<p align="center">
<a href="https://github.com/EddieEom/MES-System"><img src="assets/press.svg" width="49%" alt="Digital Twin MES · 가상 프레스 제어"></a>
<a href="https://github.com/EddieEom/Temperature_ModBus"><img src="assets/sensor.svg" width="49%" alt="Temperature Monitor · 알람 확인 후 19초 뒤 정상 복귀"></a>
</p>

### 01　[Digital Twin MES](https://github.com/EddieEom/MES-System) · 같은 지점에서 멈추던 프레스

HMI와 서버, PLC 시뮬레이터를 연결한 가상 프레스가 같은 구간에서 자꾸 멈췄습니다. PLC 갱신 주기를 바꿔도 증상이 같아 가상 설비의 **Python 스크립트에 시간을 재는 코드를 추가했습니다.** MQTT로 생산 데이터를 보낼 때마다 외부 프로그램이 종료될 때까지 기다리는 구간이 있었습니다.

AI에 증상과 로그를 전달해 수정안을 받았습니다. **발행 프로세스를 재사용하도록 바꾼 뒤 같은 조건에서 다시 돌렸고, 프레스가 멈추던 구간을 통과했습니다.** 현장 작업지시를 참고한 5개 LOT·300EA 가상 생산 시험에서도 화면·서버 로그·DB 기록을 직접 대조했습니다. [시험 범위와 본인 역할](https://github.com/EddieEom/MES-System/blob/main/docs/project-ownership-and-communication.md)

**MQTT 연결 복구 시험**　·　Linux 시험용 브로커 → 게이트웨이 수신부

| 1분간 발행 | 단절 중 추가 발행 | 복구 후 고유 ID | 누락 | 중복 |
| ---: | ---: | ---: | ---: | ---: |
| 60,000건 | 100건 | **60,100건** | **0건** | **0건** |

AI 도구를 활용해 재연결 코드와 장애 시험을 추가했습니다. [이번 시험](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-result-60000.json)에는 실제 PLC, DB, Windows 화면이 포함되지 않았습니다.

[시연 영상](https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4) · [MQTT 복구 시험](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md) · [AI와 나눈 역할](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md#llm-활용과-본인-역할)　 /　 2026 교내 캡스톤 경진대회 동상

<details>
<summary>생산 관리 화면과 데이터 수집 경로</summary>

<a href="https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4"><img src="assets/screenshots/mes-hmi.jpg" width="100%" alt="프레스 생산 관리 화면 · 시연 영상 열기"></a>

<a href="https://github.com/EddieEom/MES-System"><img src="assets/mes-flow.svg" width="100%" alt="가상 프레스 생산 이벤트 수집 경로 · Gemini → MQTT → Gateway → API → SQL Server"></a>

</details>

### 02　[Temperature Monitor](https://github.com/EddieEom/Temperature_ModBus) · 알람을 확인한 뒤 19초

작업자가 19번 알람을 확인한 시각은 **16:08:00**, 온도가 정상 범위로 돌아온 시각은 **16:08:19**였습니다. 확인 버튼을 누른 순간과 설비가 복귀한 순간을 구분할 수 있도록 두 시각을 따로 저장했습니다.

처음에는 AI가 제안한 학교 스위치 연결 방식으로 장비를 찾지 못했습니다. spFinder와 ipconfig로 확인한 후 공유기 연결 방식으로 변경하고 실제 장비의 IP를 식별해 통신했습니다. 실제 센서에 열을 가해 고온 알람을 시험하고, 알람 세 건의 시각과 온도를 화면, SQL 이력, 카카오톡 메시지에서 대조했습니다. 통신 단절은 TCP 연결 상태를 기준으로 따로 시험했습니다.

[실장비 검증 기록](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md) · [문제 해결 과정](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/troubleshooting.md)

<details>
<summary>실시간 온도 그래프와 고온 알람 화면</summary>

<a href="https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md"><img src="https://raw.githubusercontent.com/EddieEom/Temperature_ModBus/main/docs/images/monitoring/high-temperature-count.png" width="100%" alt="SIG-5560 실시간 온도 그래프 · 실장비 시험 기록 열기"></a>

</details>

<p align="center">
<a href="docs/HelloWorld.md"><img src="assets/projects/club.svg" width="49%" alt="HelloWorld 동아리 플랫폼"></a>
<a href="docs/VIPA_README.md"><img src="assets/projects/vipa.svg" width="49%" alt="VIPA 영어 학습 API"></a>
</p>

### 03　[HelloWorld](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd) · 공지와 개인 일정을 한 달력에

동아리 발표일은 게시판 공지에, 리허설은 개인 일정에 있습니다. 백엔드 팀장으로 FastAPI 서버 구조와 DB 설계를 맡았습니다. **달력을 조회할 때 두 기록을 합쳐** 운영진이 공지를 일정으로 다시 등록할 필요가 없도록 했습니다.

로컬 PostgreSQL에 테스트 계정으로 ‘동아리 발표 준비’를 등록한 뒤, 해당 날짜를 다시 조회해 제목과 시간을 확인했습니다. [구현 기록](docs/HelloWorld.md)

<details>
<summary>일정 API와 일별 조회 결과</summary>

<a href="assets/screenshots/club-schedules.png"><img src="assets/screenshots/club-schedules.png" width="100%" alt="HelloWorld 일정 등록·조회·수정·삭제 API"></a>

<a href="assets/screenshots/club-daily.png"><img src="assets/screenshots/club-daily.png" width="100%" alt="동아리 발표 준비 일정을 등록하고 일별 조회한 실제 응답"></a>

</details>

### 04　[VIPA](https://github.com/VipaForENG/Vipa_backend) · 레벨 테스트에서 다음 회화까지

팀원들과 영어 학습 앱을 기획하고 백엔드 개발 전반을 맡았습니다. 시험을 다시 봐도 이전 평가를 볼 수 있도록 **현재 등급과 회차별 분석을 분리해 저장**했습니다. 팀원이 만든 Flutter 앱에서 시험을 마치면 새 등급에 맞춰 회화 연습을 시작할 수 있습니다.

[팀 앱](https://github.com/VipaForENG/Vipa_frontend) · [담당 범위와 학습 흐름](docs/VIPA_README.md)

<details>
<summary>레벨 테스트와 회화 화면 · 서버 응답</summary>

<p align="center">
<a href="assets/screenshots/vipa-test.jpg"><img src="assets/screenshots/vipa-test.jpg" width="43%" alt="VIPA 팀 앱의 영어 레벨 테스트"></a>
<a href="assets/screenshots/vipa-conversation.jpg"><img src="assets/screenshots/vipa-conversation.jpg" width="43%" alt="VIPA 팀 앱의 음성 회화 연습"></a>
</p>

로컬 SQLite에서 공항·은행 등 회화 상황 8개를 조회한 결과입니다.

<p align="center">
<a href="assets/screenshots/vipa-categories.png"><img src="assets/screenshots/vipa-categories.png" width="80%" alt="VIPA 백엔드에서 조회한 회화 상황 카테고리 8개"></a>
</p>

</details>

## AI Company Lab

<p align="center">
<a href="https://github.com/EddieEom/paperclip"><img src="assets/agents.svg" width="55%" alt="AI 회사 구축 중 · 역할 분담, 업무 배정, 사람의 승인"></a>
</p>

**구축 중　·　회사 업무를 어디까지 AI에 맡길 수 있을까?**

오픈소스 [Paperclip](https://github.com/EddieEom/paperclip)과 [Paperclip Office](https://github.com/EddieEom/paperclip-office)를 로컬에서 연결했습니다. 테스트용 AI 직원에게 일을 배정하고 가상 사무실에 담당 업무가 표시되는 것까지 확인했습니다.

지금은 사람이 승인해야 하는 작업을 AI 직원이 **승인 전까지 보류하는지** 시험하고 있습니다.

<details>
<summary>가상 사무실과 업무 배정 화면 · 오픈소스 원본 데모</summary>

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/paperclip/master/doc/assets/pap-3368/desktop-planning-detail.png"><img src="https://raw.githubusercontent.com/EddieEom/paperclip/master/doc/assets/pap-3368/desktop-planning-detail.png" width="49%" alt="Paperclip 원본의 작업 계획 상세 화면"></a>
<a href="https://raw.githubusercontent.com/EddieEom/paperclip-office/main/docs/screenshots/office.png"><img src="https://raw.githubusercontent.com/EddieEom/paperclip-office/main/docs/screenshots/office.png" width="49%" alt="Paperclip Office 원본의 픽셀 사무실 데모"></a>
</p>

*위 두 이미지는 포크한 [Paperclip](https://github.com/paperclipai/paperclip)과 [Paperclip Office](https://github.com/Kshitijm7/paperclip-office) 원본 프로젝트의 공개 데모입니다.*

</details>

## Field Notes

<a href="https://github.com/EddieEom/AI-Study-Notes"><img src="assets/notes-wave.svg" width="100%" alt="AI Study Notes · 의식과 자아, 지능과 책임에 관한 글 모음"></a>

[AI Study Notes](https://github.com/EddieEom/AI-Study-Notes)에 지능과 의식, 인간의 결정권에 관한 생각을 씁니다. 논문에서 확인한 결과와 그 너머를 상상해 본 이야기를 구분해 적습니다.

- [이해하는 듯한 행동과 주관적인 경험을 구분할 수 있을까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/consciousness-self-and-responsibility.md)
- [AI가 스스로 개선되면 다음 개선에 드는 시간도 줄어들까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/recursive-self-improvement-and-civilization.md)

<details>
<summary>노트 미리보기 · 연구 시차와 활용 시차</summary>

<a href="https://raw.githubusercontent.com/EddieEom/AI-Study-Notes/main/docs/images/note.png"><img src="https://raw.githubusercontent.com/EddieEom/AI-Study-Notes/main/docs/images/note.png" width="100%" alt="재귀적 자기 개선 노트 첫 절의 본문과 시차 비교표"></a>

</details>

## Archive

<details>
<summary><strong>AI 앱</strong>　MindBuilder · Sadie</summary>

<a href="https://github.com/EddieEom/MindBuilder"><img src="assets/mind.svg" width="54%" alt="MindBuilder · 사용자 기록에서 AI 추천까지"></a>

**[MindBuilder](https://github.com/EddieEom/MindBuilder) · 프로토타입**  
질문에 대한 답변을 저장하고 규칙에 따라 정리한 뒤, 언어 모델에 전달해 다음 행동을 추천받습니다. 아래 미리보기에는 테스트 데이터가 포함되어 있습니다.

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/hos.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/hos.png" width="30%" alt="MindBuilder 대시보드 미리보기"></a>
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/growth.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/growth.png" width="30%" alt="성장 기록 미리보기"></a>
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/archive.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/archive.png" width="30%" alt="기록 보관함 미리보기"></a>
</p>

**[Sadie Mobile](https://github.com/EddieEom/Sadie_frontend) · [FastAPI](https://github.com/EddieEom/Sadie-backend)**  
채팅방을 열면 지난 대화를 시간순으로 불러옵니다. Flutter 위젯 테스트에서 로그인 화면과 예시 대화를 촬영했습니다.

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/login.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/login.png" width="42%" alt="Sadie 로그인 화면"></a>
<a href="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/chat.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/chat.png" width="42%" alt="예시 대화 네 건을 불러온 Sadie 채팅방"></a>
</p>

<a href="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/chat-api.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/chat-api.png" width="100%" alt="Sadie 대화 및 채팅방 관리 API 목록"></a>

<a href="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/server-response.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/server-response.png" width="100%" alt="로컬 서버의 GET / 요청에 대한 HTTP 200 응답"></a>

서버 캡처에서는 로컬 서버 기동과 루트 경로의 응답을 확인했습니다. 계정 인증과 외부 모델 호출은 이 테스트에서 제외했습니다.

</details>

<details>
<summary><strong>웹과 공공데이터</strong>　Busan Parking · CRIMAP Insight</summary>

**[Busan Parking](https://github.com/EddieEom/Busan_Parking_Website)** · 부산 공영주차장 검색과 요금 비교

<a href="assets/screenshots/parking-results.jpg"><img src="assets/screenshots/parking-results.jpg" width="100%" alt="부산 공영주차장 검색 결과와 요금 안내"></a>

**[CRIMAP Insight](https://github.com/EddieEom/CRIMAP_INSIGHT)** · 지역별 범죄 발생 건수와 유형 비교

<a href="https://raw.githubusercontent.com/EddieEom/CRIMAP_INSIGHT/main/docs/screenshots/02-map-and-categories.png"><img src="https://raw.githubusercontent.com/EddieEom/CRIMAP_INSIGHT/main/docs/screenshots/02-map-and-categories.png" width="100%" alt="CRIMAP 지역별 범죄 발생 지도와 유형별 통계"></a>

</details>

<details>
<summary><strong>업무용 앱과 데스크톱 실습</strong>　Campus Manager · Video Rental · MDI Notepad</summary>

**[Campus Manager](https://github.com/EddieEom/Java_Student-Management-System)** · 학생과 과목 조회

<a href="https://raw.githubusercontent.com/EddieEom/Java_Student-Management-System/main/docs/screenshots/erp-courses.webp"><img src="https://raw.githubusercontent.com/EddieEom/Java_Student-Management-System/main/docs/screenshots/erp-courses.webp" width="100%" alt="학사정보시스템 과목 목록과 검색 조건"></a>

**[Video Rental](https://github.com/EddieEom/VideoRentalSystem)** · 대여·반납 관리와 엑셀 출력

<a href="assets/screenshots/video-rental.jpg"><img src="assets/screenshots/video-rental.jpg" width="100%" alt="비디오 대여 프로그램의 관리 화면"></a>

**[MDI Notepad](https://github.com/EddieEom/csharp-winforms-mdi-notepad)** · 한 창에서 여러 문서 편집

<a href="assets/screenshots/mdi-notepad.jpg"><img src="assets/screenshots/mdi-notepad.jpg" width="100%" alt="메모장 안에서 여러 문서를 동시에 연 화면"></a>

</details>

---

[이력 · 수상 · 기술 포트폴리오 ↗](PORTFOLIO.md)　 /　 LG이노텍 · CJ제일제당 생산 설비 운전　 /　 한국폴리텍대학 부산캠퍼스 소프트웨어융합과

틈틈이 춤을 추거나 음악을 만들며 같은 비트를 다르게 타는 방법을 찾아봅니다.
