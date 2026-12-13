<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/eddie-cover-dark.svg">
  <img src="assets/eddie-cover-light.svg" alt="" width="100%">
</picture>

# Eddie Eom · 엄유준

**무엇이 어떻게 움직이는지, 어디까지 맡길 수 있는지.**

제조 현장에서 자동화 설비를 운전했고, 대학에서는 설비 신호가 서버와 DB를 거쳐 작업자 화면에 이르는 과정을 구현했습니다. 지금은 장비와 시스템을 운영하는 일에 관심을 두고, 별도로 AI에 어디까지 일을 맡길 수 있는지 글과 프로토타입으로 살펴봅니다. 춤과 음악은 리듬을 다루는 또 다른 작업입니다.

[작업](#selected-work) · [실험](#experiments) · [탐구와 창작](#notes-and-creative-practice) · [기술 포트폴리오](PORTFOLIO.md)

## Selected Work

### 디지털 트윈 프레스 공정 제어

작업자가 HMI에서 가상 프레스를 조작하고 생산·검사 결과를 조회하는 캡스톤 프로젝트입니다. 제공받은 가상 설비 모델에 HMI, 서버, Gateway, PLC 시뮬레이터를 연결하고 생산 이력 저장을 구성했습니다.

생산 수량이 올라가면 화면, 서버 로그, DB에서 같은 제품을 찾아 대조했습니다. 가상 공정이 멈췄을 때는 MQTT 발행 시간을 나눠 측정했고, 매 이벤트마다 프로세스를 띄우던 방식을 바꾼 뒤 같은 조건으로 다시 실행했습니다. 별도 단절 복구 시험은 브로커에서 Gateway 수신부까지 진행했습니다. **교내 캡스톤 경진대회 동상.**

[저장소](https://github.com/EddieEom/MES-System) · [시연](https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4) · [MQTT 시험 기록](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md)

### SIG-5560 온도 모니터링

온도 계측기의 값을 Modbus/TCP로 읽어 WinForms 그래프와 알람 이력에 표시하는 개인 프로젝트입니다. 계측기 연결, 온도 수집, 고온 판정, SQL Server 기록, 카카오톡 알림을 연결했습니다. 실장비 한 대에서 고온 알람 세 건의 발생·확인·복귀와 발송 결과를 화면, DB, 수신 메시지에서 대조했습니다.

[저장소](https://github.com/EddieEom/Temperature_ModBus) · [실장비 시험](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md) · [문제 해결 기록](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/troubleshooting.md)

[VIPA 영어 학습 앱 팀 작업](docs/VIPA_README.md)과 그 밖의 프로젝트는 [기술 포트폴리오](PORTFOLIO.md)에 정리했습니다.

## Experiments

- **[MindBuilder](https://github.com/EddieEom/MindBuilder) · 프로토타입.** 사용자가 남긴 기록을 바탕으로 다음 질문과 행동을 제안합니다. 화면 일부는 고정 테스트 데이터를 사용하며, 분석 기준과 전체 흐름은 추가 검증이 필요합니다.
- **로컬 AI 에이전트 · 실험 중.** 사람이 실행 시점을 정하고 업무 결과를 검수하는 구성을 살펴봅니다. 업무 배정, 실행 권한, 결과 승인에서 사람이 맡을 일을 구체화하는 실험입니다. [Paperclip 포크](https://github.com/EddieEom/paperclip) · [Office 포크](https://github.com/EddieEom/paperclip-office)

## Notes and Creative Practice

**[AI Study Notes](https://github.com/EddieEom/AI-Study-Notes)**에는 AI에 관한 질문과 가설을 기록합니다. [이해하는 듯한 답변과 주관적 경험을 구별할 수 있을까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/consciousness-self-and-responsibility.md) [AI가 더 나은 AI를 만드는 과정이 반복된다면 인간의 통제권과 선택권은 어떻게 바뀔까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/recursive-self-improvement-and-civilization.md)

춤에서는 같은 비트에 움직임을 달리 얹어 봅니다. 음악을 만들 때는 가사를 고치고, 보컬의 음역과 프레이징을 바꿔 들어 봅니다. 글과 영상에서는 질문을 인물의 선택이나 장면으로 옮겨 봅니다. 생성형 AI로 비교할 수 있는 초안을 만들고, 어떤 표현을 남길지는 직접 정합니다.

## Working With AI

기능을 기획할 때 화면과 데이터 흐름을 먼저 정합니다. AI에는 구현 방법의 초안, 메서드 작성, 디버깅 후보를 요청합니다. 적용 여부는 실행 결과를 보고 판단합니다. MES의 MQTT 작업처럼 AI가 수정 코드와 시험 작성에 관여한 경우에는 [도움을 받은 범위와 실행 조건](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md#llm-활용과-본인-역할)도 기록합니다.

## Background

기계과에서 출발해 LG이노텍과 CJ제일제당에서 생산 설비를 운전했습니다. 한국폴리텍대학 부산캠퍼스 소프트웨어융합과에서 설비 통신, 데이터베이스, 네트워크를 공부했습니다. 지금은 설비와 IT 인프라의 상태를 관찰하고, 기록을 바탕으로 이상 원인을 찾는 운영 업무에 관심이 있습니다.

[경력·학력·수상 및 전체 기술 포트폴리오](PORTFOLIO.md)
