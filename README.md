# STM32F103RC Embedded Systems Labs

**Embedded C coursework | STM32CubeIDE | Renode simulation**

Three lab reports documenting register-level peripheral configuration, debugging, and integration on the STM32F103RC. Each report includes implementation notes, debugger evidence, and software test results.

## Reports

| Report | Engineering focus | Verification shown in the report |
| --- | --- | --- |
| [Lab 6 — Analog and Digital Interface](ES24%20-%206%20-202480090101_QUANG_TRUNG.pdf) | ADC acquisition, LM35 temperature conversion, DMA configuration, and signal-processing logic | Five ADC conversion cases and 12 software ADC-to-DAC loopback cases; DAC output is modeled in software. |
| [Lab 7 — STM32 Temperature Monitor](ES24-7-202480090101.pdf) | GPIO/EXTI, USART/DMA, timer/PWM/watchdog, and integrated temperature monitoring | Software checks of alarm decisions, status reporting, and fan PWM duty-cycle calculations. |
| [Lab 8 — STM32 Smart Night Lamp](ES24%20-%208%20-%20202480090101.pdf) | GPIO/EXTI, UART/DMA, timer-driven PWM, ADC light sensing, and automatic/manual lamp control | Eight integrated software test scenarios in the Renode environment. |

## Verification scope

The reports compare expected values with register views, debugger variables, screenshots, and predefined test cases. Results are from STM32CubeIDE and Renode-based simulation. The STM32F103RC has no integrated DAC, so Lab 6 uses a software DAC model. Simulated PASS results do not establish physical sensor accuracy, electrical waveforms, or real hardware timing.

**Repository contents:** PDF reports only. Firmware source code is not included at present.
