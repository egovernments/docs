# Integrate Bluetooth Thermal Printer

Portable Bluetooth thermal printers are used to generate the mini receipts.

**Dependencies**

`bluetooth_thermal_printer`

`js`

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FNYYIUTi4xnydohGRS48A%252Fimage.png%3Falt%3Dmedia%26token%3D1ca04b64-f821-4913-8ac9-fd5141853051\&width=300\&dpr=4\&quality=100\&sign=bb7a8240\&sv=1)

### Printing Receipts via Bluetooth Thermal Printer <a href="#printing-receipts-via-bluetooth-thermal-printer" id="printing-receipts-via-bluetooth-thermal-printer"></a>

* Enable Bluetooth in the respective mobile device.
* Switch the thermal printer.
* Tap on the Print button from the respective screen if the printer device is connected already it will print the receipt directly or else it will show a dialogue with a list of Bluetooth devices, from their user need to a selected respective thermal printer, once the device is paired successfully it will generate a receipt in the printer.

### Helper Methods <a href="#helper-methods" id="helper-methods"></a>

*   `printTicket` → Used to write the bytes to the thermal printer if the device is connected otherwise it will show paired Bluetooth devices in a dialogue.

    Required Arguments → bytes, context
* `getTicket` → Used to generate the bytes from the Image and also set the paper size. Required Arguments → Image
* `showMyDialog` → Used to show the Paired Bluetooth devices Required Arguments → bytes, context
* `setConnect` → If the device is already connected it will generate the receipt or else it will show the paired devices to connect.

### **Files Path** <a href="#files-path" id="files-path"></a>

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/common\_printer.dart at master · misdwss/punjab-mgramseva](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/utils/common_printer.dart)

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/index.html at master · misdwss/punjab-mgramseva](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/web/index.html)
