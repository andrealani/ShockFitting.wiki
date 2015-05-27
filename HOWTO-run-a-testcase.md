Before running the `Shock Fitting` be sure that you have collected all the files required to execute the solver:

* [Mesh data files] (https://github.com/andrealani/ShockFitting/wiki/Mesh-data-files):
  * na00.1.node
  * na00.1.poly
  * na00.1.ele
  * na00.1.edge
  * na00.1.neigh

  ***
* [Shock data file] (https://github.com/andrealani/ShockFitting/wiki/Shock-data-file):
  * sh00.dat
  
  ***
* [Configuration file] (https://github.com/andrealani/ShockFitting/wiki/Configuration-file):
  * input.case

  ***
4. [COOLFluiD files] (https://github.com/andrealani/COOLFluiD/wiki/HOWTO-define-a-testcase):
  * CFcase file
  * Interactive file (optional)
  * CFmesh file

***
Once all the required files are collected, enter in: 

`cd build/src/TestStandardSF`

compile the test through the command:

`make -jNPROC`

where `NPROC` is the number of the processors you want to use

run the created executable file with:

`./TestStandardSF`

***REMARK***: all the files needed to run the simulation must be located in the executing directory (`build/src/TestStandardSF`).

In order to see which tests have been set up, look inside the folder:

`src/TestStandardSF`

In order to run a chosen test folder, look at the `src/TestStandardSF/testStandardSF.cxx`
file.
