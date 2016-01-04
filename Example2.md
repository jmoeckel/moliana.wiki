# Usage of `modelica_lib_depth`

Moliana.DymolaMode is applied to the Modelica library `test_library`. `modelica_lib_depth` is set to `3`, i.e. Dymolas `checkModel()` is applied to each package/model in `test_library` up to the third level, where the library itself would be level `0`.  
An Html report is generated with the name `example2` in folder `reports`.

``` Python
import os
import moliana
os.chdir('./example')

pDym = os.path.join('C:\Program Files (x86)\Dymola 2016\\bin64','Dymola.exe')
pLib = 'test_library'

rp_name = 'example2'
rp_path = 'reports'
lod = 3

dm = moliana.DymolaMode(pLib, pDym, report_name = rp_name, report_path = rp_path, modelica_lib_depth = lod)
dm.execute_check('html')
```

The corresponding report looks like this:  
![report_example2](https://github.com/jmoeckel/moliana/wiki/img/report_example2.jpg)
