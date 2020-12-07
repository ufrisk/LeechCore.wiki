## Memory Acquisition Method: WinPMEM

The LeechCore library supports reading live memory by using the WinPMEM driver.

Facts in short:
 - Is supported on **32-bit and 64-bit Windows**.
 - Acquires memory in **read-only** mode.
 - Acquired memory is assumed to be **volatile**.
 - May currently [not work](https://github.com/Velocidex/c-aff4/issues/144) in Windows 10 release 20.04 or later.
 - Have additional requirements.

The LeechCore process must be started as elevated administrator in order to load the WinPMEM memory acquisition driver into the kernel. The driver itself must also be accessible.

***

### Connection string:
**LeechCore API:**

Please specify the acquisition device type in `LC_CONFIG.szDevice` when calling `LcCreate`. If one of the required drivers _att_winpmem_64.sys / winpmem_64.sys / winpmem_x64.sys_ (for 64-bit systems or corresponding driver for 32-bit systems) exists in the same folder as the LeechCore please specify the string as `pmem`. If the required driver exists elsewhere specify it as `pmem://<path_to_driver\winpmem_64.sys`.

**PCILeech / MemProcFS:**

Please specify the device type in the `-device` option.

Examples:

`-device pmem`

`-device "pmem://C:\Temp\c-aff4\tools\pmem\resources\winpmem\att_winpmem_64.sys"`

***

### Requirements:

Depends on the pmem driver - either of the files: `att_winpmem_64.sys` or `winpmem_64.sys` or `winpmem_x64.sys` (or corresponding 32-bit versions if required). Please download winpmem from the [c-aff4](https://github.com/Velocidex/c-aff4) Github repo. Copy the [signed driver file](https://github.com/Velocidex/c-aff4/blob/master/tools/pmem/resources/winpmem/att_winpmem_64.sys) from the sub-folder [tools/pmem/resources/winpmem](https://github.com/Velocidex/c-aff4/tree/master/tools/pmem/resources/winpmem).

The driver file must be placed on a local fixed driver - such as `C:` in order for it to be able to be used.