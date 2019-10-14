## Memory Acquisition Method: FPGA over UDP (Hardware)

The LeechCore library supports reading memory using PCILeech FPGA PCIe accessed over UDP/IP.

Facts in short:
 - Is supported on **all supported platforms**.
 - Acquires memory in **read/write** mode.
 - Acquired memory is assumed to be **volatile**.

**NB!** The RawUDP protocol sends data and commands to the FPGA over an **unencrypted insecure** connection. Do not connect to a network without appropriate firewalls!

**The RawUDP protocol uses port** `28474`. The FPGA device, such as the NeTV2, will first attempt to acquire a DHCP address and if it fail fall back to a pre-defined static IPv4 address. Please see the [PCILeech-FPGA](https://github.com/ufrisk/pcileech-fpga) project for information about supported devices.

***

### Connection string:
**LeechCore API:**

Please specify the acquisition device type (and optionally speed configuration options) `LEECHCORE_CONFIG.szDevice` when calling `LeechCore_Open`. The IPv4 address is mandatory.

Syntax: `RAWUDP://<ipv4-address>:[<pcie_gen_1_or_2>]`

Example: `RAWUDP://192.168.0.222`

**PCILeech / MemProcFS:**

Please specify the device type in the `-device` option.

Examples:

`-device RAWUDP://192.168.0.222`

`-device RAWUDP://192.168.0.222:1`

***

### Requirements:

No additional requirements exist.
