# Blender 애드온

Blender 애드온을 사용하면 선택한 모델을 Delphia로 보내고, Delphia의 모델이나 그린 텍스처를 Blender로 가져올 수 있습니다. Blender 연동은 Lite와 Pro에서 사용할 수 있습니다.

애드온 이름은 **Delphia Clipboard**입니다. Blender 3D 뷰포트의 사이드바(`N`)에서 **Delphia** 탭을 열어 사용합니다. 애드온 버튼은 영문으로 표시되며, **Help · EN / JP / KR**에서 한국어 간단 도움말도 볼 수 있습니다.

## 작업별 안내

| 작업 | 상세 안내 |
| --- | --- |
| ZIP 설치, 모델 준비, 양방향 모델 전송 | [설치와 모델 보내기](Blender/설치와%20모델%20보내기.md) |
| 기존 이미지 가져오기, 페인팅 결과 적용, 머티리얼 연결 | [텍스처 주고받기](Blender/텍스처%20주고받기.md) |
| 사용하지 않는 이미지 정리, 전송 오류 확인 | [이미지 정리와 문제 해결](Blender/이미지%20정리와%20문제%20해결.md) |

## 1. 애드온 설치

1. Delphia Blender 애드온 ZIP 파일을 다운로드합니다.
2. Blender에서 **Edit > Preferences > Add-ons > Install from Disk**를 엽니다.
3. ZIP 파일을 선택하고 **Delphia Clipboard**를 활성화합니다.
4. 3D 뷰포트 오른쪽 사이드바(`N`)에서 **Delphia** 탭을 엽니다.

## 2. Blender 모델을 Delphia로 보내기

1. Blender를 **Object Mode**로 전환합니다.
2. 보낼 메시를 선택합니다.
3. Delphia 탭의 **Copy to Delphia**를 누릅니다.
4. Delphia에서 **파일 > 열기 > BlenderClip으로 열기**를 선택합니다.

현재 프로젝트의 모델을 바꾸려면 **파일 > 현재 프로젝트 모델 교체 > BlenderClip**을 사용하세요.

## 3. Delphia 텍스처를 Blender로 가져오기

1. Delphia에서 현재 캔버스만 보낼 때는 상단의 **Copy to Blender**를 누릅니다.
2. 여러 캔버스를 보낼 때는 **이미지 내보내기** 창에서 필요한 캔버스를 선택하고 **선택 항목을 Blender로 복사**를 누릅니다.
3. Blender의 Delphia 탭에서 **Import from Delphia**를 누르고 텍스처 가져오기를 확인합니다.
4. **Texture Mapping** 표에서 텍스처별 대상과 상태를 확인하고 적용합니다.

자동 연결이 되지 않으면 표의 머티리얼 목록에서 직접 선택하거나 **Unassigned**로 건너뛸 수 있습니다.

## 4. Delphia 모델을 Blender로 가져오기

1. Delphia에서 **파일 > 모델 내보내기 (.fbx/.obj)...**를 열고 형식을 **Blender로 보내기**로 선택합니다.
2. 텍스처 포함 여부와 면 삼각분할을 선택하고 내보냅니다.
3. Blender를 Object Mode로 전환하고 **Import from Delphia**를 누른 뒤 모델 가져오기를 확인합니다.
4. 새 **Delphia** 컬렉션에 추가된 모델을 확인하고 `.blend`를 저장합니다.

## 꼭 기억할 점

- 모델 또는 텍스처를 Blender에서 가져올 때까지 Delphia를 종료하지 마세요. 전송은 임시 데이터를 사용하므로 프로젝트 저장을 대신하지 않습니다.
- 가져온 텍스처는 Blender 파일에 자동으로 패킹됩니다. 작업 후 `.blend` 파일을 저장하세요.
- 수동으로 지정한 머티리얼 연결도 `.blend` 저장 후 다음 작업에서 다시 사용할 수 있습니다.
- **Unused Images**에서는 프로젝트에서 더 이상 사용하지 않는 이미지를 미리 보고 정리할 수 있습니다. 원본 파일은 삭제되지 않습니다.

## 문제 해결

**가져오기 버튼에서 경고가 표시됩니다**

Delphia에서 먼저 텍스처를 복사했는지 확인하세요. 다른 내용을 클립보드에 복사했다면 Delphia에서 다시 전송하면 됩니다.

**대상 머티리얼이 맞지 않습니다**

텍스처 매칭 표에서 올바른 머티리얼을 직접 선택한 뒤 적용하세요. 복잡한 노드 구성이나 지원하지 않는 연결은 상태 열에 이유가 표시됩니다.
