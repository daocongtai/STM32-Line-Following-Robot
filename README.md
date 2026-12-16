# STM32 line-following delivery robot

The robot follows a black line to a loading point, carries a red or blue block around a bend, and takes one of two branches at the fork. Two STM32F103C8T6 boards split the work. One estimates where the line is, and the other controls the two drive wheels.

**Project** · Mechatronics System Design, Ho Chi Minh City University of Technology (HCMUT) · May 2025 · Team of four

**My contribution — Đào Công Tài** · I worked on sensor acquisition, communication between the boards, and the C control logic for line tracking, steering and wheel speed.

## Watch the fork

| Clip | What to look for |
| --- | --- |
| 00:18–00:54 | A red block is loaded. At 00:42 the robot is following the middle branch. |
| 01:25–02:00 | A blue block is loaded. By 01:45 the robot has taken the upper branch. |

The video shows both routes. The report describes a TCS3200 color sensor, but the archived master loop sets `mau_xanh = 1` after detecting a marker. The two files do not establish how the demo selected the cargo color or which firmware revision was running.

## From the line to the wheels

| Stage | Implementation |
| --- | --- |
| Sense | ADC1 and DMA capture five TCRT5000 readings. Each channel has its own calibration. |
| Estimate | A weighted average gives lateral error. Branch logic temporarily excludes two sensors to bias the estimate at a fork. |
| Transmit | SPI1 carries the signed error as text, starting with `#` and ending with a newline. PA15 carries a separate stop request. |
| Steer | Proportional steering adds a correction to one wheel reference and subtracts it from the other. |
| Regulate | Two PI loops use TIM1/TIM2 encoder counts to adjust TIM3 PWM for the TB6612FNG driver. |

For example, the frame `#4.00\n` gives a correction of `1.5 × 4 = 6`. Starting from 40, the controller requests 46 on the left and 34 on the right. Corrections are limited to ±18. The wheel loops then adjust PWM using measured speed.

## Track trials

| Cargo | Completed | Mean time for completed runs | Range |
| --- | ---: | ---: | ---: |
| Red | 9 / 10 | 42.00 s | 41–44 s |
| Blue | 9 / 10 | 41.89 s | 41–43 s |
| **Overall** | **18 / 20 (90%)** | **41.94 s** | **41–44 s** |

The team recorded these runs in Table 7.1 on page 68 of the report. Trials 7 and 16 failed. The other 18 times sum to 755 s. The pass rate measures completion of the entire run. The report gives no separate color-classification accuracy.

## Working with the archive

The two entry points belong in separate STM32 projects. A complete build requires the STM32 project configuration, board headers, peripheral initialization support, HAL/CMSIS, startup code and linker script. These were unavailable. This archive has not been rebuilt or flashed.

The original report contains team members' student IDs. Keep this archive private.
