<img src="../assets/projects/club.svg" width="100%" alt="HelloWorld">

[팀 저장소와 설치 방법 ↗](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd) · [프로필로 돌아가기](../README.md)

# HelloWorld · 동아리 공지와 내 일정을 한 달력에

동아리 발표 날짜는 공지에 있고, 발표 준비 시간은 개인 일정에 있습니다. HelloWorld는 두 일정을 같은 달력에서 보여 줍니다. 회원 가입과 승인, 게시판, 파일 공유, 실시간 채팅도 같은 계정으로 이용합니다.

**2026.06 – 2026.10 · 한국폴리텍대학 · 약 10명 · 백엔드 팀장**

**본인 역할:** 요구사항 및 백엔드 서버·DB 구조 설계 방향, 역할 분담·기능 통합 및 프론트엔드 연동 협의. 기술 스택은 Python, FastAPI, PostgreSQL, SQLAlchemy, WebSocket입니다.

<a name="개인-협업-회고"></a>

## 협업 문제 해결 (STAR)

### 프론트엔드와 백엔드의 설계·진행 순서 조율

- **상황(S):** 약 10명의 1·2학년 동아리원이 SNS 앱을 제작하면서 프론트엔드와 백엔드로 역할을 나눴습니다. 프로젝트 초기 두 팀의 설계와 구현 순서에 의견 차이가 있었습니다.
- **과제(T):** 백엔드 팀장으로서 각 팀이 자기 개발 영역에 집중하도록 설계·구현 범위와 진행 순서를 나눠야 했습니다.
- **행동(A):** 프론트엔드 팀장과 각 팀이 중요하게 생각하는 작업 방향을 공유하고, 상호 의존하는 기능의 개발 순서를 논의하여 역할을 구분했습니다.
- **결과(R):** 각 팀의 설계·구현 범위와 작업 방향을 합의했습니다.

### 담당 코드에 개입하면서 발생한 Git 병합 충돌 해결

- **상황(S):** 개발 중 일부 팀원이 구현에 어려움을 겪자 일정 지연이 우려되어 담당 코드에 직접 개입했습니다. 충분히 소통하지 못한 상태에서 수정하면서 Git 병합 충돌이 발생했습니다.
- **과제(T):** 변경 내역을 보존하면서 충돌을 해결하고 팀원의 작업 흐름을 방해하지 않는 협업 방식을 마련해야 했습니다.
- **행동(A):** 커밋 내역과 코드 변경 사항을 확인하여 충돌을 해결했습니다. 이후 팀원의 진행 상황과 어려움을 먼저 확인하고, 코드 수정이 필요한 경우 담당자와 변경 내용을 공유·논의한 뒤 진행했습니다.
- **결과(R):** 발생한 충돌을 해결했고 이후에는 담당자의 역할을 존중하며 변경 사항을 미리 공유하는 방식으로 협업했습니다.

이 두 사례는 당시 본인의 협업 회고입니다. 일정 개선율이나 팀원의 기여를 대신 주장하지 않습니다.

## 일정 API 실행 화면

![월별·일별 조회와 개인 일정 등록·수정·삭제 경로](../assets/screenshots/club-schedules.png)

**등록한 일정을 다시 불러오기**　테스트 계정으로 ‘동아리 발표 준비’를 등록한 뒤, 같은 날짜를 조회했습니다. 응답의 `PERSONAL`은 개인 일정을 뜻합니다.

![일별 일정 조회 결과와 HTTP 200 응답](../assets/screenshots/club-daily.png)

로컬 FastAPI와 임시 PostgreSQL에서 회원가입(201), 로그인(200), 일정 등록(201), 일별 조회(200)를 확인했습니다. 가입 승인 상태는 테스트 DB에 직접 설정했습니다. 운영자 승인 화면과 실시간 채팅은 이 테스트에 포함하지 않았습니다.

## 직접 따라 하기

1. 서버 실행 후 [Swagger UI](http://127.0.0.1:8000/docs)에서 `POST /api/v1/auth/signup`으로 계정을 만듭니다. 가입 승인 전에는 로그인 요청이 거절됩니다.
2. 승인된 계정으로 `POST /api/v1/auth/login`을 호출하고 발급된 토큰을 인증 헤더에 사용합니다.
3. `POST /api/v1/schedules`에 아래 예시를 전송합니다.

```json
{
  "title": "동아리 발표 준비",
  "content": "프로젝트 시연 순서 점검",
  "start_date": "2026-12-16T16:00:00",
  "end_date": "2026-12-16T17:00:00"
}
```

4. `GET /api/v1/schedules/daily?target_date=2026-12-16`에서 제목과 시간을 확인합니다. 월 단위로 보려면 `GET /api/v1/schedules?year=2026&month=12`를 사용합니다.

## 구현을 읽는 순서

| 기능 | 코드에서 확인할 부분 |
| --- | --- |
| 가입과 승인 | [인증 서비스](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd/blob/main/app/services/auth_service.py)에서 계정 정보와 가입 상태를 확인합니다. |
| 캘린더 | [일정 API](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd/blob/main/app/api/v1/schedules.py)가 로그인한 사용자의 ID를 [조회 로직](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd/blob/main/app/crud/crud_schedule.py)에 넘깁니다. |
| 게시판과 채팅 | [게시글](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd/blob/main/app/api/v1/posts.py)과 [채팅](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd/blob/main/app/api/v1/chats.py)의 요청 경로를 분리하고 [서버 진입점](https://github.com/HelloWorld-ClubApp/HelloWorld_BackEnd/blob/main/app/main.py)에서 연결합니다. |

