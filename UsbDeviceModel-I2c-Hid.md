# I<sup>2</sup>C HID Interface
The I<sup>2</sup>C Interface allows configuration of the device's I<sup>2</sup>C peripherals and provides a mechanism for the Host to communicate
with Master and Slave devices on the I<sup>2</sup>C bus.

## Reports

| Report ID                    | Direction | Description                                                        |
|------------------------------|-----------|--------------------------------------------------------------------|
| [0x01](UsbDeviceModel-I2c-Reports-0x01)      | IN        | [Command Acknowledgement](UsbDeviceModel-I2c-Reports-0x01)                         |
| [0x04](UsbDeviceModel-I2c-Reports-0x04)      | IN / OUT  | [Bus Configuration](UsbDeviceModel-I2c-Reports-0x04)                               |
| [0x06](UsbDeviceModel-I2c-Reports-0x06-0x07) | IN / OUT  | [Master Configuration (Stored)](UsbDeviceModel-I2c-Reports-0x06-0x07)              |
| [0x07](UsbDeviceModel-I2c-Reports-0x06-0x07) | IN        | [Master Configuration (Immediate)](UsbDeviceModel-I2c-Reports-0x06-0x07)           |
| [0x08](UsbDeviceModel-I2c-Reports-0x08-0x09) | IN / OUT  | [Slave Configuration (Stored)](UsbDeviceModel-I2c-Reports-0x08-0x09)               |
| [0x09](UsbDeviceModel-I2c-Reports-0x08-0x09) | IN        | [Slave Configuration (Immediate)](UsbDeviceModel-I2c-Reports-0x08-0x09)            |
| [0x11](UsbDeviceModel-I2c-Reports-0x11) | IN / OUT  | [RAM Transaction](UsbDeviceModel-I2c-Reports-0x11)                                      |
| [0x0a](UsbDeviceModel-I2c-Reports-0x0a) | IN / OUT  | [Slave Report Configuration](UsbDeviceModel-I2c-Reports-0x0a)                           |
| [0x0c](UsbDeviceModel-I2c-Reports-0x0c) | IN        | [Slave Transaction Done](UsbDeviceModel-I2c-Reports-0x0c)                               |
| [0x10](UsbDeviceModel-I2c-Reports-0x10) | IN / OUT  | [Protected RAM Address Mask (Slave)](UsbDeviceModel-I2c-Reports-0x10)                   |
| [0x16](UsbDeviceModel-I2c-Reports-0x16) | IN / OUT  | [RAM Initialisation Contents](UsbDeviceModel-I2c-Reports-0x16)                          |
| [0x18](UsbDeviceModel-I2c-Reports-0x18) | IN / OUT  | [Protected ROM Address Mask (Slave)](UsbDeviceModel-I2c-Reports-0x18)                   |
| [0x19](UsbDeviceModel-I2c-Reports-0x19) | IN / OUT  | [ROM Transaction](UsbDeviceModel-I2c-Reports-0x19)                                      |
| [0x1c](UsbDeviceModel-I2c-Reports-0x1c) | IN / OUT  | [ROM Bank Write-Protect Flag (Slave)](UsbDeviceModel-I2c-Reports-0x1c)                  |
| [0x1e](UsbDeviceModel-I2c-Reports-0x1e) | IN / OUT  | [ROM Contents](UsbDeviceModel-I2c-Reports-0x1e)                                         |
| [0x80](UsbDeviceModel-I2c-Reports-0x80) | IN / OUT  | [Half-Duplex Transfer; 0-7 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x80)     |
| [0x81](UsbDeviceModel-I2c-Reports-0x81) | IN / OUT  | [Half-Duplex Transfer; 8-15 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x81)    |
| [0x82](UsbDeviceModel-I2c-Reports-0x82) | IN / OUT  | [Half-Duplex Transfer; 16-23 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x82)   |
| [0x83](UsbDeviceModel-I2c-Reports-0x83) | IN / OUT  | [Half-Duplex Transfer; 24-31 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x83)   |
| [0x84](UsbDeviceModel-I2c-Reports-0x84) | IN / OUT  | [Half-Duplex Transfer; 32-39 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x84)   |
| [0x85](UsbDeviceModel-I2c-Reports-0x85) | IN / OUT  | [Half-Duplex Transfer; 40-47 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x85)   |
| [0x86](UsbDeviceModel-I2c-Reports-0x86) | IN / OUT  | [Half-Duplex Transfer; 48-55 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x86)   |
| [0x87](UsbDeviceModel-I2c-Reports-0x87) | IN / OUT  | [Half-Duplex Transfer; 56-63 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x87)   |
| [0x88](UsbDeviceModel-I2c-Reports-0x88) | IN / OUT  | [Half-Duplex Transfer; 64-71 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x88)   |
| [0x89](UsbDeviceModel-I2c-Reports-0x89) | IN / OUT  | [Half-Duplex Transfer; 72-79 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x89)   |
| [0x8a](UsbDeviceModel-I2c-Reports-0x8a) | IN / OUT  | [Half-Duplex Transfer; 80-87 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x8a)   |
| [0x8b](UsbDeviceModel-I2c-Reports-0x8b) | IN / OUT  | [Half-Duplex Transfer; 88-95 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x8b)   |
| [0x8c](UsbDeviceModel-I2c-Reports-0x8c) | IN / OUT  | [Half-Duplex Transfer; 96-103 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x8c)  |
| [0x8d](UsbDeviceModel-I2c-Reports-0x8d) | IN / OUT  | [Half-Duplex Transfer; 104-111 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x8d) |
| [0x8e](UsbDeviceModel-I2c-Reports-0x8e) | IN / OUT  | [Half-Duplex Transfer; 112-119 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x8e) |
| [0x8f](UsbDeviceModel-I2c-Reports-0x8f) | IN / OUT  | [Half-Duplex Transfer; 120-127 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x8f) |
| [0x90](UsbDeviceModel-I2c-Reports-0x90) | IN / OUT  | [Half-Duplex Transfer; 128-135 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x90) |
| [0x91](UsbDeviceModel-I2c-Reports-0x91) | IN / OUT  | [Half-Duplex Transfer; 136-143 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x91) |
| [0x92](UsbDeviceModel-I2c-Reports-0x92) | IN / OUT  | [Half-Duplex Transfer; 144-151 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x92) |
| [0x93](UsbDeviceModel-I2c-Reports-0x93) | IN / OUT  | [Half-Duplex Transfer; 152-159 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x93) |
| [0x94](UsbDeviceModel-I2c-Reports-0x94) | IN / OUT  | [Half-Duplex Transfer; 160-167 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x94) |
| [0x95](UsbDeviceModel-I2c-Reports-0x95) | IN / OUT  | [Half-Duplex Transfer; 168-175 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x95) |
| [0x96](UsbDeviceModel-I2c-Reports-0x96) | IN / OUT  | [Half-Duplex Transfer; 176-183 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x96) |
| [0x97](UsbDeviceModel-I2c-Reports-0x97) | IN / OUT  | [Half-Duplex Transfer; 184-191 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x97) |
| [0x98](UsbDeviceModel-I2c-Reports-0x98) | IN / OUT  | [Half-Duplex Transfer; 192-199 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x98) |
| [0x99](UsbDeviceModel-I2c-Reports-0x99) | IN / OUT  | [Half-Duplex Transfer; 200-207 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x99) |
| [0x9a](UsbDeviceModel-I2c-Reports-0x9a) | IN / OUT  | [Half-Duplex Transfer; 208-215 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x9a) |
| [0x9b](UsbDeviceModel-I2c-Reports-0x9b) | IN / OUT  | [Half-Duplex Transfer; 216-223 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x9b) |
| [0x9c](UsbDeviceModel-I2c-Reports-0x9c) | IN / OUT  | [Half-Duplex Transfer; 224-231 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x9c) |
| [0x9d](UsbDeviceModel-I2c-Reports-0x9d) | IN / OUT  | [Half-Duplex Transfer; 232-239 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x9d) |
| [0x9e](UsbDeviceModel-I2c-Reports-0x9e) | IN / OUT  | [Half-Duplex Transfer; 240-247 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x9e) |
| [0x9f](UsbDeviceModel-I2c-Reports-0x9f) | IN / OUT  | [Half-Duplex Transfer; 248-255 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0x9f) |
| [0xa0](UsbDeviceModel-I2c-Reports-0xa0) | IN / OUT  | [Half-Duplex Transfer; 256-263 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa0) |
| [0xa1](UsbDeviceModel-I2c-Reports-0xa1) | IN / OUT  | [Half-Duplex Transfer; 264-271 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa1) |
| [0xa2](UsbDeviceModel-I2c-Reports-0xa2) | IN / OUT  | [Half-Duplex Transfer; 272-279 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa2) |
| [0xa3](UsbDeviceModel-I2c-Reports-0xa3) | IN / OUT  | [Half-Duplex Transfer; 280-287 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa3) |
| [0xa4](UsbDeviceModel-I2c-Reports-0xa4) | IN / OUT  | [Half-Duplex Transfer; 288-295 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa4) |
| [0xa5](UsbDeviceModel-I2c-Reports-0xa5) | IN / OUT  | [Half-Duplex Transfer; 296-303 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa5) |
| [0xa6](UsbDeviceModel-I2c-Reports-0xa6) | IN / OUT  | [Half-Duplex Transfer; 304-311 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa6) |
| [0xa7](UsbDeviceModel-I2c-Reports-0xa7) | IN / OUT  | [Half-Duplex Transfer; 312-319 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa7) |
| [0xa8](UsbDeviceModel-I2c-Reports-0xa8) | IN / OUT  | [Half-Duplex Transfer; 320-327 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa8) |
| [0xa9](UsbDeviceModel-I2c-Reports-0xa9) | IN / OUT  | [Half-Duplex Transfer; 328-335 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xa9) |
| [0xaa](UsbDeviceModel-I2c-Reports-0xaa) | IN / OUT  | [Half-Duplex Transfer; 336-343 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xaa) |
| [0xab](UsbDeviceModel-I2c-Reports-0xab) | IN / OUT  | [Half-Duplex Transfer; 344-351 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xab) |
| [0xac](UsbDeviceModel-I2c-Reports-0xac) | IN / OUT  | [Half-Duplex Transfer; 352-359 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xac) |
| [0xad](UsbDeviceModel-I2c-Reports-0xad) | IN / OUT  | [Half-Duplex Transfer; 360-367 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xad) |
| [0xae](UsbDeviceModel-I2c-Reports-0xae) | IN / OUT  | [Half-Duplex Transfer; 368-375 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xae) |
| [0xaf](UsbDeviceModel-I2c-Reports-0xaf) | IN / OUT  | [Half-Duplex Transfer; 376-383 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xaf) |
| [0xb0](UsbDeviceModel-I2c-Reports-0xb0) | IN / OUT  | [Half-Duplex Transfer; 384-391 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb0) |
| [0xb1](UsbDeviceModel-I2c-Reports-0xb1) | IN / OUT  | [Half-Duplex Transfer; 392-399 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb1) |
| [0xb2](UsbDeviceModel-I2c-Reports-0xb2) | IN / OUT  | [Half-Duplex Transfer; 400-407 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb2) |
| [0xb3](UsbDeviceModel-I2c-Reports-0xb3) | IN / OUT  | [Half-Duplex Transfer; 408-415 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb3) |
| [0xb4](UsbDeviceModel-I2c-Reports-0xb4) | IN / OUT  | [Half-Duplex Transfer; 416-423 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb4) |
| [0xb5](UsbDeviceModel-I2c-Reports-0xb5) | IN / OUT  | [Half-Duplex Transfer; 424-431 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb5) |
| [0xb6](UsbDeviceModel-I2c-Reports-0xb6) | IN / OUT  | [Half-Duplex Transfer; 432-439 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb6) |
| [0xb7](UsbDeviceModel-I2c-Reports-0xb7) | IN / OUT  | [Half-Duplex Transfer; 440-447 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb7) |
| [0xb8](UsbDeviceModel-I2c-Reports-0xb8) | IN / OUT  | [Half-Duplex Transfer; 448-455 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb8) |
| [0xb9](UsbDeviceModel-I2c-Reports-0xb9) | IN / OUT  | [Half-Duplex Transfer; 456-463 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xb9) |
| [0xba](UsbDeviceModel-I2c-Reports-0xba) | IN / OUT  | [Half-Duplex Transfer; 464-471 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xba) |
| [0xbb](UsbDeviceModel-I2c-Reports-0xbb) | IN / OUT  | [Half-Duplex Transfer; 472-479 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xbb) |
| [0xbc](UsbDeviceModel-I2c-Reports-0xbc) | IN / OUT  | [Half-Duplex Transfer; 480-487 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xbc) |
| [0xbd](UsbDeviceModel-I2c-Reports-0xbd) | IN / OUT  | [Half-Duplex Transfer; 488-495 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xbd) |
| [0xbe](UsbDeviceModel-I2c-Reports-0xbe) | IN / OUT  | [Half-Duplex Transfer; 496-503 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xbe) |
| [0xbf](UsbDeviceModel-I2c-Reports-0xbf) | IN / OUT  | [Half-Duplex Transfer; 504-511 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xbf) |
| [0xc0](UsbDeviceModel-I2c-Reports-0xc0) | IN / OUT  | [Half-Duplex Transfer; 512-519 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc0) |
| [0xc1](UsbDeviceModel-I2c-Reports-0xc1) | IN / OUT  | [Half-Duplex Transfer; 520-527 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc1) |
| [0xc2](UsbDeviceModel-I2c-Reports-0xc2) | IN / OUT  | [Half-Duplex Transfer; 528-535 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc2) |
| [0xc3](UsbDeviceModel-I2c-Reports-0xc3) | IN / OUT  | [Half-Duplex Transfer; 536-543 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc3) |
| [0xc4](UsbDeviceModel-I2c-Reports-0xc4) | IN / OUT  | [Half-Duplex Transfer; 544-551 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc4) |
| [0xc5](UsbDeviceModel-I2c-Reports-0xc5) | IN / OUT  | [Half-Duplex Transfer; 552-559 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc5) |
| [0xc6](UsbDeviceModel-I2c-Reports-0xc6) | IN / OUT  | [Half-Duplex Transfer; 560-567 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc6) |
| [0xc7](UsbDeviceModel-I2c-Reports-0xc7) | IN / OUT  | [Half-Duplex Transfer; 568-575 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc7) |
| [0xc8](UsbDeviceModel-I2c-Reports-0xc8) | IN / OUT  | [Half-Duplex Transfer; 576-583 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc8) |
| [0xc9](UsbDeviceModel-I2c-Reports-0xc9) | IN / OUT  | [Half-Duplex Transfer; 584-591 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xc9) |
| [0xca](UsbDeviceModel-I2c-Reports-0xca) | IN / OUT  | [Half-Duplex Transfer; 592-599 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xca) |
| [0xcb](UsbDeviceModel-I2c-Reports-0xcb) | IN / OUT  | [Half-Duplex Transfer; 600-607 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xcb) |
| [0xcc](UsbDeviceModel-I2c-Reports-0xcc) | IN / OUT  | [Half-Duplex Transfer; 608-615 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xcc) |
| [0xcd](UsbDeviceModel-I2c-Reports-0xcd) | IN / OUT  | [Half-Duplex Transfer; 616-623 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xcd) |
| [0xce](UsbDeviceModel-I2c-Reports-0xce) | IN / OUT  | [Half-Duplex Transfer; 624-631 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xce) |
| [0xcf](UsbDeviceModel-I2c-Reports-0xcf) | IN / OUT  | [Half-Duplex Transfer; 632-639 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xcf) |
| [0xd0](UsbDeviceModel-I2c-Reports-0xd0) | IN / OUT  | [Half-Duplex Transfer; 640-647 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd0) |
| [0xd1](UsbDeviceModel-I2c-Reports-0xd1) | IN / OUT  | [Half-Duplex Transfer; 648-655 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd1) |
| [0xd2](UsbDeviceModel-I2c-Reports-0xd2) | IN / OUT  | [Half-Duplex Transfer; 656-663 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd2) |
| [0xd3](UsbDeviceModel-I2c-Reports-0xd3) | IN / OUT  | [Half-Duplex Transfer; 664-671 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd3) |
| [0xd4](UsbDeviceModel-I2c-Reports-0xd4) | IN / OUT  | [Half-Duplex Transfer; 672-679 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd4) |
| [0xd5](UsbDeviceModel-I2c-Reports-0xd5) | IN / OUT  | [Half-Duplex Transfer; 680-687 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd5) |
| [0xd6](UsbDeviceModel-I2c-Reports-0xd6) | IN / OUT  | [Half-Duplex Transfer; 688-695 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd6) |
| [0xd7](UsbDeviceModel-I2c-Reports-0xd7) | IN / OUT  | [Half-Duplex Transfer; 696-703 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd7) |
| [0xd8](UsbDeviceModel-I2c-Reports-0xd8) | IN / OUT  | [Half-Duplex Transfer; 704-711 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd8) |
| [0xd9](UsbDeviceModel-I2c-Reports-0xd9) | IN / OUT  | [Half-Duplex Transfer; 712-719 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xd9) |
| [0xda](UsbDeviceModel-I2c-Reports-0xda) | IN / OUT  | [Half-Duplex Transfer; 720-727 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xda) |
| [0xdb](UsbDeviceModel-I2c-Reports-0xdb) | IN / OUT  | [Half-Duplex Transfer; 728-735 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xdb) |
| [0xdc](UsbDeviceModel-I2c-Reports-0xdc) | IN / OUT  | [Half-Duplex Transfer; 736-743 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xdc) |
| [0xdd](UsbDeviceModel-I2c-Reports-0xdd) | IN / OUT  | [Half-Duplex Transfer; 744-751 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xdd) |
| [0xde](UsbDeviceModel-I2c-Reports-0xde) | IN / OUT  | [Half-Duplex Transfer; 752-759 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xde) |
| [0xdf](UsbDeviceModel-I2c-Reports-0xdf) | IN / OUT  | [Half-Duplex Transfer; 760-767 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xdf) |
| [0xe0](UsbDeviceModel-I2c-Reports-0xe0) | IN / OUT  | [Half-Duplex Transfer; 768-775 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe0) |
| [0xe1](UsbDeviceModel-I2c-Reports-0xe1) | IN / OUT  | [Half-Duplex Transfer; 776-783 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe1) |
| [0xe2](UsbDeviceModel-I2c-Reports-0xe2) | IN / OUT  | [Half-Duplex Transfer; 784-791 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe2) |
| [0xe3](UsbDeviceModel-I2c-Reports-0xe3) | IN / OUT  | [Half-Duplex Transfer; 792-799 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe3) |
| [0xe4](UsbDeviceModel-I2c-Reports-0xe4) | IN / OUT  | [Half-Duplex Transfer; 800-807 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe4) |
| [0xe5](UsbDeviceModel-I2c-Reports-0xe5) | IN / OUT  | [Half-Duplex Transfer; 808-815 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe5) |
| [0xe6](UsbDeviceModel-I2c-Reports-0xe6) | IN / OUT  | [Half-Duplex Transfer; 816-823 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe6) |
| [0xe7](UsbDeviceModel-I2c-Reports-0xe7) | IN / OUT  | [Half-Duplex Transfer; 824-831 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe7) |
| [0xe8](UsbDeviceModel-I2c-Reports-0xe8) | IN / OUT  | [Half-Duplex Transfer; 832-839 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe8) |
| [0xe9](UsbDeviceModel-I2c-Reports-0xe9) | IN / OUT  | [Half-Duplex Transfer; 840-847 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xe9) |
| [0xea](UsbDeviceModel-I2c-Reports-0xea) | IN / OUT  | [Half-Duplex Transfer; 848-855 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xea) |
| [0xeb](UsbDeviceModel-I2c-Reports-0xeb) | IN / OUT  | [Half-Duplex Transfer; 856-863 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xeb) |
| [0xec](UsbDeviceModel-I2c-Reports-0xec) | IN / OUT  | [Half-Duplex Transfer; 864-871 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xec) |
| [0xed](UsbDeviceModel-I2c-Reports-0xed) | IN / OUT  | [Half-Duplex Transfer; 872-879 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xed) |
| [0xee](UsbDeviceModel-I2c-Reports-0xee) | IN / OUT  | [Half-Duplex Transfer; 880-887 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xee) |
| [0xef](UsbDeviceModel-I2c-Reports-0xef) | IN / OUT  | [Half-Duplex Transfer; 888-895 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xef) |
| [0xf0](UsbDeviceModel-I2c-Reports-0xf0) | IN / OUT  | [Half-Duplex Transfer; 896-903 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf0) |
| [0xf1](UsbDeviceModel-I2c-Reports-0xf1) | IN / OUT  | [Half-Duplex Transfer; 904-911 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf1) |
| [0xf2](UsbDeviceModel-I2c-Reports-0xf2) | IN / OUT  | [Half-Duplex Transfer; 912-919 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf2) |
| [0xf3](UsbDeviceModel-I2c-Reports-0xf3) | IN / OUT  | [Half-Duplex Transfer; 920-927 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf3) |
| [0xf4](UsbDeviceModel-I2c-Reports-0xf4) | IN / OUT  | [Half-Duplex Transfer; 928-935 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf4) |
| [0xf5](UsbDeviceModel-I2c-Reports-0xf5) | IN / OUT  | [Half-Duplex Transfer; 936-943 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf5) |
| [0xf6](UsbDeviceModel-I2c-Reports-0xf6) | IN / OUT  | [Half-Duplex Transfer; 944-951 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf6) |
| [0xf7](UsbDeviceModel-I2c-Reports-0xf7) | IN / OUT  | [Half-Duplex Transfer; 952-959 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf7) |
| [0xf8](UsbDeviceModel-I2c-Reports-0xf8) | IN / OUT  | [Half-Duplex Transfer; 960-967 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf8) |
| [0xf9](UsbDeviceModel-I2c-Reports-0xf9) | IN / OUT  | [Half-Duplex Transfer; 968-975 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xf9) |
| [0xfa](UsbDeviceModel-I2c-Reports-0xfa) | IN / OUT  | [Half-Duplex Transfer; 976-983 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xfa) |
| [0xfb](UsbDeviceModel-I2c-Reports-0xfb) | IN / OUT  | [Half-Duplex Transfer; 984-991 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xfb) |
| [0xfc](UsbDeviceModel-I2c-Reports-0xfc) | IN / OUT  | [Half-Duplex Transfer; 992-999 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xfc) |
| [0xfd](UsbDeviceModel-I2c-Reports-0xfd) | IN / OUT  | [Half-Duplex Transfer; 1000-1007 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xfd) |
| [0xfe](UsbDeviceModel-I2c-Reports-0xfe) | IN / OUT  | [Half-Duplex Transfer; 1008-1015 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xfe) |
| [0xff](UsbDeviceModel-I2c-Reports-0xff) | IN / OUT  | [Half-Duplex Transfer; 1016-1023 Bytes Out, 0+ Bytes In](UsbDeviceModel-I2c-Reports-0xff) |
