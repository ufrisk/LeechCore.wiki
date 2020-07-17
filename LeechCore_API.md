## The LeechCore native C/C++ API

All functionality in the LeechCore library is exported in a C/C++ API for use by developers. The header file is named: `leechcore.h` which use `leechcore.dll` / `leechcore.lib` on Windows and `leechcore.so` on Linux.

NB! Currently 64-bit Linux and 32-bit and 64-bit versions of Windows are supported. The Windows version may have somewhat better performance than Linux for select memory acquisition methods - such as FPGA DMA.

This wiki entry contains an overview of the LeechCore API. The complete documentation is found in `leechcore.h` If developing a plugin device for LeechCore please also see `leechcore_device.h` (not documented in this guide).

### Example:

Examples how to use LeechCore may be found in the sources for [PCILeech](https://github.com/ufrisk/PCILeech) and [MemProcFS](https://github.com/ufrisk/MemProcFS) which makes use of the LeechCore library.

### Initialize / Close:

After `leechcore.dll` is loaded it has to be initialized by calling the `LeechCore_Open` function. When it no longer is in use `LeechCore_Close` should be called before unloading the .dll. Only one instance of an initialized LeechCore library may exist within a single process.

The `LeechCore_Open` takes a pointer to a `LEECHCORE_CONFIG` struct which contains initial configuration information - such as, but not limited to, the desired device type (in the _.szDevice_ property) and possible remote connection configuration (in the _.szRemote_ property). The LeechCore library, will upon success, update this struct with more values that are returned on success. NB! The caller must also fill in the required magic and struct version before making the call to LeechCore_Open. For a complete documentation of the `LEECHCORE_CONFIG` struct please check out the definition in the `leechcore.h` header file

Upon initialization LeechCore tries to auto-identify the maximum physical memory address if it is previously unknown.

```C
BOOL LeechCore_Open(
    _Inout_ PLEECHCORE_CONFIG pConfig
);

VOID LeechCore_Close();
```

### Read / Write:

The functionality below allows a the calling function to read and possibly write physical memory by using an initialized LeechCore library. The `LeechCore_AllocScatterEmpty` is a utility function to ease the allocation of `MEM_IO_SCATTER_HEADER` used in `LeechCore_ReadScatter`. The preferred read function is `LeechCore_ReadScatter` due to being more efficient than `LeechCore_Read` if many non-contiguous memory pages are to be read.

```C
BOOL LeechCore_AllocScatterEmpty(
    _In_ DWORD cMEMs,
    _Out_ PPMEM_IO_SCATTER_HEADER *pppMEMs
);

VOID LeechCore_ReadScatter(
    _Inout_ PPMEM_IO_SCATTER_HEADER ppMEMs,
    _In_ DWORD cpMEMs
);

DWORD LeechCore_Read(
    _In_ ULONG64 pa,
    _Out_writes_(cb) PBYTE pb,
    _In_ DWORD cb
);

DWORD LeechCore_ReadEx(
    _In_ ULONG64 pa,
    _Out_writes_(cb) PBYTE pb,
    _In_ DWORD cb,
    _In_ DWORD flags,
    _In_opt_ PLEECHCORE_PAGESTAT_MINIMAL pPageStat
);

BOOL LeechCore_Write(
    _In_ ULONG64 pa,
    _In_reads_(cb) PBYTE pb,
    _In_ DWORD cb
);

BOOL LeechCore_WriteEx(
    _In_ ULONG64 pa, 
    _In_reads_(cb) PBYTE pb, 
    _In_ DWORD cb, 
    _In_ DWORD flags
);

BOOL LeechCore_Probe(
    _In_ QWORD pa,
    _In_ DWORD cPages,
    _Inout_updates_bytes_(cPages) PBYTE pbResultMap
);
```

### Get / Set Options:

Sometimes it's necessary to query the underlying devices for device specific configuration settings - or even set configurations settings. This is possible to do with the functions below. Numeric options are most often queried and set via the `LeechCore_GetOption` and `LeechCore_SetOption` functions while more complex binary options are queried and set via the `LeechCore_CommandData` function.

Options related to `LeechCore_GetOption` and `LeechCore_SetOption` are found in defines `LEECHCORE_OPT_*` in the `leechcore.h` header.
Options related to `LeechCore_CommandData` are found in defines `LEECHCORE_COMMANDDATA_*` in the `leechcore.h` header. 

```C
BOOL LeechCore_GetOption(
    _In_ ULONG64 fOption,
    _Out_ PULONG64 pqwValue
);

BOOL LeechCore_SetOption(
    _In_ ULONG64 fOption,
    _In_ ULONG64 qwValue
);

BOOL LeechCore_CommandData(
    _In_ ULONG64 fOption,
    _In_reads_(cbDataIn) PBYTE pbDataIn,
    _In_ DWORD cbDataIn,
    _Out_writes_opt_(cbDataOut) PBYTE pbDataOut,
    _In_ DWORD cbDataOut,
    _Out_opt_ PDWORD pcbDataOut
);
```

### LeechAgent:

When connected to a remote LeechAgent it is possible to communicate with the remote agent using the AgentCommand API below. Commands related to `LeechCore_AgentCommand` is found in defines `LEECHCORE_AGENTCOMMAND_*` in the `leechcore.h` header.
```C
BOOL LeechCore_AgentCommand(
    _In_ ULONG64 fCommand,
    _In_ ULONG64 fDataIn,
    _In_reads_(cbDataIn) PBYTE pbDataIn,
    _In_ DWORD cbDataIn,
    _Out_writes_opt_(*pcbDataOut) PBYTE *ppbDataOut,
    _Out_opt_ PDWORD pcbDataOut
);
```