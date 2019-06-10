```shell
$ python setup.py bdist_egg
$ python setup.py install
```

# Module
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

# OOP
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