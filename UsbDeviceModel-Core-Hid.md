# Core HID Interface
The Core Interface handles microcontroller, pin and device configuration.  It allows pins to be assigned to other interfaces, configured as inputs or outputs or
one of a number of other functions.  As well as configuration this interface can be used to change the values of the pins or query their current values, and also
allows the Host to be notified of certain events.

## Reports

| Report ID               | Direction | Board Variants | Description                                                  |
|-------------------------|-----------|----------------|--------------------------------------------------------------|
| [0x01](UsbDeviceModel-Core-Reports-0x01) | IN        |                | [Command Acknowledgement](UsbDeviceModel-Core-Reports-0x01).                  |
| [0x02](UsbDeviceModel-Core-Reports-0x02) | IN        |                | [Device Status](UsbDeviceModel-Core-Reports-0x02).                            |
| [0x04](UsbDeviceModel-Core-Reports-0x04) | OUT       |                | [Set Unlock Key](UsbDeviceModel-Core-Reports-0x04).                           |
| [0x08](UsbDeviceModel-Core-Reports-0x08) | OUT       |                | [Store Current Configuration](UsbDeviceModel-Core-Reports-0x08).              |
| [0x14](UsbDeviceModel-Core-Reports-0x14) | OUT       |                | [Pin Parallel Load / Set / Reset / Toggle](UsbDeviceModel-Core-Reports-0x14). |
| [0x16](UsbDeviceModel-Core-Reports-0x16) | IN        |                | [Pin Parallel Status](UsbDeviceModel-Core-Reports-0x16).                      |
| [0x18](UsbDeviceModel-Core-Reports-0x18) | IN        |                | [Pins Changed](UsbDeviceModel-Core-Reports-0x18).                             |
| [0x19](UsbDeviceModel-Core-Reports-0x19) | OUT       |                | [Pins Changed One-Shot Reset](UsbDeviceModel-Core-Reports-0x19).              |
| [0x40](UsbDeviceModel-Core-Reports-0x40) | IN / OUT  | Lite Only      | [Pin Configuration (A0)](UsbDeviceModel-Core-Reports-0x40).                   |
| [0x41](UsbDeviceModel-Core-Reports-0x41) | IN / OUT  | Lite Only      | [Pin Configuration (A1)](UsbDeviceModel-Core-Reports-0x41).                   |
| [0x42](UsbDeviceModel-Core-Reports-0x42) | IN / OUT  |                | [Pin Configuration (A2)](UsbDeviceModel-Core-Reports-0x42).                   |
| [0x43](UsbDeviceModel-Core-Reports-0x43) | IN / OUT  |                | [Pin Configuration (A3)](UsbDeviceModel-Core-Reports-0x43).                   |
| [0x44](UsbDeviceModel-Core-Reports-0x44) | IN / OUT  |                | [Pin Configuration (A4)](UsbDeviceModel-Core-Reports-0x44).                   |
| [0x50](UsbDeviceModel-Core-Reports-0x50) | IN / OUT  |                | [Pin Configuration (B0)](UsbDeviceModel-Core-Reports-0x50).                   |
| [0x51](UsbDeviceModel-Core-Reports-0x51) | IN / OUT  |                | [Pin Configuration (B1)](UsbDeviceModel-Core-Reports-0x51).                   |
| [0x52](UsbDeviceModel-Core-Reports-0x52) | IN / OUT  |                | [Pin Configuration (B2)](UsbDeviceModel-Core-Reports-0x52).                   |
| [0x53](UsbDeviceModel-Core-Reports-0x53) | IN / OUT  |                | [Pin Configuration (B3)](UsbDeviceModel-Core-Reports-0x53).                   |
| [0x54](UsbDeviceModel-Core-Reports-0x54) | IN / OUT  |                | [Pin Configuration (B4)](UsbDeviceModel-Core-Reports-0x54).                   |
| [0x55](UsbDeviceModel-Core-Reports-0x55) | IN / OUT  |                | [Pin Configuration (B5)](UsbDeviceModel-Core-Reports-0x55).                   |
| [0x57](UsbDeviceModel-Core-Reports-0x57) | IN / OUT  |                | [Pin Configuration (B7)](UsbDeviceModel-Core-Reports-0x57).                   |
| [0x58](UsbDeviceModel-Core-Reports-0x58) | IN / OUT  | Lite Only      | [Pin Configuration (B8)](UsbDeviceModel-Core-Reports-0x58).                   |
| [0x59](UsbDeviceModel-Core-Reports-0x59) | IN / OUT  | Lite Only      | [Pin Configuration (B9)](UsbDeviceModel-Core-Reports-0x59).                   |
| [0x69](UsbDeviceModel-Core-Reports-0x69) | IN / OUT  |                | [Pin Configuration (C9)](UsbDeviceModel-Core-Reports-0x69).                   |
