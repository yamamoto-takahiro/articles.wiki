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

# Shared Object file

The shared object (`.so`) file, a compiled library file is created after the compilation.

There are two Linux C/C++ library types that can be created. Those are Static libraries (`.a`) and Dynamically linked shard object libraries (`.so`)

* Dynamically linked at run time but statically aware. The libraries must be available during compile/link phase. The shared objects are not included into the executable component but are tied to the execution.

* Dynamically loaded/unloaded and linked during execution (i.e. browser plug-in) using the dynamic linking loader system functions.

Normally package files will place ".so" files in `/lib` or `/usr/lib` when installing.

```shell
$ cd qulacs/bin
$ ls
qulacs.cpython-37m-darwin.so
```