# 지휘자 (Arduino Uno)

박자 펄스를 보내고, 세 악기의 연주 기록을 I²C로 모아 USB로 넘기고, 곡이 끝나면 채점합니다.

- **시작:** D2 버튼 또는 시리얼 `START`, `START,<bpm>` (60~140, 기본 90). `STOP`으로 멈춥니다.
- **박자:** 카운트 4박 뒤 0~63번 박마다 D8에 10 ms 펄스를 냅니다. 카운트에는 펄스를 내지 않습니다.
- **채점:** 곡이 끝나고 1.5초 뒤 악기별 `#EVAL` 줄을 냅니다. 박자만 보는 근사 채점이며, 게임보다 판정 창이 좁습니다.

핵심 코드: [`conductor.ino`](conductor/conductor.ino) · [메시지 형식](../docs/serial-protocol.md) · [개발 기록](../docs/dev-notes/uno.md)
