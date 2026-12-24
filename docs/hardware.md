# 하드웨어

[← README](../README.md)

<img src="images/circuit-full.png" alt="전체 배선도">

## 공통 연결

| Uno | 각 STM32 | 용도 | 비고 |
|---|---|---|---|
| D8 | D4 = PB5 | 박자 펄스 | 1 kΩ + 2 kΩ 분압으로 5 V → 약 3.3 V. **PB5는 5 V 내성이 아니므로 분압이 꼭 필요합니다.** |
| A4 (SDA) | D14 = PB9 | I²C | I2C1 리맵, 5 V 내성 핀 |
| A5 (SCL) | D15 = PB8 | I²C | I2C1 리맵, 5 V 내성 핀 |
| 5V | - | I²C 풀업 | 4.7 kΩ을 SDA와 SCL에 하나씩, 버스 전체에 한 쌍 |
| GND | GND | 공통 접지 | 모든 보드와 앰프 전원 |
| D2 | - | 시작 버튼 | 반대쪽 GND, 내부 풀업 |

세 STM32 모두 B1(PC13)으로 DMA ON/OFF를 바꾸고, LD2(PA5)가 켜지면 DMA OFF입니다. 곡 연주 중에는 바뀌지 않습니다.

I2C1의 기본 핀 PB6은 관악기와 드럼의 PWM 출력과 겹쳐 PB8·PB9로 리맵했습니다.

<img src="images/circuit-uno.png" width="560" alt="지휘자 회로도">

## 전원

- **STM32:** USB 충전기 또는 보조배터리
- **앰프(PAM8403):** USB→DC 케이블로 받은 별도 5 V. 소리가 클 때 수백 mA를 쓰므로 Nucleo의 5 V를 쓰지 않습니다.
- **스피커:** 앰프의 L OUT+와 L OUT−에만 연결합니다. **L OUT−는 GND가 아닙니다.**

## 관악기 (STM32 #1)

| 부품 | 핀 | 설정 |
|---|---|---|
| 마이크 AO | PA0 (A0) | ADC1 채널 0 |
| 조이스틱 X / Y | PA1 (A1) / PA4 (A2) | ADC1 채널 1 / 4 |
| 조이스틱 SW | PB0 (A3) | 풀업 입력, 누르면 한 옥타브 위 |
| 소리 | PB6 (D10) | TIM4_CH1 → 1 kΩ + 100 nF → PAM8403 |

<img src="images/circuit-wind.png" width="520" alt="관악기 회로도">

<img src="images/wind-outside.jpg" width="380" alt="관악기 바깥쪽"> <img src="images/wind-inside.jpg" width="380" alt="관악기 안쪽">

## 레이저 하프 (STM32 #2)

| 부품 | 핀 | 설정 |
|---|---|---|
| CdS 도 / 레 / 미 / 솔 | PA0 / PA1 / PA4 / PB0 (A0~A3) | ADC1 채널 0 / 1 / 4 / 8, 10 kΩ 분압 |
| 레이저 ×4 | 5 V, GND | S → 5 V, − → GND |
| 소리 | PA6 (D12) | TIM3_CH1 → 1 kΩ + 100 nF → PAM8403 |

CdS는 3.3 V, 레이저는 5 V를 씁니다. 두 전원 레일이 섞이지 않게 합니다. 센서 앞에는 검은 튜브를 씌워 실내조명을 막았습니다.

<img src="images/circuit-harp.png" width="520" alt="하프 회로도">

## 드럼 (STM32 #3)

| 부품 | 핀 | 설정 |
|---|---|---|
| 킥 / 스네어 피에조 | PA0 (A0) / PA1 (A1) | ADC1 채널 0 / 1 |
| 소리 | PB6 (D10) | TIM4_CH1 → 1 kΩ + 100 nF → 1 µF 직렬 → PAM8403 |

**입력 보호:** 피에조는 맞을 때 수십 V가 나올 수 있습니다. 1 MΩ 병렬 저항으로 전하를 빼고, 22 kΩ 직렬 저항과 1N5817 다이오드 2개로 입력을 3.3 V와 GND 사이에 묶습니다. 아래 그림에는 22 kΩ, 1N5817, 1 µF가 생략되어 있습니다.

<img src="images/circuit-drum.png" width="520" alt="드럼 회로도">
