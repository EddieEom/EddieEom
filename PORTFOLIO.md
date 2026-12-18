# 엄유준 · Yujun Eom

**제조 현장 경험을 갖춘 산업용 소프트웨어 엔지니어**

LG이노텍과 CJ제일제당에서 생산 설비를 운전하며 공정 이상을 확인하고 관계자와 함께 문제를 해결했습니다. 이후 대학에서 C# 기반 HMI, PLC 시뮬레이터 제어, 산업용 통신 및 설비 모니터링 프로그램을 구현했습니다. 현장에서 확인한 문제를 소프트웨어의 기능과 데이터 흐름으로 연결하고, 실제 실행 결과와 기록을 대조하는 데 집중하고 있습니다.

**부산 · 소프트웨어 엔지니어**  
[Email](mailto:pom159753@gmail.com) · [GitHub](https://github.com/EddieEom) · [메인 프로필](README.md)

| 제조 현장 경력 | 전공 | 자격 및 수상 |
| --- | --- | --- |
| 1년 1개월 · LG이노텍 / CJ제일제당 (계약직) | 한국폴리텍대학 부산캠퍼스 소프트웨어융합과 · 4.02 / 4.5 · 2027.02 졸업 예정 | 정보처리산업기사 최종합격(2026.12) · 2026 교내 캡스톤 경진대회 동상 |

**대표 작업:** [프레스 공정제어](https://github.com/EddieEom/MES-System) · [산업용 온도 모니터링](https://github.com/EddieEom/Temperature_ModBus)

[핵심 역량](#핵심-역량) · [경력](#experience) · [대표 프로젝트](#projects) · [팀 프로젝트](#team-projects) · [기술 경험](#technical-skills) · [학력·수상·자격](#education) · [기타 프로젝트](#applications) · [AI 실험](#ai-lab)

## 핵심 역량

| 분야 | 경험과 확인된 결과 |
| --- | --- |
| 제조공정 및 현장 문제 대응 | 머신비전 검사 화면으로 도포 이상 발견, 설비 정지·재측정·조치 후 생산 재개. MES LOT 누락 발견 및 이관 보류·보고. |
| 설비 제어 및 산업용 통신 | PLC 시뮬레이터의 M 디바이스 제어, MQTT 발행 지연 분석 및 프로세스 재사용, 실제 온도 계측기와 Modbus/TCP 연결. |
| 데이터 검증 | 5개 LOT·300EA 가상 생산의 HMI·서버 로그·DB 기록 대조, 실장비 고온 알람 3건의 화면·SQL 이력·카카오톡 메시지 비교. |
| 협업 및 기록 | 설비 협력업체·공정 엔지니어와 증상 및 레시피 공유, 교대 인수인계, LOT·잔량 기록, 팀 프로젝트의 역할 조율 및 Git 병합 충돌 해결. |

## Experience

### CJ제일제당 · 햇반공정파트
**2024.05 – 2024.08 · 계약직 · 생산 설비 운전**

- 햇반 용기 공급 및 쌀 충전 설비의 시작·정지 조작
- 용기 투입 불량으로 정지한 설비의 걸림 제거 및 담당자 조치 완료 후 재가동

### LG이노텍 · 광학솔루션 Actuator 생산기술팀
**2023.06 – 2024.02 · 계약직 · 양산 설비 운전 및 시제품 생산**

아이폰 카메라용 OIS 부품의 에폭시 디스펜싱·마그넷 부착·오븐 경화 공정을 수행했습니다.

- 자동화 설비 운전, 머신비전 검사 화면 모니터링, 자재 흡착·안착 오류 및 알람 대응
- 생산 바코드 등록 및 MES 이관 전 실물과 전산 기록 확인
- 공정 엔지니어에게 생산 레시피를 요청하고 협력업체에 설비 셋업을 요청. 도포량 설정 후 시제품을 생산하여 신뢰성 테스터에게 전달
- 반복 불량 및 신규 설비 셋업 특이사항을 교대 근무자에게 인수인계하고, 에폭시 폐기 시 LOT 정보와 잔량을 엑셀로 기록

#### 현장 문제 해결 성과

- 머신비전 검사 화면에서 도포 부족 발견 → 10회 재측정 및 배럴 교체 → 레시피 기준 도포량 확인 후 생산 재개.
- 실물과 MES LOT 기록 불일치 발견 → 다음 공정 이관 보류·보고 → 협력업체 및 전산팀의 누락 구간 확인.
- 약 1분 간격의 반복 설비 오류 → 이송 과정 점검 및 협력업체와 설정값 조정 → 정상 생산 재개.

<details>
<summary>현장 문제 해결 사례 4건 · STAR 상세 기록</summary>

**머신비전 검사 화면에서 반복 도포 부족 발견 및 생산 정상화**

- **상황(S):** 머신비전 검사 화면에서 에폭시가 부족하게 도포되는 현상이 반복되었습니다.
- **과제(T):** 도포량 부족의 원인을 확인하고 레시피 기준을 충족한 뒤 생산을 재개해야 했습니다.
- **행동(A):** 설비를 정지하고 공정 리더에게 보고했습니다. 자동 도포량 측정 기능으로 10회 재측정한 후 배럴을 분리해 확인했습니다. 해동 부족으로 니들이 막혀 도포량이 불안정해진 것을 확인하고 충분히 해동된 배럴로 교체했습니다.
- **결과(R):** 재측정에서 레시피에 설정된 양이 일정하게 도포되는 것을 확인했습니다. 설비 재가동 후 머신비전 검사 화면에서도 적정량의 도포를 확인한 뒤 생산을 이어갔습니다.

**MES LOT 정보 누락 발견 및 후속 공정 이관 보류**

- **상황(S):** 오븐 경화 후 실물은 모두 있었지만 MES에는 특정 LOT 정보가 등록되지 않았습니다.
- **과제(T):** 전산 기록이 누락된 제품이 다음 공정으로 이관되지 않도록 해야 했습니다.
- **행동(A):** 실물 수량과 MES 기록을 대조해 누락을 발견하고, 이관을 보류한 뒤 공정 리더에게 보고했습니다.
- **결과(R):** 설비 협력업체와 전산팀의 확인 과정에서 설비에서 특정 LOT 정보가 누락되고 있음을 확인했습니다. 본인은 발견·이관 보류·보고를 담당했으며 전산 오류의 직접 수정은 담당하지 않았습니다.

**1분 간격으로 반복되던 마그넷 부착 설비 오류 해결**

- **상황(S):** 제품 안착 오류와 마그넷 흡착 각도 이상이 약 1분 간격으로 반복되어 임시 조치만으로는 안정적인 생산이 어려웠습니다.
- **과제(T):** 오류가 발생하는 이송 구간과 근본 원인을 확인해야 했습니다.
- **행동(A):** 피커에서 제품 안착 위치까지 이송 과정을 하나씩 점검하고 증상을 설비 협력업체에 전달했습니다. 함께 기구부의 좌표값 설정 문제를 확인하고 위치를 조정했습니다.
- **결과(R):** 반복 오류가 해소되어 안정적으로 생산을 이어갈 수 있었습니다.

**시제품 생산 중 설비 이동부 충돌 원인 확인**

- **상황(S):** 시제품 생산 중 에폭시 도포량을 측정하다 X축 이동부가 정상 위치를 벗어나 기구부와 충돌했습니다.
- **과제(T):** 이상 동작의 원인을 확인하기 위해 설비 담당자의 조치가 필요했습니다.
- **행동(A):** 설비 협력업체에 조치를 요청했습니다.
- **결과(R):** 협력업체의 확인을 통해 프로그램 로직 오류가 원인임을 알게 되었습니다. 현장에서 프로그램을 수정해 문제를 해결하는 모습을 보며 산업용 소프트웨어 개발에 대한 관심을 구체화했습니다. 본인이 직접 로직을 수정한 것은 아닙니다.

</details>

## Projects

### 01 · [디지털 트윈 기반 프레스 공정 제어](https://github.com/EddieEom/MES-System)

**2026.09 – 2026.11 · 한국폴리텍대학 캡스톤 · 개인 프로젝트 · 2026 교내 경진대회 동상**

**개요:** 작업지시별 가상 프레스 운전, 생산수량·LOT·수율·검사 결과를 관리하는 HMI와 설비 연동 시스템.

**기술:** C# · WinForms · ASP.NET Core · SignalR · MX Component · Python · MQTT · MSSQL · GX Works2 / GX Simulator2 · MELSOFT Gemini

**본인 역할:** 요구사항 정의, 계층별 역할과 데이터 흐름 설계, HMI·서버·Gateway·PLC 시뮬레이터 연동 및 검증. ㈜퍼씨엠에서 제공받은 가상 설비 모델 활용. AI와 DB 설계 및 코드 구현을 보완했습니다.

- HMI 시작·정지·알람 초기화 명령을 서버와 Gateway를 거쳐 M0·M1·M2로 전달하고 D110·D111의 상태값 조회.
- 가상 설비의 이동·검사 이벤트를 Python과 MQTT로 발행하고 서버 및 DB에 반영.

**문제 해결 · 제품 이동 시 반복 정지하는 공정의 MQTT 병목 분석**

- **상황(S):** 가상 공정의 특정 구간에서 통신 지연 오류와 시뮬레이션 정지가 반복됨.
- **과제(T):** 제어와 생산 데이터 수집을 유지하면서 정지 원인을 분리하고 정상적인 공정 진행을 확인해야 함.
- **행동(A):** PLC 갱신 주기 조정 후에도 문제가 지속되어 Python 발행 함수에 측정 코드를 추가. 매번 외부 프로그램 종료를 기다리는 구간을 확인하고 AI의 수정안을 검토해 발행 프로세스를 유지·재사용하도록 변경.
- **결과(R):** 두 토픽의 Python 호출 기록이 각각 5,645.37ms → 3.84ms, 5,504.06ms → 1.88ms로 변경되었으며 기존 정지 구간을 다시 통과함. 종료 조건이 다른 호출 구간 측정값으로 종단 간 지연이나 개선 배수는 아님.

**검증 및 성과**

- 개발 당시 5개 LOT·300EA 가상 생산에서 HMI 수량·서버 로그·MSSQL 기록을 직접 대조하여 생산수량과 LOT 불일치가 없음을 확인. 당시 회고이며 전량 원본 로그는 공개 저장소에 별도 첨부되지 않음.
- 별도의 AI 활용 MQTT 수신 시험에서 1분간 60,000건 및 단절 중 추가 100건을 발행해 복구 후 고유 ID 60,100건, 누락·중복 각각 0건 확인. 시험용 Linux 브로커 → Gateway 수신부만 포함하며 실제 PLC·DB·Windows HMI는 제외.
- 실물 PLC 연동 및 장시간 생산은 별도 검증 대상.

[프로젝트 README 및 STAR 상세 기록](https://github.com/EddieEom/MES-System#설비-제어-및-mqtt-발행-지연-문제-해결) · [26초 시연 영상](https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4) · [본인 역할과 검증 범위](https://github.com/EddieEom/MES-System/blob/main/docs/project-ownership-and-communication.md) · [MQTT 시험 원본](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-result-60000.json)

<details>
<summary>실행 화면 · 시스템 구조 · 추가 시험 기록</summary>

<a href="https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4"><img src="assets/screenshots/mes-hmi.jpg" width="100%" alt="프레스 생산 관리 HMI · 시연 영상 열기"></a>

<a href="assets/mes-flow.svg"><img src="assets/mes-flow.svg" width="100%" alt="가상 프레스 생산 이벤트 수집 경로 · Gemini → MQTT → Gateway → API → SQL Server"></a>

첫 복구 시험에서는 브로커가 세션을 보관하지 않아 실패했습니다. 시험용 브로커에서 지속 세션을 활성화한 뒤 재구독과 수신 결과를 확인했습니다.

[시험 조건과 AI 활용 범위](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md)

</details>

### 02 · [산업용 온도 모니터링](https://github.com/EddieEom/Temperature_ModBus)

**2026.11 · 한국폴리텍대학 · 개인 프로젝트 · 실장비 1대**

**개요:** SIG-5560 계측기와 PT100 센서의 온도를 실시간으로 수집하고, 고온 알람과 작업자 확인·정상 복귀 이력을 관리하는 Windows 프로그램.

**기술:** C# · .NET 8 · WinForms · Modbus/TCP · ScottPlot · MSSQL · 카카오톡 API

**본인 역할:** 필요한 기능 정의, 장비·PC 네트워크 확인, 실장비 연결 및 시험, 화면·DB·카카오톡 결과 대조. AI와 설계 및 C#·SQL 코드 구현을 보완했습니다.

**문제 해결 · 실제 계측기와 TCP 연결 실패**

- **상황(S):** AI가 제안한 학교 스위치 연결 방식에서 spFinder 장비 검색 및 TCP 접속에 실패함.
- **과제(T):** 실제 네트워크에서 계측기 IP를 식별해 온도 데이터 수신을 확인해야 함.
- **행동(A):** 배선과 ipconfig를 점검해 노트북 유선 인터페이스의 169.254 대역 주소를 확인. 기존 연결 대신 계측기를 공유기에 직접 연결하고 DHCP 목록에서 장비 IP를 확인한 뒤 WinForms에 입력해 통신함.
- **결과(R):** Modbus/TCP로 실제 센서의 25.0℃ 온도를 수신하고 실시간 그래프에 표시함. 이후 고온 판정·이력 저장·카카오톡 알림 기능을 실장비에서 확인함.

**구현 및 검증**

- 80℃ 이상 연속 3회 수신 시 고온, 40℃ 이하 연속 3회 수신 시 정상 복귀 판정. 작업자 확인 시각과 복귀 시각을 별도로 기록.
- 세 건의 실제 고온 알람 번호·온도·발생 시각이 SQL 이력 화면 및 카카오톡 메시지와 일치.
- [Modbus/TCP 수신 코드](https://github.com/EddieEom/Temperature_ModBus/blob/main/Temperature_Modbus/MainForm.cs#L93-L160)에서 요청·응답 트랜잭션 ID 대조. TCP 단절도 별도 시험.
- [SQL 저장 프로시저](https://github.com/EddieEom/Temperature_ModBus/blob/main/SQL/%EC%98%A4%EB%A5%98%20%EC%95%8C%EB%9E%8C%20%EC%A0%80%EC%9E%A5%20%ED%94%84%EB%A1%9C%EC%8B%9C%EC%A0%80.sql#L30-L72)에서 기존 오류 조회 및 등록·복귀 갱신을 트랜잭션 처리.

[프로젝트 README](https://github.com/EddieEom/Temperature_ModBus) · [실장비 검증 기록](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md) · [문제 해결 과정](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/troubleshooting.md)

<details>
<summary>실장비 실행 화면 · 알람 19번 확인 기록</summary>

<a href="https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md"><img src="https://raw.githubusercontent.com/EddieEom/Temperature_ModBus/main/docs/images/monitoring/high-temperature-count.png" width="100%" alt="SIG-5560 실시간 온도 그래프 · 고온 판정"></a>

| 알람 19번 | 기록 |
| --- | --- |
| 발생 | 16:07:35 · 93.6℃ |
| 작업자 확인 | 16:08:00 |
| 정상 복귀 | 16:08:19 · 확인 후 19초 |

19초는 시험에서 관찰된 확인 시각과 정상 복귀 시각의 차이이며 처리 속도 개선 수치가 아닙니다.

</details>

## Team Projects

### 03 · [HelloWorld · 동아리 운영 플랫폼](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd)

**2026.06 – 2026.10 · 한국폴리텍대학 · 약 10명 · 백엔드 팀장**

**개요:** 회원·게시판·일정·채팅 관리가 가능한 동아리 SNS 앱.

**기술:** Python · FastAPI · PostgreSQL · SQLAlchemy · WebSocket

**본인 역할:** 팀 내 요구사항·서버 구조·DB 설계 방향 결정, 백엔드 작업 분담, 연동 및 기능 통합. 팀원 담당 구현과 구분합니다.

**문제 해결 · 설계 및 개발 순서 조율, Git 병합 충돌 대응**

- **상황(S):** 프로젝트 초기 프론트엔드와 백엔드 팀의 설계·구현 순서에 의견 차이가 있었습니다. 이후 일부 팀원의 구현이 지연되면서 담당 코드에 직접 개입했다가 Git 병합 충돌이 발생했습니다.
- **과제(T):** 팀별 역할과 진행 순서를 합의하고 충돌을 해결하면서 협업 흐름을 유지해야 했습니다.
- **행동(A):** 각 팀의 작업 방향과 우선순위를 공유하고 설계·구현 범위를 협의했습니다. 충돌은 커밋 내역과 코드 변경 사항을 대조해 해결했습니다. 이후 팀원의 진행 상황을 먼저 확인하고 코드 수정 전 변경 내용을 논의하도록 작업 방식을 바꿨습니다.
- **결과(R):** 팀별 역할과 진행 순서를 합의했으며 병합 충돌을 해결했습니다. 이후 담당자와 사전에 변경 사항을 공유하며 협업했습니다. 일정 개선율은 별도로 산정하지 않았습니다.

**구현 및 검증:** 날짜가 있는 공지와 개인 일정을 월별·일별 조회에서 통합. 여러 날에 걸친 공지는 시작일·종료일을 비교하여 해당 기간에 표시. 로컬 PostgreSQL에서 일정 등록(201)과 일별 조회(200)의 제목·시간이 일치하는 것을 확인했습니다. 테스트 DB에서 승인 상태를 직접 설정했습니다.

[개인 역할 및 협업 회고](docs/HelloWorld.md#협업-문제-해결-star) · [일정 조회 코드](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd/blob/main/app/crud/crud_schedule.py)

<details>
<summary>일정 API 및 실제 응답</summary>

<a href="assets/screenshots/club-schedules.png"><img src="assets/screenshots/club-schedules.png" width="100%" alt="HelloWorld 일정 등록·조회·수정·삭제 API"></a>
<a href="assets/screenshots/club-daily.png"><img src="assets/screenshots/club-daily.png" width="100%" alt="동아리 발표 준비 일정을 등록하고 일별 조회한 실제 응답"></a>

[재현 절차](docs/HelloWorld.md)

</details>

### 04 · [VIPA · 사용자 수준별 맞춤 영어 학습](https://github.com/VipaForENG/Vipa_backend)

**2026.03 – 2026.06 · 한국폴리텍대학 · 팀장 / 백엔드 담당 · 3명 → 2명**

**개요:** 영어 수준 평가·취약점 분석·수준별 AI 회화 학습 앱.

**기술:** Python · FastAPI · PostgreSQL · SQLAlchemy · Flutter 연동 · Render · Supabase

**본인 역할:** 공동 기획, 팀장, 백엔드 전반 및 DB·API 설계, 초기 Flutter 구조 구성과 프론트엔드·백엔드 연동 지원. 처음 디자인·프론트·백엔드 각 1명으로 구성했으나 팀원 1명의 조기취업으로 2명으로 진행했고 프론트 팀원이 디자인을 함께 담당했습니다.

**설계 과제 · 반복 레벨 평가와 회화 데이터를 연결**

- **상황(S):** 사용자가 레벨 테스트를 여러 번 수행할 수 있고, 회화는 현재 평가 수준을 활용해야 하는 학습 흐름이었습니다.
- **과제(T):** 최신 등급과 과거 시험 결과를 함께 보존하면서 이후 회화 요청에 현재 등급을 전달해야 했습니다.
- **행동(A):** 현재 등급과 회차별 분석 데이터를 구분해 저장하고 대화 데이터를 세션과 턴으로 나누었습니다. 구조화된 AI 응답을 학습 기록과 연결하고 프론트엔드 요청·응답 형식을 맞췄습니다.
- **결과(R):** 앱에서 레벨 테스트 → 평가 결과 저장 → 맞춤 시나리오 생성 → 회화로 이어지는 흐름을 확인했습니다.

AI Hub 영어 문장은 기존 Hugging Face 모델을 이용해 CEFR A1~C2 수준으로 분류했습니다. 직접 모델을 재학습한 작업과 구분합니다.

[담당 범위·설계 과정](docs/VIPA_README.md) · [팀 프론트엔드](https://github.com/VipaForENG/Vipa_frontend)

<details>
<summary>팀 앱의 레벨 테스트 및 회화 화면</summary>

<p align="center">
<a href="assets/screenshots/vipa-test.jpg"><img src="assets/screenshots/vipa-test.jpg" width="44%" alt="VIPA 팀 앱의 레벨 테스트 화면"></a>
<a href="assets/screenshots/vipa-conversation.jpg"><img src="assets/screenshots/vipa-conversation.jpg" width="44%" alt="VIPA 팀 앱의 회화 화면"></a>
</p>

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


### AI와 작업한 방식

프로젝트 기획, 요구사항 정의, 필요한 데이터 선별과 시스템의 방향 결정은 제가 맡았습니다. AI와 설계 보완·개발 순서를 논의하고 코드 생성·수정 및 오류 분석에 도움을 받았습니다. 오류가 발생하면 먼저 관련 코드와 로직을 살펴보고, 원인을 찾기 어려울 때 오류 로그를 AI와 분석했습니다. 제안받은 코드와 설계를 요구사항에 맞는지 검토해 적용하고 화면·로그·DB 기록을 대조했습니다. MES의 발행 프로세스 재사용 방식은 AI가 제안했으며, 온도 모니터링에서는 AI가 제안한 연결 방식이 실제 학교 네트워크와 맞지 않아 배선과 IP를 직접 확인해 변경했습니다. 독자적으로 모든 코드를 작성했다고 주장하지 않으며, 추가 재연결 코드와 장애 시험에도 AI 도구를 사용했습니다. [세부 기여와 시험 조건](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md#llm-활용과-본인-역할)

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


## Applications

| 프로젝트 | 개발 기간 | 주요 구현 |
| --- | --- | --- |
| [비디오 대여 관리](https://github.com/EddieEom/VideoRentalSystem) | 2026.06 – 09 | C#·MSSQL 대여·반납 및 이력 관리 |
| [학사정보 관리](https://github.com/EddieEom/Java_Student-Management-System) | 2026.10 – 12 | Java·Spring Boot 학생·과목 정보 관리 및 REST API |
| [MDI 메모장](https://github.com/EddieEom/csharp-winforms-mdi-notepad) | 2026.05 | C#·WinForms 다중 문서 편집·저장 |
| [지역별 범죄 통계](https://github.com/EddieEom/CRIMAP_INSIGHT) | 2026.10 | ASP.NET Core·Vue 공공데이터 수집·조회·비교 |
| [부산 공영주차장 웹](https://github.com/EddieEom/Busan_Parking_Website) | 2026.10 | JavaScript·Node.js·MCP 기반 주차장 안내 |

### 업무 데이터와 데스크톱

<details>
<summary><strong>학생·과목 학사정보시스템</strong>　2026.10 – 12 · Java 21 · Spring Boot · JPA</summary>

웹 폼과 REST API가 같은 서비스에서 학생과 과목 정보를 처리합니다. 과목명과 담당교수를 함께 검색하고 페이지를 이동해도 정렬 기준을 유지합니다. 웹은 세션 쿠키를, REST API는 API 키를 사용합니다.

로컬 시연 중 과목 목록에 삭제 버튼이 빠진 것을 발견했습니다. AI와 화면 코드를 검토해 기존 삭제 기능을 목록에 연결하고 학생·과목 화면의 조작 방식을 맞췄습니다.

<a href="https://github.com/EddieEom/Java_Student-Management-System#readme"><img src="https://raw.githubusercontent.com/EddieEom/Java_Student-Management-System/main/docs/screenshots/erp-courses.webp" width="100%" alt="학사정보시스템에서 과목명과 담당교수로 검색하고 과목을 수정·삭제하는 화면"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/Java_Student-Management-System#readme) · [AI 활용 기록](https://github.com/EddieEom/Java_Student-Management-System#ai를-어떻게-활용했는가)

</details>

<details>
<summary><strong>비디오 대여 관리</strong>　2026.06 – 09 · C# · WinForms · SQL Server</summary>

수업의 CRUD 과제를 고객·비디오 등록부터 대여·반납 이력 조회까지 확장했습니다. 여러 화면에서 같은 SQL을 다시 작성하지 않도록 자주 쓰는 JOIN과 집계 쿼리를 저장 프로시저로 묶었습니다. ADO.NET 비동기 호출이 끝나면 화면을 갱신하고, 조회 결과는 ClosedXML로 엑셀에 내보냅니다.

<a href="https://github.com/EddieEom/VideoRentalSystem"><img src="assets/screenshots/video-rental.jpg" width="100%" alt="비디오 대여 관리 프로그램"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/VideoRentalSystem)

</details>

<details>
<summary><strong>여러 문서를 한 창에서 편집하는 메모장</strong>　2026.05 · C# · WinForms MDI</summary>

메뉴 명령을 현재 선택한 자식 창에 전달하도록 구성했습니다. 문서별 파일 입출력과 BeginInvoke를 이용한 화면 갱신을 연습했습니다.

<a href="https://github.com/EddieEom/csharp-winforms-mdi-notepad"><img src="assets/screenshots/mdi-notepad.jpg" width="100%" alt="WinForms MDI 메모장"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/csharp-winforms-mdi-notepad)

</details>

### 웹과 공공데이터

<details>
<summary><strong>CRIMAP INSIGHT</strong>　2026.10 · ASP.NET Core 8 · EF Core · Vue 3 · TypeScript</summary>

경찰청 통계를 연도별로 수집하고 정규화한 뒤 유효성을 검사합니다. 해시로 변경 여부를 확인하고 트랜잭션 안에서 해당 연도 데이터를 교체합니다. 대시보드는 지역별 발생 건수와 유형, 수집 이력을 보여 줍니다. 인구 차이는 보정하지 않았습니다.

<a href="https://github.com/EddieEom/CRIMAP_INSIGHT"><img src="https://raw.githubusercontent.com/EddieEom/CRIMAP_INSIGHT/main/docs/screenshots/01-dashboard.png" width="100%" alt="CRIMAP INSIGHT 범죄 통계 대시보드"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/CRIMAP_INSIGHT)

</details>

<details>
<summary><strong>부산 공영주차장 웹</strong>　2026.10 · JavaScript · MCP · Cloudflare Pages</summary>

공영주차장 목록과 실시간 현황 데이터를 병합해 검색·상세 조회·비교 기능을 만들었습니다. MCP 도구를 OpenRouter 기반 안내 기능에 연결하고 지도 주소 검색과 PWA 업데이트 처리를 보완했습니다.

<a href="https://github.com/EddieEom/Busan_Parking_Website"><img src="assets/screenshots/parking-search.jpg" width="100%" alt="부산 공영주차장 검색 화면"/></a>

[소스코드와 상세 기록](https://github.com/EddieEom/Busan_Parking_Website) · [배포 사이트](https://busan-parking-website.pages.dev/)

</details>


## AI Lab

| 프로젝트 | 개발 기간 | 역할 및 범위 |
| --- | --- | --- |
| [AI Company Lab](https://github.com/EddieEom/paperclip) | 2026.12 – 현재 | 오픈소스 구축 및 승인 제어 검증 |
| [Sadie](https://github.com/EddieEom/Sadie-backend) | 2026.03 – 04 | Python 백엔드·AI 대화 및 기존 모델 추가 학습 실험 |
| [MindBuilder](https://github.com/EddieEom/MindBuilder) | 2026.07 – 09 | Python·Flutter 사용자 기록 기반 활동 추천 |

### AI Company Lab · 구축 중

**2026.12 – 현재 · 개인 프로젝트 · TypeScript · Node.js · PostgreSQL**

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
<summary><strong>Sadie</strong>　2026.03 – 04 · AI 대화 앱 및 모델 추가 학습 실험</summary>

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
<summary><strong>MindBuilder</strong>　2026.07 – 09 · 사용자 기록 기반 행동 추천</summary>

질문에 대한 답변과 사용자 기록을 PostgreSQL에 저장하고, 규칙으로 분석한 결과를 OpenRouter 모델 요청에 연결했습니다. 입력·저장·분석·추천을 분리해 각 단계에서 어떤 정보를 사용하는지 확인했습니다.

<p align="center">
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/hos.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/hos.png" width="30%" alt="MindBuilder 대시보드 미리보기"></a>
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/growth.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/growth.png" width="30%" alt="성장 기록 미리보기"></a>
<a href="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/archive.png"><img src="https://raw.githubusercontent.com/EddieEom/MindBuilder/main/frontend/artifacts/previews/archive.png" width="30%" alt="기록 보관함 미리보기"></a>
</p>

테스트 데이터가 포함된 Flutter 미리보기입니다. [FastAPI 서버와 구현 범위](https://github.com/EddieEom/MindBuilder)

</details>

**[AI Study Notes](https://github.com/EddieEom/AI-Study-Notes)**　의식·자아·책임에 관한 질문과 재귀적 자기 개선 연구를 읽으며 쓴 개인 노트입니다. 논문에서 관찰한 결과와 가정에 기반한 미래 시나리오를 구분해 기록합니다.


## Contact

**엄유준 · Yujun Eom**　 /　 [pom159753@gmail.com](mailto:pom159753@gmail.com)　 /　 [GitHub](https://github.com/EddieEom)　 /　 [메인 프로필로 돌아가기](README.md)
