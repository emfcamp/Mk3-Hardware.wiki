# Power Management

Tests relating to the power supplies on the board

## Battery Protection (onboard)

| Test | Expected Values | Test Results |
|---|---|---|
| Over current protection| 2~3A |  |
| Under voltage protection | ~3V | 2.8V |
| General operation | | |

## Internal Battery Protection

| Test | Expected Values | Test Results |
|---|---|---|
| Under voltage protection | ~3V | |
|Give several charge/discharge cycles | | Charge time: |

##Main Regulator

| Test | Expected Values | Test Results |
|---|---|---|
| Output voltage  | 3.3V | |
| Able to output current specified in datasheet | ~1.2A | Ripple: |


##STM32 Vbat

| Test | Expected Values | Test Results |
|---|---|---|
| Maintains Vbat within range when in low power mode  | 1.55 < Vbat < 3.6 | |

##CC3100 power stability

Monitor the power rail when the CC3100 is drawing most current (during calibrate or TX). See datasheet page regarding brownout limits. Repeat under the following conditions

| Test | Max voltage droop | 
|---|---|
| Powered from battery, with 2x 100u   |  |
| Powered from USB, with 2x 100u   |  |
| Powered from battery, with no 100u caps  |  |
| Powered from USB, with no 100u caps  |  |


#Sensors

##Light Sensor
Measure the voltages (or ADC readings) under the following conditions

| Test | % of supply voltage | 
|---|---|
| Direct sunlight |   |
| Cloudy |  |
| Inside well lit |  |
| Inside poorly lit |  |


#Communication Interfaces

##CC3100 SPI
| Test | Done/notes | 
|---|---|
| Check edge characteristics at receiving end when operating at full speed |  |

##Gyro I2C
| Test | Done/notes | 
|---|---|
| Check rise time is good when using internal pullups |  |