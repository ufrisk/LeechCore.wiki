## Python API

Most functionality in LeechCore is exported in a Python API. To make things easier the API is packaged in a pip package which is available as [`leechcorepyc`](https://pypi.org/project/leechcorepyc/) on Python PIP. This is also the preferred way of installing the Python package even though it's completely possible to compile and install locally.

The Python PIP package is a native CPython C Extension and are only available for 64-bit Linux (in source and binary) and for 64-bit Windows (binary).

If using the Python API outside the Python PIP package please note that python may have to be started from the same folder as `leechcorepyc.pyd` (Windows) or `leechcorepyc.so` (Linux).

## Installing:

To install LeechCore for Python please run:

`pip install leechcorepyc`

If successful, LeechCore should now be installed and possible to use. If doing DMA attacks using an FPGA on Linux permissions may have to be relaxed on some /dev/ devices (please see the [FPGA](https://github.com/ufrisk/LeechCore/wiki/Device_FPGA) guide section) or be run as root. On 64-bit Windows 10 it should just work.

## Minimal Example:

```Python
import leechcorepyc

# Initialize using FPGA hardware device for DMA memory acquisition:
x = leechcorepyc.LeechCore('fpga')
# Read 0x10 bytes from physical address 0x1000 using DMA:
b = x.read(0x1000, 0x10)
print(b) # -> b'\xe9M\x06\x00\x01\x00\x00\x00\x01\x00\x00\x00?\x00\x18\x10'

```


## Example Initialize:
The examples below show how it's possible to initialize LeechCore in different ways. Each initialization example should be run individually and not at the same time.
```Python
# 1. Initialize using FPGA hardware device for DMA memory acquisition (Intel):
x = leechcorepyc.LeechCore('fpga')


# 2. Initialize using FPGA hardware device for DMA memory acquisition (AMD and Thunderbolt):
# AMD and Thunderbolt are sensitive for reads outside allowed ranges. A memory map must
# be provided manually (get it from the target with MemProcFS or Sysinternals RAMMap).
# By default LeechCore will try to auto-detect memory unless memmap is manually specified
# here as -1.
text_memmap = """
0000         1000 -        9cfff
0001       100000 -       101fff
0002       103000 -     ad137fff
0003    100000000 -    43e5fffff"""
x = leechcorepyc.LeechCore('fpga', '', 0, -1)
x.command_data(leechcorepyc.LC_CMD_MEMMAP_SET, bytes(text_memmap, 'utf-8'))




# Initialize connecting to remote LiveCloudKd hyper-v machine

```






### Functionality:

#### Initialization API
After `VmmPy` is loaded it has to be initialized. Depending on whether it should be initialized from file, fpga or something else different VmmPy_Initialize should be called with a different list of string parameters in the first argument. The arguments are the same as given as options when starting The Memory Process File System.

```Python
def VmmPy_Initialize(args, is_printf = True, is_verbose = False, is_verbose_extra = False, is_verbose_tlp = False, page_table_base = 0):
def VmmPy_Initialize_Plugins():
def VmmPy_Close():
def VmmPy_Refresh():

```