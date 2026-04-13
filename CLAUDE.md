# MDV 프로젝트 — Claude 컨텍스트 문서

## 프로젝트 개요
- **목표**: Obsidian 유사 마크다운 뷰어+편집기 (C++ 네이티브)
- **개발자 수준**: C++ 언리얼 주니어
- **핵심 목표**: 프로젝트 완성 + C++/DirectX11/ImGui 렌더링 지식 증진

## 기술 스택
| 역할 | 라이브러리 |
|------|-----------|
| GUI | Dear ImGui (docking branch) |
| 마크다운 파서 | MD4C |
| 그래픽 API | DirectX 11 |
| 폰트 | FreeType (ImGui 내장 연동) |
| 빌드 | CMake + Visual Studio 2022 |
| 패키지 매니저 | vcpkg |
| 설정 직렬화 | nlohmann/json |

## 주요 문서 위치
- **전체 개발 계획서**: `C:\Users\Dove\.claude\plans\vectorized-wobbling-pelican.md`
- **초안 (작업 체크리스트)**: `D:\DoveObs\Reports\MDV\main\초안.md`

## 현재 진행 단계
- Phase 0 시작 전 — 계획 수립 완료
- 다음 작업: vcpkg 설치 → FreeType 설치 → git submodule 추가

## 요구 기능
1. 마크다운 뷰 + 편집 동시 제공 (Split View)
2. 옵션: 폰트, 글자색, 배경색 커스터마이징
3. 자동저장 (기본 30초 간격)
