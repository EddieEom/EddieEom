<a href="README.md"><img src="assets/busan-night.svg" width="100%" alt="Eddie Eom · 메인 프로필로 이동"></a>

# 엄유준 · 기술 포트폴리오

**Yujun Eom　 /　 Industrial Systems · Software · AI**

LG이노텍과 CJ제일제당에서 생산 설비를 운전했습니다. 대학에서는 작업자가 화면에서 내린 명령이 설비에 전달되고, 설비에서 발생한 데이터가 다시 화면에 표시되는 과정을 구현했습니다.

**제조 현장 1년 1개월**　·　소프트웨어융합과 **4.02 / 4.5**　·　**2026 교내 캡스톤 경진대회 동상**　·　**정보처리산업기사 최종합격 (2026.12)**

[대표 작업](#projects)　·　[팀 프로젝트](#team-projects)　·　[AI 실험](#ai-lab)　·　[응용 프로그램](#applications)　·　[기술 경험](#technical-skills)　·　[경력](#experience)　·　[학력과 수상](#education)　·　[연락처](#contact)

## Projects

### 01　[디지털 트윈 프레스 공정 제어](https://github.com/EddieEom/MES-System)

**개인 프로젝트 · 가상 설비 연동**　 /　 [26초 시연 영상](https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4)

<a href="https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4"><img src="assets/screenshots/mes-hmi.jpg" width="100%" alt="프레스 생산 관리 화면 · 시연 영상 열기"></a>

LG이노텍에서 사용했던 생산관리 화면을 직접 구현하고 싶었습니다. 작업지시 수량, 현재 LOT, 생산 수량·수율, 설비 움직임, 최근 공정 이벤트, 활성 알람을 필수 기능으로 정했습니다. 현장 작업지시를 참고해 1건당 5개 LOT·300EA를 생산하도록 설정했습니다. 실물 PLC가 없는 환경에서 ㈜퍼씨엠에 공정과 연동 조건을 전달해 MELSOFT Gemini 가상 설비 모델을 제공받았고, PLC 시뮬레이터와 WinForms HMI·서버·Gateway·DB를 연동했습니다. 각 계층을 분리한 이유는 기능별 수정과 장애 확인을 용이하게 하기 위해서였습니다. 필요한 데이터를 먼저 선별하고 AI와 함께 DB 설계·정규화, 개발 순서 및 코드 구현을 보완했습니다.

- **제어**　작업자가 HMI에서 시작·정지를 누르면 ASP.NET Core 서버가 SignalR로 게이트웨이에 명령을 보냅니다. 게이트웨이는 MX Component를 통해 PLC 시뮬레이터에 전달합니다.
- **수집**　제품 이동과 검사 결과를 MQTT로 받아 SQL Server에 저장합니다. HMI에 표시된 생산 수량과 DB에 기록된 생산 수량을 대조했습니다.

**같은 지점에서 멈추던 프레스**  
PLC 갱신 주기를 바꿔도 같은 구간에서 멈췄습니다. 가상 설비의 Python 스크립트에 측정 코드를 넣어 MQTT로 생산 데이터를 한 건씩 보내는 데 걸리는 시간을 쟀습니다. 매번 외부 프로그램의 종료를 기다리는 동작을 확인하고, AI가 제안한 대로 발행 프로세스를 재사용하도록 바꿨습니다. 같은 조건에서 다시 실행하자 프레스가 해당 구간을 통과했습니다.

**가상 생산 검증**　개발 당시 작업지시 1건에 해당하는 300EA를 가상 생산하고 비동기로 갱신되는 HMI 수량·서버 로그·MSSQL 데이터를 직접 대조했습니다. 해당 시험에서 생산 수량과 LOT 정보의 불일치를 발견하지 않았습니다. 이는 개발 당시 본인의 시험 기록에 대한 설명이며, 현재 공개 저장소에는 300EA 전량의 원본 로그·DB 결과를 별도로 확보하지 못했습니다. 추가 반복·장시간 검증이 필요합니다. [본인 역할과 검증 범위](https://github.com/EddieEom/MES-System/blob/main/docs/project-ownership-and-communication.md)

**별도 통신 시험**　AI 도구를 활용해 재연결 코드와 장애 시험을 추가했습니다. Linux에서 1분간 메시지 60,000건을 보내고 TCP 연결이 끊긴 동안 100건을 더 발행했습니다. 복구 후 [게이트웨이 수신 기록](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-result-60000.json)에서 **고유 ID 60,100건, 누락 0건, 중복 0건**을 확인했습니다. 측정 범위는 시험용 브로커부터 게이트웨이 수신부까지입니다. 실제 PLC와 Windows 화면을 포함한 장시간 부하 시험은 남아 있습니다.

<details>
<summary>수집 경로와 재연결 시험 기록</summary>

<a href="assets/mes-flow.svg"><img src="assets/mes-flow.svg" width="100%" alt="가상 프레스 생산 이벤트 수집 경로 · Gemini → MQTT → Gateway → API → SQL Server"></a>

첫 복구 시험에서는 브로커가 세션을 보관하지 않아 실패했습니다. 시험용 브로커에서 지속 세션을 활성화한 뒤 재구독과 수신 결과를 확인했습니다.

[시험 조건과 AI 활용 범위](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md) · [60,000건 시험 원본](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-result-60000.json)

</details>

### 02　[SIG-5560 온도 모니터링](https://github.com/EddieEom/Temperature_ModBus)

**개인 프로젝트 · 실장비 1대**　 /　 C# · .NET 8 · Modbus/TCP · ScottPlot · SQL Server

<a href="https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md"><img src="https://raw.githubusercontent.com/EddieEom/Temperature_ModBus/main/docs/images/monitoring/high-temperature-count.png" width="100%" alt="SIG-5560 실시간 온도 그래프 · 실장비 시험 기록 열기"></a>

가상 설비에서의 경험을 실물 장비와의 통신으로 확장하고자 학교에서 지원받은 SIG-5560과 PT100을 연결했습니다. 처음에는 AI가 제안한 학교 스위치 연결 방식에서 spFinder 장비 검색과 TCP 연결에 실패했습니다. 노트북을 스위치에 직접 연결해 ipconfig로 유선 어댑터의 169.254 대역 주소를 확인한 뒤, 연결 방식을 변경하여 계측기를 공유기에 연결하고 DHCP 목록에서 장비의 주소를 식별했습니다. 확인한 IP로 Modbus/TCP 통신에 성공했습니다.

산업용 온도 계측기에서 약 1초마다 측정값을 읽어 WinForms 그래프에 표시하고, 시험 기준인 80℃ 이상을 3회 연속 수신하면 고온 알람을 카카오톡으로 보냈습니다. 정상 복귀는 40℃ 이하 연속 3회로 판단합니다. 작업자가 알람을 확인해도 온도가 계속 높을 수 있어 **작업자 확인과 정상 복귀를 별도 사건으로 저장**했습니다.

| 19번 알람 | 기록 |
| --- | --- |
| 발생 | 16:07:35 · 93.6℃ |
| 작업자 확인 | 16:08:00 |
| 정상 복귀 | 16:08:19 · 확인 후 19초 |

- **고온 시험**　실제 센서에 열을 가해 온도 변화와 알람 발생을 확인했습니다. 알람 세 건의 시각과 온도를 화면, SQL 이력, 카카오톡 메시지에서 대조했습니다.
- **통신 시험**　TCP 연결 상태를 기준으로 통신 단절을 따로 시험했습니다. [Modbus/TCP 수신 코드](https://github.com/EddieEom/Temperature_ModBus/blob/main/Temperature_Modbus/MainForm.cs#L93-L160)는 응답의 트랜잭션 ID가 요청 ID와 일치하는지 검사합니다.
- **오류 이력**　[SQL 저장 프로시저](https://github.com/EddieEom/Temperature_ModBus/blob/main/SQL/%EC%98%A4%EB%A5%98%20%EC%95%8C%EB%9E%8C%20%EC%A0%80%EC%9E%A5%20%ED%94%84%EB%A1%9C%EC%8B%9C%EC%A0%80.sql#L30-L72)는 같은 장비에 같은 오류가 이미 기록돼 있는지 조회한 뒤 새 오류를 등록하거나 기존 오류의 복귀 시각을 갱신합니다. 조회부터 등록 또는 갱신까지 하나의 DB 트랜잭션으로 묶습니다.

[실장비 시험 기록](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md) · [문제 해결 과정](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/troubleshooting.md)

## Team Projects

<p align="center">
<a href="https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd"><img src="assets/projects/club.svg" width="49%" alt="HelloWorld 동아리 플랫폼"></a>
<a href="https://github.com/VipaForENG/Vipa_backend"><img src="assets/projects/vipa.svg" width="49%" alt="VIPA 영어 학습 API"></a>
</p>

### 03　[HelloWorld](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd) · 동아리 운영 플랫폼

**백엔드 팀장 · 서버 구조와 DB 설계 · 기능 통합**　 /　 Python · FastAPI · PostgreSQL · SQLAlchemy · WebSocket

게시판과 일정 화면에서 같은 행사 날짜를 두 번 관리하면 공지를 수정했을 때 날짜가 어긋날 수 있습니다. 팀원들이 구현한 게시판을 공통 사용자·게시글 모델에 연결하고, 날짜가 있는 공지와 로그인한 회원의 개인 일정을 조회할 때 합쳤습니다.

월별 조회는 시작일을 기준으로 합니다. 일별 조회에서는 여러 날에 걸친 공지가 행사 기간 내내 표시되도록 시작일과 종료일을 함께 비교합니다.

**협업 경험**　약 10명의 1·2학년 동아리원과 SNS 앱을 만들며 백엔드 팀장을 맡았습니다. 초기에는 설계와 구현 순서를 두고 의견 차이가 있어, 프론트엔드 디자인·구조와 백엔드 DB·구조 설계를 분담하자고 제안했습니다. 개발 중 일정에 대한 조급함으로 팀원의 담당 코드를 수정해 Git 병합 충돌이 일어났고, 커밋과 코드 변경 사항을 확인해 해결했습니다. 이후 담당 역할을 존중하고 변경 내용을 먼저 논의하는 방식으로 협업을 바꿨습니다. [개인 협업 회고](docs/HelloWorld.md#개인-협업-회고)

**검증**　로컬 PostgreSQL에서 테스트 계정을 만들고 ‘동아리 발표 준비’를 등록했습니다. 등록 응답은 201, 날짜별 조회는 200이었고 제목과 시간이 일치했습니다. 가입 승인 상태는 테스트 DB에 직접 설정했습니다.

<details>
<summary>일정 API와 실제 응답 보기</summary>

<a href="assets/screenshots/club-schedules.png"><img src="assets/screenshots/club-schedules.png" width="100%" alt="HelloWorld 일정 등록·조회·수정·삭제 API"></a>

<a href="assets/screenshots/club-daily.png"><img src="assets/screenshots/club-daily.png" width="100%" alt="동아리 발표 준비 일정을 등록하고 일별 조회한 실제 응답"></a>

[재현 절차](docs/HelloWorld.md) · [일정 조회 코드](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd/blob/main/app/crud/crud_schedule.py)

</details>

### 04　[VIPA](https://github.com/VipaForENG/Vipa_backend) · 영어 레벨 평가와 맞춤 회화

**공동 기획 · 백엔드 전반 담당**　 /　 FastAPI · PostgreSQL · SQLAlchemy · Render · Supabase

팀원들과 학습 흐름을 기획하고 DB 테이블과 테이블 간 관계를 설계했습니다. 기능을 수정할 때 관련 코드를 쉽게 찾을 수 있도록 백엔드 디렉터리를 기능별로 나눴습니다.

팀원이 구현한 Flutter 앱에서 시험을 다시 봐도 이전 평가를 확인할 수 있도록 현재 등급은 갱신하고 회차별 분석은 새 기록으로 저장했습니다. 회화 요청에는 현재 등급을 전달해 학습 수준에 맞는 시나리오를 생성했습니다.

**검증**　앱에서 레벨 테스트를 풀고 평가 결과를 확인한 뒤 맞춤 시나리오로 대화하는 과정까지 연결했습니다. 어휘 자료는 AI Hub의 영어 문장을 기존 Hugging Face 모델로 CEFR A1~C2 수준에 따라 분류해 준비했습니다.

<details>
<summary>팀 앱의 레벨 테스트와 회화 화면 보기</summary>

<p align="center">
<a href="assets/screenshots/vipa-test.jpg"><img src="assets/screenshots/vipa-test.jpg" width="44%" alt="VIPA 팀 앱의 영어 레벨 테스트"></a>
<a href="assets/screenshots/vipa-conversation.jpg"><img src="assets/screenshots/vipa-conversation.jpg" width="44%" alt="VIPA 팀 앱의 음성 회화 연습"></a>
</p>

[팀 프론트엔드](https://github.com/VipaForENG/Vipa_frontend) · [담당 범위와 데이터 준비](docs/VIPA_README.md)

</details>

## AI Lab

### AI Company Lab · 구축 중

**회사 업무를 어디까지 AI에 맡길 수 있을까?** 오픈소스 [Paperclip](https://github.com/EddieEom/paperclip)과 [Paperclip Office](https://github.com/EddieEom/paperclip-office)를 포크해 로컬에서 연결하고, AI 직원이 스스로 처리할 수 있는 일과 사람의 승인이 필요한 일을 구분하는 실험을 진행하고 있습니다.

- **확인한 동작**　테스트용 AI 직원에게 업무를 배정하고 가상 사무실에서 담당 업무를 확인했습니다.
- **진행 중**　승인이 필요한 업무가 실제로 승인 전까지 실행되지 않는지 확인하고 있습니다.

<details>
<summary>Paperclip과 Office의 공개 데모 보기</summary>

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/paperclip/master/doc/assets/pap-3368/desktop-planning-detail.png"><img src="https://raw.githubusercontent.com/EddieEom/paperclip/master/doc/assets/pap-3368/desktop-planning-detail.png" width="44%" alt="Paperclip 원본의 작업 계획 상세 화면"></a>
<a href="https://raw.githubusercontent.com/EddieEom/paperclip-office/main/docs/screenshots/office.png"><img src="https://raw.githubusercontent.com/EddieEom/paperclip-office/main/docs/screenshots/office.png" width="44%" alt="Paperclip Office 원본의 픽셀 사무실 데모"></a>
</p>

위 이미지는 두 오픈소스 원본 프로젝트에서 제공하는 데모입니다.

</details>

<details>
<summary><strong>Sadie</strong>　모델 추가 학습 실험과 Flutter 대화 앱</summary>

학교 A100 GPU 서버에서 AI Hub 데이터를 JSONL로 가공해 LLaMA 3.1 추가 학습을 시도했습니다. 응답 품질이 개선됐는지는 확인하지 못했습니다.

앱은 Hugging Face Router의 외부 모델을 호출합니다. FastAPI에서 대화 요청자의 채팅방 소유권을 확인하고 최근 메시지와 pgvector로 검색한 문맥을 모델에 전달합니다.

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/login.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/login.png" width="44%" alt="Sadie 로그인 화면"></a>
<a href="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/chat.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie_frontend/main/docs/images/chat.png" width="44%" alt="예시 대화 네 건을 불러온 Sadie 채팅방"></a>
</p>

개발 당시 앱과 서버를 연결해 대화 동작을 확인했습니다. 위 사진은 Flutter 위젯 테스트에서 예시 대화를 불러온 화면입니다. 아래는 로컬 서버의 루트 경로 응답입니다.

<a href="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/server-response.png"><img src="https://raw.githubusercontent.com/EddieEom/Sadie-backend/main/docs/images/server-response.png" width="100%" alt="로컬 서버의 GET / 요청에 대한 HTTP 200 응답"></a>

[백엔드와 학습 실험](https://github.com/EddieEom/Sadie-backend) · [Flutter 앱](https://github.com/EddieEom/Sadie_frontend)

</details>

<details>
<summary><strong>MindBuilder</strong>　사용자 기록으로 다음 행동을 제안하는 프로토타입</summary>

질문에 대한 답변과 사용자 기록을 PostgreSQL에 저장하고, 규칙으로 분석한 결과를 OpenRouter 모델 요청에 연결했습니다. 입력·저장·분석·추천을 분리해 각 단계에서 어떤 정보를 사용하는지 확인했습니다.

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/hos.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/hos.png" width="30%" alt="MindBuilder 대시보드 미리보기"></a>
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/growth.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/growth.png" width="30%" alt="성장 기록 미리보기"></a>
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/archive.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/archive.png" width="30%" alt="기록 보관함 미리보기"></a>
</p>

테스트 데이터가 포함된 Flutter 미리보기입니다. [FastAPI 서버와 구현 범위](https://github.com/EddieEom/MindBuilder)

</details>

**[AI Study Notes](https://github.com/EddieEom/AI-Study-Notes)**　의식·자아·책임에 관한 질문과 재귀적 자기 개선 연구를 읽으며 쓴 개인 노트입니다. 논문에서 관찰한 결과와 가정에 기반한 미래 시나리오를 구분해 기록합니다.

## Applications

### 업무 데이터와 데스크톱

<details>
<summary><strong>학생·과목 학사정보시스템</strong>　Java 21 · Spring Boot · JPA</summary>

웹 폼과 REST API가 같은 서비스에서 학생과 과목 정보를 처리합니다. 과목명과 담당교수를 함께 검색하고 페이지를 이동해도 정렬 기준을 유지합니다. 웹은 세션 쿠키를, REST API는 API 키를 사용합니다.

로컬 시연 중 과목 목록에 삭제 버튼이 빠진 것을 발견했습니다. AI와 화면 코드를 검토해 기존 삭제 기능을 목록에 연결하고 학생·과목 화면의 조작 방식을 맞췄습니다.

<a href="https://github.com/EddieEom/Java_Student-Management-System#readme"><img src="https://raw.githubusercontent.com/EddieEom/Java_Student-Management-System/main/docs/screenshots/erp-courses.webp" width="100%" alt="학사정보시스템에서 과목명과 담당교수로 검색하고 과목을 수정·삭제하는 화면"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/Java_Student-Management-System#readme) · [AI 활용 기록](https://github.com/EddieEom/Java_Student-Management-System#ai를-어떻게-활용했는가)

</details>

<details>
<summary><strong>비디오 대여 관리</strong>　C# · WinForms · SQL Server</summary>

수업의 CRUD 과제를 고객·비디오 등록부터 대여·반납 이력 조회까지 확장했습니다. 여러 화면에서 같은 SQL을 다시 작성하지 않도록 자주 쓰는 JOIN과 집계 쿼리를 저장 프로시저로 묶었습니다. ADO.NET 비동기 호출이 끝나면 화면을 갱신하고, 조회 결과는 ClosedXML로 엑셀에 내보냅니다.

<a href="https://github.com/EddieEom/VideoRentalSystem"><img src="assets/screenshots/video-rental.jpg" width="100%" alt="비디오 대여 관리 프로그램"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/VideoRentalSystem)

</details>

<details>
<summary><strong>여러 문서를 한 창에서 편집하는 메모장</strong>　C# · WinForms MDI</summary>

메뉴 명령을 현재 선택한 자식 창에 전달하도록 구성했습니다. 문서별 파일 입출력과 BeginInvoke를 이용한 화면 갱신을 연습했습니다.

<a href="https://github.com/EddieEom/csharp-winforms-mdi-notepad"><img src="assets/screenshots/mdi-notepad.jpg" width="100%" alt="WinForms MDI 메모장"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/csharp-winforms-mdi-notepad)

</details>

### 웹과 공공데이터

<details>
<summary><strong>CRIMAP INSIGHT</strong>　ASP.NET Core 8 · EF Core · Vue 3 · TypeScript</summary>

경찰청 통계를 연도별로 수집하고 정규화한 뒤 유효성을 검사합니다. 해시로 변경 여부를 확인하고 트랜잭션 안에서 해당 연도 데이터를 교체합니다. 대시보드는 지역별 발생 건수와 유형, 수집 이력을 보여 줍니다. 인구 차이는 보정하지 않았습니다.

<a href="https://github.com/EddieEom/CRIMAP_INSIGHT"><img src="https://raw.githubusercontent.com/EddieEom/CRIMAP_INSIGHT/main/docs/screenshots/01-dashboard.png" width="100%" alt="CRIMAP INSIGHT 범죄 통계 대시보드"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/CRIMAP_INSIGHT)

</details>

<details>
<summary><strong>부산 공영주차장 웹</strong>　JavaScript · MCP · Cloudflare Pages</summary>

공영주차장 목록과 실시간 현황 데이터를 병합해 검색·상세 조회·비교 기능을 만들었습니다. MCP 도구를 OpenRouter 기반 안내 기능에 연결하고 지도 주소 검색과 PWA 업데이트 처리를 보완했습니다.

<a href="https://github.com/EddieEom/Busan_Parking_Website"><img src="assets/screenshots/parking-search.jpg" width="100%" alt="부산 공영주차장 검색 화면"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/Busan_Parking_Website) · [배포 사이트](https://busan-parking-website.pages.dev/)

</details>

## Technical Skills

| 활용 분야 | 프로젝트에서 해 본 일 |
| --- | --- |
| 산업 통신 | Modbus/TCP로 온도 수집 · MQTT로 생산 이벤트 수신 · SignalR과 MX Component로 제어 명령 전달 |
| Windows 앱 | C# WinForms로 HMI 구현 · ScottPlot으로 온도 시각화 · ClosedXML로 조회 결과 출력 |
| 서버 | ASP.NET Core로 설비·통계 API 구현 · Spring Boot와 Spring Security로 학사 관리 웹과 API 인증 구성 · Python FastAPI로 동아리·학습 서비스 연결 |
| 데이터 | SQL Server 저장 프로시저로 반복 쿼리 재사용 · 오류 이력 조회와 갱신에 DB 트랜잭션 적용 · PostgreSQL 학습 이력 설계 · ADO.NET, EF Core, JPA, SQLAlchemy로 데이터 접근 |
| 웹·모바일 | Vue와 TypeScript로 통계 표시 · Thymeleaf와 JavaScript로 관리 화면 구성 · Flutter 앱 실습과 서버 연동 |
| 개발·운영 환경 | Git과 GitHub로 변경 관리 · Docker로 SQL Server 실행 · Linux/WSL과 SSH로 서버 접속 · Swagger로 API 확인 · Render와 Cloudflare Pages 배포 |
| AI 활용 | LLM API와 MCP 연동 · Hugging Face 모델로 문장 분류 · LLaMA 추가 학습 실험 · AI 에이전트 업무 배정 실험 |

**AI와 작업한 방식**　프로젝트 기획, 요구사항 정의, 필요한 데이터 선별과 시스템의 방향 결정은 제가 맡았습니다. AI와 설계 보완·개발 순서를 논의하고 코드 생성·수정 및 오류 분석에 도움을 받았습니다. 오류가 발생하면 먼저 관련 코드와 로직을 살펴보고, 원인을 찾기 어려울 때 오류 로그를 AI와 분석했습니다. 제안받은 코드와 설계를 요구사항에 맞는지 검토해 적용하고 화면·로그·DB 기록을 대조했습니다. MES의 발행 프로세스 재사용 방식은 AI가 제안했으며, 온도 모니터링에서는 AI가 제안한 연결 방식이 실제 학교 네트워크와 맞지 않아 배선과 IP를 직접 확인해 변경했습니다. 독자적으로 모든 코드를 작성했다고 주장하지 않으며, 추가 재연결 코드와 장애 시험에도 AI 도구를 사용했습니다. [세부 기여와 시험 조건](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md#llm-활용과-본인-역할)

## Experience

**제조 현장 경력 1년 1개월** · 생산 설비 운전 및 시제품 생산

### 제조 현장에서 산업용 소프트웨어에 관심을 갖기까지

코로나19 시기 국민취업지원제도를 통해 6개월간 Java 웹 개발 교육을 받으며 게시판 CRUD 웹사이트를 만들었습니다. 코드와 DB가 연결되는 과정에 흥미를 느꼈지만 기초를 더 체계적으로 공부하고 싶어 대학 진학을 결정했고, 학비를 마련하기 위해 제조현장에서 근무했습니다.

LG이노텍 시제품 생산 중 에폭시 도포량을 측정하다 설비의 X축 이동부가 정해진 위치를 벗어나 기구부와 충돌했습니다. 협력업체에 조치를 요청해 프로그램 로직 오류가 원인임을 확인했습니다. 현장에서 프로그램을 수정하는 직원을 보며 설비를 제어하는 소프트웨어를 만들어 보고 싶어졌습니다. 이후 대학에서 가상 프레스 제어 및 실장비 온도 모니터링 프로그램을 제작했습니다.

### CJ제일제당 · 햇반공정파트
**2024.05 – 2024.08**

- 햇반 용기 공급 및 쌀 충전 설비의 시작·정지 조작
- 용기 투입 불량으로 설비 정지 시 용기 걸림 제거
- 설비 고장 시 담당자 조치 완료 후 설비 재가동

### LG이노텍 · 광학솔루션 Actuator 생산기술팀
**2023.06 – 2024.02**

- 마그넷 부착 자동화 설비 운영 및 생산 상태·불량 발생 구간 확인
- 자재 흡착·안착 오류 시 자재 정위치 조치, 알람 해제 및 설비 재가동
- 반복 불량의 발생 구간과 증상을 설비 협력업체에 전달
- HMI에서 에폭시 도포 조건 조정, 도포 중량의 레시피 기준 충족 여부 확인 및 MT 담당자에게 측정 결과 제출
- 시제품 생산 기간에 엔지니어 지정 조건에 따른 도포 설정·시제품 생산
- 바코드 스캔, 오븐 경화 작업 및 MES를 통한 다음 공정 이관

**실물과 MES 수량 대조**　카메라용 OIS 부품 생산 후 제품 바코드를 등록하고 오븐 경화를 거쳐 다음 공정으로 넘겼습니다. 이송 중 마그넷이 떨어질 수 있어 실물 수량을 확인하는 습관이 있었고, 이관 전 실물 수량과 MES 기록을 대조하다 특정 LOT 정보가 누락된 것을 발견했습니다. 후속 설비가 전산 오류로 가동되지 않을 가능성을 고려해 이관을 보류하고 공정 리더에게 보고했습니다. 협력업체와 전산팀의 확인 과정에서 설비에서 특정 LOT 정보가 누락되는 것을 확인했습니다. 직접 전산 오류를 수정한 것은 아니며, 발견·이관 보류·보고와 원인 확인 요청이 본인의 담당 범위였습니다.

**반복 설비 오류 원인 확인**　제품 안착 오류와 마그넷 흡착 각도 이상이 약 1분 간격으로 반복되자, 매번 임시 조치하기보다 피커와 각 제품 안착 위치의 이송 과정을 하나씩 점검했습니다. 증상을 협력업체에 전달해 기구부 좌표값 설정 문제를 확인했고, 협력업체와 위치를 미세 조정한 뒤 연속 생산이 가능해졌습니다.

---

## Education

**한국폴리텍대학 부산캠퍼스 · 소프트웨어융합과**  
2025.03 – 2027.02 졸업 예정　 /　 누적 학점 4.02 / 4.5

**2026 캡스톤 프로젝트 작품 경진대회 동상**  
[디지털 트윈 연동 프레스 공정제어 PLC 프로그램](https://github.com/EddieEom/MES-System)

| 기간 | 교육기관과 과정 |
| --- | --- |
| 2026.09.01 – 10.30 | 한국폴리텍대학 꿈드림공작소 · 인공지능 다관절로봇 제어 프로젝트, 공장자동화(FA) 구축을 위한 시퀀스 제어, 네트워크 프로그래밍 |
| 2022.06 – 2022.12 | 동성인재개발원 · (디지털컨버전스) Java 기반 웹융합 풀스택 개발자 과정 |
| 2017.03 – 2020.02 | 부산공업고등학교 기계과 졸업 |

### 자격증

- **정보처리산업기사** · 한국산업인력공단 · 최종합격 2026.12
- 2종보통운전면허 · 2022.10

## Contact

**엄유준 · Yujun Eom**　 /　 [pom159753@gmail.com](mailto:pom159753@gmail.com)　 /　 [GitHub](https://github.com/EddieEom)　 /　 [메인 프로필로 돌아가기](README.md)
