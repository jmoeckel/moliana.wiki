Two Report instances are initialized and filled with data from already existing Html files:
One is the Html file, which is the output of [Example2](https://github.com/jmoeckel/moliana/wiki/Usage-of-modelica_lib_depth), the second is a manually altered and compact version of this file, which has the name `example6` ('compact' means, that only the overall check result is displayed. See `Report.mode` for more information).

The report based on `example6` is compared to the other one using the `compare_to` function. An Html report is generated with the name `example6_compare` in folder `reports`.

``` Python
import os
import moliana
os.chdir('./example')

rep1 = moliana.Report()
rep1.name = 'example6'
rep1.path = 'reports'
rep1.read_html()

rep2 = moliana.Report()
rep2.name = 'example2'
rep2.path = 'reports'
rep2.read_html()

rep1.compare_to(rep2)
```

The corresponding reports looks like this, where in the third report (the one which is the result of the comparison) only the differences between the first two reports are highlighted:  
![report_example2](https://github.com/jmoeckel/moliana/wiki/img/report_example2.jpg)  
![report_example6](https://github.com/jmoeckel/moliana/wiki/img/report_example6.jpg)![report_example6_compare](https://github.com/jmoeckel/moliana/wiki/img/report_example6_compare.jpg)
