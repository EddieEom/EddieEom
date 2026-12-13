<div align="center">
  <img src="assets/identity-banner.svg" width="100%" alt="Eddie Eom — Understand systems. Question intelligence. Create possibilities." />

  <h1>엄유준 · Yoojun Eom</h1>

  <p><strong>Software · Industrial Systems · AI</strong></p>
  <p>
    <a href="PORTFOLIO.md">Portfolio</a> ·
    <a href="https://github.com/EddieEom/AI-Study-Notes">AI Study Notes</a>
  </p>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring" />
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT" />
</p>

공장에서 설비를 운전할 때는 다음 공정으로 넘길 수량과 전산 기록을 맞춰 봤습니다. 대학에서 생산 관리 화면을 만들면서는 그 숫자가 만들어지는 과정을 따라가 봤습니다. **제품 하나가 화면의 숫자 1이 되기까지, 어떤 기록이 남을까?**

지금은 설비와 IT 인프라가 어떻게 돌아가는지, 그중 어떤 일을 AI에 맡길 수 있을지 탐구합니다.

## Selected work

### [Digital Twin MES](https://github.com/EddieEom/MES-System)　·　가상 프레스가 멈춘 이유

처음엔 PLC 갱신 주기를 의심했습니다. 주기를 바꿔도 같은 구간에서 멈추길래, 생산 이벤트를 보내는 코드에 시간을 찍어 봤습니다. 메시지 한 건마다 외부 프로그램을 실행하고 종료를 기다리고 있었습니다.

발행 프로세스 하나를 계속 쓰도록 바꾸자 **같은 조건에서 멈추던 구간을 통과했습니다.**

- **담당**　제공받은 가상 설비에 HMI·서버·Gateway·PLC 시뮬레이터 연동, 생산 이력 저장과 조회
- **결과**　2026 교내 캡스톤 프로젝트 경진대회 동상

[시연 영상](https://github.com/EddieEom/MES-System/blob/main/docs/media/hmi-gemini-demo.mp4)　 [MQTT 단절·복구 시험](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md)

### [Temperature Monitor](https://github.com/EddieEom/Temperature_ModBus)　·　알람 확인과 정상 복귀 사이의 19초

고온 알람을 확인하면 바로 정상으로 표시해도 될까요? 19번 알람의 기록을 보면 작업자는 `16:08:00`에 확인을 눌렀고, 온도는 `16:08:19`에 복귀 조건을 충족했습니다. 두 시각을 따로 저장해 작업자의 대응과 장비 상태를 각각 확인할 수 있게 했습니다.

- **구현**　SIG-5560 계측기에서 Modbus/TCP로 온도를 읽어 실시간 그래프, SQL 이력, 카카오톡 알림 연결
- **검증**　계측기 한 대에서 고온 알람 세 건의 발생 시각과 온도를 화면·DB·수신 메시지에서 대조

[실장비 시험 기록](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/verification.md)　 [문제 해결 과정](https://github.com/EddieEom/Temperature_ModBus/blob/main/docs/troubleshooting.md)

## AI experiments

**AI가 다음 행동을 추천하려면 어떤 기록을 먼저 보여줘야 할까?**  
[MindBuilder](https://github.com/EddieEom/MindBuilder)에서 사용자 답변을 저장하고, 규칙으로 정리한 정보를 언어 모델에 전달하는 흐름을 설계했습니다. 일부 화면에 테스트 데이터를 쓰는 개인 프로토타입입니다.

**어디까지 자동으로 실행하고, 어디서 내 승인을 받아야 할까?**  
[Paperclip](https://github.com/EddieEom/paperclip)과 [Paperclip Office](https://github.com/EddieEom/paperclip-office)를 로컬에서 연결해 에이전트에게 일을 배정하고 실행 권한을 나누는 방식을 실험하고 있습니다.

제 작업에서도 이 경계를 정합니다. MES에서는 증상과 로그를 바탕으로 AI가 제안한 수정 코드를 적용하고, 직접 같은 조건에서 다시 실행했습니다. [AI의 기여와 시험 범위](https://github.com/EddieEom/MES-System/blob/main/docs/validation/mqtt-reliability.md#llm-활용과-본인-역할)를 함께 기록했습니다.

## Writing

- [AI가 이해하는 것처럼 답한다면, 실제로 이해했다고 볼 수 있을까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/consciousness-self-and-responsibility.md)
- [AI가 더 나은 AI를 만들게 되면, 누가 기술의 방향을 결정할까?](https://github.com/EddieEom/AI-Study-Notes/blob/main/notes/recursive-self-improvement-and-civilization.md)

---

LG이노텍 · CJ제일제당 생산 설비 운전　/　한국폴리텍대학 부산캠퍼스 소프트웨어융합과  
[전체 프로젝트와 경력](PORTFOLIO.md)　 [VIPA 팀 프로젝트 기여](docs/VIPA_README.md)

틈틈이 춤을 추거나 음악을 만들며 같은 비트를 다르게 타는 방법을 찾아봅니다.
