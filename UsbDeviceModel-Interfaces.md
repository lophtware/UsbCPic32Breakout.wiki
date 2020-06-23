# USB Interfaces
The following USB Interfaces are exposed to the Host, broadly based on the hardware modules provided by
the [PIC32MM0256GPM028](https://github.com/lophtware/UsbCPic32Breakout/blob/master/doc/datasheets/mcu/PIC32MM0256GPM028.pdf).

| ID  | Name                                             | Description                                                                                        |
|----:|--------------------------------------------------|----------------------------------------------------------------------------------------------------|
|   0 | [Core](UsbDeviceModel-Core-Interface)                        | Device-, pin- and configuration-related functions, such as GPIO, interrupt-on-change, etc.         |
|   3 | [USB](UsbDeviceModel-Usb-Interface)                          | USB (Universal Serial Bus) information, such as Debug Accessory Mode detection and general status. |
|   4 | [I2C](UsbDeviceModel-I2c-Interface)                          | I<sup>2</sup>C (Inter-Integrated Circuit) bus functions.                                           |

<!--
|   1 | [Timer](UsbDeviceModel-Timer-Interface)                      | Basic timer functions.                                                                             |
|   2 | [CCP](UsbDeviceModel-Ccp-Interface)                          | CCP (Capture / Compare / Pulse-Width-Modulation) functions.                                        |
|   3 | [USB](UsbDeviceModel-Usb-Interface)                          | USB (Universal Serial Bus) information, such as Debug Accessory Mode detection and general status. |
|   4 | [I2C](UsbDeviceModel-I2c-Interface)                          | I<sup>2</sup>C (Inter-Integrated Circuit) bus functions.                                           |
|   5 | [UART](UsbDeviceModel-Uart-Interface)                        | UART (Universal Asynchronous Receive / Transmit) functions.                                        |
|   6 | [SPI](UsbDeviceModel-Spi-Interface)                          | SPI (Serial Peripheral Interface) bus functions.                                                   |
|   7 | [ADC](UsbDeviceModel-Adc-Interface)                          | ADC (Analogue-Digital Converter) functions.                                                        |
|   8 | [DAC](UsbDeviceModel-Dac-Interface)                          | DAC (Digital-Analogue Converter) functions.                                                        |
|   9 | [Comparator](UsbDeviceModel-Comparator-Interface)            | Comparator functions.                                                                              |
|  10 | [CLC](UsbDeviceModel-Clc-Interface)                          | CLC (Configurable Logic Cell) functions.                                                           |
-->

## Reports
Each HID interface has its own set of IN and OUT Reports and the IDs can overlap.  However, there are some generic reports that are consistent across all
interfaces:

| Report ID                    | Direction | Description                                                        |
|------------------------------|-----------|--------------------------------------------------------------------|
| [0x01](UsbDeviceModel-Reports-0x01)      | IN        | [Command Acknowledgement](UsbDeviceModel-Reports-0x01)                         |

Reports are categorised as _IN_, _Interrupt IN_ and _OUT_:

| Direction    | Description                                                                                                                                |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| IN           | The Host can request the report via a standard USB `Get_Report` transaction.                                                               |
| Interrupt IN | The device sends the report to the Host, possibly in response to a previous command or as a notification of an external or periodic event. |
| OUT          | The Host sends the report to the device.                                                                                                   |
