# Adding disp information to a report
A report instance is initialized and filled with data of an already existing report (in this case `example1.html` of [Example1](https://github.com/jmoeckel/moliana/wiki/Example1)). The `disp` dictionary is extended by a new information.

The changed report is converted to an Html file with the name `example5` in folder `reports`.

``` Python
import os
import moliana
os.chdir('./example')

rep = moliana.Report()
rep.read_html(os.path.join('reports','example1.html'))

rep.name = 'example5'
rep.disp.append({'Key':'This line', 'Val':'is new'})
rep.generate_html()
```

The corresponding report looks like this:  
![report_example5](https://github.com/jmoeckel/moliana/wiki/img/report_example5.jpg)
