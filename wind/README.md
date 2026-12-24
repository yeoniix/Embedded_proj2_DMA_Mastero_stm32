# 관악기 (STM32 #1)

입김 세기로 소리를 켜고 음량을 정하며, 조이스틱으로 음을 고릅니다.

- **센서:** TIM3 8 kHz → ADC1 3채널 scan → DMA1 채널 1 → 8 ms마다 `process_half()`
- **소리:** 64칸 사인파 표를 DMA1 채널 7이 TIM4 CCR1로 전송. 타이머 주기가 음높이를 정합니다.
- **판정:** 입김이 잡음 기준 +200을 넘으면 켜지고 +100 아래면 꺼집니다.
- **보정:** 켠 뒤 2초 동안 불거나 조이스틱을 건드리지 않습니다.

핵심 코드: [`wind.c`](wind_instrument/Core/Src/wind.c) · [배선](../docs/hardware.md#관악기-stm32-1) · [개발 기록](../docs/dev-notes/wind.md)
