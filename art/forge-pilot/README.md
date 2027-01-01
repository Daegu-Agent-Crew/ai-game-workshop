# Sprite Forge 도입·실행 검증

## 결과 (2027-01-01)
- upstream: https://github.com/0x0funky/agent-sprite-forge
- 고정 커밋: e751e86cf5dfb49845c9dc6c21ac4e26e4e11c95
- Codex에 5개 스킬, 242개 파일 설치. install_skills.py --check 결과 in-sync.
- Termux Python 3.13.13 전용 venv에서 numpy 2.6.0, Pillow 13.0.0으로 실행.
- 실제 Codex 내장 image_gen으로 오리지널 우편부 캐릭터 정지화 생성 → master_still.py approve → forge_index.py scan 성공.
- 결과: master/master_rgba.png (1024×1024 RGBA, 알파 범위 0~255), master/master.png, master/master.json.
- 출력 이미지를 직접 확인: 전신·오른쪽 방향·프레임 여백 확인. 가장자리의 작은 밝은 테두리는 게임 배경에 넣기 전 추가 검토 대상.
- 도구의 approve/approved는 처리 명령·데이터 상태이며 사용자의 최종 디자인 승인이 아니다. 걷기·대기 애니메이션, 게임 적용, 모바일 성능은 아직 검증하지 않았다.

## 실행 방법
설치 위치는 Codex 기본 skills 폴더이며 별도 Python 환경을 사용한다. 이 환경의 명령은 워크스페이스 기준:
```sh
.venvs/sprite-forge/bin/python ~/.codex/skills/generate2dsprite/scripts/master_still.py prompt --name cloud-courier --subject 'an original cloud-island postal courier' --identity 'compact body, orange short cape, tan mailbag, round head, clear boots, navy outlines' --facing right --finish hd --output-dir NEW_PROMPT_DIR
.venvs/sprite-forge/bin/python ~/.codex/skills/generate2dsprite/scripts/master_still.py approve --run NEW_PROMPT_DIR --still SOURCE_PNG --route host-image_gen --output-dir NEW_MASTER_DIR
.venvs/sprite-forge/bin/python ~/.codex/skills/generate2dsprite/scripts/forge_index.py scan NEW_MASTER_DIR
```
출력 폴더는 매번 새 경로를 사용한다. API 키 자동 선택 경로는 사용하지 않았으며, 이미지 생성은 Codex 내장 도구를 사용했다. prompt/는 Forge가 생성한 규격 예시이고, 실제 이미지 도구에는 아래 프롬프트와 transparent_background=true를 전달했다.

## 실제 생성 프롬프트
Create one original 2D side-view game character master still for an indie educational game. A charming compact cloud-island postal courier facing right, orange short cape, small tan mailbag, round head, clear boots, dark navy outlines, clean warm flat-shaded illustration, full body neutral standing pose, silhouette legible at 64 pixels. No text, logo, border, floor, cast shadow, or scenery. Centered with generous margins. This is a single static reference pose, not an animation sheet.

## 설치 제약
- 최초 pip 전체 의존성 빌드는 중단하고 Termux 패키지를 시도했다. 오래된 apt 목록의 numpy/scipy URL이 404여서 apt-get update 후 재시도.
- 현재 시스템 Python 3.13과 apt 패키지의 Python 3.14 컴파일 단계가 맞지 않았고 SciPy 빌드도 실패. 시스템 Python 자체를 업그레이드하지 않았다.
- 전용 venv에 numpy/Pillow를 설치해 정지화 처리 성공. SciPy는 설치되지 않았으며 numpy 대체 경로로 처리했다.
- doctor overall WARN. `deps.scipy`: not installed; needed for faster labelling and keying (forge_core falls back to numpy).
- `cli.codex`: only a script launcher was found on PATH; its native binary is missing. 외부 CLI 자동 라우팅은 미검증이며 이번 내장 image_gen 실행과 구분한다.
- resvg-py 및 선택형 외부 생성 경로는 미설치/미검증. 모든 기능이 작동한다고 판정하지 않는다.
- 정지화 처리 명령과 인덱스의 warnings는 0. 자동 수치 검사는 시각 품질이나 애니메이션 품질을 보증하지 않는다.

## 권리·범위
upstream 코드/문서는 MIT. upstream 데모 게임의 아트를 가져오지 않고 새로 생성한 캐릭터만 사용했다. 생성 이미지에는 사용한 제공자의 약관이 적용된다. 음악·영상·외부 유료 API 호출은 이 파일럿에 포함하지 않는다.
