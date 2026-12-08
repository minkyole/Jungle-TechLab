# Jungle TechLab — 15주 C++ 게임 엔진 개발

정글 게임테크랩에서 15주 동안 **매주 새로운 팀**과 C++ / DirectX 11 기반 게임 엔진을 만들며
렌더링, 에디터, 최적화, 스크립팅, 애니메이션, 파티클, 물리, 지형을 구현했습니다.

- 매주 다른 팀원의 코드베이스에 합류해 기능을 설계하고 통합했습니다.
- 각 주차 레포는 원본 팀 레포를 포트폴리오용으로 미러링했고, 최종 제출본에 `v1.0` 태그를 달았습니다.

## 에픽 프로젝트: Macaw (Week 15)

<!-- TODO: 대표 GIF와 한 줄 소개 (팀과 상의 후 작성) -->
[week15-Macaw](https://github.com/minkyole/week15-Macaw) · [상세](docs/week15.md)

## 주차별 프로젝트

| 주차 | 주제 | 내가 맡은 대표 기능 | 링크 |
|---|---|---|---|
| 1 | 2D 과일 머지 게임 | 머지/스코어 로직, 게임패드 입력, 오디오 | [repo](https://github.com/minkyole/Jungle-week1) · [v1.0](https://github.com/minkyole/Jungle-week1/releases/tag/v1.0) · [상세](docs/week01.md) |
| 2 | 기본 도형 · 에디터 | 기본 도형(Cube/Plane/Sphere), AABB 피킹, 기즈모 UI, 아웃라이너 | [repo](https://github.com/minkyole/Jungle-week2) · [v1.0](https://github.com/minkyole/Jungle-week2/releases/tag/v1.0) · [상세](docs/week02.md) |
| 3 | 엔진 기반 시스템 | FName, 그리드, ini 설정, UUID 빌보드, ShowFlag | [repo](https://github.com/minkyole/Jungle-week3) · [v1.0](https://github.com/minkyole/Jungle-week3/releases/tag/v1.0) · [상세](docs/week03.md) |
| 4 | OBJ 임포트 · UObject 순회 | OBJ/MTL 파서, TObjectIterator, 로딩 이미지 | [repo](https://github.com/minkyole/Jungle-week4) · [v1.0](https://github.com/minkyole/Jungle-week4/releases/tag/v1.0) · [상세](docs/week04.md) |
| 5 | 렌더링 최적화 | BVH 피킹/절두체 컬링, HZB 오클루전 컬링, 캐시 최적화, 프로파일링 | [repo](https://github.com/minkyole/Jungle-week5) · [v1.0](https://github.com/minkyole/Jungle-week5/releases/tag/v1.0) · [상세](docs/week05.md) |
| 6 | 엔진 구조 · 컴포넌트 | UWorld/ULevel, UEditorEngine 구조, PIE 월드 복제, 컴포넌트 계층 직렬화 | [repo](https://github.com/minkyole/Jungle-week6) · [v1.0](https://github.com/minkyole/Jungle-week6/releases/tag/v1.0) · [상세](docs/week06.md) |
| 7 | 라이팅 | Uber Shader, Lambert/Gouraud, Point Light, 노멀맵, MTL 확장 | [repo](https://github.com/minkyole/Jungle-week7) · [v1.0](https://github.com/minkyole/Jungle-week7/releases/tag/v1.0) · [상세](docs/week07.md) |
| 8 | 그림자 | Spot 섀도우맵, PCF/PCSS(Directional·Spot·Point), CSM 필터링 | [repo](https://github.com/minkyole/Jungle-week8) · [v1.0](https://github.com/minkyole/Jungle-week8/releases/tag/v1.0) · [상세](docs/week08.md) |
| 9 | 스크립팅 · 게임 제작 | Lua ScriptSystem + Hot Reload, 시퀀서 에디터, 게임 UI | [repo](https://github.com/minkyole/Jungle-week9) · [v1.0](https://github.com/minkyole/Jungle-week9/releases/tag/v1.0) · [상세](docs/week09.md) |
| 10 | 데칼 | DBuffer 데칼, Projected Decal(SSD), 데칼 노멀, Fake Spot Light | [repo](https://github.com/minkyole/Jungle-week10) · [v1.0](https://github.com/minkyole/Jungle-week10/releases/tag/v1.0) · [상세](docs/week10.md) |
| 11 | 스켈레탈 애니메이션 | GPU 스키닝, 애니메이션 시퀀스 뷰어, Anim Notify, Bone Weight Heatmap | [repo](https://github.com/minkyole/TechLabWeek11-Team4) · [상세](docs/week11.md) |
| 12 | 파티클 시스템 | 이미터 인스턴스/모듈, 파티클 LOD, 메시 이미터, 쇼케이스 씬 | [repo](https://github.com/minkyole/TechLabWeek12-Team4) · [상세](docs/week12.md) |
| 13 | 물리 (PhysX) | Physics Asset 에디터, 물리 디버그 드로우, PhysX 씬 쿼리 | [repo](https://github.com/minkyole/Jungle-week13) · [v1.0](https://github.com/minkyole/Jungle-week13/releases/tag/v1.0) · [상세](docs/week13.md) |
| 14 | 지형 | 하이트맵 로더, 청크 렌더링, Geomipmapping LOD + Stitching, 쿼드트리 컬링 | [repo](https://github.com/minkyole/Jungle-week14) · [v1.0](https://github.com/minkyole/Jungle-week14/releases/tag/v1.0) · [상세](docs/week14.md) |
| 15 | Macaw 엔진 (에픽) | *(팀과 상의 후 작성)* | [repo](https://github.com/minkyole/week15-Macaw) · [상세](docs/week15.md) |

## 기술 스택

C++ · DirectX 11 · HLSL · ImGui · Lua · PhysX · premake · vcpkg · Tracy
