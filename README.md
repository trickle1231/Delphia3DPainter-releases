# Delphia3DPainter 위키

Delphia3DPainter의 사용자 문서 저장소입니다. MkDocs Material로 `docs/`를 사이트로 생성합니다.

## 공식 사이트 및 다운로드

- [공식 사이트](https://delphia3dpainter.com/)
- [앱 다운로드](https://delphia3dpainter.com/downloads)
- [GitHub 릴리즈](https://github.com/trickle1231/Delphia3DPainter-releases/releases)
- [사용자 위키](https://trickle1231.github.io/Delphia3DPainter-releases/)

## 권장사양

| 항목 | 권장 기준 |
| --- | --- |
| CPU | Intel Core i5-10300H 또는 동급 이상 |
| GPU | NVIDIA GeForce GTX 1650 |
| RAM | 16GB |
| 저장장치 | SSD 권장 |

위 사양은 i5-10300H, GTX 1650, RAM 16GB 노트북에서의 테스트를 기준으로 한 권장 안내이며, 최소 실행 사양을 의미하지 않습니다. 프로젝트의 해상도, 레이어 수 및 모델 복잡도에 따라 더 높은 사양이 필요할 수 있습니다.

내장 GPU와 외장 GPU가 함께 있는 노트북에서는 앱이 외장 GPU를 사용하는지 확인해 주세요. 환경설정의 그래픽 탭에서 현재 사용 중인 GPU를 확인할 수 있으며, 필요한 경우 Windows 설정 → 시스템 → 디스플레이 → 그래픽에서 앱의 GPU 기본 설정을 **고성능**으로 지정한 뒤 앱을 다시 실행해 주세요.

## 문서 구성

- `docs/index.md`: 사용자 시작 페이지
- 기능 설명과 주의사항은 변경 요약 페이지로 분리하지 않고 해당 기능 문서에 통합합니다.
- `docs/편집/`: 필터·노이즈·경사 블러/워프·레이어·선택
- `docs/도구/`: 브러시·채우기·현재 AO Bake V2
- `mkdocs.yml`: 사이트 메뉴
- [출시 전 점검표](RELEASE_CHECKLIST.md): 코드 대조 결과와 수동 확인할 사항. 공개 사이트에 포함하지 않습니다.

현재 내용은 2026-10-04 작업 트리를 기준으로 정리했습니다. 설치 파일의 공개 버전과 실제 기능이 일치하는지 릴리스 전에 확인하세요.

## 검증과 로컬 보기

MkDocs Material이 설치된 환경에서 실행합니다.

```powershell
mkdocs build --strict
mkdocs serve
```

`site/`는 생성 결과이며 편집 원본은 `docs/`입니다. 공개 배포는 `.github/workflows/main.yml`의 GitHub Pages 작업이 담당합니다. main 브랜치 push 또는 수동 workflow 실행 시 배포되므로, 검토 전에는 push하지 마세요.

이번 사용자 문서와 별개로, 관리자 도구 운영 안내는 앱 저장소의 `tools/license-admin/README.md`에서 관리합니다. 관리자 인증 정보나 실제 고객 라이선스를 위키에 넣지 않습니다.
