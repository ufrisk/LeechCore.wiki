## Memory Acquisition Method: Total Meltdown

The LeechCore library supports reading and writing memory from Windows 7 / 2008R2 systems vulnerable to CVE-2018-1038 "Total Meltdown"

Facts in short:
 - Is supported on **64-bit Windows 7 / 2008R2**.
 - Acquires memory in **read/write** mode.
 - Acquired memory is assumed to be **volatile**.
 - Have additional requirements.

***

### Connection string:
**LeechCore API:**

Please specify the acquisition device type in `LEECHCORE_CONFIG.szDevice` when calling `LeechCore_Open`. Example: `totalmeltdown`.

**Memory Process File System:**

Please specify the device type in the `-device` option.

Example:

`-device totalmeltdown`

***

### Requirements:

The target system must be a Windows 7 or Windows 2008R2 system vulnerable to the Total Meltdown vulnerability (CVE-2018-1038). This vulnerability was live between January 2018 to March 2018. Please see more information in the following [blog entry](http://blog.frizk.net/2018/03/total-meltdown.html).