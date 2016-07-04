Download the SF source code with:

`svn co https://github.com/andrealani/ShockFitting/trunk  ShockFitting`

Before starting the configuration and compilation of SF you must install in your system:

  * `cmake` (version > 2.8)

  * `COOLFluiD` platform, whose installation instructions are available online at:

     https://github.com/andrealani/COOLFluiD/wiki/HOWTO

Once the previous components are installed in your system, to get started, create a directory "build" inside your ShockFitting home, then move into it:

`mkdir build`

`cd build`

You can configure by running the command 

`cmake .. -DMPI_HOME=MPIDIR -DCMAKE_CXX_COMPILER=CXX -DCMAKE_INSTALL_PREFIX=INSTALLDIR -DCF_BUILD_Framework_API=ON -DCMAKE_BUILD_TYPE=DEBUG`

where:
  
`CXX`        : chosen C++ compiler

`MPIDIR`     : directory of existing MPI installation

`INSTALLDIR` : directory where ShockFitting libraries will be installed

***REMARK***: if you are VKI-user be sure of having tape `module load cf2-2014.11/openmpi-optim` before configuring the `ShockFitting` code.

The libraries can now be compiled with:

`make install`

Upon successful completion, you will find all shared libraries and include files (from the Framework only) respectively inside:
  
`INSTALLDIR/lib`

`INSTALLDIR/include/ShockFitting/Framework`

When the compilation is finished, the executable TestStandarSF is created inside:

`BUILD_PATH/build/src/TestStandardSF`

where `BUILD_PATH` is the path of the build directory.