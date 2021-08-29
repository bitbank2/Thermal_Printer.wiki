The Thermal_Printer library does not contain a C++ class, but is structured as a set of C-style functions. The main purpose is to simplify printing text and graphics on inexpensive thermal printers. The basic usage flow goes like this:<br>

- Scan for supported BLE devices (matching the supported device names)<br>
- Connect to a supported device<br>
- Print text or graphics<br>
- Disconnect<br>
<br>
Please see the code examples for a clearer understanding of the individual steps. Here are the exposed functions:<br>
<br>
**int tpScan(void)**<br>
Initiates a BLE scan for supported devices for 5 seconds. This version of the scan function will only succeed if it finds a printer name from the supported printers list (e.g. MTP-2). You may have a printer that is supported, but presents an unrecognized bLE name. In this case, use the other tpScan function which allows you to specify the name.<br>
Returns true for success, false for failure.<br>
<br>
**int tpScan(char *szName, int iSeconds)**<br>
Initializes a BLE scan for the named device for a duration of iSeconds.<br>
Returns true for success, false for failure.<br>
<br>
