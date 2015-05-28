Before running the `Shock Fitting` be sure that you have collected all the files required to execute the solver:

* [Mesh data files] (https://github.com/andrealani/ShockFitting/wiki/Mesh-data-files):
  * na00.1.node
  * na00.1.poly
  * na00.1.ele
  * na00.1.edge
  * na00.1.neigh

***REMARK***: if you are starting from a `COOLFluiD`solution, you do not need them since there are generated during the `Shock Fitting`execution.

  ***
* [Shock data file] (https://github.com/andrealani/ShockFitting/wiki/Shock-data-file):
  * sh00.dat

***REMARK***: if you are starting from a `COOLFluiD`solution, you do not need them since there are generated during the `Shock Fitting`execution.
  
  ***
* [Configuration file] (https://github.com/andrealani/ShockFitting/wiki/Configuration-file):
  * **case** file

***REMARK***: if you are starting from a `COOLFluiD`solution, remember to specify it side the *input.case*.

  ***
4. [COOLFluiD files] (https://github.com/andrealani/COOLFluiD/wiki/HOWTO-define-a-testcase):
  * **CFcase** file
  * Interactive file (optional)
  * **CFmesh** file

***

Before running a testcase from a generic `TESTDIR` folder, you must create a soft link to the `Shock Fitting` executable file:

`cd TESTDIR`

`ln -sf BUILD_PATH/build/src/TestStandardSF/TestStandardSF .`

where `BUILD_PATH` is the path of the `build` directory.

***REMARK***: a soft link must be created also to the `COOLFluiD` executable file, as explained [here] (https://github.com/andrealani/COOLFluiD/wiki/HOWTO-run-a-testcase).

In order to run a testcase named **file.CFcase**, located in `TESTPATH`, you must do:

`./TestStandardSF TESTPATH/file.CFcase`

Note: you do not need to specify the `TESTPATH` if the case file is in the current directory, for example:

`./TestStandardSF file.CFcase`

