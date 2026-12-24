<div align="center">

# 🎼 DMAestro

### DMA로 지휘하는 센서 오케스트라

STM32 3대가 **관악기·레이저 하프·드럼**이 되고 Arduino Uno가 지휘자가 되어 「나비야」를 합주합니다.<br>
같은 곡을 DMA와 폴링으로 연주해, **DMA의 이점을 귀로 듣고 숫자로 확인**합니다.

![STM32](https://img.shields.io/badge/STM32-NUCLEO--F103RB%20%C3%973-03234B?logo=stmicroelectronics&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-Uno-00878F?logo=arduino&logoColor=white)
![C](https://img.shields.io/badge/C-CMSIS%20Register-A8B9CC?logo=c&logoColor=black)
![DMA](https://img.shields.io/badge/DMA-ADC%20In%20%2B%20PWM%20Out-FF6F00)
![Web Serial](https://img.shields.io/badge/Game-Canvas%20%2B%20Web%20Serial-F7DF1E?logo=javascript&logoColor=black)

<img src="docs/images/ensemble.jpg" height="275" alt="레이저 하프, 드럼, 관악기와 보드를 연결한 합주 시스템">
<img src="docs/images/game.gif" height="275" alt="리듬게임 나비야 정원의 자동 연주 화면">

<sub>왼쪽: 합주 시스템 · 오른쪽: 리듬게임 「나비야 정원」 (자동 연주 화면)</sub>

</div>

## 한눈에 보는 결과

| 곡 전체 | DMA ON | DMA OFF (폴링) |
|---|:-:|:-:|
| 센서 읽기 CPU 사용률 (세 보드 합) | **5.1 %** | 62.8 % |
| 놓친 센서 샘플 (관악기·드럼) | **0개** | 65,875개 |
| 감지되지 않은 음 (133음 중) | **8회** | 29회 |
| 게임 점수 (13,300점 만점) | **10,290** | 8,620 |
| 박자 오차 표준편차 | 110 ms | 120 ms |

DMA는 센서 읽기에 드는 CPU를 **약 12분의 1**로 줄였고 샘플을 하나도 놓치지 않았습니다. 반면 박자 오차는 비슷했습니다. 박자는 읽기 방식보다 연주자의 타이밍과 센서 반응에 더 좌우되기 때문으로 보입니다.

<div align="center">
<img src="docs/images/panel-on-off.jpg" width="800" alt="연주 중 센서 읽기 부담 패널. 왼쪽 DMA ON, 오른쪽 DMA OFF">
</div>

> 모드마다 한 판씩 연주한 결과입니다. CPU와 놓친 샘플은 보드가 직접 잰 값이고, 놓친 음과 점수에는 연주자의 실수가 섞일 수 있습니다. 자세한 분석은 [측정 문서](docs/measurement.md)에 있습니다.

## 시연 영상

| 영상 | 내용 |
|---|---|
| [▶ DMA ON 합주](https://www.youtube.com/watch?v=vLCvvQ76XbI) | Uno의 박자에 맞춰 세 악기가 함께 연주 |
| [▶ DMA OFF 합주](https://www.youtube.com/watch?v=8QOAmAKDy0U) | B1 버튼으로 폴링으로 바꾼 뒤 같은 곡을 연주 |

## 악기

| | 관악기 | 레이저 하프 | 드럼 |
|---|:-:|:-:|:-:|
| | <img src="docs/images/wind-outside.jpg" width="250" alt="관악기"> | <img src="docs/images/harp.jpg" height="190" alt="레이저 하프"> | <img src="docs/images/drum.jpg" width="250" alt="드럼"> |
| **연주** | 마이크에 불고 조이스틱으로 음 선택 | 레이저 줄을 손으로 가림 | 패드를 손으로 침 |
| **센서** | 마이크, 조이스틱 | 레이저 + CdS 4쌍 | 피에조 2개 |
| **음** | 도·레·미·파·솔, 누르면 한 옥타브 위 | 도·레·미·솔, 화음 가능 | 킥·스네어 |
| **센서 입력** | 3채널, 8 kHz | 4채널, 연속 변환 | 2채널, 8 kHz |
| **소리 합성** | 64칸 사인파 표 | 32 kHz 4음 합성 | 31.25 kHz PCM, 4보이스 |
| **코드** | [`wind/`](wind) | [`harp/`](harp) | [`drum/`](drum) |

## 시스템 구조

```mermaid
flowchart LR
    BTN(["시작 버튼"]) --> U["Arduino Uno<br/>지휘자"]
    U -->|"박자 펄스 · EXTI"| S
    S -->|"연주 기록 · I2C 100 kHz"| U
    subgraph S["STM32 NUCLEO-F103RB ×3"]
        direction TB
        W["#1 관악기"] ~~~ H["#2 레이저 하프"] ~~~ D["#3 드럼"]
    end
    U -->|"USB 115200 bps"| PC["노트북<br/>나비야 정원"]
```

1. Uno가 박마다 10 ms 펄스를 보냅니다.
2. 각 STM32는 펄스 시각과 연주 시각을 **같은 보드의 시계로** 비교해 박자 오차를 구합니다. 그래서 USB 지연이 판정에 섞이지 않습니다.
3. 세 STM32가 I²C 마스터가 되어 연주 기록을 Uno에 보내고, Uno는 이를 USB 한 줄로 모아 게임에 넘깁니다.

### DMA 입출력

```mermaid
flowchart LR
    S["센서"] --> ADC["ADC1<br/>scan"]
    ADC -->|"DMA1 CH1<br/>circular"| IN["센서 버퍼"]
    IN --> CPU["CPU<br/>판정 · 파형 계산"]
    CPU --> OUT["파형 버퍼"]
    OUT -->|"DMA1 CH7<br/>circular"| CCR["TIM CCR1<br/>PWM"]
    CCR --> SPK["RC 필터<br/>앰프 · 스피커"]
```

B1 버튼을 누르면 **센서 쪽 DMA만** 폴링으로 바뀝니다. 처리 함수와 판정 주기, 소리 DMA는 그대로 두어 차이가 나는 조건을 "누가 ADC 값을 옮기는가" 하나로 줄였습니다.

## 구현 포인트

- **레지스터 직접 설정:** ADC, DMA, 타이머, GPIO, EXTI, I²C, DWT를 CMSIS 레지스터로 설정했습니다. 드럼은 HAL을 전혀 쓰지 않습니다.
- **더블 버퍼링:** 버퍼의 반이 전송될 때마다 인터럽트를 받아, 한쪽을 보내는 동안 다른 쪽을 계산합니다. CPU가 바빠도 소리가 끊기지 않습니다.
- **DAC 없는 소리 출력:** F103RB에는 DAC가 없어 PWM 듀티비를 샘플마다 바꾸고 RC 필터(약 1.6 kHz)로 파형을 만듭니다.
- **멀티 마스터 I²C:** 세 보드가 동시에 보내는 상황을 하드웨어 중재, 재시도, 보드별 대기 시간으로 처리합니다. F103의 BUSY 고착 결함(ES096)에 대비한 버스 복구도 넣었습니다.
- **누적되지 않는 박자:** `delay()` 대신 `시작 시각 + k × 박 길이`로 계산해 곡이 길어져도 박이 밀리지 않습니다.
- **공통 모듈:** 박자 수신, 오차 계산, CPU 측정, I²C 전송을 [`ensemble_link`](common) 하나로 만들어 세 보드가 같이 씁니다.

## 실행 방법

### 보드 없이 게임만 해보기

```bash
cd game/nabiya-garden
python3 -m http.server 8000
```

크롬이나 엣지에서 `http://localhost:8000`을 엽니다. `T`는 자동 연주, `A`·`S`·`D`는 키보드 연주입니다.

### 합주하기

1. [하드웨어 문서](docs/hardware.md)를 보고 배선합니다. **모든 보드와 앰프 전원의 GND를 공통으로 연결합니다.**
2. STM32CubeIDE의 `Import → Existing Projects into Workspace`로 아래 프로젝트를 열어 각 보드에 굽습니다.
   - `wind/wind_instrument` · `harp/DMA_Project` · `drum/stm_drum`
3. Arduino IDE로 `uno/conductor/conductor.ino`를 Uno에 올립니다.
4. Uno만 노트북에 연결하고, STM32는 충전기나 보조배터리로 전원을 넣습니다. 켠 직후 약 2초는 센서를 보정하므로 악기를 건드리지 않습니다.
5. 게임에서 `STM32 연결`을 눌러 Uno 포트를 고르고 `Space`를 누른 다음, Uno의 시작 버튼을 누릅니다.

> CubeMX의 **Generate Code는 실행하지 마세요.** 직접 작성한 레지스터 설정이 덮어써질 수 있습니다.

## 폴더 구조

```text
├── wind/        # STM32 #1 관악기
├── harp/        # STM32 #2 레이저 하프
├── drum/        # STM32 #3 드럼
├── uno/         # Arduino Uno 지휘자
├── common/      # 세 STM32 공통 모듈 ensemble_link (원본)
├── game/        # 리듬게임 「나비야 정원」
├── tools/       # 시리얼 기록 저장·검사 (Python)
└── docs/
    ├── hardware.md         # 핀 연결, 회로도, 전원
    ├── measurement.md      # DMA ON/OFF 비교와 분석
    ├── serial-protocol.md  # 보드 간 메시지 형식
    └── dev-notes/          # 개발 당시 기록
```

## 한계와 개선 방향

| 한계 | 개선 방향 |
|---|---|
| CdS의 응답이 느려 하프 반응이 늦을 수 있음 | 포토트랜지스터나 포토다이오드로 교체 |
| 하프는 메인 루프에서 판정해 시각 해상도가 5~6 ms | TIM3 트리거와 DMA 인터럽트로 판정 |
| 세 보드가 동시에 보내면 I²C 재시도나 유실 가능 | Uno가 차례로 묻는 구조로 변경 |
| Uno의 채점은 박자만 확인 | 음높이도 채점에 포함 |

## 만든 사람들

경희대학교 임베디드 프로젝트 2 · 1조 (5인 팀) · 2026

팀 원본 레포: [Jihohohaha/stm32_instruments](https://github.com/Jihohohaha/stm32_instruments). 커밋 기록을 유지한 채 가져와 문서를 정리했습니다. 개발 과정에서 AI(Claude)의 제안과 검토를 활용했고, 게임 그림 일부는 Higgsfield로 생성했습니다.
