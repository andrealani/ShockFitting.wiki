If you have not already created the shock data file, you can generate it by using a `Tecplot` file.

***REMARK***: up-to-date the shock data file creation is implemented only for the *Circular Cylinder* instance.

You can follow these few steps:

1. Extract a polyline on `Tecplot` following the shock outline

  1.1. Open a *.plt* file using `Tecplot`

  1.2. Erase the variables that do not correspond to the degrees of freedom (`Data/Delete/Variable`)

  1.3. Extract a polyline that outlines the shock in a file *.dat* (`Data/Extract/Points From Polyline`)

       ![alt text](https://github.com/ShockFitting/trunk/pics/ShockPolyline.png "shock polyline")

2. Add the following lines to the *input.case* file in order to specify to the `Shock Fitting` that there isn't the *sh00.dat* file and it must be generated during the `Shock Fitting` execution:



