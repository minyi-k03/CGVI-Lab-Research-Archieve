# CGVI Lab Research Archive

> 상명대학교 CGVI Lab **학부연구생(2025.06 ~)** 으로 참여하며 진행한 **AI · 컴퓨터 그래픽스 논문 서베이**와 **공개 코드 포팅** 기록입니다.

<p align="center">
  <img src="SIGGRAPH_2025_SwiftSketch/assets/swiftsketch_teaser.png" width="85%" alt="SwiftSketch: 노이즈 스트로크에서 벡터 스케치를 복원하는 과정">
</p>
<p align="center"><sub>SwiftSketch (SIGGRAPH 2025) — 가우시안 노이즈가 섞인 스트로크에서 벡터 스케치를 복원합니다. 출처: Arar et al., 2025</sub></p>

## 연구 목록

| # | 논문 | 학회 | 한 줄 요약 | 자료 | 상태 |
|:-:|---|:-:|---|---|---|
| 1 | **SwiftSketch: A Diffusion Model for Image-to-Vector Sketch Generation** | SIGGRAPH 2025 | 이미지 → 벡터 스케치를 **약 0.5초**에 생성하는 Transformer 디퓨전 모델 | [정리](./SIGGRAPH_2025_SwiftSketch) · [발표 PDF](./SIGGRAPH_2025_SwiftSketch/docs/SwiftSketch-Paper-Survey.pdf) | ✅ 서베이 · 🔄 포팅 코드 정리 중 |

## 진행 방식

1. **서베이** — 논문을 읽고 배경 · 기여 · 방법 · 한계를 정리해 연구실 세미나에서 발표 (56장 슬라이드)
2. **포팅** — 공개 코드를 연구실 환경에 맞게 옮겨 실행하고 재현 과정의 이슈를 기록
3. **연계** — 한계점에서 연구실 주제로 이어질 수 있는 지점을 정리

## 폴더 구조

```text
SIGGRAPH_2025_SwiftSketch/
├── README.md   # 논문 요약 (동기 · 기여 · 방법 · 한계)
├── docs/       # 서베이 발표 자료 (PDF)
├── src/        # 포팅 코드
└── assets/     # README 그림
```

## Author

**고용민 (Yongmin Ko)** · 상명대학교 소프트웨어학과 · [@minyi-k03](https://github.com/minyi-k03)
