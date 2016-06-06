The Opsis as shipped from Numato will appear under Linux as follows;

 * When booting it will appear as ID 2a19:5440 with no serial number
 * Once booted it will appear as ID 2a19:5442 with serial number equal to the MAC address of your board and as a UVC camera + CDC serial port.

This is what the dmesg output looks like on Linux;
```
[1763773.282010] usb 3-4.4: new high-speed USB device number 65 using xhci_hcd
[1763773.383555] usb 3-4.4: New USB device found, idVendor=2a19, idProduct=5440
[1763773.383561] usb 3-4.4: New USB device strings: Mfr=0, Product=0, SerialNumber=0
[1763773.839089] usb 3-4.4: USB disconnect, device number 65
[1763775.330019] usb 3-4.4: new high-speed USB device number 66 using xhci_hcd
[1763775.431933] usb 3-4.4: config 1 interface 2 altsetting 0 endpoint 0x81 has an invalid bInterval 64, changing to 10
[1763775.433609] usb 3-4.4: New USB device found, idVendor=2a19, idProduct=5442
[1763775.433615] usb 3-4.4: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[1763775.433619] usb 3-4.4: Product: HDMI2USB.tv - Numato Opsis Board
[1763775.433622] usb 3-4.4: Manufacturer: TimVideos.us
[1763775.433625] usb 3-4.4: SerialNumber: ffffd8803956c79a
[1763775.436144] cdc_acm 3-4.4:1.2: ttyACM0: USB ACM device
[1763775.452605] media: Linux media interface: v0.10
[1763775.461984] Linux video capture interface: v2.00
[1763775.472086] uvcvideo: Found UVC 1.00 device HDMI2USB.tv - Numato Opsis Board (2a19:5442)
[1763775.472723] uvcvideo: UVC non compliance - GET_DEF(PROBE) not supported. Enabling workaround.
[1763775.473421] usbcore: registered new interface driver uvcvideo
[1763775.473424] USB Video Class driver (1.1.1)
```