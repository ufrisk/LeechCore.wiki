## Installing the LeechAgent service
This wiki entry is about installing the LeechAgent as a service on a remote or local computer. For general information about the LeechAgent check out the [wiki entry](https://github.com/ufrisk/LeechCore/wiki/LeechAgent) about the LeechAgent, the general project [README](https://github.com/ufrisk/LeechCore) or the blog entry [Introducing the LeechAgent](http://blog.frizk.net/2019/04/LeechAgent.html).

The video below shows the process of installing the LeechAgent to a remote computer, connecting to it with MemProcFS to analyze and dump the memory while also connecting to it in parallel with PCILecch to submit a Python memory analysis script that make use of the [MemProcFS API](https://github.com/ufrisk/MemProcFS/wiki/API_Python) to analyze the remote CPU page tables for rwx-sections. Click on the videos to open higher-quality versions on Youtube.
<p align="center"><a href="https://www.youtube.com/watch?v=UIsNWJ5KTvQ" alt="Installing the LeechAgent, Dumping remote memory and running remote Python analysis scripts." target="_new"><img src="https://raw.githubusercontent.com/wiki/ufrisk/LeechCore/resources/agent-anim.gif"/></a>&nbsp;&nbsp;<a href="https://www.youtube.com/watch?v=Mij6LY1z4SY" alt="Demo: Remote memory analysis with MemProcFS and PCILeech" target="_new"><img src="http://img.youtube.com/vi/Mij6LY1z4SY/0.jpg" height="285"/></p>



### 64-bit and 32-bit:
The LeechAgent supports both 32-bit and 64-bit Windows systems. The 32-bit version will work on both 32-bit and 64-bit systems - but in limited mode without the ability to process memory analysis scripts on the remote host. The 64-bit LeechAgent is strongly recommended!

The LeechAgent may be downloaded from the [LeechCore repository on Github](https://github.com/ufrisk/LeechCore). The 64-bit version of the LeechAgent is located in [LeechCore/files/agent/x64](https://github.com/ufrisk/LeechCore/tree/master/files/agent/x64). The LeechAgent have dependencies on Python for analysis and WinPMEM for memory dumping. [DumpIt](https://www.comae.com) may also be used for memory dumping if running in interactive (non-service) mode.



### Dependencies:
* **Python** - download [Windows x86-64 embeddable zip file](https://www.python.org/ftp/python/3.7.3/python-3.7.3-embed-amd64.zip) from [python.org](https://www.python.org/downloads/) and unzip its contents in the `LeechAgent\Python` sub-folder.
* **WinPMem** - download the [signed 64-bit driver](https://github.com/Velocidex/c-aff4/blob/master/tools/pmem/resources/winpmem/att_winpmem_64.sys) from [Github](https://github.com/Velocidex/c-aff4/tree/master/tools/pmem/resources/winpmem) and place it in the `LeechAgent` folder alongside `leechagent.exe`.



### Target system requirements:
* **Windows 7** or later.
* **Bitness** - it's not possible to install the 64-bit version of the LeechAgent on a 32-bit system. 
* **Active Directory environment** - if installing as a service. (In lab environments it's possible to execute LeechAgent in an unauthenticated insecure mode which does not rely on Active Directory for authentication).
* **Administrative access** - user running the LeechAgent installation is required to be an administrator on the remote computer. If installing on localhost the user is required to be an elevated administrator.
* **File share - Installation** - access to the `C$` administrative file share. 
* **Firewall openings - Installation** - access to the service control manager (SCM) and file sharing is required for remote installation/uninstallation only. Please find example openings in the image below:
<p align="center"><img src="https://raw.githubusercontent.com/wiki/ufrisk/LeechCore/resources/agent-fwinstall.png"/></p>

* **Firewall openings** - Using: Access to the LeechAgent or tcp/28473 is required. Please find an example opening opening in the image below:
<p align="center"><img src="https://raw.githubusercontent.com/wiki/ufrisk/LeechCore/resources/agent-fw.png"/></p>



### Local Installation with Examples:
It's possible to install the LeechAgent locally without copying the files to the default `Program Files` folder. In order to copy files to the default `Program Files` folder please follow the remote installation examples and set the remote computer to the local computer. Note! Installation towards the local computer must always happen as elevated administrator even if using the remote method.

Install the LeechAgent locally. The LeechAgent and its dependencies are already located on a non-removable fixed local drive - ideally `C:`. The command must be run as elevated administrator.
- `LeechAgent.exe -install`



### Remote Installation with Examples:
It's possible to install the LeechAgent and its dependencies to a remote computer. To do so execute the command below (replace the `remotehost.contoso.com` with your target computer of choice). The dependencies and requirements detailed in the above sections must be satisfied prior to executing the `-remoteinstall` command.
- `LeechAgent.exe -remoteinstall remotehost.contoso.com`



### Updating or Uninstalling:
It's possible to update or uninstall a remote LeechAgent. The same requirements as for installation applies. Upgrading a LeechAgent is the same as first uninstalling it completely and then installing the new version.

Uninstall a remote LeechAgent by deleting the service and removing the files from the `Program Files\LeechAgent` directory.
- `LeechAgent.exe -remoteuninstall remotehost.contoso.com`

Uninstall a LeechAgent from the local computer by deleting its service but leaving any files intact on the file system. Command must be run as elevated administrator.
- `LeechAgent.exe -uninstall`

Update a remote LeechAgent by first uninstalling the existing version and and then installing the new version.
- `LeechAgent.exe -remoteupdate remotehost.contoso.com`
