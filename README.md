# LP5814 브리딩 (LP5562 동작 맞춤)

LP5562 브리딩과 같은 동작을 LP5814 자동 애니메이션으로 만든 값과, 두 칩을 비교하는 시뮬레이터입니다.

| 파일 | 내용 |
|---|---|
| `lp5814_breathing.h` | **A**: 피크 유지 없음 (기본) |
| `lp5814_breathing_hold.h` | **B**: 피크 0.2초 유지 (비교용) |
| `lp5814-breathing.html` | LP5562와 LP5814(A)를 나란히 비교 |
| `lp5562-breathing.html` | LP5562 엔진 코드 시뮬레이터 |

HTML은 인터넷 없이 브라우저로 바로 열립니다.

## 쓰는 법

- 배열의 `{레지스터, 값}`을 **위에서부터 순서대로** I2C로 씁니다. STOP과 START도 배열에 들어 있습니다.
- 첫 줄(`0x00 = 0x01`, 칩 켜기)은 전원이 들어가고 약 1 ms 뒤에 씁니다.
- 7비트 I2C 주소는 `0x2C`입니다 (LP5814IYCHR은 `0x2E`).
- 연결 가정: OUT0 = R, OUT1 = G, OUT2 = B, OUT3 = W. **보드 연결이 다르면 값을 바꿔야 합니다.**

```c
#include "lp5814_breathing.h"

for (size_t i = 0; i < sizeof(lp5814_breathing) / sizeof(lp5814_breathing[0]); i++)
    i2c_write_reg(0x2C, lp5814_breathing[i][0], lp5814_breathing[i][1]); /* 보드의 I2C 쓰기 함수로 교체 */
```

`lp5814_breathing_hold.h`의 배열 이름은 `lp5814_breathing_hold`입니다.

## 동작

| | A | B |
|---|---|---|
| 한 사이클 | 3.6초 | 3.6초 |
| R / G 전류 | 24.5 / 7.7 mA | 24.5 / 7.7 mA |
| R 최대 PWM | 99 | 99 |
| 피크 유지 | 없음 | 0.2초 |

계산으로만 확인한 값이며, **실물 보드에서는 아직 확인하지 않았습니다.**

## 데이터시트

- [TI LP5814](https://www.ti.com/lit/ds/symlink/lp5814.pdf)
- [TI LP5562](https://www.ti.com/lit/ds/symlink/lp5562.pdf)
