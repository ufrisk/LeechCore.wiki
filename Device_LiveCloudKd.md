## Memory Acquisition Method: LiveCloudKd

The LeechCore library with LiveCoudKd additions supports reading **live Hyper-V Guest VM** memory **from the Hyper-V host** at very high speeds.

Facts in short:
 - Is supported on 64-bit Windows Hyper-V host.
 - Acquires memory in **read-only** mode.
 - Acquired memory is assumed to be **volatile**.
 - Have additional requirements (separate download).
 - Externally contributed plugin by Arthur Khudyaev - [@gerhart_x](https://twitter.com/gerhart_x).

The LeechCore/PCILeech/MemProcFS process must be started in elevated administrator mode for LiveCoudKd to be able to capture live memory from Hyper-V guests if running in local (non remote) mode.

***

### tl;dr;
1) Download [MemProcFS binaries](https://github.com/ufrisk/MemProcFS/releases/latest) - unzip to directory on Hyper-V host C: drive.
2) Download [LiveCloudKd binaries](https://github.com/gerhart01/LiveCloudKd/releases/latest/) - unzip to same directory as MemProcFS.
3) Install the [dokany user mode file system](https://github.com/dokan-dev/dokany/releases/latest) (required by MemProcFS).
4) Run in elevated administrator command prompt: `MemProcFS.exe -device hvmm`

***

### Connection string:
**LeechCore API:**

Please specify the acquisition device type in `LC_CONFIG.szDevice` when calling `LcCreate`. The acquisition device type is `hvmm`.

**PCILeech / MemProcFS:**

Please specify the device type in the `-device` option to PCIleech/MemProcFS.

Examples:

`-device hvmm -remote rpc://<spn>:<somehost>`

`-device hvmm`

***

### Requirements:

Depends on LiveCloudKd. Please download the latest version of **[LiveCloudKd - leechcore_hyperv_plugin.zip](https://github.com/gerhart01/LiveCloudKd/releases/latest/)** from Github. Please unzip the contents i.e. `hvmm.sys`, `leechcore_device_hvmm.dll` and `LiveCloudKdSdk.dll` into the directory where `leechcore.dll` resides (usually alongside `pcileech.exe` / `MemProcFS.exe`).

Please note that MemProcFS also have a separate dependency on the dokany user mode file system (documented in MemProcFS project).

***

### Example:
The below example shows a user starting MemProcFS, from an elevated administrative command prompt, by running `MemProcFS.exe -device hvmm`. LiveCloudKd will load the hvmm.sys driver into the kernel - querying which Hyper-V Guest VMs that may be selected. The user selects a Guest VM and is then able to access the guest virtual memory in the MemProcFS file system.

Please note that the slow copying speed (179MB/s) in the below example is related to a the target disk - not LiveCloudKd.

[[resources/livecloudkd.png]]

### Additional Notes:
Thanks to Arthur Khudyaev - [@gerhart_x](https://twitter.com/gerhart_x) for making this possible.
LiveCloudKd: https://github.com/gerhart01/LiveCloudKd

LiveCloudKd is currently in beta stage. While very stable on various Hyper-V hosts, such as Windows Server 2019 no commitments are made about LiveCloudKd being production quality as of yet.

LiveCloudKd is supported by LeechCore/PCILeech/MemProcFS an external plugin and is not directly related LeechCore/PCILeech/MemProcFS.

LiveCloudKd currently supports analysis of one Hyper-V guest at a given time. Possible future additions may include support for simultaneous analysis of multiple Guest VMs.
