## C# API

Most functionality in LeechCore is made available in a C# API for the use by developers. The C# API is a wrapper for the C/C++ API. Since the LeechCore native library is 64-bit only the C# process must be running in 64-bit mode to be able to make use of the C# library.

The C# API is located in [`vmm_example.cs`](https://github.com/ufrisk/MemProcFS/blob/master/vmmsharp/vmmsharp.cs) in the [`vmmsharp`](https://github.com/ufrisk/MemProcFS/tree/master/vmmsharp) project within the [`MemProcFS`](https://github.com/ufrisk/MemProcFS) project.

The example project contains examples for both MemProcFS and LeechCore.

The complete documentation is found in `cmmsharp.cs`. This wiki entry contains an overview of the C# API.

### Example:

An example file containing a lot of use cases are found in the file `vmm_example.cs` in the vmmsharp project in the visual studio solution.

### Functionality:

The functionality mirror the functionality of the C/C++ API at large. Please consult the C# API sources or the C/C++ API documentation for information and guidance.
