# Integrated Transfer Molding Testbed for Wire Sweeping and Mold Parallelism Control
**와이어 스위핑 및 금형 평행도 제어 통합 트랜스퍼 몰딩 실험 장비**

- **과목명:** 첨단반도체패키징 (기말 프로젝트)
- **작성자:** 백기은 (학번: 20231157)

---

## 1. 프로젝트 개요
반도체 트랜스퍼 몰딩 공정에서 발생하는 핵심 불량인 **와이어 스위핑(Wire Sweeping)**과 **몰드 플래시(Mold Flash)**를 상온·저압 가시화 금형 플랫폼에서 동시에 재현하고 정량화하기 위한 통합 실험 장비 및 디지털 트윈 시뮬레이션 시스템입니다.

## 2. 핵심 하드웨어 및 계측 사양
- **장비 풋프린트 / 상부 플래튼:** `500 × 450 mm` 베이스 / `Al6061-T6` (`250 × 210 × 20 mm`)
- **가시화 창 / 캐비티:** 상온·저압 전용 투명창 (`200 × 140 × 15 mm`) / 캐비티 (`120 × 80 mm`), 교체형 스페이서 (`1 / 2 / 3 mm`)
- **3점 평행도 및 클램프 제어:** 적색 로드셀 3점(하중 감시)과 녹색 간극 센서 3점(기울기 `±0.5°`, 해상도 `0.01°` 계측) 분리 배치
- **동기화 계측:** 상부 고속 카메라(`H=340 mm` 지주) 영상 변형량($\delta_{\max}$)과 내부 압력·하중·간극 데이터의 단일 시간축(Timestamp) 동기화

## 3. 저장소 디렉토리 구조
```text
├── index.html                                    # 디지털 트윈 웹 HMI & DOE(실험 A~D) 시뮬레이터
├── docs/
│   ├── engineering_drawings.pdf                  # 제작용 설계 도면 4매 (도면 1/4 ~ 4/4)
│   └── technical_report.pdf                      # 최종 기술 레포트 및 트러블슈팅 로그
├── media/
│   ├── digital_twin_simulation_narration.mp4     # 공정 유동·와이어 스위핑 음성 설명 시뮬레이션 영상
│   └── hardware_operation_simulation.mp4         # 설계 도면 기반 4단계 하드웨어 동작 설명 영상
└── src/
    ├── digital_twin_sim.py                       # 공정 시뮬레이션 및 TTS 영상 생성 코드
    └── hardware_sim.py                           # 하드웨어 기구 구동 시뮬레이션 영상 생성 코드
