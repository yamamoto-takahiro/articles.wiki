# The Zen of Python
https://www.python.org/dev/peps/pep-0020/

# Style
Google Python Style Guide <br>
http://google.github.io/styleguide/pyguide.html

# Project template
Cookiecutter: Better Project Templates
https://cookiecutter.readthedocs.io/en/latest/

# Build
```shell
$ python setup.py bdist_egg
$ python setup.py install
```

# Packages and setuptools
```shell
pipenv install --dev
```

To locally install your project in “editable” or “develop” mode:
```shell
$ python -m pip install -e '.[develop]'
```
here `pip install -e` allows your project to be both installed and editable in project form.

Building and Distributing Packages with Setuptools <br>
https://setuptools.readthedocs.io/en/latest/setuptools.html#configuring-setup-using-setup-cfg-files

Pipenv: A Guide to the New Python Packaging Tool <br>
https://realpython.com/pipenv-guide/

Pipenv: Python Dev Workflow for Humans <br>
https://pipenv.kennethreitz.org/en/latest/

# Module
```
package_name = __import__('module-name')
from package_name import * 
```

`importlib.reload(module)`
```
Reload a previously imported module. The argument must be a module object, 
so it must have been successfully imported before. 
This is useful if you have edited the module source file 
using an external editor and want to try out the new version 
without leaving the Python interpreter. The return value is the module object 
(which can be different if re-importing causes a different object 
to be placed in sys.modules).
```
https://cpython-test-docs.readthedocs.io/en/latest/library/importlib.html#importlib.reload

## Why import star in Python is a bad idea
Using import `*` in python programs is considered a bad habit because this way you are polluting your namespace, the import 8 statement imports all the functions and classes into your own namespace, which may clash with the functions you define or functions of other libraries that you import. Also it becomes very difficult at some times to say from which library does a particular function came from. The risk of overriding the variables/functions etc always persist with the import `*` practice.

Below are some points about why import `*` should not be used:
* Code Readability
* It is always remains a mystery what is imported and cannot be found easily from which module a certain thing was imported that result in low code readability.
* Polluting the namespace, import * imports all the functions and classes in your own namespace that may clash with the function and classes you define or function and classes of other libraries that you may import.
* Concrete possibility of hiding bugs
* Tools like pyflakes can’t be used to statically detect errors in the source code.

Ref: <br>
https://www.geeksforgeeks.org/why-import-star-in-python-is-a-bad-idea/

## Lazy-importing
Note that putting an import in a function can speed up the initial loading of the module, especially if the imported module might not be required. This is generally a case of a "lazy" optimization -- avoiding work (importing a module, which can be very expensive) until you are sure it is required.

This is only a significant saving in cases where the module wouldn't have been imported at all (from any module) -- if the module is already loaded (as will be the case for many standard modules, like string or re), avoiding an import doesn't save you anything. To see what modules are loaded in the system look in sys.modules.

A good way to do lazy imports is:
```python
email = None

def parse_email():
    global email
    if email is None:
        import email
    ...
```
This way the email module will only be imported once, on the first invocation of `parse_email()`. <br>
https://wiki.python.org/moin/PythonSpeed/PerformanceTips#head-c849d5d5d94bc3eacbff9d5746af4083443cf2ca

### Use of `importlib`
https://docs.python.org/3/library/importlib.html#importing-programmatically

```python
from bzrlib.lazy_import import lazy_import
lazy_import(globals(), '''
from bzrlib import (
    foo,
    bar,
    baz,
    )
import bzrlib.branch
import bzrlib.transport
''')
```
Then 'foo, bar, baz' and 'bzrlib' will exist as lazy-loaded objects which will be replaced with a real object on first use.

In general, it is best to only load modules in this way. This is because other objects (functions/classes/variables) are frequently used without accessing a member, which means we cannot tell they have been used. <br>
https://people.canonical.com/~mwh/bzrlibapi/bzrlib.lazy_import.html

# OOP
## hashable and immutable
An object is hashable if it 
* has a hash value which never changes during its lifetime (it needs a `__hash__()` method) 
* can be compared to other objects (it needs an `__eq__()` method). 

Hashable objects which compare equal must have the same hash value.

Hashability makes an object usable as a dictionary key and a set member, because these data structures use the hash value internally.

