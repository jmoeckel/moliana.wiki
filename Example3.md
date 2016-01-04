# Usage of `modelica_lib_firstlevel`

Moliana.DymolaMode is applied to the Modelica library `test_library`.

`modelica_lib_firstlevel` is set to `L1Pck1`, i.e. the top level in the library, which is considered by Dymolas `checkModel()` is `L1Pck1` and no longer the library itself.  

`modelica_lib_depth` is set to `3`. Because of the usage of `modelica_lib_firstlevel`, in contrast to [Example2](https://github.com/jmoeckel/moliana/wiki/Example2) Dymolas `checkModel()` is now applied to each package/model in `test_library.L1Pck1` up to the third level, where the package `L1Pck1` itself would be level `0`.  

An Html report is generated with the name `example3` in folder `reports`.

``` Python
import os
import moliana
os.chdir('./example')

pDym = os.path.join('C:\Program Files (x86)\Dymola 2016\\bin64','Dymola.exe')
pLib = 'test_library'

options = {'report_name' : 'example3',
           'report_path' : 'reports',
           'modelica_lib_depth' : 3,
           'modelica_lib_firstlevel' : 'L1Pck1'}

dm = moliana.DymolaMode(pLib, pDym, **options)
dm.execute_check('html')
```

The corresponding report looks like this:  
![report_example3](https://github.com/jmoeckel/moliana/wiki/img/report_example3.jpg)
