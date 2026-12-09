<div align="center">

# 🎮 Jungle TechLab

**매주 새로운 팀과 C++ 게임 엔진을 만든 기록**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)
![PhysX](https://img.shields.io/badge/PhysX-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

`14주` · `매주 새로운 팀`

</div>

---

## 📖 소개

크래프톤 정글 게임테크랩 4기에서 **매주 새로운 팀**과 C++ / DirectX 11 기반 게임 엔진을 만들었습니다.<br>
매주 다른 팀원의 코드베이스에 합류해서, 렌더링 · 에디터 · 최적화 · 스크립팅 · 애니메이션 · 파티클 · 물리 · 지형 기능을 설계하고 통합했습니다.

> 💡 각 주차 레포는 원본 팀 레포를 포트폴리오용으로 미러링했습니다.

## 🏆 분야별 하이라이트

<table>
<tr>
<td width="33%" valign="top">

### 🎨 렌⁠더⁠링
- Uber Shader · Point Light
- Shadow Map · **PCF / PCSS**
- **DBuffer · Projected Decal**
- Terrain **Geomipmapping**

</td>
<td width="33%" valign="top">

### ⚡ 최⁠적⁠화
- **BVH** 피⁠킹 · 절⁠두⁠체 컬⁠링
- **HZB 오⁠클⁠루⁠전 컬⁠링**
- 쿼⁠드⁠트⁠리 청⁠크 컬⁠링
- 캐⁠시 · Tracy 프⁠로⁠파⁠일⁠링

</td>
<td width="33%" valign="top">

### 🏗️ 엔⁠진 구⁠조
- UWorld / ULevel
- UEditorEngine · **PIE**
- FName · TObjectIterator
- 컴⁠포⁠넌⁠트 계⁠층 직⁠렬⁠화

</td>
</tr>
<tr>
<td valign="top">

### 🛠️ 툴 · 에⁠디⁠터
- **시⁠퀀⁠서 에⁠디⁠터**
- **Physics Asset 에⁠디⁠터**
- 애⁠니⁠메⁠이⁠션 시⁠퀀⁠스 뷰⁠어
- 기⁠즈⁠모 · 아⁠웃⁠라⁠이⁠너

</td>
<td valign="top">

### 🦴 애⁠니⁠메⁠이⁠션 · 이⁠펙⁠트
- **GPU 스⁠키⁠닝**
- Anim Notify
- **파⁠티⁠클 시⁠스⁠템 · LOD**
- Bone Weight Heatmap

</td>
<td valign="top">

### 📜 스⁠크⁠립⁠팅 · 물⁠리
- **Lua ScriptSystem**
- Hot Reload
- PhysX 씬 쿼⁠리
- 물⁠리 디⁠버⁠그 드⁠로⁠우

</td>
</tr>
</table>

## 🗓️ 주차별 프로젝트

| 주⁠차 | 주⁠제 | 내⁠가 맡⁠은 대⁠표 기⁠능 | 레⁠포 | 태⁠그&nbsp;/&nbsp;문⁠서 |
|:---:|---|---|:---:|:---:|
| **01** | 🐸 FrogEgg Merge (2D 물⁠리 합⁠성 게⁠임) | 합⁠성 · 스⁠코⁠어 로⁠직, 게⁠임⁠패⁠드 입⁠력, 오⁠디⁠오 | [레⁠포](https://github.com/minkyole/Jungle-week1) | [v1.0](https://github.com/minkyole/Jungle-week1/releases/tag/v1.0) |
| **02** | 🧊 기⁠본 도⁠형 · 에⁠디⁠터 | Cube · Plane · Sphere, AABB 피⁠킹, 기⁠즈⁠모, 아⁠웃⁠라⁠이⁠너 | [레⁠포](https://github.com/minkyole/Jungle-week2) | [v1.0](https://github.com/minkyole/Jungle-week2/releases/tag/v1.0) |
| **03** | 🧱 엔⁠진 기⁠반 시⁠스⁠템 | FName, 그⁠리⁠드, ini 설⁠정, UUID 빌⁠보⁠드, ShowFlag | [레⁠포](https://github.com/minkyole/Jungle-week3) | [v1.0](https://github.com/minkyole/Jungle-week3/releases/tag/v1.0) |
| **04** | 📦 OBJ 임⁠포⁠트 · UObject 순⁠회 | OBJ / MTL 파⁠서, TObjectIterator, 로⁠딩 이⁠미⁠지 | [레⁠포](https://github.com/minkyole/Jungle-week4) | [v1.0](https://github.com/minkyole/Jungle-week4/releases/tag/v1.0) |
| **05** | ⚡ 렌⁠더⁠링 최⁠적⁠화 | BVH 피⁠킹 · 절⁠두⁠체 컬⁠링, HZB 오⁠클⁠루⁠전 컬⁠링, 캐⁠시 | [레⁠포](https://github.com/minkyole/Jungle-week5) | [v1.0](https://github.com/minkyole/Jungle-week5/releases/tag/v1.0) |
| **06** | 🏗️ 엔⁠진 구⁠조 · 컴⁠포⁠넌⁠트 | UWorld / ULevel, UEditorEngine, PIE, 계⁠층 직⁠렬⁠화 | [레⁠포](https://github.com/minkyole/Jungle-week6) | [v1.0](https://github.com/minkyole/Jungle-week6/releases/tag/v1.0) |
| **07** | 💡 라⁠이⁠팅 | Uber Shader, Lambert / Gouraud, Point Light, 노⁠멀⁠맵 | [레⁠포](https://github.com/minkyole/Jungle-week7) | [v1.0](https://github.com/minkyole/Jungle-week7/releases/tag/v1.0) |
| **08** | 🌑 그⁠림⁠자 | Spot 섀⁠도⁠우⁠맵, PCF / PCSS, CSM 필⁠터⁠링 | [레⁠포](https://github.com/minkyole/Jungle-week8) | [v1.0](https://github.com/minkyole/Jungle-week8/releases/tag/v1.0) |
| **09** | 📜 스⁠크⁠립⁠팅 · 게⁠임 제⁠작 | Lua + Hot Reload, 시⁠퀀⁠서 에⁠디⁠터, 게⁠임 UI | [레⁠포](https://github.com/minkyole/Jungle-week9) | [v1.0](https://github.com/minkyole/Jungle-week9/releases/tag/v1.0) |
| **10** | 🎯 데⁠칼 | DBuffer 데⁠칼, Projected Decal, 데⁠칼 노⁠멀 | [레⁠포](https://github.com/minkyole/Jungle-week10) | [v1.0](https://github.com/minkyole/Jungle-week10/releases/tag/v1.0) |
| **11** | 🦴 스⁠켈⁠레⁠탈 애⁠니⁠메⁠이⁠션 | GPU 스⁠키⁠닝, 시⁠퀀⁠스 뷰⁠어, Anim Notify | [레⁠포](https://github.com/minkyole/TechLabWeek11-Team4) | [문⁠서](docs/week11.md) |
| **12** | ✨ 파⁠티⁠클 시⁠스⁠템 | 이⁠미⁠터 인⁠스⁠턴⁠스 · 모⁠듈, 파⁠티⁠클 LOD, 메⁠시 이⁠미⁠터 | [레⁠포](https://github.com/minkyole/TechLabWeek12-Team4) | [문⁠서](docs/week12.md) |
| **13** | 🧲 물⁠리 (PhysX) | Physics Asset 에⁠디⁠터, 디⁠버⁠그 드⁠로⁠우, 씬 쿼⁠리 | [레⁠포](https://github.com/minkyole/Jungle-week13) | [v1.0](https://github.com/minkyole/Jungle-week13/releases/tag/v1.0) |
| **14** | ⛰️ 지⁠형 | 하⁠이⁠트⁠맵, 청⁠크 렌⁠더⁠링, Geomipmapping + Stitching | [레⁠포](https://github.com/minkyole/Jungle-week14) | [v1.0](https://github.com/minkyole/Jungle-week14/releases/tag/v1.0) |

> 각 레포 README에 내가 맡은 기능, 동작 흐름, 빌드 방법을 정리했습니다. `v1.0`은 최종 제출본입니다.

## 🧰 기술 스택

| 분⁠류 | 사⁠용 기⁠술 |
|---|---|
| 언⁠어 | C++, HLSL, Lua |
| 그⁠래⁠픽⁠스 | DirectX 11 |
| 에⁠디⁠터 UI | ImGui, ImSequencer |
| 물⁠리 | PhysX |
| 빌⁠드 · 도⁠구 | premake, vcpkg, Tracy Profiler |
