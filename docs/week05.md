# Week 5 — 렌더링 최적화

| 📌 항목 | 내용 |
|---|---|
| 📦 레포 | [Jungle-week5](https://github.com/minkyole/Jungle-week5) |
| 🏷️ 최종 제출본 | [v1.0](https://github.com/minkyole/Jungle-week5/releases/tag/v1.0) |
| 👥 팀 | ppika-chu, minkyole, VirtualExplorer7613, dev-ghlee |
| ✍️ 내 커밋 | 32개 |

## 🖼️ 결과

<!-- TODO: 스크린샷/GIF를 images/week05-*.png 로 넣고 아래 주석을 해제하세요 -->
<!-- ![week05](../images/week05-demo.gif) -->

## 🙋 내가 맡은 부분

- **컬링**: BVH 기반 피킹/절두체 컬링, 평면 마스크 컬링, HZB 오클루전 컬링
- **캐시 최적화**: World Matrix/AABB/텍스처/샘플러 캐시, 움직일 때만 Refit
- **프로파일링**: `ScopeCycleCounter`, Tracy 구간, Stat 표시

> 📂 **주요 파일:** `FBVH.*`, `FFrustum.h`, `UStaticMeshComponent.cpp`, `Renderer.cpp`

## 🏗️ 구조

<!-- TODO: 내가 만든 기능의 클래스 계층도 (Mermaid). 예시:
```mermaid
classDiagram
    UObject <|-- AActor
```
-->

## 🔥 어려웠던 점과 해결

<!-- TODO: 문제 → 원인 → 해결 → 결과 순으로 1~2개 -->
- **문제**:
- **원인**:
- **해결**:

---
[← 목록으로](../README.md)
