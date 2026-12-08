<div align="center">

# 🎮 Jungle TechLab

**매주 새로운 팀과 C++ 게임 엔진을 만든 기록**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)
![PhysX](https://img.shields.io/badge/PhysX-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

`14주` · `매주 새로운 팀` · `내 커밋 517개`

</div>

---

## 📖 소개

정글 게임테크랩에서 **매주 새로운 팀**과 C++ / DirectX 11 기반 게임 엔진을 만들었습니다.
매주 다른 팀원의 코드베이스에 합류해서, 렌더링 · 에디터 · 최적화 · 스크립팅 · 애니메이션 · 파티클 · 물리 · 지형 기능을 설계하고 통합했습니다.

> 💡 각 주차 레포는 원본 팀 레포를 포트폴리오용으로 미러링했고, 최종 제출본에 `v1.0` 태그를 달았습니다.

## 🏆 분야별 하이라이트

<table>
<tr>
<td width="33%" valign="top">

### 🎨 렌더링
- Uber Shader · Point Light
- Shadow Map · **PCF / PCSS**
- **DBuffer · Projected Decal**
- Terrain **Geomipmapping**

</td>
<td width="33%" valign="top">

### ⚡ 최적화
- **BVH** 피킹 · 절두체 컬링
- **HZB 오클루전 컬링**
- 쿼드트리 청크 컬링
- 캐시 · Tracy 프로파일링

</td>
<td width="33%" valign="top">

### 🏗️ 엔진 구조
- UWorld / ULevel
- UEditorEngine · **PIE**
- FName · TObjectIterator
- 컴포넌트 계층 직렬화

</td>
</tr>
<tr>
<td valign="top">

### 🛠️ 툴 · 에디터
- **시퀀서 에디터**
- **Physics Asset 에디터**
- 애니메이션 시퀀스 뷰어
- 기즈모 · 아웃라이너

</td>
<td valign="top">

### 🦴 애니메이션 · 이펙트
- **GPU 스키닝**
- Anim Notify
- **파티클 시스템 · LOD**
- Bone Weight Heatmap

</td>
<td valign="top">

### 📜 스크립팅 · 물리
- **Lua ScriptSystem**
- Hot Reload
- PhysX 씬 쿼리
- 물리 디버그 드로우

</td>
</tr>
</table>

## 🗓️ 주차별 프로젝트

| 주차 | 주제 | 내가 맡은 대표 기능 | 커밋 | 링크 |
|:---:|---|---|:---:|---|
| **01** | 🍉 2D 과일 머지 게임 | 머지 · 스코어 로직, 게임패드 입력, 오디오 | 29 | [📦](https://github.com/minkyole/Jungle-week1) [🏷️](https://github.com/minkyole/Jungle-week1/releases/tag/v1.0) [📝](docs/week01.md) |
| **02** | 🧊 기본 도형 · 에디터 | Cube · Plane · Sphere, AABB 피킹, 기즈모, 아웃라이너 | 24 | [📦](https://github.com/minkyole/Jungle-week2) [🏷️](https://github.com/minkyole/Jungle-week2/releases/tag/v1.0) [📝](docs/week02.md) |
| **03** | 🧱 엔진 기반 시스템 | FName, 그리드, ini 설정, UUID 빌보드, ShowFlag | 44 | [📦](https://github.com/minkyole/Jungle-week3) [🏷️](https://github.com/minkyole/Jungle-week3/releases/tag/v1.0) [📝](docs/week03.md) |
| **04** | 📦 OBJ 임포트 · UObject 순회 | OBJ / MTL 파서, TObjectIterator, 로딩 이미지 | 25 | [📦](https://github.com/minkyole/Jungle-week4) [🏷️](https://github.com/minkyole/Jungle-week4/releases/tag/v1.0) [📝](docs/week04.md) |
| **05** | ⚡ 렌더링 최적화 | BVH 피킹 · 절두체 컬링, HZB 오클루전 컬링, 캐시 | 32 | [📦](https://github.com/minkyole/Jungle-week5) [🏷️](https://github.com/minkyole/Jungle-week5/releases/tag/v1.0) [📝](docs/week05.md) |
| **06** | 🏗️ 엔진 구조 · 컴포넌트 | UWorld / ULevel, UEditorEngine, PIE, 계층 직렬화 | 29 | [📦](https://github.com/minkyole/Jungle-week6) [🏷️](https://github.com/minkyole/Jungle-week6/releases/tag/v1.0) [📝](docs/week06.md) |
| **07** | 💡 라이팅 | Uber Shader, Lambert / Gouraud, Point Light, 노멀맵 | 27 | [📦](https://github.com/minkyole/Jungle-week7) [🏷️](https://github.com/minkyole/Jungle-week7/releases/tag/v1.0) [📝](docs/week07.md) |
| **08** | 🌑 그림자 | Spot 섀도우맵, PCF / PCSS, CSM 필터링 | 28 | [📦](https://github.com/minkyole/Jungle-week8) [🏷️](https://github.com/minkyole/Jungle-week8/releases/tag/v1.0) [📝](docs/week08.md) |
| **09** | 📜 스크립팅 · 게임 제작 | Lua + Hot Reload, 시퀀서 에디터, 게임 UI | **75** | [📦](https://github.com/minkyole/Jungle-week9) [🏷️](https://github.com/minkyole/Jungle-week9/releases/tag/v1.0) [📝](docs/week09.md) |
| **10** | 🎯 데칼 | DBuffer 데칼, Projected Decal, 데칼 노멀 | 17 | [📦](https://github.com/minkyole/Jungle-week10) [🏷️](https://github.com/minkyole/Jungle-week10/releases/tag/v1.0) [📝](docs/week10.md) |
| **11** | 🦴 스켈레탈 애니메이션 | GPU 스키닝, 시퀀스 뷰어, Anim Notify | 41 | [📦](https://github.com/minkyole/TechLabWeek11-Team4) [📝](docs/week11.md) |
| **12** | ✨ 파티클 시스템 | 이미터 인스턴스 · 모듈, 파티클 LOD, 메시 이미터 | 63 | [📦](https://github.com/minkyole/TechLabWeek12-Team4) [📝](docs/week12.md) |
| **13** | 🧲 물리 (PhysX) | Physics Asset 에디터, 디버그 드로우, 씬 쿼리 | 47 | [📦](https://github.com/minkyole/Jungle-week13) [🏷️](https://github.com/minkyole/Jungle-week13/releases/tag/v1.0) [📝](docs/week13.md) |
| **14** | ⛰️ 지형 | 하이트맵, 청크 렌더링, Geomipmapping + Stitching | 36 | [📦](https://github.com/minkyole/Jungle-week14) [🏷️](https://github.com/minkyole/Jungle-week14/releases/tag/v1.0) [📝](docs/week14.md) |

<sub>📦 레포 · 🏷️ 최종 제출본 (v1.0) · 📝 상세 문서</sub>

## 🧰 기술 스택

| 분류 | 사용 기술 |
|---|---|
| 언어 | C++, HLSL, Lua |
| 그래픽스 | DirectX 11 |
| 에디터 UI | ImGui, ImSequencer |
| 물리 | PhysX |
| 빌드 · 도구 | premake, vcpkg, Tracy Profiler |
