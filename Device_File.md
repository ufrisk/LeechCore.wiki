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
- Full ELF Core Dump.
- LiME v1 Dump File.
- VMware memory save file.

The dump file must be a minimum of 16MB to be recognized as a dump file. i.e. - if the file opened contains the crash dump header it will be treated as a crash dump file. If no special file format is detected the file will be treated as a raw linear memory dump file.

VMware note: Please copy both the .vmem and .vmss/.vmsn files. In some cases the .vmss file is required in order to properly parse the .vmem memory file.

***

### Connection string:
**LeechCore API:**

Please specify the file name in `LC_CONFIG.szDevice` when calling `LcCreate` If a dump file have the same name as another device it's also possible to set the file name on the format `file://<file_name>`.

**PCILeech / MemProcFS:**

Please specify the file name in the `-device` option.

Examples:

`-device c:\temp\mydumpfile.dmp`

`-device "file://c:\temp\mydumpfile.dmp"`

***

### Requirements:

No additional requirements exist.