Most of Python’s immutable built-in objects are hashable; mutable containers (such as lists or dictionaries) are not; immutable containers (such as tuples and frozensets) are only hashable if their elements are hashable. 
Objects which are instances of user-defined classes are hashable by default. They all compare unequal (except with themselves), and their hash value is derived from their `id()`.

Ref: <br>
https://docs.python.org/3/glossary.html#term-hashable

Called by built-in function `hash()` and for operations on members of hashed collections including `set`, `frozenset`, and `dict. __hash__()` should return an integer. 
The only required property is that objects which compare equal have the same hash value; it is advised to mix together the hash values of the components of the object that also play a part in comparison of objects by packing them into a tuple and hashing the tuple. 

If a class does not define an `__eq__()` method it should not define a `__hash__()` operation either; if it defines `__eq__()` but not `__hash__()`, its instances will not be usable as items in hashable collections. 

Ref: <br>
https://docs.python.org/3/reference/datamodel.html#object.__hash__

## Super function
```python
class MyParentClass():
def __init__(self, x, y):
pass

class SubClass(MyParentClass):
def __init__(self, x, y):
super().__init__(x, y)
```
https://docs.python.org/2/library/functions.html#super

See also: <br>
Supercharge Your Classes With Python `super()` <br>
https://realpython.com/python-super/

# Comparison, `==` and `is`
* The `==` operator compares by checking for equality
* The `is` operator, however, compares identities

```python
a = [1, 2, 3]
b = a

a == b # True
a is b # True

c = list(a)
a == c # True
a is c # False
```

# List
```python
a[start:stop]  # items start through stop-1
a[start:]      # items start through the rest of the array
a[:stop]       # items from the beginning through stop-1
a[:]           # a copy of the whole array
a[start:stop:step] # start through not past stop, by step
```

```python
a[-1]    # last item in the array
a[-2:]   # last two items in the array
a[:-2]   # everything except the last two items
a[::-1]    # all items in the array, reversed
a[1::-1]   # the first two items, reversed
a[:-3:-1]  # the last two items, reversed
a[-3::-1]  # everything except the last two items, reversed
```

```python
a[start:stop:step]
# is equivalent to
a[slice(start, stop, step)]
```

# `*args` and `**kwargs`
## `*args`
`*args` is used to send a *non-keyworded* variable length argument list to the function.
```python
# first with *args
>>> args = ("two", 3, 5)
>>> test_args_kwargs(*args)
arg1: two
arg2: 3
arg3: 5
```

## `**kwargs`
`**kwargs` allows you to pass keyworded variable length of arguments to a function. 
You should use `**kwargs` if you want to handle named arguments in a function. 
```python
# now with **kwargs:
>>> kwargs = {"arg3": 3, "arg2": "two", "arg1": 5}
>>> test_args_kwargs(**kwargs)
arg1: 5
arg2: two
arg3: 3
```

### Order of using *args **kwargs and formal args
If you want to use all three of these in functions then the order is
```python
some_func(fargs, *args, **kwargs)
```

Ref: <br>
http://book.pythontips.com/en/latest/args_and_kwargs.html

# Deep copy and shallow copy
```
Deep copy is a process in which the copying process occurs recursively. 
It means first constructing a new collection object and then 
recursively populating it with copies of the child objects found in the original. 
In case of deep copy, a copy of object is copied in other object. 
It means that any changes made to a copy of object do not reflect in the original object. 
In python, this is implemented using `deepcopy()`.

A shallow copy means constructing a new collection object and then populating it 
with references to the child objects found in the original. 
The copying process does not recurse and therefore won’t create copies of the child objects themselves. 
In case of shallow copy, a reference of object is copied in other object. 
It means that any changes made to a copy of object do reflect in the original object. 
In python, this is implemented using `copy()` .
```
https://www.geeksforgeeks.org/copy-python-deep-copy-shallow-copy/

# `reduce`
The argument function is applied cumulatively to arguments in the list from left to right. The result of the function in the first call becomes the first argument and the third item in list becomes second. This is repeated until the list is exhausted.

https://www.tutorialsteacher.com/python/python-reduce-function

# `with`
```python
class controlled_execution:
    def __enter__(self):
        set things up
        return thing
    def __exit__(self, type, value, traceback):
        tear things down

with controlled_execution() as thing:
     some code
```
Now, when the `with` statement is executed, Python evaluates the expression, calls the `__enter__` method on the resulting value (which is called a “context guard”), and assigns whatever `__enter__` returns to the variable given by as. Python will then execute the code body, and no matter what happens in that code, call the guard object’s `__exit__` method.

