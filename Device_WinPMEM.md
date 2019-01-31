## Memory Acquisition Method: WinPMEM

The LeechCore library supports reading live memory by using the Rekall WinPMEM driver.

Facts in short:
 - Is supported on **64-bit Windows**.
 - Acquires memory in **read-only** mode.
 - Acquired memory is assumed to be **volatile**.
 - Have additional requirements.

The LeechCore process must be started as elevated administrator in order to load the Rekall WinPMEM memory acquisition driver into the kernel. The driver itself must also be accessible.

Please note that Rekall WinPMEM may blue-screen your computer if running a recent Windows 10 versions with Hyper-V or virtualization functionality enabled. If possible, the Comae DumpIt memory acquisition method is preferred due to stability reasons. 

***

### Connection string:
**LeechCore API:**

Please specify the acquisition device type in `LEECHCORE_CONFIG.szDevice` when calling `LeechCore_Open`. If the required driver _winpmem_x64.sys_ exists in the same folder as the LeechCore please specify the string as `pmem`. If the required driver exists elsewhere specify it as `pmem://<path_to_driver\winpmem_x64.sys`.

**Memory Process File System:**

Please specify the device type in the `-device` option.

Examples:

`-device pmem`

`-device "pmem://C:\Program Files\Rekall\resources\WinPmem\winpmem_x64.sys"`

***

### Requirements:

Depends on the `winpmem_x64.sys` driver. Please download and install the latest version of [Rekall](https://github.com/google/rekall/releases) and copy the signed driver file from the folder: `C:\Program Files\Rekall\resources\WinPmem\`

The driver file must be placed on a local fixed driver - such as c: in order for it to be able to be used.