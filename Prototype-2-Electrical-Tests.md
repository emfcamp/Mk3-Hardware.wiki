# Power Management

Tests relating to the power supplies on the board

## Battery Protection (onboard)

| Test | Expected Values | Test Results | Done? |
|---|---|---|---| 
| Over current protection| 2~3A |  | |
| Under voltage protection | ~3V | 2.8V |✔ |
| General operation | | | |

## Internal Battery/Protection

| Test | Expected Values | Test Results | Done? |
|---|---|---|---|
| Under voltage protection | ~3V | | |
|Give several charge/discharge cycles | | Charge time: | |

##Main Regulator

| Test | Expected Values | Test Results | Done? |
|---|---|---|---|
| Output voltage  | 3.3V | 3.28V | |
| Able to output current specified in datasheet | ~1.2A | Ripple: | |


##STM32 Vbat

| Test | Expected Values | Test Results | Done? |
|---|---|---|---|
| Maintains Vbat within range when in low power mode  | 1.55 < Vbat < 3.6 | |

##CC3100 power stability

Monitor the power rail when the CC3100 is drawing most current (during calibrate or TX). See datasheet page regarding brownout limits. Repeat under the following conditions

| Test | Max voltage droop | Done? |
|---|---|---|
| Powered from battery, with 2x 100u   |  |
| Powered from USB, with 2x 100u   |  |
| Powered from battery, with no 100u caps  |  |
| Powered from USB, with no 100u caps  |  |


#LEDs

| LED | Value on v0.3 | Confirmed value | Done? |
|---|---|---|---|
| Red LED (3.3V) | | | |
| Green LED (3.3V) | | | |
| Red LED (5V) | | | |
| LCD Backlight  | 4.7R |Measured 30mA/LED @ 3.12V - seems too high| | |

##Light Sensor
Measure the voltages (or ADC readings) under the following conditions

| Test | % of supply voltage |  Done? |
|---|---|---|
| Direct sunlight |   |
| Cloudy |  |
| Inside well lit |  |
| Inside poorly lit |  |


#Communication Interfaces

##CC3100 SPI
| Test | Notes |  Done? |
|---|---|---|
| Check edge characteristics at receiving end when operating at full speed |  |

##Gyro I2C
| Test | Notes |  Done? |
|---|---|---|
| Check rise time is good when using internal pullups |  |

#General

After getting each of these working, add a demo to the /examples folder

| Feature | Notes |  Done? |
|---|---|---|
| Red LED | Test written | |
| Green LED | Test written | |
| Buzzer | Test written | |
| FET LED | Test written | |
| ADC on header | uPy ADC seems broken for L4 | |
| DAC on header | | |
| TIM1/2 on header | | |
| UART/SPI on header | | |
| WS2812 LED | | |
| Buttons/joystick via IRQ | | |