As an extra bonus, the `__exit__` method can look at the exception, if any, and suppress it or act on it as necessary. To suppress the exception, just return a true value. For example, the following `__exit__` method swallows any `TypeError`, but lets all other exceptions through:

```python
def __exit__(self, type, value, traceback):
    return isinstance(value, TypeError)
```

http://effbot.org/zone/python-with-statement.htm

# Typing
https://docs.python.org/3/library/typing.html

# Numpy module
## `numpy.reshape(a, newshape, order='C')`
```python
>>> a = np.arange(6).reshape((3, 2))
>>> a
array([[0, 1],
       [2, 3],
       [4, 5]])
```
https://docs.scipy.org/doc/numpy/reference/generated/numpy.reshape.html

## `numpy.kron(a, b)`
Kronecker product of two arrays.
```python
>>> np.kron([1,10,100], [5,6,7])
array([  5,   6,   7,  50,  60,  70, 500, 600, 700])
```
https://docs.scipy.org/doc/numpy/reference/generated/numpy.kron.html

## `numpy.eye(N, M=None, k=0, dtype=<class 'float'>, order='C')[source]`
Return a 2-D array with ones on the diagonal and zeros elsewhere.
```python
>>> np.eye(2, dtype=int)
array([[1, 0],
       [0, 1]])
```
https://docs.scipy.org/doc/numpy/reference/generated/numpy.eye.html

# `iterpools` module
* https://docs.python.org/2/library/itertools.html
* https://cran.r-project.org/web/packages/itertools/itertools.pdf

`iterpools.enumerate`

## `itertools.combinations(iterable, r) `
This tool returns the  length subsequences of elements from the input iterable.
Combinations are emitted in lexicographic sorted order. So, if the input iterable is sorted, the combination tuples will be produced in sorted order.

```python
print list(combinations('12345',2))
[('1', '2'), ('1', '3'), ('1', '4'), ('1', '5'), ('2', '3'), ('2', '4'), ('2', '5'), 
('3', '4'), ('3', '5'), ('4', '5')]
>>> 
```

## itertools.compress(data, selectors)
```python
# (d[0] if s[0]), (d[1] if s[1]), …
compress('ABCDEF', [1,0,1,0,1,1]) 
A C E F
>>> 
```

## itertools.groupby(iterable[, keyfunc])
For grouping objects in an iterable a snap. 
It takes an iterable inputs and a key to group by, and returns an object containing iterators over the elements of inputs grouped by the key.
When working with groupby(), you need to sort your data on the same key that you would like to group by. Otherwise, you may get unexpected results, as `groupby()` traverses the data, it aggregates elements until an element with a different key is encountered, at which point it starts a new group.

```python
>>> data = [{'name': 'Alan', 'age': 34},
...         {'name': 'Catherine', 'age': 34},
...         {'name': 'Betsy', 'age': 29},
...         {'name': 'David', 'age': 33}]
...
>>> grouped_data = it.groupby(data, key=lambda x: x['age'])
>>> for key, grp in grouped_data:
...     print('{}: {}'.format(key, list(grp)))
...
34: [{'name': 'Alan', 'age': 34}, {'name': 'Betsy', 'age': 34}]
29: [{'name': 'Catherine', 'age': 29}]
33: [{'name': 'David', 'age': 33}]
```
The object returned by groupby() is sort of like a dictionary in the sense that the iterators returned are associated with a key. 
However, unlike a dictionary, it won’t allow you to access its values by key name.
`groupby()` returns an iterator over tuples whose first components are keys and second components are iterators over the grouped data:
```python
>>> grouped_data = it.groupby([1, 1, 2, 2, 2, 3])
>>> list(grouped_data)
[(1, <itertools._grouper object at 0x7ff3056130b8>),
 (2, <itertools._grouper object at 0x7ff3056130f0>),
 (3, <itertools._grouper object at 0x7ff305613128>)]
```
Ref: <br>
https://realpython.com/python-itertools/  <br>
https://docs.python.org/2/library/itertools.html#itertools.groupby

## itertools.ifilter(pred, seq)
elements of seq where pred(elem) is true
```python
ifilter(lambda x: x%2, range(10)) 
1 3 5 7 9
>>> 
```

## itertools.imap(func, p, q, …)
```python
# func(p0, q0), func(p1, q1), …
imap(pow, (2,3,10), (5,2,3)) 
32 9 1000
>>> 
```

