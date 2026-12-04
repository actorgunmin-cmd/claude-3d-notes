# [3D 자료] 클로드로 3D 만들기: 자료 정리

Claude를 이용한 3D 제작 자료 3개를 한국어로 요약한 노트입니다. (2026-12-02 기준)

| 자료 | 한 줄 설명 | 형태 | 라이선스 | 정리 |
|---|---|---|---|---|
| [How to Make Anything in 3D With Claude and Blender](https://x.com/0xRhinoX/status/2126313938870522306) (Rhino, 2026-11-27) | Claude + Blender 제작 과정 전체 가이드 | X 아티클 | 저작권은 작성자에게 있음 | [01](docs/01-claude-blender-course.md) |
| [scenario-labs/blender-plugin](https://github.com/scenario-labs/blender-plugin) | Blender 안에서 이미지·영상·3D·재질을 AI로 생성 + 로컬 MCP 서버 | Blender 5.0+ 확장 | GPL-3.0-or-later | [02](docs/02-scenario-blender-plugin.md) |
| [xikhar/papercraft](https://github.com/xikhar/papercraft) | 팝업북 종이공예 스타일의 게임·웹·영상을 만드는 에이전트 스킬 | Agent Skill (three.js / Canvas 2D) | MIT | [03](docs/03-papercraft.md) |

2026-12-02 조회 기준 스타 수는 blender-plugin 1,603개, papercraft 2,477개입니다. 마지막 푸시(UTC)는 각각 11월 27일과 11월 28일입니다.

## 무엇을 언제 쓰나

| 만들고 싶은 것 | 쓸 것 |
|---|---|
| 가전·가구·건물처럼 치수를 잴 수 있는 물체 | Claude + Blender 코드 모델링 (01) |
| 얼굴·동물·옷 주름처럼 조각해야 하는 형태 | 3D 생성기로 만든 뒤 Claude로 정리·리깅 (01, 02) |
| Blender 안에서 바로 쓰는 AI 텍스처·HDRI·메시 | Scenario 플러그인 (02, 유료 크레딧 소모) |
| 종이 질감의 웹페이지·미니게임·릴스 영상 | papercraft (03, Blender 불필요) |
| 실사 촬영본 뒤에 놓을 종이 공작 세트 배경 | Blender + Cycles로 직접 모델링 (03 끝의 실전 메모, [flareu-bg3d](https://github.com/actorgunmin-cmd/flareu-bg3d)) |

## 주의할 점

- **Blender MCP(01)** 는 Claude가 보낸 Python을 그대로 실행합니다. 시작하기 전에 파일을 저장하세요.
- **Scenario(02)** 의 로컬 MCP 서버는 인증이 없습니다. 같은 PC의 프로그램이면 무엇이든 접속해 유료 생성을 요청할 수 있습니다.
- **papercraft(03)** 는 에이전트가 코드를 작성하는 방식이므로 실행하기 전에 확인하세요.

## 이 저장소에 대해

원문과 소스 코드는 복사하지 않고 요약과 링크만 담았습니다. 도구를 직접 설치해 검증한 기록이 아니라 공개 문서를 읽고 정리한 내용이며, 명령과 버전은 바뀔 수 있으니 원본을 확인하세요. 03 끝의 실전 메모만 직접 작업한 기록입니다(2026-12).
