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

| | 기능 | 내용 |
|:---:|---|---|
| ⚙️ | **코어** | 이미터 인스턴스 메모리 블록, Spawn / Kill / Tick, Rate · Burst 스폰, 로컬 · 월드 스페이스 |
| 🏗️ | **구조** | ParticleSystemComponent / Actor, SceneProxy, Sprite · Mesh 이미터 분리, 고정 · 동적 바운드 |
| 📉 | **LOD** | 카메라 거리 기반 LOD, 에디터 LOD 편집 · Regen |
| 🎆 | **기타** | 메시 이미터 그림자, 쇼케이스 씬 |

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

| 팀원 | 내 커밋 |
|---|:---:|
| ksang9609, minkyole, 808Jade, songkuk1 | 40개 (merge 제외) |

---

<div align="center">

[📚 전체 주차 보기](../README.md)

</div>
