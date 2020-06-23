# USB HID Interface
The USB Interface is for USB event notifications and device configuration, such as descriptor values.

## Reports

| Report ID               | Direction | Description                                                    |
|-------------------------|-----------|----------------------------------------------------------------|
| [0x01](UsbDeviceModel-Usb-Reports-0x01) | IN        | [Command Acknowledgement](UsbDeviceModel-Usb-Reports-0x01).                    |
| [0x04](UsbDeviceModel-Usb-Reports-0x04) | IN / OUT  | [Configuration Name Descriptor](UsbDeviceModel-Usb-Reports-0x04).              |
| [0x08](UsbDeviceModel-Usb-Reports-0x08) | IN / OUT  | [Power Configuration](UsbDeviceModel-Usb-Reports-0x08).                        |
| [0x10](UsbDeviceModel-Usb-Reports-0x10) | IN        | [I<sup>2</sup>C Message from Master to Host](UsbDeviceModel-Usb-Reports-0x10). |
