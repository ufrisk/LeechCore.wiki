## Memory Acquisition Method: Hyper-V Saved State

The MemProcFS/PCILeech/LeechCore supports reading memory from Hyper-V saved state files (VMRS).

Facts in short:
 - Is supported on **64-bit Windows**.
 - Acquires memory in **read-only** mode.
 - Acquired memory is assumed to be **static**.
 - Have additional requirements.

***



### Connection string:
**PCILeech / MemProcFS:**

Specify the device type in the `-device` option.

Example:

`-device "HvSavedState://C:\VM\Virtual Machines\E3F3756F-1116-41F6-AFC5-5AB7AC46C4D2.vmrs"`

***



### Requirements:
Depends on the `vmsavedstatedumpprovider.dll` library from Microsoft. The library exists in the most recent Windows SDK.

The `vmsavedstatedumpprovider.dll` file is usually found in the location: `C:\Program Files (x86)\Windows Kits\10\bin\10.0.<buildnr>.0\x64\vmsavedstatedumpprovider.dll`. This should be copied to the folder of MemProcFS or PCILeech if the Windows Kit is not installed on the local computer.



### Dumping memory from Hyper-V:
To ease memory dumping the [`dump_vm.ps1`](resources/dump_vm.ps1) powershell script is provided for convenience. The script should be run as administrator on the Hyper-V host. It allows to dump memory of an active running VM without suspending or pausing it. It may optionally also allows copying of the page file pagefile.sys.

<p align="center"><img src="resources/hvsavedstate_hyperv_dumpvm.png"/></p>

It is then possible to use the dumped .vmrs file together with MemProcFS. In the below screenshot the dumped pagefile.sys is also used to increase the quality of the memory analysis results.

<p align="center"><img src="resources/hvsavedstate_memprocfs_mount.png"/></p>