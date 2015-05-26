The *sh00.dat* file contains informations on the discontinuities appearing inside the domain.

***
How to create the shock data file is explained [here] (https://github.com/andrealani/ShockFitting/wiki/HOWTO-create-the-Shock-data-file).
***

The **shock data file format** is the following:

`<nb of discontinuities>`

then, for each discontinuity:

 `<nb of points>` `<type of discontinuity ("S" or "D")>`

   and following, for each point:

   `<x>` `<y>` `<downstream state (<nb of eqs> entries)>` `<upstream state (<nb of eqs> entries)>`

   `...`

At the end of the file the special points are listed. Special points representing the crossing points between two or more discontinuities or between a discontinuity and a domain boundary.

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