Welcome to the Meccanum wiki!


| Usage | Type | GPIO | Pin | | Pin | GPIO | Type | Usage |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| _Reserved for serial comms_ | UART TX | GP0 | 1 | | 40 | N/A | VBUS | _Not Connected_ |
| _Reserved for serial comms_ | UART RX  | GP1 | 2 | | 39 | N/A | VSYS | Connected to 5v external power supply |
| __Ground__ | GND | N/A | 3 | | 38 | N/A | GND | __Ground__ |
| Common data pin to slave I2C ports | I2C1 SDA | GP2 | 4 | | 37 | N/A | 3V3_EN | _Not Connected_ |
| Slave I2C clock pin to Motor 0 (front right) | I2C1 SCL | GP3 | 5 | | 36 | N/A | 3V3(OUT) | Provides 3.3v rail for angle sensors and motor drivers |
| PWM Motor 0 | PWM_A(2) | GP4 | 6 | | 35 | N/A | ADC_VREF | _Reserved for battery monitor_ |
| PWM Motor 1 | PWM_B(2) | GP5 | 7 | | 34 | N/A | ADC2 | _Reserved for battery monitor_ |
| __Ground__ | GND | N/A | 8 | | 33 | N/A | AGND | __Ground__ / _Reserved for battery monitor_ |
| Motor 0 Forward | GPIO | GP6 | 9 | | 32 | N/A | ADC1 | _Reserved for battery monitor_ |
| Slave I2C clock pin to Motor 1 (front left) | I2C1 SCL | GP7 | 10 | | 31 | N/A | ADC0 | _Reserved for battery monitor_ |
| PWM Motor 2 | PWM_A(4) | GP8 | 11 | | 30 | N/A | RUN | _Not Connected_ |
| PWM Motor 3 | PWM_B(4) | GP9 | 12 | | 29 | GP22 | PWM_A(3) | Horn Channel 1 |
| __Ground__ | GND | N/A | 13 | | 28 | N/A | GND | __Ground__ |
| Motor 0 Reverse | GPIO | GP10 | 14 | | 27 | GP21 | PWM_B(2)| Horn Channel 0 |
| Slave I2C clock pin to Motor 2 (rear left) | I2C1 SCL | GP11 | 15 | | 26 | GP20 | GPIO | Motor 3 Reverse |
| Motor 1 Forward | GPIO | GP12 | 16 | | 25 | GP19 | I2C1 SCL | _Reserved for additional I2C slave channel_ |
| Motor 1 Reverse | GPIO | GP13 | 17 | | 24 | GP18 | GPIO | Neopixel Data |
| __Ground__ | GND | N/A | 18 | | 23 | N/A | GND | __Ground__ |
| Motor 2 Forward | GPIO | GP14 | 19 | | 22 | GP17 | GPIO | Motor 3 Forwards |
| Slave I2C clock pin to Motor 3 (rear right) | I2C1 SCL | GP15 | 20 | | 21 | GP16 | GPIO | Motor 2 Reverse |



Channel 0

- Set as Slaved devie on Pins 21 (SDA) and 22 (SCL).  
- Address to be determined
- Registers to be determined.

Channel 1

- Set as master with Pin 4 as common data pin (SDA).
- Clock Pins (SCL) set up as follows:

| Pin | GPIO Number | Motor Number | Motor Position |
| ----- | ----- | ----- | ----- |
| 5 | GP3 | 0 | Front Right |
| 10 | GP7 | 1 | Front Left |
| 15 | GP11 | 2 | Rear Right |
| 20 | GP15 | 3 | Rear Left |

(Note that the header positions on the board are nearest to the motor to be controlled. For this prototype the wiring was an afterthought to be addressed by subsequent revisions.)

lock pin.