# partial derivatives of multivariate function
## partial derivatives
```python
>>> from sympy import symbols, diff
>>> x, y, z = symbols('x y z', real=True)
>>> f = 4*x*y + x*sin(z) + x**3 + z**8*y
>>> diff(f, x)
4*y + sin(z) + 3*x**2
```

```python
from sympy import symbols, diff
x, y = symbols('x y', real=True)
f = lambda x,y: y*y*y - (x+y)*(x+y) * sqrt(5*x*x + 8*x*y + 4*y*y)

hxx = diff(self._eigenvalue, (x,y), (2,0))
hxy = diff(self._eigenvalue, (x,y), (1,1))
hyy = diff(self._eigenvalue, (x,y), (0,2))
# hxx = diff(self._eigenvalue, (0.5,0.5), (2,0))
# hxy = diff(self._eigenvalue, (0.5,0.5), (1,1))
# hyy = diff(self._eigenvalue, (0.5,0.5), (0,2))
```