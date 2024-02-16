Some SuiteSparse solvers (CHOLMOD/UMFPACK/SPQR/KLU) depend on [BLAS](https://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms) and [LAPACK](https://en.wikipedia.org/wiki/LAPACK). By default, the Visual Studio projects expect 3 static libraries to be present in the _libs_ subfolder: `f2c.lib`, `blas.lib` and `lapack.lib`. The actual folder depends on the current configuration and is defined as `$(SolutionDir)..\libs\$(PlatformTarget)`, where platform target is either `x64` or `x86`.

Since this project doesn't provide any binaries, the following section will give a detailed description on where to obtain binaries or how to build the dependencies on Windows.

## Intel MKL

[Intel's oneAPI Math Kernel Library](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html) is distributed under the [Intel Simplified Software License](https://software.intel.com/sites/landingpage/pintool/intel-simplified-software-license.txt), also see [license FAQ](https://www.intel.com/content/www/us/en/developer/articles/tool/onemkl-license-faq.html). To get started, use the following Nuget packages:

* [intelmkl.devel.win-x64](https://www.nuget.org/packages/intelmkl.devel.win-x64) contains headers and static libraries to link
* [intelmkl.redist.win-x64](https://www.nuget.org/packages/intelmkl.redist.win-x64/) contains the shared runtime libraries
* [intelopenmp.redist.win](https://www.nuget.org/packages/intelopenmp.redist.win/) for OpenMP support

To use Intel MKL in this project, cd into the subdirectory `"src/Visual Studio/shared"` and run the following PowerShell command, which replaces the default dependencies with `mkl_rt.lib`:
```powershell
ls *.vcxproj -rec | %{ $file=$_.PSPath; (Get-Content $file).replace('libf2c.lib;blas.lib;lapack.lib;', 'mkl_rt.lib;') | Set-Content $file }
```
Copy `mkl_rt.lib` to the `libs\$(PlatformTarget)` folder or adjust the *.vcxproj `LibraryPath` (you can use the same PowerShell command as above). Make sure that the `mkl_rt` DLL is available on your system (copy it to a location in your `PATH` or to the program directory).

## OpenBLAS

You can obtain precompiled versions of OpenBLAS from [github.com/xianyi/OpenBLAS/releases](https://github.com/xianyi/OpenBLAS/releases/). The latest version is [0.3.26](https://github.com/xianyi/OpenBLAS/releases/download/v0.3.26/OpenBLAS-0.3.26-x64.zip) (last checked January 2024).

The shared link library `libopenblas.lib` isn't suited for import with Visual Studio, so we will have to create an import library from the provided `libopenblas.dll`:

* Open Visual Studio `x64 Native Tools Command Prompt`
* cd to the directory that contains `libopenblas.def`, delete existing `libopenblas.lib`
* Run `lib /def:libopenblas.def /machine:x64 /out:libopenblas.lib`

Optionally, you can extract the exported symbols with `dumpbin /EXPORTS libopenblas.dll > libopenblas.exp` and then copy the symbol names to `libopenblas.def`. 

To use OpenBLAS in this project, cd into the subdirectory `"src/Visual Studio/shared"` and run the following PowerShell command, which replaces the default dependencies with `libopenblas.lib`:
```powershell
ls *.vcxproj -rec | %{ $file=$_.PSPath; (Get-Content $file).replace('libf2c.lib;blas.lib;lapack.lib;', 'libopenblas.lib;') | Set-Content $file }
```

Copy `libopenblas.lib` to the `libs\$(PlatformTarget)` folder or adjust the *.vcxproj `LibraryPath` (you can use the same PowerShell command as above). Make sure that the `libopenblas` DLL is available on your system (copy it to a location in your `PATH` or to the program directory).

## Building BLAS and LAPACK

A non-optimized version of the BLAS and LAPACK is available at [http://icl.cs.utk.edu/lapack-for-windows/clapack/index.html](http://icl.cs.utk.edu/lapack-for-windows/clapack/index.html#build). The FORTRAN code is already translated to C, so we can use Visual Studio to compile the sources. Please download the source code archive ([direct link](http://icl.cs.utk.edu/lapack-for-windows/clapack/clapack-3.2.1-CMAKE.tgz)) and extract it to a folder of your choice (in the following, the folder will be named `LAPACK_FOLDER`, replace all occurrences with the real folder name).

We will use CMake, so if you don't have it installed already, go to https://cmake.org/download/ and download the latest version.

1. Start the CMake GUI and enter `LAPACK_FOLDER` as the source code directory and `LAPACK_FOLDER/build` as the build directory.
2. Click the "Configure" button and select the Visual Studio version you have installed.
3. Unselect the `BUILD_TESTING` option
4. Enter `LAPACK_FOLDER/install` as the `CMAKE_INSTALL_PREFIX`.
5. Click the "Generate" button, then close CMake.
6. Go to the `LAPACK_FOLDER/build` folder and open the Visual Studio solution.
7. Switch to `Release` mode, right click on the `ALL_BUILD` project and choose "Build".
8. When the build has finished, right click on the `INSTALL` project and choose "Build".
9. Close Visual Studio.

Navigate to `LAPACK_FOLDER/install`: you will now have an `include` folder and a `lib` folder containing the static libraries that were just built. Copy the binaries to the `libs\$(PlatformTarget)` folder of this project. Make sure that the f2c library is named `f2c.lib` (and not `libf2c.lib`).
