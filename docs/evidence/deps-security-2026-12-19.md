# 의존성 보안 업데이트 (2026-12-19)

## 왜

2026-12-18 PR #60(README만 바꿈)에서 `Dependency audit` 단계가 실패했다. 코드 변경과 무관하게 10월 이후 공개된 취약점이 lock에 걸렸다. 추적 목록(`.github/pip-audit-known-vulns.txt`)에 넣지 않고 ADR-0002 원칙대로 업그레이드로 해결한다.

## 무엇이 걸렸나 (OSV, 2026-12-19 조회)

| 패키지 | 이전 | 이후 | 근거 |
|---|---|---|---|
| pillow | 12.3.0 | 13.0.0 | 취약점 63건, 모두 13.0.0에서 수정 |
| filelock | 4.0.3 | 4.6.1 | 최대 수정 버전 4.3.0 |
| soupsieve | 2.10 | 4.1.5 (`python_full_version >= '3.11.5'`), 3.0.1 (`< '3.11.5'`) | 3건, 최대 수정 버전 4.0.0. 수정판은 모두 Python 3.11.5 이상만 지원 |
| certifi | 2026.7.22 | 2026.11.20 | 수정 버전 2026.10.18 |
| msgpack (개발 lock) | 1.2.2 | 1.2.4 | 수정 버전 1.2.3 |
| opentelemetry-api (개발·MCP lock) | 1.44.0 | 1.46.1 | 수정 버전 1.45.2 |

pillow 13을 쓰려면 상위 사슬을 같이 올려야 한다: fastembed 0.8.1은 `pillow<13.0`, fastembed 0.9.1부터 `pillow<14.0`(qdrant/fastembed#830). qdrant-client 1.19.1은 `fastembed<0.9`, 1.20.x는 `fastembed>=0.9,<0.10`. 그래서 `qdrant-client[fastembed]` 1.19.1 → 1.20.1, fastembed 0.8.1 → 0.9.1.

## 확인한 것

- 바뀐 패키지의 의존 조건(PyPI 메타데이터, Python 3.11~3.14 × Linux·macOS·Windows 마커)을 lock의 나머지 고정 버전과 대조: 빠진 의존성 0, 충돌 0.
- 다른 패키지가 바뀐 패키지에 거는 조건: beautifulsoup4 `soupsieve>=1.6.1`, cachecontrol `msgpack<2.0.0`·`filelock>=3.8.0`, huggingface-hub `filelock>=3.10.0`, mcp `opentelemetry-api>=1.28.0`. 모두 만족.
- 해시는 PyPI JSON API의 배포 파일 sha256 전부(기존 lock과 같은 방식: 예 pillow 12.3.0 87개 = PyPI 파일 87개).
- qdrant-client 1.20.0 동작 변경(macOS 병렬 업로드 시작 방식, REST 경로 인코딩, 업로드 길이 검사)과 fastembed 0.9.x 업그레이드 노트는 이 저장소가 쓰는 API(`models.Document` + `upsert`/`query_points`, 모델 `paraphrase-multilingual-MiniLM-L12-v2`)에 해당하지 않는다.
- soupsieve 3.0.1 분기는 Python 3.11.0~3.11.4 전용이다. CI(`setup-python` 3.11 최신)와 백엔드 이미지(`python:3.11.16-slim-trixie`)는 4.1.5를 쓴다. pip-audit는 현재 환경에 맞지 않는 마커 줄을 건너뛴다(pip-audit 2.10.1 `requirement.py`).
- 새 lock을 OSV로 다시 조회: 3.11.5 미만 분기의 soupsieve 3.0.1 말고 취약점 0.

## 남은 것

- 이번 lock은 `uv pip compile --upgrade-package <위 패키지>`와 같은 결과를 손으로 만들었다(이 맥에서 uv를 쓰지 않음). 다음에 lock 전체를 다시 만들 때 `requirements-dev.in` 머리말의 uv 명령으로 같은 결과가 나오는지 확인한다.
- 최종 판정은 CI(단위 테스트, pip-audit, 통합 테스트, Compose 이미지 빌드)다.
