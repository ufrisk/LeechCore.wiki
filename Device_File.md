## Memory Acquisition Method: File

The LeechCore library supports reading memory from memory dump files in various formats.

Facts in short:
 - Is supported on **all supported platforms**.
 - Acquires memory in **read-only** mode.
 - Acquired memory is assumed to be **static**.
 - No additional requirements.

The currently supported formats are:
- Raw Memory Dump File.
- Full Microsoft Crash Dump File.

The dump file must be a minimum of 16MB to be recogniced as a dump file. If the file opened contains the crash dump header it will be treated as a crash dump file - otherwise it will be treated as a raw linear memory dump file.

***

### Connection string:
**LeechCore API:**

Please specify the file name in `LEECHCORE_CONFIG.szDevice` when calling `LeechCore_Open` If a dump file have the same name as another device it's also possible to set the file name on the format `file://<file_name>`.

**Memory Process File System:**

Please specify the file name in the `-device` option.

Examples:

`-device c:\temp\mydumpfile.dmp`

`-device "file://c:\temp\mydumpfile.dmp"`

***

### Requirements:

No additional requirements exist.