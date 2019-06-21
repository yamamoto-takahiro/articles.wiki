# Header
```hpp
#include <pybind11/pybind11.h>
namespace py = pybind11;
```

# `Compile`
```shell
$ c++ -O3 -Wall -shared -std=c++11 -fPIC `python3 -m pybind11 --includes` example.cpp -o example`python3-config --extension-suffix`
```
Ref: <br>
https://pybind11.readthedocs.io/en/stable/basics.html