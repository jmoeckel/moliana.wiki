# Usage of `Converter`

A `Converter` instance is used to convert the Html report file `example6` into a `Report` instance.

The name of the `Report` instance is changed to `example7` and an Html report file is generated.

``` Python
import os
import moliana
os.chdir('./example')

conv = moliana.Converter()

rep = conv.html_to_report(os.path.join('reports','example6.html'))
rep.name = 'example7'

conv.report_to_html(rep)
```
