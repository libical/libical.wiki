When cross-compiling, executables built for the host architecture cannot be run on the build architecture. CMake doesn't provide something like CC_FOR_BUILD from autotools, and recommended way to handle this case is the export the required binary from the native build for use by the cross-compiled build.

See the "Searching and finding external software" section of 
https://gitlab.kitware.com/cmake/community/-/wikis/doc/cmake/CrossCompiling#using-executables-in-the-build-created-during-the-build

Libical can cross-compile ok if you disable building libical-glib by passing -DICAL_GLIB=False to CMake.

If you want/need libical-glib for your cross-compile then:

* build and install a native build of libical into (for example) /usr/local
* then pass -DIMPORT_ICAL_GLIB_SRC_GENERATOR=/usr/local/lib64/cmake/LibIcal/IcalGlibSrcGenerator.cmake to CMake for the cross-compile build.

Read the [cmake-toolchains](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html) documentation to help you write your own Toolchain file if needed.

Look in the libical/cmake folder for some Toolchain files that may or may not work out-of-the-box.