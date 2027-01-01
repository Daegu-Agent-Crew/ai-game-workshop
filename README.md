# AI Game Workshop

AI와 게임 하나를 완성하며 11가지 제작 요령을 배우는 한국어 튜토리얼입니다.

## 현재 상태
- 배달 게임과 11단계 실습: 플레이 가능한 초안.
- 게임 선택: 배달·회피 생존·점프 액션·연결 퍼즐 후보와 제작 지침 준비. 선택 UI와 다른 세 게임은 미구현.
- 이미지·효과음: 제작 명세만 준비. 완성 에셋은 아직 없음.
- 실제 초보 학습자 완주와 재미 평가는 미완료. 제품 완성·공개 배포를 뜻하지 않습니다.

## 시작하기
```sh
python3 -m http.server 8765
```
브라우저에서 http://localhost:8765/tutorials/ai-hill-delivery/ 를 엽니다.
[시작 코드](tutorials/ai-hill-delivery/starter/starter.html)를 복제해 수정할 수 있습니다.

## 자료
- [게임 선택·품질 재료팩](tasks/CLE2-39/ai-game-tutorial/materials/README.md)
- [목표](tasks/CLE2-39/ai-game-tutorial/GOAL.md) · [진행 상태](tasks/CLE2-39/ai-game-tutorial/STATUS.md)
- [원본 이전·검증 이력](MIGRATION.md)
- [CLE2 요구사항](https://github.com/Daegu-Agent-Crew/creative-loop-engineering2/issues/217)

## 검사
```sh
node tutorials/ai-hill-delivery/tests/check.mjs
```
GitHub Actions는 push/PR에서 정적·엔진 검사와 Chromium 데스크톱/모바일 검사를 실행하고 화면 캡처를 보관합니다. 사람의 재미 평가를 대신하지 않습니다.

## 역할 분리
이 저장소에서 코드·재료·검증을 관리합니다. CLE2에서는 요구사항·우선순위·단계 승인을 추적합니다. 기존 CLE2 PR은 이전 전 기록이며, 향후 제품 변경은 여기에서 관리합니다.
