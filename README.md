# Agent Track

Assistant·Demian·pydemia-desktop의 실시간 Agent 실행·작업 관리 대시보드.

| 영역 | 역할 |
| --- | --- |
| Track | 지금 진행 중인 업무, 실행, 승인 요청과 다음 행동 |
| Trail | 작업 이력, 파일 변경, 산출물과 인계 |
| Trace | 실행 단계, 도구 호출, 오류와 성능 근거 |
| Map | 프로젝트, 목표, 작업, 세션과 의존 관계 |

- 제품 주소: https://track.pydemia.ai — Entra 로그인·실제 Demian 실행 관측 배포/검증
- 벤치마크 앱: https://trail.pydemia.ai — 원본 AgentTrail의 보호된 원격 접속
- [제품 기획안](docs/product-plan.md)
- [단계별 개발계획·작업 목록·현재 상태](docs/development-plan.md)
- [Node Group·작업 묶음·깊이별 Flow 탐색 기획](docs/mission-ui-plan.md#node-group과-탐색-깊이)
- [화면 시안](docs/prototype.html) — 예시 데이터로 동작하는 검토용 HTML
- [AgentTrail 운영 안내](docs/trail-operations.md)
- [Entra ID 기본 인증 구성·활성화 상태](docs/entra-sso.md)
- [다중 프로젝트 관측·세션 수집 범위](docs/multi-project-overview.md)

Agent Track은 [sodiumsun/agenttrail](https://github.com/sodiumsun/agenttrail)을
벤치마크하는 독립 제품입니다. Demian 실행을 먼저 연결하고 Projects가 업무
원본을 유지하도록 설계했습니다. 현재 제품은 실제 실행 조회와 단일 소유자의 Demian 취소를 지원하는 단계입니다.
전체 실행 관리 goal의 달성 상태는 [수용 기준표](docs/goal-status.md)에 있습니다.

## 실행

Node 26.15.1 LTS가 필요합니다.

```powershell
npm ci
npm test
npm run typecheck
npm run build
$env:TRACK_CONFIG = 'C:/private/track-product.config.json'
npm start
```

[설정 예시](deploy/track/config.example.json)를 비공개 경로에 복사해 경로·계정을
설정합니다. 공개 환경은 Entra proxy key와 허용 계정을 모두 검증합니다.
비밀값·source token·DB는 Git에 두지 않습니다. `auth.mode=local`은 명시한
로컬 개발 환경만 허용하며 공개 Host나 전달 identity를 신뢰하지 않습니다.

## 현재 지원 범위

- SQLite 이벤트 원장, string int64 cursor, 중복·역순·누락·재시작 검사.
- Demian Run/Session snapshot·per-Run SSE adapter·허용된 세션의 Run 이력 탐색. 기존 private credential 참조·실제 Run 수집/공개 Trace 검증.
- Codex 로컬 metadata 수집: 허용 저장소·기간·파일 수 한계 표시, 대화와 도구
  입출력 저장 제외. 이것은 Demian native 또는 desktop bridge 연결과 별개입니다.
- Projects 원본 읽기: 전용 소유자 principal·현재 Project ACL로 실제 업무 제목/revision/상태 조회, 접근 축소 시 관련 metadata 비노출.
- 명시적 Run 업무 연결: 원본 revision 확인, 재연결 이력·동일 요청 receipt·동시 수정 충돌 처리. 실행 성공과 업무 완료를 각각 유지합니다.
- 원본 승인 요청: 명시적 내용 검토, 이번 호출/세션의 같은 도구 허용·거절, 만료·철회 재검사, 동일 receipt·미확정 결과의 읽기 대조. 기본 목록과 원장에는 도구 인자를 남기지 않습니다.
- Projects 원본 업무 생성·실행 배정: 별도 QA creator, 최신 내용/Session 정책 검토, 원본 Task/Run 접수와 binding 복구, 초안·미확정 요청 보호. 실제 동일 Task·Session2·Run2 성공과 업무 todo 유지 대조.
- native Run별 산출물 metadata: 현재 원본 인가와 Run ID를 대조하고, 최근 목록 범위·철회·원문 제외를 표시합니다.
- Trail 파일 근거: native 편집 요청과 성공/실패·원본 diff metadata 연결, 단순 요청·모호함 구분, 조회 한도·Project 철회 반영. 파일 내용과 patch는 저장·표시하지 않습니다.
- 실제 원장을 조회하는 Track·Trail·Trace·typed 관계 목록, 전체 저장소 필터,
  URL 선택 복원, 접힘·너비 조절 SNB·모바일 drawer.
- Projects 실제 선행 관계 Map: 업무 목록·업무별 실행 조직에서 진입, 선행→의존 화살표와 원본 관계 ID·현재/기록 revision 상세. 같은 업무의 명시적 Run·Session 연결, 390px·키보드·URL 복원·실제 범위 철회 시 그래프/URL 제거를 확인했습니다. [원본 계약·운영 경계](integrations/projects-dependencies/README.md).
- Map·Trace node group: Project/Task/Session/Run·호출의 명시 소속과 사용자 화면 업무 묶음을 구분합니다. 중첩 접기·펼치기, 개요/구조/상세 깊이, 내부 흐름·상위 경로·원본 node/edge 상세를 제공합니다. 임시 화면 묶음과 [계정별 저장 보기](docs/saved-flow-views.md)를 구별하며, 저장한 구성은 다음 접속에서 명시적으로 불러옵니다. [기획·탐색 규칙](docs/mission-ui-plan.md#node-group과-탐색-깊이), [실기·검사 범위](docs/node-groups-verification.json), [현재 API·웹 운영 반영](docs/track-runtime-upgrade-verification.json).
- 원본 앱 문맥 요약: private reader별 명시 scope·현재 원본 재인가 API, 서버 client·React 요약 component. Projects BFF·개요·Task 목록/상세에 소유자 QA Project 한정 연결하고, 실제 Map 이동·연결 장애 중 업무 생성/수정·자동 복구를 확인했습니다. [Projects 통합](integrations/projects/README.md).
- Demian 대화 요약: native owner/Session 재인가 BFF·펼침 요약·동일 Run Map 연결 구현. 분리 native web에서 요약 장애 중 실제 Run 성공·자동 복구·모바일·키보드를 확인했습니다. 원본 운영 적용은 기존 Docker DB 장애로 보류했습니다. [통합·적용 경계](integrations/demian/README.md), [검증 기록](docs/demian-context-native-ui-verification.json).
- 온라인 backup·검사와 백업 선행 archive. 재개·실제 child/peer·Demian 요약의 운영 적용과 Assistant/
  desktop native 연결은 후속 작업이며 미지원 기능을 성공으로 표시하지 않습니다.

[실제 API 계약 조사](docs/integration-contracts.md),
[원본 앱 문맥 요약 계약](docs/context-summary-contract.md),
[제품 운영·복구](docs/track-operations.md),
[구현 QA와 한계](docs/implementation-qa.md)를 함께 확인하세요.
