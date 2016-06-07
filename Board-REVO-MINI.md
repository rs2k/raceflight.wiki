# Board - CC3D REVO MINI

The CC3D Revo MINI (Not to be confused with the REVO NANO) is a version of the full sized REVO Board without an onboard OPLINK Modem. Instead the REVO MINI has an extra OPLINK AIR port. Aside from the board layout the REVO MINI has the exact same hardware as the standard REVO. It has three sensors, the MPU6000 SPI based Accelerometer/Gyro, the MS5611 barometric pressure sensor and the and the Honeywell HMC5883L three axis digital compass module. 
It also features a 2Mbit SPI based EEPROM chip.  It has 6 ports labeled RC INPUT, PWM OUT, PWR SENSE/SONAR, Flexi, Main, and OPLINK AIR.

It uses an STM32F4 MCU with 1 MB of flash storage , 192 Kb of RAM and runs at 168 MHz.

If issues are found with this board please report via the [github issue tracker](https://github.com/rs2k/raceflight/issues).

The board has a USB port directly connected to the processor.  Other boards like the Naze and Flip32
have an on-board USB to uart adapter which connect to the processor's serial port instead.

All Cleanflight support is untested, please report success or failure if you try it. 



# Pinouts

The 8 pin RC_INPUT connector has the following pinout when used in RX_PPM/RX_PARALLEL_PWM mode

| Pin | Function  | Notes                            |
| --- | --------- | -------------------------------- |
| 1   | Ground    |                                  |
| 2   | VCC       | This board does not have a 5v regulator and requires an external BEC for power |
| 3   | PWM input 1 / PPM input 1-8 | Enable `feature RX_PPM` | 
| 4   | PWM input 2 | |
| 5   | PWM input 3 / USART6 Tx | |
| 6   | PWM input 4 / USART6 RX | |
| 7   | PWM input 5 | |
| 8   | PWM input 6 | |


The 6 pin PWM_Output connector has the following pinout

| Pin | Function  | Notes |
| --- | ----------| ------|
| 1   | MOTOR 1   |       |
| 2   | MOTOR 2   |       |
| 3   | MOTOR 3   |       |
| 4   | MOTOR 4   |       |
| 5   | LED Strip |       |
| 6   | Unused    |       |

# Serial Ports

| Value | Identifier   | Board Markings | Notes                                     |
| ----- | ------------ | -------------- | ------------------------------------------|
| 1     | VCP          | USB PORT       |                                           |
| 2     | USART1       | MAIN PORT      | Connected to an MCU controllable inverter |
| 3     | USART3       | FLEX PORT      |                                           |
| 4     | USART6       | RC-Input       | Pins 5 and 6 (Tx and Rx respectively)     |

USART6 is not available when RX_PARALLEL_PWM is used.

To connect the GUI to the flight controller you just need a USB cable to use the Virtual Com Port (VCP) or you can use USART3 (FLEX Port 9600 baud).

# Main Port

The main port is connected to an inverter which is automatically enabled as required.  For example, if the main port is used for SBus Serial RX then an external inverter is not required.

## Main port pinout

| Pin | Signal             | Notes                   |
| --- | ------------------ | ----------------------- |
| 1   | GND                |                         |
| 2   | VCC unregulated    |                         |
| 3   | USART1 TX          | 3.3v level              |
| 4   | USART1 RX          | 3.3v level (5v tolerant)|

# Flex Port

The Revo uses the same FlexiPort as the CC3D. The port can be used as either a UART or for I2C bus connectivity. It can be connected to serial devices like the OP GPS or any I2C device like the the EagleTree Airspeed expander module, ADCs, I2C ESCs and a lot more. It can also be used to connect Spektrum DSM2/DSMX Satellite to be used as receiver, or any other custom component interfacing with I2C or a serial connection including custom extension boards. Of course, it’s also possible to run a serial Telemetry link to the GCS over the FlexiPort.

The Flex port has MSP support enabled on it by default 9600 Baud.

The flex port will be enabled in I2C mode unless USART3 is used.  You can connect external I2C sensors and displays to this port.

You cannot use USART3 and I2C at the same time.

## Flex port pinout

| Pin | Signal             | Notes                   |
| --- | ------------------ | ----------------------- |
| 1   | GND                |                         |
| 2   | VCC unregulated    |                         |
| 3   | I2C SCL / UART3 TX | 3.3v level              |
| 4   | I2C SDA / UART3 RX | 3.3v level (5v tolerant)|

# Current/Sonar Port

This port can be configured to accommodate an Autopilot current sensor and a low cost Sonar sensor such as the HC-SR04. It can also be used as a general purpose input/output port or as a one or two channel analog input port.

## Current/Sonar port pinout

| Pin | Signal             | Notes                   |
| --- | ------------------ | ----------------------- |
| 1   | GND                |                         |
| 2   | VCC unregulated    |                         |
| 3   | Current | 3.3v level              |
| 4   | Voltage | 3.3v level (5v tolerant)|

# SWD Port

The SWD Port on the REVO MINI can still be accessed by removing the plastic cover and soldering a wire to the pads on the board labeled K (CLK) and O (IO) and - (GND).

The REVO MINI also has a pad labeled + that is connected to the 3.3v regulator. This can be used to power a DSMX Reciever.

# Flashing

To install Raceflight on the REVO MINI for the first time use the librepilot software. Choose rescue and select the receflight_REVO.bin

Once Raceflight is installed on the REVO MINI install the VCP & zadig drivers and follow the instructions for future upgrades.
https://github.com/rs2k/raceflight/wiki/Installing-RaceFlight

Raceflight should automatically put the board into DFU mode without having to jumper the boot pins.
This is useful since the boot pins are not easily accessible on the REMO MINI.

