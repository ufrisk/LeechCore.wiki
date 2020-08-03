## Memory Acquisition Method: SP605-TCP (Hardware)

The LeechCore library supports reading memory using a compromised server iLO interface via a Raw TCP proxy.

Facts in short:
 - Is supported on **all supported platforms**.
 - Acquires memory in **read/write** mode.
 - Acquired memory is assumed to be **volatile**.
 - Have additional requirements.

***

### Connection string:
**LeechCore API:**

Please specify the acquisition device type, the remote IP and optionally the remote port `LC_CONFIG.szDevice` when calling `LcCreate`. Examples:
`SP605TCP://<remote-host>`
`SP605TCP://<remote-host>:<remote-port>`

**PCILeech / MemProcFS:**

Please specify the device type in the `-device` option.

Examples:

`-device SP605TCP://192.168.1.2`

`-device SP605TCP://192.168.1.2:6666`

***

### Requirements:

Requires a SP605 board flashed with the bitstream by [@d_olex](https://twitter.com/d_olex) as described in the following [README and Github project](https://github.com/Cr4sh/s6_pcie_microblaze).

Requires the external plugin leechcore_device_sp605tcp from the [LeechCore-plugins](https://github.com/ufrisk/LeechCore-plugins) project. Place `leechcore_device_sp605tcp.[so|dll]` alongside `leechcore.[so|dll]`. This plugin is pre-packaged together with the binary release distribution of LeechCore.
