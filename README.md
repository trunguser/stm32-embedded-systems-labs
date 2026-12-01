# STM32F103RC Embedded Systems Labs

Selected coursework reports on embedded C, peripheral configuration, debugging, and system integration using STM32CubeIDE and Renode. The reports document software verification in a simulated environment.

## Reports

| Lab | Focus | What is demonstrated |
| --- | --- | --- |
| 6 — Analog and Digital Interface | ADC, DMA, and signal-processing logic | Single-channel ADC conversion, LM35 temperature calculations, multi-channel ADC configuration, simulated circular DMA buffering, a software DAC model, ADC-to-DAC loopback, and a timer-triggered acquisition/reporting exercise. |
| 7 — STM32 Temperature Monitor | Monitoring and control integration | Startup and memory-map inspection, GPIO traffic-light control, USART/DMA logic, timer/PWM/watchdog tests, and an integrated temperature monitor with alarm, fan-duty control, and status reporting. |
| 8 — STM32 Smart Night Lamp | Multi-peripheral application | GPIO and button handling, EXTI, USART/DMA, timer-driven PWM, ADC light-level processing, and automatic/manual lamp control in an integrated software test. |

## Verification approach

The reports use register inspection, debugger state, screenshots, and predefined software test cases to compare observed values with expected behavior. They distinguish configuration and algorithm checks from physical peripheral measurements.

## Scope and limitations

The results were obtained with STM32CubeIDE and Renode-based simulation. The DAC behavior in Lab 6 is modeled in software because STM32F103RC has no integrated DAC. Simulated PASS flags do not establish physical ADC accuracy, DMA transfer timing, UART waveforms, PWM output, or sensor behavior on a development board. Source code is not included in this repository at present.

## Repository status

The three PDF reports are pending upload. Links will be added after the files appear in the repository.
