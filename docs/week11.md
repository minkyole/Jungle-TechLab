<div align="center">

# 🦴 Week 11 · GPU 스키닝 · 애니메이션 뷰어 · Anim Notify

**스켈레탈 애니메이션**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)

*크래프톤 정글 게임테크랩 4기 · 11주차 · 팀 프로젝트*

</div>

---

## 📖 소개

FBX 스켈레탈 메시를 GPU로 스키닝하고, 애니메이션을 확인 · 편집하는 뷰어와 Notify 시스템을 만들었습니다.

## 🙋 내가 맡은 부분

| | 기⁠능 | 내⁠용 |
|:---:|---|---|
| 🦴 | **스⁠키⁠닝** | `ApplyPose`, GPU 스⁠키⁠닝 |
| 🎞️ | **뷰⁠어** | 애⁠니⁠메⁠이⁠션 시⁠퀀⁠스 뷰⁠어(타⁠임⁠라⁠인 · 스⁠크⁠럽 · 재⁠생 속⁠도), HDR + ToneMap, Bone Weight Heatmap |
| 🔔 | **Anim Notify** | Notify / NotifyState, `.notify` 저⁠장 · 로⁠드, 뷰⁠어 편⁠집 · 미⁠리⁠보⁠기, Lua 시⁠연 |

> 📂 **주요 파일:** `SkeletalMeshViewerPanel.*`, `SkinnedMeshComponent.*`, `AnimNotify.h`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[애니메이션<br/>클립] --> B[현재 시간 포즈<br/>샘플링]
    B --> C[ApplyPose<br/>본 행렬 계산]
    C --> D[본 행렬 상수<br/>버퍼]
    D --> E[정점 셰이더<br/>GPU 스키닝]
    B --> F[Notify 구간<br/>검사]
    F --> G[Notify 발동 ·<br/>NotifyState<br/>Begin/End]
```

## 🚀 빌드 및 실행

```bat
SlnGenerator.bat
```

생성된 `Hitori.slnx`를 Visual Studio 2022로 열고 빌드합니다. (Windows · x64)

## 👥 팀

| 팀⁠원 | 내 커⁠밋 |
|---|:---:|
| tiresomenist, ksang9609, taehun01, minkyole | 25개 (merge 제⁠외) |

---

<div align="center">

[📚 전체 주차 보기](../README.md)

</div>
