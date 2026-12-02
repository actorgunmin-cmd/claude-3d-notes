# 01. Claude + Blender 3D 제작 가이드 요약

- 원문: [How to Make Anything in 3D With Claude and Blender (Full Course)](https://x.com/0xRhinoX/status/2126313938870522306), Rhino (@0xRhinoX), 2026-11-27
- 아래는 요약입니다. 프롬프트 전문은 원문에서 확인하세요.

## 핵심 흐름

1. 사람이 물체를 설명한다.
2. Claude가 Python을 작성한다.
3. Blender가 만들고 렌더한다.
4. Claude가 레퍼런스와 비교해 고친다. (최대 3회)
5. 사람이 승인하면 다음 부품으로 넘어간다.

## 연결 방법 두 가지

| | Blender MCP | Claude Code + 백그라운드 Blender |
|---|---|---|
| 방식 | 열려 있는 Blender 창을 Claude가 조작 | 창 없이 스크립트 실행 후 렌더 이미지 확인 |
| 적합한 일 | 학습, 부분 수정 | 큰 작업, 긴 렌더 |

### Blender MCP 설치

1. Blender와 Claude Code(또는 Claude Desktop)를 설치한다.
2. [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp)의 `addon.py`를 Blender의 Edit > Preferences > Add-ons > Install from Disk로 설치한다.
3. Claude Code에 서버를 등록한다.

   ```
   claude mcp add blender uvx blender-mcp
   ```

4. Blender에서 N 키 > BlenderMCP 탭 > Connect를 누른다.
5. 씬의 오브젝트 목록을 물어봐서 연결을 확인한다.

한 번에 하나의 Claude 세션만 연결할 수 있습니다.

### 백그라운드 실행

```
blender -b scene.blend --python script.py
```

프로젝트의 `CLAUDE.md`에 적어 둘 내용: Blender 실행 경로, 단계별로 `.py` 파일 분리, 미터 단위·실제 크기, 원점은 바닥 중앙, Z축이 위, 변경할 때마다 768px 미리보기 확인, 부품당 수정 3회 제한.

### 모델 선택 (원문 기준)

| 모델 | 용도 |
|---|---|
| Opus 5.5 | 대부분의 작업 |
| Fable 5.2 | 긴 작업, 전체 씬, Opus 에이전트 지휘 |
| Sonnet 5.5 | 단순 부품, 변형 |

## 판단 규칙

- 자로 잴 수 있다 → **코드**
- 조각해야 한다 → **3D 생성기** (이후 정리·리깅은 Claude)
- 느낌, 조명, 완성 시점 → **사람**

## 작업별 요약

| 작업 | 방법 |
|---|---|
| 레퍼런스 | 원근 없는 정면·측면·상면 이미지를 준비하고, 모델링 전에 부품별 치수·위치·재질을 `parts.json`으로 만들어 사람이 검토 |
| 하드서피스 | 세션마다 부품 하나씩. 다 만든 뒤 간격·겹침·전체 크기를 숫자로 검사 |
| 건물·거리 | 집을 하나씩 만들지 말고 매개변수와 시드를 받는 생성 스크립트 작성 (건물 → 거리 → 구역) |
| 캐릭터 | A포즈 턴어라운드 시트 → Tripo·Hunyuan3D 등으로 생성 → 정리 → 뼈대 → 포즈 테스트 → 애니메이션 → 내보내기 |
| 재질·조명 | 절차적 재질, 키·필·림 3점 조명, 85mm 카메라. 조명은 한 번에 하나만 변경 |
| 렌더 | 미리보기는 Eevee, 최종은 Cycles |
| 애니메이션 | 샷 리스트 승인 → 샷마다 스크립트 → Eevee 미리보기 승인 → Cycles 최종 |

## 내보내기

| 대상 | 형식 | 확인 |
|---|---|---|
| 웹 | GLB | 파일 크기, 1024px 텍스처 |
| Unity / Unreal | FBX | 스케일 1, 본 |
| Roblox | FBX | 메시당 2만 삼각형 미만 |
| 3D 프린트 | STL | 닫힌 메시, 두께 2mm 이상 |

## 문제 해결

| 증상 | 해결 |
|---|---|
| 부품이 뜨거나 겹침 | 평면 레퍼런스와 `parts.json` 사용 |
| 완료했다는데 씬이 비어 있음 | 변경할 때마다 오브젝트 목록 확인 |
| 앞 부품을 잊어버림 | 세션당 부품 1개, 768px 렌더 |
| 검은 면, 이상한 음영 | 노멀 재계산 |
| 분홍색 오브젝트 | 텍스처를 `.blend`에 팩 |
| 검은 렌더 | 조명 테스트, 카메라가 물체 안에 있는지 확인 |
| 불리언 구멍 | Exact 솔버로 자른 뒤 베벨 |
| 내보낸 뒤 크기가 다름 | 먼저 트랜스폼 적용 |
| 리깅 후 옷이 늘어남 | 신체 부위별 웨이트 규칙 |
| MCP 응답 없음 | N 패널에서 다시 Connect |

## 원문에 소개된 사례 (작성자들의 주장, 미검증)

- 유리 키보드: Fable 5.2와 Opus 5.5 에이전트 3개, 7시간 2분, $139.87
- 2분 길이 4K 단편: Fable 5.2에 프롬프트 하나, 약 4시간 30분
