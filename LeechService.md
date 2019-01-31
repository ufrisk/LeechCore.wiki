## The LeechService

The LeechService is a service (or ordinary program) that opens up an RPC listener on port `tcp/28473`. The LeechService only exists for Windows.

The LeechService only accept, (by default), incoming connections from clients using the LeechCore library if they are administrators on the system running the LeechService (when the default kerberos active directory based authentication scheme is in use).

The LeechService then uses a local instance of the LeechCore library to perform memory acquisition and alteration (if supported by the selected LeechCore device).

Pre-built statically compiled (no dependency) binaries of `LeechSvc.exe` and `LeechCore.dll` is found in the `files` folder of this project. Please note that the memory acquisition method used may have additional dependencies. As an example if [WinPMEM](./Device_WinPMEM) is to be used the file `winpmem_x64.sys` must be placed alongside the service.

Please see the blog entry [Remote LIVE Memory Analysis with The Memory Process File System v2.0](https://blog.frizk.net/2019/01/remote-live-memory-analysis.html) for additional details.

## Service installation
Ensure that the directory containing the `LeechSvc.exe` and `LeechCore.dll` is located on `c:` or any other local fixed drive. Also ensure that any additional dependencies required by the LeechCore device that should be used is satisfied.

### Examples:
Install the LeechService. The service will start automatically after installation as SYSTEM. At startup an event, containing the kerberos SPN used by the service, will be written to the event log.

- `LeechSvc.exe install`

To uninstall an already installed service:

- `LeechSvc.exe uninstall`

## Interactive no-service mode
It's possible to run the LeechSvc.exe in interactive non-service mode. If running in interactive mode the `insecure` flag may optionally be specified.

Interactive mode is useful for testing, or if the [DumpIt](./Device_DumpIt) memory acquisition method is used to acquire live memory.

If running in insecure mode no authentication takes place - anyone with network access to the 
port `tcp/28473` may connect and start acquiring memory. Also the connection between the client and server won't be encrypted over the network. Furthermore, no logging to the event log will take place. Insecure mode may be useful for testing or if the target computer is not a part of an active directory domain.

If using DumpIt or WinPMEM to acquire memory remember to start the application as elevated administrator.

### Examples:
Start the LeechService as a stand-along non-service executable in interactive mode using standard kerberos-secured authentication.

- `LeechSvc.exe interactive`

Start the LeechService as a stand-along non-service executable in interactive mode insecure (no security) mode - allowing anyone with network access to port `tcp/28473` to connect.

- `LeechSvc.exe interactive insecure`

Start eh LeechService in interactive no-security mode using DumpIt - allowing anyone with network access to port `tcp/28473` to connect.

- `DumpIt.exe /LIVEKD /A LeechSvc.exe /C "interactive insecure"`
