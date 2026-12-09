<div align="center">

# ✨ Week 12 · 파티클 시스템 · LOD

**언리얼 Cascade 구조를 따른 파티클**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)

*크래프톤 정글 게임테크랩 4기 · 12주차 · 팀 프로젝트*

</div>

---

## 📖 소개

이미터 · 모듈 구조의 파티클 시스템을 만들었습니다. 저는 **이미터 인스턴스 코어, 컴포넌트 · 씬 프록시 구조, 파티클 LOD**를 맡았습니다.

## 🙋 내가 맡은 부분

| | 기⁠능 | 내⁠용 |
|:---:|---|---|
| ⚙️ | **코⁠어** | 이⁠미⁠터 인⁠스⁠턴⁠스 메⁠모⁠리 블⁠록, Spawn / Kill / Tick, Rate · Burst 스⁠폰, 로⁠컬 · 월⁠드 스⁠페⁠이⁠스 |
| 🏗️ | **구⁠조** | ParticleSystemComponent / Actor, SceneProxy, Sprite · Mesh 이⁠미⁠터 분⁠리, 고⁠정 · 동⁠적 바⁠운⁠드 |
| 📉 | **LOD** | 카⁠메⁠라 거⁠리 기⁠반 LOD, 에⁠디⁠터 LOD 편⁠집 · Regen |
| 🎆 | **기⁠타** | 메⁠시 이⁠미⁠터 그⁠림⁠자, 쇼⁠케⁠이⁠스 씬 |

> 📂 **주요 파일:** `ParticleEmitterInstance.*`, `ParticleSystemComponent.*`, `ParticleLODLevel.cpp`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[UParticleSystem<br/>에셋] --> B[카메라 거리로<br/>LOD 선택]
    B --> C[이미터<br/>인스턴스 Tick]
    C --> D[Spawn 모듈<br/>Rate · Burst]
    C --> E[Update 모듈]
    D --> F[메모리 블록에<br/>파티클 기록]
    E --> F
    F --> G[DynamicEmitterData]
    G --> H[SceneProxy →<br/>Sprite · Mesh<br/>그리기]
```

## 🚀 빌드 및 실행

```bat
SlnGenerator.bat
```

생성된 `Hitori.slnx`를 Visual Studio 2022로 열고 빌드합니다. (Windows · x64)

## 👥 팀

| 팀⁠원 | 내 커⁠밋 |
|---|:---:|
| ksang9609, minkyole, 808Jade, songkuk1 | 40개 (merge 제⁠외) |

---

<div align="center">

[📚 전체 주차 보기](../README.md)

</div>
