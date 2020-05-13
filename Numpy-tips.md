## Linear algebra
### Dot product of two arrays
```python
# product of complex numbers
np.dot([2j, 3j], [2j, 3j])

# product of two arrays
a = [[1, 0], [0, 1]]
b = [[4, 1], [2, 2]]
val = np.dot(a, b)
```

`numpy.transpose`
https://numpy.org/doc/1.18/reference/generated/numpy.transpose.html

`numpy.linalg.pinv` <br>
Computing SVD and pseudoinverse <br>
https://www.johndcook.com/blog/2018/05/05/svd/

### Boolean Indexing. Boolean Maskes

### Condition of element
`numpy.where` 
https://docs.scipy.org/doc/numpy/reference/generated/numpy.where.html

### Construct an array by repeating A 
`numpy.tile`
https://www.geeksforgeeks.org/numpy-tile-python/

### Universal Functions (`UFuncs`)
https://jakevdp.github.io/PythonDataScienceHandbook/02.03-computation-on-arrays-ufuncs.html

### Reshaping/resizing array
* `numpy.resize` (if new array is larger, filled with repeated copies)
* `numpy.ndarray.resize` (if new array is larger, filled with zeros)
```
If the new array is larger than the original array, 
then the new array is filled with repeated copies of a. 
Note that this behavior is different from a.resize(new_shape) 
which fills with zeros instead of repeated copies of a.
```
Refs:
* https://docs.scipy.org/doc/numpy/reference/generated/numpy.resize.html
* https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.resize.html#numpy.ndarray.resize

```python
a = np.array([0.1, 0.2, 0.3])
np.resize((5,))
>>> [0.1, 0.2, 0.3, 0.1, 0.2]
a.resize((5,))
a
>>> [0.1, 0.2, 0.3, 0.0, 0.0]
```

## Diagonal matrix
```python
a = np.zeros((4, 4), complex)
np.fill_diagonal(a, [-1.27785301, -1.27785301, -0.4482997, -0.4482997])
a
>>> 
[[-1.27785301+0.j  0.        +0.j  0.        +0.j  0.        +0.j]
 [ 0.        +0.j -1.27785301+0.j  0.        +0.j  0.        +0.j]
 [ 0.        +0.j  0.        +0.j -0.4482997 +0.j  0.        +0.j]
 [ 0.        +0.j  0.        +0.j  0.        +0.j -0.4482997 +0.j]]
```
https://docs.scipy.org/doc/numpy/reference/generated/numpy.fill_diagonal.html

# Vectorization
```python
y = myfunc(x) # scalar input
vfunc = np.vectorize(myfunc, otypes=[float], signature='()->()')
y_vec = vfunc(x_vec) # numpy.ndarray
```
* output type `otype` is determined by evaluating the first element of the input, unless it is specified
* `signature` argument allows for vectorizing functions that act on non-scalar arrays of fixed length

https://docs.scipy.org/doc/numpy/reference/generated/numpy.vectorize.html

### See also: 
Speeding up your code (2): vectorizing the loops with Numpy <br>
https://hackernoon.com/speeding-up-your-code-2-vectorizing-the-loops-with-numpy-e380e939bed3

“Vectorized” Operations: Optimized Computations on NumPy Arrays <br>
https://www.pythonlikeyoumeanit.com/Module3_IntroducingNumpy/VectorizedOperations.html

2.2. Advanced NumPy <br>
https://scipy-lectures.org/advanced/advanced_numpy/index.html