# Components

| Part | Description  | Supplier  | Order Number  | Cost  | Notes |
|---|---|---|---|---|---|
|   |   |   |   |   |   |


# Peripheral Table

| Part | | Peripherals Required  | Notes  |   |
|---|---|---|---|---|
| CC3100  | 4-wire SPI + 2xIRQ + n xGPIO  | Best to have its own SPI peripheral  |   |   |
| Screen  | 3-wire SPI + n xGPIO  | Best to have its own SPI peripheral  |   |   |
| Light sensor  | 1x ADC  |   |   |   |
| Joystick  | 5x GPIO  |   |   |   |
| D-Pad  | 4x GPIO  | See if a button combination can be connected to BOOT0   |   |  |
| Ws2812  | SPI MOSI  |  Will probably have to share. Will need an AND gate to disable when not asserted. |   |   |
| SD Card | SDIO + n xGPIO  |   |   |   |
| USB | USB pins | Some attention needed to USB otg power arrangement | | |
| Lipo charger | 2x GPIO | For 'charging' detect. STM32 could potentially control charge rate based on current available from host ||||
| Battery + USB voltage | 2x ADC ||||
| Some status LEDs | n xGPIO|||
| Expansion headers | 1x I2C,SPI,UART; n xPWM; n xGPIO | These comms peripherals should not be shared with internal ones |||

# Pinmap

| Pin | Name | Used function | Connected to |
|---|---|---|---|
| 1 |   |   |   |
| 2 |   |   |   |
| 3 |   |   |   |
| 4 |   |   |   |
| 5 |   |   |   |
| 6 |   |   |   |
| 7 |   |   |   |
| 8 |   |   |   |
| 9 |   |   |   |
|10 |   |   |   |
|11 |   |   |   |
|12 |   |   |   |
|13 |   |   |   |
|14 |   |   |   |
|15 |   |   |   |
|16 |   |   |   |
|17 |   |   |   |
|18 |   |   |   |
|19 |   |   |   |
|20 |   |   |   |
|21 |   |   |   |
|22 |   |   |   |
|23 |   |   |   |
|24 |   |   |   |
|25 |   |   |   |
|26 |   |   |   |
|27 |   |   |   |
|28 |   |   |   |
|29 |   |   |   |
|30 |   |   |   |
|31 |   |   |   |
|32 |   |   |   |
|33 |   |   |   |
|34 |   |   |   |
|35 |   |   |   |
|36 |   |   |   |
|37 |   |   |   |
|38 |   |   |   |
|39 |   |   |   |
|40 |   |   |   |
|41 |   |   |   |
|42 |   |   |   |
|43 |   |   |   |
|44 |   |   |   |
|45 |   |   |   |
|46 |   |   |   |
|47 |   |   |   |
|48 |   |   |   |
|49 |   |   |   |
|50 |   |   |   |
|51 |   |   |   |
|52 |   |   |   |
|53 |   |   |   |
|54 |   |   |   |
|55 |   |   |   |
|56 |   |   |   |
|57 |   |   |   |
|58 |   |   |   |
|59 |   |   |   |
|60 |   |   |   |
|61 |   |   |   |
|62 |   |   |   |
|63 |   |   |   |
|64 |   |   |   |
