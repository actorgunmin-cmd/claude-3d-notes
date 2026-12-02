# 02. Scenario for Blender

- 저장소: [scenario-labs/blender-plugin](https://github.com/scenario-labs/blender-plugin)
- 라이선스: GPL-3.0-or-later (번들 의존성과 에셋은 각자의 라이선스)
- 상태: 프로젝트 스스로 Experimental로 표기

## 기능

- **이미지 / 영상**: 텍스트, 레퍼런스, 씬 캡처로 생성
- **3D**: 메시 생성, 선택한 메시 편집
- **재질**: PBR 텍스처 세트를 지정한 재질 슬롯에 적용
- **환경**: 360 파노라마와 HDRI를 World에 적용
- **블록아웃**: 설명을 그레이박스 레이아웃으로 변환
- **오디오**: 음성, 음악, 효과음을 시퀀서에 추가
- **에이전트(MCP)**: Claude Code 등에서 열린 씬에 접근

## 준비물

- Blender 5.0 이상
- Scenario 계정과 API 키·시크릿
- 인터넷 연결, Blender의 Allow Online Access 켜기
- 생성할 때 Creative Units(CU) 소모. README에 가격은 없음

## 설치

1. Edit > Preferences > System > Network에서 Allow Online Access를 켠다.
2. Edit > Preferences > Get Extensions > Repositories > Add Remote Repository에 아래 주소를 넣는다.

   ```
   https://blender.scenario.com/repo/index.json
   ```

3. Get Extensions에서 Scenario를 설치한다.
4. Scenario의 Organization settings > API Keys에서 키를 발급한다.
5. Edit > Preferences > Add-ons > Scenario에 키를 넣고 Test connection을 누른 뒤 Output Folder를 정한다.

ZIP으로도 설치할 수 있지만 자동 업데이트가 되지 않습니다.

## 사용

3D 뷰포트에서 N 키 > Scenario 탭 > 종류와 모델 선택 > 프롬프트 입력 > 예상 비용 확인 > Generate.

## Claude Code 연결

Blender를 켜 둔 상태에서 실행합니다. 다른 포트를 쓰면 주소를 바꾸세요.

```
claude mcp add --transport http scenario-blender http://127.0.0.1:9876/mcp
```

Blender의 Agents (MCP) 패널에 있는 Connect a client 버튼을 써도 됩니다.

## 보안·비용

- 로컬 서버는 127.0.0.1에만 열리지만 **인증이 없습니다**. 같은 PC의 어떤 프로그램이든 접속할 수 있습니다.
- 연결된 에이전트는 씬을 읽고 변경하며 **유료 생성을 요청**할 수 있습니다.
- 임의 Python 실행은 별도 옵션이며 기본값은 꺼짐입니다.
- API 키는 OS 키체인이 아닌 Blender 환경설정에 저장됩니다.
- 포트를 외부에 공개하지 마세요.

## 주요 한계 (KNOWN_LIMITATIONS 문서 기준)

- 데스크톱 검증이 대부분 macOS(Apple 칩) + Blender 5.1.2에서 이뤄졌고 **Windows와 Linux는 대체로 미검증**
- 진행 중인 모델 작업은 대부분 취소 불가
- 전송 결과가 불확실한 작업은 자동으로 복구되지 않음
- 가우시안 스플랫은 색상 포인트 클라우드로 가져옴
- ASCII FBX, STL, USD 등 일부 형식은 가져오기 미지원
- 컴포저 프롬프트의 IME 입력 관련 과제가 남아 있음
