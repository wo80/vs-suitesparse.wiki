Some SuiteSparse solvers (CHOLMOD/UMFPACK/SPQR/KLU) depend on [BLAS](https://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms) and [LAPACK](https://en.wikipedia.org/wiki/LAPACK). By default, the Visual Studio projects expect 3 static libraries to be present in the <em>libs</em> subfolder: `libf2c.lib`, `blas.lib` and `lapack.lib`. The actual folder depends on the current configuration and is defined as `$(SolutionDir)..\libs\$(PlatformTarget)`, where platform target is either `x86` or `x64`.

Since this project doesn't provide any binaries, the following section will give a detailed description on where to obtain and how to build the dependencies. We will use CMake, so if you don't have it installed already, go to https://cmake.org/download/ and download the latest version.

## Building BLAS and LAPACK

A non-optimized version of the BLAS and LAPACK is available at [http://icl.cs.utk.edu/lapack-for-windows/clapack/index.html](http://icl.cs.utk.edu/lapack-for-windows/clapack/index.html#build). The FORTRAN code is already translated to C, so we can use Visual Studio to compile the sources. Please download the source code archive ([direct link](http://icl.cs.utk.edu/lapack-for-windows/clapack/clapack-3.2.1-CMAKE.tgz)) and extract it to a folder of your choice (in the following, the folder will be named `LAPACK_FOLDER`, replace all occurances with the real folder name).

1. Start the CMake GUI and enter `LAPACK_FOLDER` as the source code directory and `LAPACK_FOLDER/build` as the build directory.
2. Click the &quot;Configure&quot; button and select the Visual Studio version you have installed.
3. Unselect the `BUILD_TESTING` option
4. Enter `LAPACK_FOLDER/install` as the `CMAKE_INSTALL_PREFIX`.
5. Click the &quot;Generate&quot; button, then close CMake.
6. Go to the `LAPACK_FOLDER/build` folder and open the Visual Studio solution.
7. Switch to `Release` mode, right click on the `ALL_BUILD` project and choose &quot;Build&quot;.
8. When the build has finished, right click on the `INSTALL` project and choose &quot;Build&quot;.
9. Close Visual Studio.

Navigate to `LAPACK_FOLDER/install`: you will now have an `include` folder and a `lib` folder containing the static libraries that were just built. Copy the binaries to the corresponding <em>libs</em> subfolder of our project.

<strong>Hint:</strong> CMake does not support the generation of project files containing both x86 and x64 configurations. When configuring the project (step 2), you can choose between &quot;Visual Studio 15 2017&quot; and &quot;Visual Studio 15 2017 Win64&quot;. If you want to have both x86 and x64 builds, you'll have to configure twice and select different build directories (for example <em>build32</em> and <em>build64</em>).

## Using a custom BLAS and LAPACK setup

Instead of compiling the C version of BLAS and LAPACK, you can also obtain optimized versions like Intel's [MKL](https://en.wikipedia.org/wiki/Math_Kernel_Library), the open source [OpenBLAS](https://en.wikipedia.org/wiki/OpenBLAS) or precompiled versions of the original FORTRAN code on http://icl.cs.utk.edu/lapack-for-windows/. 

If you choose to use a custom setup, for each of the shared library projects `libcholmod`, `libumfpack`, `libspqr` and `libklu` do:

* Open the project properties
* Go to **VC++ Directories** property page and make sure, that **Library Directories** contains the path to the static BLAS/LAPACK libraries.
* Go to **Linker > Input**, add missing library names and remove any libraries that don't exist.

As an example, the next section will describe how to use OpenBLAS:

You can obtain precompiled (but probably outdated) versions of OpenBLAS on [SourceForge](https://sourceforge.net/projects/openblas/files/). The latest win64 binary is [v0.3.7](https://sourceforge.net/projects/openblas/files/v0.3.7/OpenBLAS-0.3.7-x64.zip/download) (last checked August 2020).

<strong>NOTE:</strong> Since OpenBLAS is compiled using [MinGW](https://sourceforge.net/projects/mingw-w64/files/), you will get additional dependencies on the MinGW runtime libraries (e.g. `libgcc_s_seh-1.dll`, `libgfortran-3.dll` and `libquadmath-0.dll`). Download the [x86_64-win32-seh](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/6.4.0/threads-win32/seh/x86_64-6.4.0-release-win32-seh-rt_v5-rev0.7z) package (v6.4.0) and extract the 3 DLLs from the `mingw64/bin` subfolder.

Alternatively, use Conda to get [libopenblas](https://anaconda.org/search?q=platform%3Awin-64+libopenblas) and any dependencies.

To link a shared library project (like `libcholmod`) against OpenBLAS, extract `libopenblas.dll.a` from the ZIP archives <em>lib</em> folder to the corresponding <em>libs</em> folder (either `x86` or `x64`). Then open the project configuration, go to the linker settings and replace the static libraries `libf2c.lib;blas.lib;lapack.lib` with `libopenblas.dll.a`. Make sure to copy the OpenBLAS DLL from the ZIP archives <em>bin</em> folder to your output folder.
