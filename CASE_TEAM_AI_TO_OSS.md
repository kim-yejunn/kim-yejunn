# team-ai에서 이어진 외부 오픈소스 기여 사례

## 1. 배경: 도구마다 다른 세션 경로와 Git 훅 규칙

팀의 AI 코딩 기록을 수집해 커밋 전 파일 겹침을 감지하는 서버([team-ai](https://github.com/kim-yejunn/team-ai))를 만들면서, 에이전트와 IDE마다 세션 저장 위치와 Git 훅 처리 규칙이 다르다는 점을 다뤘다. 이 경험과 맞닿은 외부 도구의 공개 이슈를 찾아 두 건의 기여를 진행했다.

---

## 2. TokenTracker: Orca에서 실행한 Antigravity 세션 누락 수정

- **상태**: 머지 완료 ([이슈 #1254](https://github.com/xiufengsun/TokenTracker/issues/1254) · [PR #1258](https://github.com/xiufengsun/TokenTracker/pull/1258) · [릴리스 v1.5.46](https://github.com/xiufengsun/TokenTracker/releases/tag/v1.5.46))

### 문제와 원인
- 다른 사용자가 등록한 이슈 #1254에서, Orca가 격리해 실행한 Antigravity 세션이 TokenTracker 집계에서 빠지는 현상이 보고됐다.
- Orca별 세션 데이터가 기본 탐색 경로 밖에 저장돼 기존 탐색 로직이 해당 세션을 찾지 못하는 것이 원인이었다.

### 수정과 리뷰에서의 설계 변경
- `sync`와 `status`가 같은 탐색 경로를 보도록 Orca 격리 세션 경로를 추가했다.
- 중간 구현에서는 복사본 사이에 집계 장부를 옮기는 방식을 검토했다. 그러나 장부가 줄 단위가 아니라 버킷 합계를 저장하는 구조여서, 집계량 보존과 이중 집계 방지를 함께 보장하기 어려웠다.
- CodeRabbit 자동 리뷰가 이 부분에서 지적을 반복해 원인을 다시 분석했고, 모든 경우를 안전하게 만들 수 없다고 판단해 장부 이전을 뺐다. 그 뒤 기존 대화는 기존 추적 경로를 유지하며 신규 대화에서만 DB 파일 존재 여부 등을 기준으로 한 사본을 선택하도록 정리했다. (이미 집계된 대화가 다른 경로로 복사돼 그쪽에서만 이어질 경우 후속분이 누락될 수 있는 제약은 PR 본문에 명시했다.)

### 검증과 결과
- Antigravity 관련 테스트 785건 통과와 macOS 로컬 재동기화 시 추가 행 0건을 확인했다(관련 범위 밖의 기존 실패 및 린트 오류는 PR 본문에 분리해 명시).
- 메인테이너 머지 후 `v1.5.46` 릴리스에 포함됐다.

---

## 3. entire CLI: 추적되는 Git 훅 보존

- **상태**: 열림 · 메인테이너 리뷰 대기 ([이슈 #2965](https://github.com/entireio/cli/issues/2965) · [PR #3357](https://github.com/entireio/cli/pull/3357))

### 문제와 진행 내용
- 저장소가 Git으로 추적하는 훅 폴더(`core.hooksPath`)를 쓰는 프로젝트에서 Entire를 켜면 기존 프로젝트 훅이 제대로 유지되지 않는 문제(이슈 #2965, 다른 사용자 보고)를 다뤘다. 앞서 이슈 작성자의 PR #2966은 머지 없이 닫혔다.
- 추적되는 셸 훅에는 기존 내용을 바꾸지 않고 shebang 바로 뒤에 Entire 명령을 끼워 넣도록 고쳤고, LF·CRLF 줄바꿈 경우를 테스트로 확인했다.
- 이슈 작성자가 PR 변경 사항을 직접 빌드해 검증한 댓글([검증 댓글](https://github.com/entireio/cli/pull/3357#issuecomment-7676435548))을 남겼으며, 현재 메인테이너 리뷰를 기다리고 있다.
