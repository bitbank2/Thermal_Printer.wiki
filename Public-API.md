The Thermal_Printer library does not contain a C++ class, but is structured as a set of C-style functions. The main purpose is to simplify printing text and graphics on inexpensive thermal printers. The basic usage flow goes like this:<br>

- Scan for supported BLE devices (matching the supported device names)<br>
- Connect to a supported device<br>
- Print text or graphics<br>
- Disconnect<br>
<br>
Please see the code examples for a clearer understanding of the individual steps. Here are the exposed functions:<br>
<br>
<b>int tpScan(void)</b><br>
Initiates a BLE scan for supported devices for 5 seconds. This version of the scan function will only succeed if it finds a printer name from the supported printers list (e.g. MTP-2). You may have a printer that is supported, but presents an unrecognized bLE name. In this case, use the other tpScan function which allows you to specify the name.<br>
Returns true for success, false for failure.<br>
<br>
<b>int tpScan(char *szName, int iSeconds)</b><br>
Initializes a BLE scan for the named device for a duration of iSeconds.<br>
Returns true for success, false for failure.<br>
<br>
<b>int tpConnect(void)</b><br>
After a successful scan, this starts a BLE connection to the printer. While connected, other computers cannot interact with the printer. The information gathered during the scan (BLE MAC address) is kept internally and can be used to repeatedly connect/disconnect to the same printer if desired until a new scan is done.<br>
<br>
<b>void tpDisconnect(void)</b><br>
Disconnects the current BLE connection. If not connected, this is ignored.<br>
<br>
<b>int tpIsConnected(void)</b><br>
Returns true if currently connected to a printer, false if not.<br>
<br>
<b>void tpSetWriteMode(uint8_t bWriteMode)</b><br>
Bluetooth Low Energy data transfer allows for writing data "withResponse" and without. The difference is that withResponse will take much longer because the sender has to wait for acknowledgement of each packet transmitted. Some printers can handle receiving data as fast as you can send it and others cannot. The default value is set to enable writes withResponse. You can pass it the values MODE_WITH_RESPONSE or MODE_WITHOUT_RESPONSE to control this behavior.<br>
<br>
<b>void tpSetBackBuffer(uint8_t *pBuffer, int iWidth, int iHeight)</b><br>
To generate and print graphics, it's necessary to define an area of RAM to hold onto the image before sending it to the printer. Since the printer uses 1 bit per pixel, the amount of memory isn't very large. 57mm printers have a maximum width of 384 pixels and for 80mm printers, it's 576 pixels. This translates into 48 and 72 bytes respectively. To work on a square image of 384x384 pixels requires 48x384 = 18432 bytes of RAM. Use this function to pass a buffer <b>you allocate</b> to facilitate printing graphics. Since you provide the pointer, you can allocate this buffer statically or dyanmically. This isn't necessary to know to use this library, but if you want direct access to the pixels, they are laid out internally in a horizontal orientation with the MSB (0x80) on the left. For example, if pixels (0,0),(1,0) and (4,0) (3 pixels on scanline 0) are set, the byte value at offset 0 will be 0xc8.<br>
<br>

