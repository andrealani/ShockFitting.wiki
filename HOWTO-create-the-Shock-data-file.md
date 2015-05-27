If you don't have the [shock data file] (https://github.com/andrealani/ShockFitting/wiki/Shock-data-file), you can generate it by using a `Tecplot` file.

***REMARK***: up-to-date the shock data file creation is implemented only for the *Circular Cylinder* instance.

You can follow these few steps:

1. Extract a polyline on `Tecplot` following the shock outline

  1.1. Open a *.plt* file using `Tecplot`

  1.2. Erase the variables that do not correspond to the degrees of freedom (`Data/Delete/Variable`)

  1.3. Extract a polyline that outlines the shock in a file *.dat* (`Data/Extract/Points From Polyline`)

![alt text](https://github.com/andrealani/ShockFitting/blob/master/pics/ShockPolyline.png "Logo Title Text 1")

2. Add the `ShockFileConverter` library to the Converter libraries inside the input.case file in order to specify to the Shock fitting that there isn't the shock data files and it must be generated during the execution. Moreover you must include the following lines:

  ```
  .StandardShockFitting.ShockFileConverter.InputFile = FILEPATH/file.dat
  ```

  specifies the name of the file storing the shock polyline


  ```  
  .StandardShockFitting.ShockFileConverter.nbDof = 6
  ```

  specifies the number of degrees of freedom

  ```
  .StandardShockFitting.ShockFileConverter.nbShocks = 1
  ```

  defines the number of discontinuities inside the domain

  ```
  .StandardShockFitting.ShockFileConverter.nbSpecPoints = 2
  .StandardShockFitting.ShockFileConverter.TypeSpecPoints = OPY
  ```
  specifies the number of special points and their type
  ```
  .StandardShockFitting.ShockFileConverter.From = Prim
  .StandardShockFitting.ShockFileConverter.To = Param
  .StandardShockFitting.ShockFileConverter.GasModel = TCneq
  .StandardShockFitting.ShockFileConverter.AdditionalInfo = Dimensional
  ```

  define the strings assembling the name of the VariableTrasformerSF object asked to make the variables transformation from the `COOLFluiD`format `Shock Fitting` format.

  Up-to-date the `From` and the `To` options have `Prim` (Primitive form) and `Param` (Roe parameter vector form) as possible values.

  The `GasModel` can be `Pg` (Perfect Gas) or `Cneq` (Chemical non-equilibrium) or `TCneq` (Thermo-chemical non-equilibrium).

  The `AdditionalInfo` specifies the `COOLFluiD` variables format (`Dimensional` or `Adimensional`).