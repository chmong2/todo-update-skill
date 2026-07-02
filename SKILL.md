---
name: todo-update
description: Slack 메시지, Gmail 이메일, Notion 미팅 노트를 읽고 Notion Todo List를 자동 업데이트한다. 사용자가 todo 업데이트, todo list 갱신, /todo-update를 요청할 때 사용.
---

아래 프로세스를 수행해서 Notion Todo List를 업데이트해줘.

## 기본 설정

> ⚠️ 아래 값들은 예시(placeholder)입니다. 사용하기 전에 본인의 환경에 맞게 반드시 채워 넣으세요. (자세한 내용은 README.md의 "설정" 섹션 참고)

- **업데이트 기준일**: 오늘 ($CURRENT_DATE)
- **수집 기간**: 오늘 기준 이전 3일 ~ 오늘
- **Notion DB URL**: `<YOUR_NOTION_DB_URL>` (예: https://www.notion.so/your-workspace/your-database-id)
- **Notion data_source_id**: `<YOUR_NOTION_DATA_SOURCE_ID>`
- **Slack user_id**: `<YOUR_SLACK_USER_ID>` (본인의 Slack 사용자 이름/닉네임)
- **Gmail 계정**: `<YOUR_EMAIL_ADDRESS>` (본인의 Gmail/Google Workspace 이메일 주소)

## 사용 도구 — Claude 공식 커넥터 (MCP)
아래 모든 외부 데이터 접근은 Claude 공식 커넥터(claude.ai에서 연결)를 통해 수행한다.
- **Slack 커넥터**: 메시지 검색 및 조회
- **Gmail 커넥터**: 이메일 검색 및 조회
- **Notion 커넥터**: 데이터베이스 쿼리, 미팅 노트 조회, 페이지 생성

## 수행 순서

### 1단계: 기존 Notion Todo 항목 조회
Notion 커넥터를 사용해 기존 항목 전체를 조회해서 완료 항목과 미완료 항목 제목을 파악한다.

```sql
SELECT "작업 이름", "상태" FROM "collection://<YOUR_NOTION_DATA_SOURCE_ID>"
```

- **완료** 상태 항목: 동일하거나 유사한 내용은 새로 추가하지 않음
- **미완료** 항목: 중복 추가 방지

### 2단계: Slack 메시지 수집
Slack 커넥터를 사용해 기간(오늘-3일 ~ 오늘)에 해당하는 메시지를 검색한다.
- 보낸 메시지: `from:<YOUR_SLACK_USER_ID> after:YYYY-MM-DD before:YYYY-MM-DD`
- 받은 메시지: `to:<@YOUR_SLACK_USER_ID> after:YYYY-MM-DD before:YYYY-MM-DD`

업무 관련 액션 아이템, 팔로업 필요 항목, 마감 일정 등을 추출한다.

**수집 제외 대상** (아래와 같은 자동 발송 봇/알림 계정은 Todo 생성 대상에서 제외):
- 자동 발송되는 주간 성과 보고서, 봇 알림 등 (예: 모니터링 봇, 리포팅 봇 DM). 본인 워크스페이스에 맞는 제외 목록을 직접 추가하세요.

### 3단계: Gmail 이메일 수집
Gmail 커넥터를 사용해 기간(오늘-3일 ~ 오늘)에 해당하는 이메일을 검색한다.

검색 쿼리:
- 받은 이메일: `to:<YOUR_EMAIL_ADDRESS> after:YYYY/MM/DD before:YYYY/MM/DD`
- 보낸 이메일: `from:<YOUR_EMAIL_ADDRESS> after:YYYY/MM/DD before:YYYY/MM/DD`

필요 시 개별 이메일 상세 조회 후, 업무 관련 액션 아이템, 요청사항, 팔로업 필요 항목, 마감 일정 등을 추출한다.

**수집 제외 대상** (아래와 같은 발신자의 이메일은 Todo 생성 대상에서 제외):
- 자동 발송 마케팅/광고 플랫폼 알림 메일 (예: 광고 리포트 발송 계정)
- Firebase 등 서비스 알림 메일 (예: `firebase-noreply@google.com`)
- 기타 자동 발송 알림 이메일 (시스템 노티피케이션, 뉴스레터 등)
- 캘린더 초대/변경 알림
- Slack이나 Notion 미팅 노트에서 이미 수집된 동일 내용

> 본인이 받는 자동 발송 메일의 발신자 주소를 위 목록에 직접 추가/수정하세요.

### 4단계: Notion 미팅 노트 수집
Notion 커넥터를 사용해 기간 내 미팅 노트를 조회하고,
각 미팅에서 액션 아이템 및 팔로업 필요 항목을 추출한다.

### 5단계: 신규 Todo 항목 생성
아래 규칙을 반드시 준수:
- **완료 항목과 동일하거나 유사한 내용은 추가하지 않음**
- **기존 미완료 항목과 중복되는 내용은 추가하지 않음**
- 새로운 항목만 Notion 커넥터를 통해 Notion DB에 추가

**Notion DB 스키마** (data_source_id: `<YOUR_NOTION_DATA_SOURCE_ID>`):
- `작업 이름` (title): 할일 제목
- `상태` (select): `시작 전` / `진행 중` / `실패` / `완료`
- `우선순위` (select): `높음` / `보통` / `낮음`
- `마감일` (date): `date:마감일:start` 형식, `date:마감일:is_datetime: 0`
- `작업 유형` (multi_select): `팀 업무` / `인사업무` / `경영진` / `기타` / `사내 커뮤니케이션`
- `노력 수준` (select): `작게` / `보통` / `크게`

> Notion DB 속성 이름/옵션은 예시입니다. 본인의 Notion DB 스키마에 맞게 자유롭게 수정하세요.

**페이지 본문 (content) 필수 기입**:
각 Todo 항목을 생성할 때 반드시 `content` 필드에 해당 항목의 출처 정보를 아래 형식으로 작성한다.

```
## 생성 근거

- **출처**: [Slack / Gmail / Notion 미팅 노트] — [채널명 또는 이메일 발신자/제목 또는 미팅 제목]
- **날짜**: YYYY-MM-DD
- **원문 요약**: [해당 항목을 생성하게 된 메시지 또는 액션 아이템 원문 (1~3줄 이내)]
```

예시:
```
## 생성 근거

- **출처**: Notion 미팅 노트 — 주간 업무 미팅
- **날짜**: 2026-03-18
- **원문 요약**: "API 설정 진행 (연동 작업)" — 런칭 전 API 연동 필요, 미팅 중 직접 액션 아이템으로 언급됨
```

예시 (Gmail):
```
## 생성 근거

- **출처**: Gmail — john.doe@partner.com "Q2 마케팅 예산 검토 요청"
- **날짜**: 2026-03-20
- **원문 요약**: "Q2 마케팅 예산안 검토 후 3/25까지 피드백 부탁드립니다" — 파트너사에서 예산안 검토 및 피드백 요청
```

**우선순위 기준**:
- `높음`: 마감 임박, 외부 협업, 예산/보고 관련
- `보통`: 내부 팔로업, 자료 준비, 일정 조율
- `낮음`: 참고/검토 사항, 장기 과제

### 6단계: 결과 요약 보고
- 새로 추가된 항목 목록
- 완료/중복으로 제외된 항목 (있을 경우)
을 간략히 요약해서 알려준다.
