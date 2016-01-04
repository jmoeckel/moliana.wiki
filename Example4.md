# Changing Color-Setting in one `Report` instance

Moliana.DymolaMode is applied to the Modelica library `test_library`. An Html report is generated with the name `example41` in folder `reports`.   
After that, the color regarding the keyword `False` is changed. Based on this changed instance, a second Html report is generated with the name `example42` in folder `reports`.

``` Python
import os
import moliana
os.chdir('./example')

pDym = os.path.join('C:\Program Files (x86)\Dymola 2016\\bin64','Dymola.exe')
pLib = 'test_library'

options = {'report_name' : 'example41',
           'report_path' : 'reports'}

#First check
dm = moliana.DymolaMode(pLib, pDym, **options)
dm.execute_check('html')

#Second Check
dm.report_name = 'example42'
dm.report_colors = {'cFalse': 'blue'}
dm.execute_check('html')
```   

The corresponding reports look like this:  
![report_example41](https://github.com/jmoeckel/moliana/wiki/img/report_example41.jpg)  
![report_example42](https://github.com/jmoeckel/moliana/wiki/img/report_example42.jpg)
