Welcome to the Meccanum wiki!


| Usage | Type | GPIO | Pin | &#124; | Pin | GPIO | Type | Usage |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| _Reserved for serial comms_ | UART TX | GP0 | 1 | &#124; | 40 | N/A | VBUS | _Not Connected_ |
| _Reserved for serial comms_ | UART RX  | GP1 | 2 | &#124; | 39 | N/A | VSYS | Connected to 5v external power supply |
| __Ground__ | GND | N/A | 3 | &#124; | 38 | N/A | GND | __Ground__ |
| Common data pin to master I2C ports | I2C1 SDA | GP2 | 4 | &#124; | 37 | N/A | 3V3_EN | _Not Connected_ |
| Master I2C clock pin to Motor 0 (front right) | I2C1 SCL | GP3 | 5 | &#124; | 36 | N/A | 3V3(OUT) | Provides 3.3v rail for angle sensors and motor drivers |
| PWM Motor 0 | PWM_A(2) | GP4 | 6 | &#124; | 35 | N/A | ADC_VREF | _Reserved for battery monitor_ |
| PWM Motor 1 | PWM_B(2) | GP5 | 7 | &#124; | 34 | N/A | ADC2 | _Reserved for battery monitor_ |
| __Ground__ | GND | N/A | 8 | &#124; | 33 | N/A | AGND | __Ground__ / _Reserved for battery monitor_ |
| Motor 0 Direction | GPIO | GP6 | 9 | &#124; | 32 | N/A | ADC1 | _Reserved for battery monitor_ |
| Master I2C clock pin to Motor 1 (front left) | I2C1 SCL | GP7 | 10 | &#124; | 31 | N/A | ADC0 | _Reserved for battery monitor_ |
| PWM Motor 2 | PWM_A(4) | GP8 | 11 | &#124; | 30 | N/A | RUN | _Not Connected_ |
| PWM Motor 3 | PWM_B(4) | GP9 | 12 | &#124; | 29 | GP22 | PWM_A(3) | Horn Channel 1 |
| __Ground__ | GND | N/A | 13 | &#124; | 28 | N/A | GND | __Ground__ |
| Motor 1 Direction | GPIO | GP10 | 14 | &#124; | 27 | GP21 | PWM_B(2)| Horn Channel 0 |
| Master I2C clock pin to Motor 2 (rear left) | I2C1 SCL | GP11 | 15 | &#124; | 26 | GP20 | N/A| _Not connected_ |
| Motor 2 Direction | GPIO | GP12 | 16 | &#124; | 25 | GP19 | I2C1 SCL | _Reserved for additional I2C master channel_ |
| Motor 3 Direction | GPIO | GP13 | 17 | &#124; | 24 | GP18 | GPIO | Neopixel Data |
| __Ground__ | GND | N/A | 18 | &#124; | 23 | N/A | GND | __Ground__ |
| _Not connected_ | N/A | GP14 | 19 | &#124; | 22 | GP17 | I2C0 SCL | Slave I2C Clock |
| Master I2C clock pin to Motor 3 (rear right) | I2C1 SCL | GP15 | 20 | &#124; | 21 | GP16 | I2C0 SDA | Slave I2C Data |



Channel 0

To enable the pico to be used as a slave device from another MCU.

- Set as __Slave__ devie on Pins 21 (SDA) and 22 (SCL).  
- Address to be determined
- Registers to be determined.

Channel 1

To control other I2C devices needed for control and output.

- Set as __Master__ with Pin 4 as common data pin (SDA).
- Clock Pins (SCL) set up as follows:

| Pin | GPIO Number | Motor Number | Motor Position |
| ----- | ----- | ----- | ----- |
| 5 | GP3 | 0 | Front Right |
| 10 | GP7 | 1 | Front Left |
| 15 | GP11 | 2 | Rear Right |
| 20 | GP15 | 3 | Rear Left |

(Note that the header positions on the board are nearest to the motor to be controlled. For this prototype the wiring was an afterthought to be addressed by subsequent revisions.)

lock pin.