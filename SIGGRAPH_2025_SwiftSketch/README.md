# SwiftSketch (SIGGRAPH 2025)

> **SwiftSketch: A Diffusion Model for Image-to-Vector Sketch Generation**
> Ellie Arar, Yarden Frenkel, Daniel Cohen-Or, Ariel Shamir, Yael Vinker · [논문 (DOI)](https://doi.org/10.1145/3721238.3730612) · [서베이 발표 자료 (PDF)](./docs/SwiftSketch-Paper-Survey.pdf)

| 문제 | 해결 | 결과 |
|---|---|---|
| 기존 VLM 최적화 방식은 스케치 한 장에 **수 분~1시간** | 스트로크 좌표 공간에서 바로 노이즈를 지우는 **Transformer 디퓨전 모델** | 스케치당 **약 0.5초**, 100개 클래스에서 일반화 |

![SwiftSketch 학습 과정](./assets/swiftsketch_training.png)
<sub>학습 과정: CLIP 이미지 임베딩을 조건으로, 노이즈가 섞인 스트로크 제어점 S<sup>t</sup>에서 원래 스케치 S<sup>0</sup>를 예측합니다. 손실은 제어점 L1 + 래스터 LPIPS. 출처: Arar et al., 2025 (발표 자료에서 주석 추가)</sub>

## 1. 연구 배경
- 기존 VLM 기반 벡터 스케치 생성은 반복 최적화(역전파)에 의존해 스케치 한 장에 수 분 이상 걸립니다.
- 그래서 대화형 애플리케이션이나 대규모 스케치 데이터 생성에는 쓰기 어렵습니다.

## 2. 핵심 기여
- **ControlSketch & 데이터셋** — SDS 손실에 Depth ControlNet을 결합한 최적화 기법으로 **100개 클래스, 35,000쌍 이상**의 이미지-스케치 데이터를 구축
- **SwiftSketch 모델** — 스트로크 제어점 공간에서 가우시안 노이즈를 점진적으로 제거하는 Transformer-decoder 디퓨전 모델
- **빠른 생성** — 10분 가까이 걸리던 최적화 결과의 분포를 학습해 스케치당 약 0.5초 (완전한 실시간은 아니지만 실시간을 향한 진전)

## 3. 방법
1. **특징 추출** — 사전학습 CLIP 이미지 인코더(ResNet)로 입력 이미지의 기하·의미 특징 추출
2. **디노이징** — 이미지 임베딩과 타임스텝을 cross-attention으로 Transformer-decoder에 넣어 **32개 스트로크** 좌표의 노이즈 제거
3. **학습 목표** — 제어점 L1 거리 $\mathcal{L}_{points}$ + 래스터 이미지 LPIPS 거리 $\mathcal{L}_{raster}$
4. **정제 단계** — 마지막에 미세조정된 복제 네트워크 $M_{\theta^+}$로 남은 노이즈를 한 번 더 제거

## 4. 한계와 향후 연구
- 학습에 없던 카테고리에서는 스케치가 노이즈처럼 보이는 등 **일반화 성능이 떨어집니다.**
- 정제 단계가 눈·코 같은 **세부 디테일까지 지나치게 단순화**합니다.
- 스트로크 수가 **32개로 고정**되어 있어, 추상화 수준을 바꿀 수 있는 가변 스트로크 생성이 과제입니다.

## 5. 포팅 기록과 생각

> ✏️ **직접 작성 필요** — 포팅하면서 겪은 문제(환경 · 의존성 · GPU 메모리 등)와 해결, 직접 돌려 보고 확인한 한계(예: Unseen 카테고리 결과)를 2~3줄로 적어 주세요. 실행 결과 그림이 있으면 `assets/`에 넣어 여기에 배치하면 좋습니다.
