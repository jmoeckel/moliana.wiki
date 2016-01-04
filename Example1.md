# General Usage of Moliana
Moliana.DymolaMode is applied to the Modelica library `test_library`. An Html report is generated with the name `example1` in folder `reports`.

``` Python
import os
import moliana
os.chdir('./example')

pDym = os.path.join('C:\Program Files (x86)\Dymola 2016\\bin64','Dymola.exe')
pLib = os.path.join('test_library')

dm = moliana.DymolaMode(pLib, pDym, report_name ='example1', report_path = 'reports')
dm.execute_check('html')
```

The corresponding report looks like this:  
![report_example1](https://github.com/jmoeckel/moliana/wiki/img/report_example1.jpg)