## itertools.izip(p, q, …)
```python
# (p[0], q[0]), (p[1], q[1]), …
izip('ABCD', 'xy') 
Ax By
>>> 
```

## product(p, q, … [repeat=1])
cartesian product, equivalent to a nested for-loop
```python
product('ABCD', repeat=2)
AA AB AC AD BA BB BC BD CA CB CC CD DA DB DC DD
>>> 
```

## permutations(p[, r])
r-length tuples, all possible orderings, no repeated elements
```python
permutations('ABCD', 2)
AB AC AD BA BC BD CA CB CD DA DB DC
>>> 
```

## combinations(p, r)
r-length tuples, in sorted order, no repeated elements
```python
combinations('ABCD', 2)
AB AC AD BC BD CD
>>> 
```

## `filter(function, iterable)`
```python
my_list = [12, 65, 54, 39, 102, 339, 221, 50, 70, ] 
  
# use anonymous function to filter and comparing if divisible or not 
result = list(filter(lambda x: (x % 13 == 0), my_list))  

```
Ref: <br>
https://www.geeksforgeeks.org/lambda-filter-python-examples/

## `sorted()`
```python
>>> from operator import itemgetter, attrgetter
>>> student_tuples = [
...     ('john', 'A', 15),
...     ('jane', 'B', 12),
...     ('dave', 'B', 10),
... ]
>>> sorted(student_tuples, key=itemgetter(2))
[('dave', 'B', 10), ('jane', 'B', 12), ('john', 'A', 15)]
# In a reverse parameter with a boolean value
>>> sorted(student_tuples, key=itemgetter(2), reverse=True)
[('john', 'A', 15), ('jane', 'B', 12), ('dave', 'B', 10)]

```
https://docs.python.org/3/howto/sorting.html#operator-module-functions

## List count
`List.count(elem)`
```python
# vowels list
vowels = ['a', 'e', 'i', 'o', 'i', 'u']

# count element 'i'
count = vowels.count('i')
```
Ref: <br>
https://www.programiz.com/python-programming/methods/list/count

## `operator`
### `operator.itemgetter`
Return a callable object that fetches item from its operand. 
If multiple items are specified, returns a tuple of lookup values.
```python
>>> itemgetter(1)('ABCDEFG')
'B'
>>> itemgetter(1,3,5)('ABCDEFG')
('B', 'D', 'F')
```
https://docs.python.org/3/library/operator.html#operator.itemgetter

## Set
https://realpython.com/python-sets/

## Convert set into a list
```python
# using list()
s = list(my_set) 

# using sorted()
s = sorted(my_set) 

# using [*set, ]
s = [*my_set, ]
```
https://www.geeksforgeeks.org/python-convert-set-into-a-list/

## Regular Expressions
https://www.python-course.eu/python3_re.php

## Dictionary
```python
obj = dict() 
obj[key] = value
obj.add(key, value)
```

## Bitwise Operators
```python
# int(string, base)
int(0101, 2) # 5
```

```python
a = 8 ## 0b1000
b = 5 ## 0b0101
# & Binary AND
(a & b) # 0b0000

# | Binary OR
(a | b) # 0b1101

# ^ Binary XOR
(a ^ b) # 0b1101
```

## @property
In Python, property() is a built-in function that creates and returns a property object. The signature of this function is
```python
property(fget=None, fset=None, fdel=None, doc=None)
```
A property object has three methods, getter(), setter(), and deleter() to specify fget, fset and fdel at a later point.

`property` is to deal with the problem of non-backward-compatiblity.

Ref: <br>
https://www.programiz.com/python-programming/property

# Unit test
12 Unit Testing Tips for Software Engineers <br>
https://readwrite.com/2008/08/13/12_unit_testing_tips_for_software_engineers/

13 Tips for Writing Useful Unit Tests <br>
https://medium.com/better-programming/13-tips-for-writing-useful-unit-tests-ca20706b5368

## `unittest`
```python
import unittest

class TestMyClass(unittest.TestCase):
    def test_method(self):
        ...
        self.assertEqual(obj1, obj2)
        self.assertAlmostEqual(obj1, obj2, places=6)
        self.assertListEqual(obj1, obj2)

if __name__ == '__main__':
    unittest.main()
```

