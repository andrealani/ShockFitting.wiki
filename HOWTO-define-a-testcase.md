In order to set up a testcase with `SF`, you need the mesh data files containing the informations about the grid points and the mesh connectivity, the shock data file including the informations about the discontinuities inside of the domain and the configuration file.

During its execution, `SF` calls the `COOLFluiD` platform. In order to allow that, you need to collect the `COOLFluiD` files, too.

[Mesh data files] (https://github.com/andrealani/ShockFitting/wiki/Mesh-data-files)
---------------------------------


[Shock data file](https://github.com/andrealani/ShockFitting/wiki/Shock-data-file)
-----------------------------------
The *shock* data file named as *sh00.dat* contains informations on the discontinuities appearing inside the domain. The file format is the following:

`<nb of discontinuities>`

then, for each discontinuity:

`<nb of points>` `<type of discontinuity ("S" or "D")>`

`<x>` `<y>` `<downstream state (<nb of eqs> entries)>` `<upstream state (<nb of eqs> entries)>`

`... (<nb of points> entry lines)`

at the end of the file the special points are listed. Special points representing the crossing points between two or more discontinuities or between a discontinuity and a domain boundary.

`<nb of special points>`

then, for each special point:

`<type special point>`

`<nb of shock it belongs to>` `<edge of the shock>`

Up-to-date the following special points are implemented inside the code:

`OPX (OPY)` : outlet point floating along x (or y) direction

`WPNRX (WPNRY)` : wall point without reflection floating along x (or y) direction

`IPX (IPY)` : inlet point floating along x (or y) direction

`RRX` : regular reflection along x

`TP` : triple point

`QP` : quadruple point

`EP` : end-point in supersonic zone

`C` : connection between two shocks

[Configuration file](https://github.com/andrealani/ShockFitting/wiki/Configuration-file)
-----------------------------------------
