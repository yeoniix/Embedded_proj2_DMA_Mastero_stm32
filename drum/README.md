# 드럼 (STM32 #3)

피에조 패드 2개를 친 순간과 세기를 읽어 킥과 스네어 샘플을 재생합니다. HAL 없이 레지스터만 사용합니다.

- **센서:** TIM3 8 kHz → ADC1 2채널 scan → DMA1 채널 1 → 2 ms마다 `adc_process()`
- **소리:** PCM 샘플 4보이스를 섞어 DMA1 채널 7이 TIM4 CCR1로 전송 (31.25 kHz)
- **판정:** 기준값 60을 넘은 뒤 2 ms 동안의 최댓값이 세기입니다. 킥 35 ms, 스네어 30 ms 동안은 다시 감지하지 않습니다.
- **고장 검사:** DMA 오류나 처리 지연이 생기면 소리를 멈추고 LD2를 깜빡입니다.

핵심 코드: [`main.c`](stm_drum/Core/Src/main.c) · [배선](../docs/hardware.md#드럼-stm32-3) · [개발 기록](../docs/dev-notes/drum.md)