A testcase is created by subclassing unittest.TestCase. 
The three individual tests are defined with methods whose names start with the letters `test`. 
This naming convention informs the test runner about which methods represent tests.

`assertAlmostEqual` has an additional parameter place which takes the number of decimal places up to which the number will be rounded of too. 
By default `places=7` which makes the above two floats not equal.

For more precise calculations 4th parameter `delta` can also be added which ensures difference between first and second must be less or equal to `delta`. Default value for `delta` is 0.

The final block shows a simple way to run the tests. `unittest.main()` provides a command-line interface to the test script. 

```shell
python -m unittest -v test_module
```
Passing the `-v` option to your test script will instruct `unittest.main()` to enable a higher level of verbosity.

For executing all unit tests in a directory recursively 
```shell
python -m unittest discover .
```

```python
import unittest

class TestMyClass(unittest.TestCase):
    def setUp(self):
        ...

    def test_method(self):
        ...

    @unittest.skip("demonstrating skipping")
    def test_skiped(self):
        ...
```

Ref: <br>
https://docs.python.org/3/library/unittest.html

## `pytest`
```python
# content of test_sample.py
def func(x):
    return x + 1


def test_answer():
    assert func(3) == 5
```

### Checking exception
```python
# content of test_sysexit.py
import pytest


def f():
    raise SystemExit(1)


def test_mytest():
    with pytest.raises(SystemExit):
        f()
```

```shell
$ pytest -q test_sysexit.py
```

The writing and reporting of assertions in tests <br>
https://docs.pytest.org/en/latest/assert.html#assertraises

## Enum
https://docs.python.org/3/library/enum.html#creating-an-enum

## Logging
Logging facility for Python <br>
https://docs.python.org/3/library/logging.html

## Pipenv

```shell
pipenv install numpy
```

Pipfile:
```
[packages]
numpy = "*"
```

NumPy is also appended in `Pipfile.lock`.

```shell
pipenv install --dev autopep8 flake8
```

```
Pipfile
[dev-packages]
autopep8 = "*"
flake8 = "*"
```

```shell
pipenv install -r ./requirements.txt
```

```shell
pipenv install # set up env from Pipfile
pipenv install --dev
```

```shell
pipenv sync # set up env from Pipfile.lock
pipenv sync --dev
```

### `Pipfile`
* Pipfile intends to replace `requirements.txt`, the syntax for which is `TOML`
* Pipenv is even the official package management tool recommended by Python itself
* `[dev-packages]` for development-only packages
* `[packages]` for minimally required packages
* `[requires]` for other requirements like a specific version of Python

```
[[source]]
url = "https://pypi.python.org/simple"
verify_ssl = true
name = "pypi"

[dev-packages]
pytest = "*"

[packages]
flask = "==0.12.1"
numpy = "*"
requests = {git = "https://github.com/requests/requests.git", editable = true}

[requires]
python_version = "3.6"
```

### `Pipfile.lock`
* enables deterministic builds by specifying the exact requirements for reproducing an environment. 
* contains exact versions for packages and hashes to support more secure verification, which pip itself now supports as well. 

```json
{
    "_meta": {
        ...
    },
    "default": {
        "flask": {
            "hashes": [
                "sha256:6c3130c8927109a08225993e4e503de4ac4f2678678ae211b33b519c622a7242",
                "sha256:9dce4b6bfbb5b062181d3f7da8f727ff70c1156cbb4024351eafd426deb5fb88"
            ],
            "version": "==0.12.1"
        },
        "requests": {
            "editable": true,
            "git": "https://github.com/requests/requests.git",
            "ref": "4ea09e49f7d518d365e7c6f7ff6ed9ca70d6ec2e"
        },
        ...
    },
    "develop": {
        "pytest": {
            "hashes": [
                "sha256:8970e25181e15ab14ae895599a0a0e0ade7d1f1c4c8ca1072ce16f25526a184d",
                "sha256:9ddcb879c8cc859d2540204b5399011f842e5e8823674bf429f70ada281b3cc6"
            ],
            "version": "==3.4.1"
        },
        ...
    }
}
```

Ref: <br>
Pipenv: A Guide to the New Python Packaging Tool <br>
https://realpython.com/pipenv-guide/

## Python Boilerplate
https://www.python-boilerplate.com/py3+executable

# Others
## Abstract Base Classe
https://docs.python.org/3/library/abc.html

## `__call__` method

## `iter()` method
https://www.w3schools.com/python/ref_func_iter.asp