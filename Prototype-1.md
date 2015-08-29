# Components

| Part | Description  | Supplier  | Order Number  | Cost  | Notes |
|---|---|---|---|---|---|
|   |   |   |   |   |   |


# Peripheral Table

| Part | Peripherals Required  | Notes  |   |
|---|---|---|---|---|
| CC3100  | 4-wire SPI + 2xIRQ + n xGPIO  | Best to have its own SPI peripheral  |   |   |
| ESP8266 | UART + 3x GPIO | Alternative to CC3100 |||
| Screen  | 3-wire SPI + n xGPIO  | Best to have its own SPI peripheral  |   |   |
| Light sensor  | 1x ADC  |   |   |   |
| Joystick  | 5x GPIO  |   |   |   |
| D-Pad  | 4x GPIO  | See if a button combination can be connected to BOOT0   |   |  |
| Ws2812  | SPI MOSI  |  Will probably have to share. Will need an AND gate to disable when not asserted (or use the STM32 pin remapping). |   |   |
| SD Card | SDIO + n xGPIO  |   |   |   |
| USB | USB pins | Some attention needed to USB otg power arrangement | | |
| Lipo charger | 2x GPIO | For 'charging' detect. STM32 could potentially control charge rate based on current available from host ||||
| Battery + USB voltage | 2x ADC ||||
| Some status LEDs | n xGPIO|||
| Expansion headers | 1x I2C,SPI,UART; n xPWM; n xGPIO | These comms peripherals should not be shared with internal ones |||

# Pinmap
Based on using STM32F401RE as the MCU

| Pin | Name | Used function | Connected to |
|---|---|---|---|
| 1 | Vbat  |   | Connect to Vbat via potential divider + cap  |
| 2 | PC13  |   |   |
| 3 | PC14  | 32kHz osc |   |
| 4 | PC15  | 32Khz osc  |   |
| 5 | PH0  | HSE osc  |   |
| 6 | PH1  | HSE osc |   |
| 7 | NRST  |   | connect to SWD header  |
| 8 | PC0  |   |   |
| 9 | PC1  |   |   |
|10 | PC2  |   |   |
|11 | PC3  |   |   |
|12 | VSSA  |   |   |
|13 | VDDA  |   |   |
|14 | PA0  |   |   |
|15 | PA1  |   |   |
|16 | PA2  |   |   |
|17 | PA3  |   |   |
|18 | Vss  |   |   |
|19 | Vdd  |   |   |
|20 | PA4  |   |   |
|21 | PA5  |   |   |
|22 | PA6  |   |   |
|23 | PA7  |   |   |
|24 | PC4  |   |   |
|25 | PC5  |   |   |
|26 | PB0  |   |   |
|27 | PB1  |   |   |
|28 | PC2  |   |   |
|29 | PC10  |   |   |
|30 | VCAP1  |   | 4.1uF, ESR <= 1ohm  |
|31 | Vss  |   | needs optional jumper to be compatible with 405/7   |
|32 | Vdd  |   |   |
|33 | PB12  |   |   |
|34 | PB13  |   |   |
|35 | PB14  |   |   |
|36 | PB15  |   |   |
|37 | PC6  |   |   |
|38 | PC7  |   |   |
|39 | PC8  |   |   |
|40 | PC9  |   |   |
|41 | PA8  |   |   |
|42 | PA9  |   |   |
|43 | PA10  |   |   |
|44 | PA11  |   |   |
|45 | PA12  |   |   |
|46 | PA13  |   |   |
|47 | VSS  |   |  needs optional jumper to be compatible with 405/7 |
|48 | VDD  |   |   |
|49 | PA14  |   |   |
|50 | PA15 |   |   |
|51 | PC10  |   |   |
|52 | PC11  |   |   |
|53 | PC12  |   |   |
|54 | PD2  |   |   |
|55 | PB3  |   |   |
|56 | PB4  |   |   |
|57 | PB5  |   |   |
|58 | PB6  |   |   |
|59 | PB7  |   |   |
|60 | BOOT0  |   | needs a switch (or some arrangement with existing switches)  |
|61 | PB8  |   |   |
|62 | PB9  |   |   |
|63 | Vss  |   |   |
|64 | Vdd  |   |   |