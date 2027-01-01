# CLE2-39 이전 기록 (2027-01-01)

## 원본
- 저장소: https://github.com/Daegu-Agent-Crew/creative-loop-engineering2
- 브랜치: cle2-39-phase1
- 원본 커밋: 96fb993d7ac574a684a1e166963ee94c77ebd907
- 기획 PR: https://github.com/Daegu-Agent-Crew/creative-loop-engineering2/pull/218
- 구현 PR: https://github.com/Daegu-Agent-Crew/creative-loop-engineering2/pull/219
- 이전 전 성공한 브라우저 검사: https://github.com/Daegu-Agent-Crew/creative-loop-engineering2/actions/runs/53084873682

## 방법과 범위
`git fast-export`/`git fast-import`로 아래 경로에 한정된 변경 이력을 새 저장소 main에 이전했습니다. 작성자·시간·메시지를 보존하며 경로 필터링으로 커밋 해시는 바뀝니다. 다른 프로젝트·비밀 파일·워크스페이스 설정은 이전하지 않았습니다.
- tutorials/ai-hill-delivery/
- tasks/CLE2-39/ai-game-tutorial/
- .github/workflows/cle2-39-smoke.yml

이전 직후 원본과 파일 내용을 비교했습니다. 이식 설정은 CI의 main push 트리거·읽기 전용 권한 추가와 저장소 안내뿐이며 게임 로직은 변경하지 않습니다. 디렉터리를 유지해 상대 경로·기존 테스트를 보존합니다.

## 문서 해석
과거 문서의 CLE2 PR·CI 링크는 역사적 근거입니다. 옛 CLE2 Pages 주소는 이전 전 계획이며 현재 배포 주소가 아닙니다. 이번 이전은 게임 선택 UI·아트 제작·학습자 평가를 완료하지 않습니다. 원본 PR은 기록용으로 남기고 병합하지 않습니다.

## 복구
기존 CLE2 파일과 브랜치는 삭제하지 않았습니다. 필요하면 원본 커밋으로 돌아갈 수 있습니다. 제품 변경은 새 저장소를 정본으로 사용해 이중 수정하지 않습니다.

## 이전 검수
- 범위: 허용한 세 경로만 이력에 포함.
- 정확성: 게임 파일과 테스트의 상대 경로를 유지. 새로운 기능 구현 없음.
- 보안: CI contents: read, 비밀값 추가 없음, 외부 PR에서 쓰기 권한 실행 없음.
- 가독성/구조: 루트 README에서 실행·재료·CLE2 추적 경로 제공.
- 성능: 게임 실행 코드 변경 없음.
- L1: 새 저장소에서 기존 엔진/콘텐츠 검사 실행. L2/L3는 새 저장소 Actions 결과를 별도로 확인.
