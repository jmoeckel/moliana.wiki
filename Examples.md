This section contains small examples, which should give a first but sufficient impression on how to use Moliana.

* [Example1](https://github.com/jmoeckel/moliana/wiki/General-Usage-of-Moliana) - General usage of Moliana
* [Example2](https://github.com/jmoeckel/moliana/wiki/Usage-of-modelica_lib_depth) - Setting the level, up to which the report should be broken down
* [Example3](https://github.com/jmoeckel/moliana/wiki/Usage-of-modelica_lib_firstlevel) - Setting the first level that should be checked
* [Example4](https://github.com/jmoeckel/moliana/wiki/Changing-colors-in-a-Report-instance) - Changing the report colors while using the same report instance
* [Example5](https://github.com/jmoeckel/moliana/wiki/Adding-information-to-report-disp) - Adding some displayed information to an already existing report
* [Example6](https://github.com/jmoeckel/moliana/wiki/Usage-of-report-compare_to) - Comparing two reports to each other
* [Example7](https://github.com/jmoeckel/moliana/wiki/Usage-of-Converter) - Using Converter to convert an Html report into a `Report` instance

Each example is applied to a small Modelica library named `test_library`, which can be found at [examples/test_library](https://github.com/jmoeckel/moliana/tree/master/examples/test_library). Each model is very, very simple as their only purpose is to generate some different cases to show results of Moliana. The structure of the library (displayed in Dymola) can be seen in the below picture. Note, that the package/model names are generic in order to ease the process of validation of the results. Note furthermore, that `L1Pck5` is just is a copy of `L1Pck1` where the content is stored in one file.  

![structure_test_library](https://github.com/jmoeckel/moliana/wiki/img/structure_test_library.jpg)  
All examples can be found as runnable Python modules in [examples/examples.py](https://github.com/jmoeckel/moliana/blob/master/examples/examples.py)
