# 03. papercraft

- 저장소: [xikhar/papercraft](https://github.com/xikhar/papercraft)
- 라이선스: MIT
- 확인한 스킬 버전: 0.7.0

## 무엇인가

AI 코딩 에이전트가 팝업북 종이공예 스타일의 게임, 인터랙티브 씬, 웹페이지, 애니메이션, 영상을 만들도록 가르치는 Agent Skill입니다. three.js와 Canvas 2D 기반이며 Blender는 필요 없습니다.

지원 대상으로 Claude Code, Codex, Cursor, Gemini CLI, OpenCode가 적혀 있습니다.

## 들어 있는 것

- 종이 질감, 절단면, 그림자, 매크로 렌즈 느낌에 대한 지침
- 구조 유형: 교차 끼움, 겹친 평면, 접은 상자, 돔, 다리, 계단 등
- JS 라이브러리(`assets/lib/`): 2D, 3D, 모션, 소리, 음악 등
- 템플릿: `popup-3d`(three.js), `popup-2d`(Canvas 2D)
- `capture.py`: 스틸과 MP4 렌더 (16:9, 9:16, 정사각형, 4:5, 4K 등)

## 준비물

| 용도 | 필요한 것 |
|---|---|
| 스킬 설치 명령 | Node.js (`npx`) |
| 템플릿 보기 | 최신 브라우저 (three.js는 CDN에서 로드) |
| 스크립트 | Python 3, numpy, Pillow |
| 캡처·영상 | Playwright + Chrome, 영상에는 ffmpeg |

이미지 생성은 사용자가 요청할 때만 쓰며, 그 외에는 API 키가 필요 없습니다.

## 설치

```
npx skills add xikhar/papercraft
```

또는 `skills/papercraft/` 폴더를 에이전트의 스킬 폴더로 복사합니다.

## 사용

전용 슬래시 명령은 문서에 없고, 자연어로 종이공예 작업을 요청하면 됩니다. 예시(README 내용을 바꿔 씀):

- 팝업 동화책 느낌의 빵집 랜딩 페이지
- 땅에서 접혀 올라오는 작은 항구 마을 (three.js)
- 새벽의 종이 등대 마을, 8초 세로 릴스

템플릿을 직접 보려면 저장소를 받은 폴더에서:

```
npx serve skills/papercraft/assets
```

서버가 알려준 주소 뒤에 `/templates/popup-3d/` 또는 `/templates/popup-2d/`를 붙여 엽니다. WASD나 방향키로 이동합니다.

## 스킬의 작업 순서

1. 요청과 레퍼런스를 읽고 종이 사양서 작성
2. 테스트 카드 한 장으로 재질·조명·렌즈 검증
3. 15~25종의 조각과 세계 제작
4. 경첩 회전 중심의 모션
5. 소리 (선택)
6. 시드와 고정 시간 간격으로 재현 가능한 캡처
7. 측정·비평 후 최대 3회 개선
8. 검증한 것과 못 한 것을 보고

## 참고

- 2026-11-21에 생성된 새 저장소이고 커밋이 적습니다(조회 시 4개).
- README에 텔레메트리나 샌드박스에 대한 설명은 없습니다.
- `npx` 명령은 npm에서 패키지를 내려받으므로 실행하기 전에 확인하세요.
