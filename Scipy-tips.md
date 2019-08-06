## Sparse Matrices
### Types os sparse matrices
* `bsr_matrix`: Block Sparse Row matrix
* `coo_matrix`: COOrdinate format matrix
* `csc_matrix`: Compressed Sparse Column matrix
* `csr_matrix`: Compressed Sparse Row matrix
* `dia_matrix`: Sparse matrix with DIAgonal storage
* `dok_matrix`: Dictionary Of Keys based sparse matrix.
* `lil_matrix`: Row-based linked list sparse matrix

### Efficiency
1. efficient for construction: `lil_matrix`, `dok_matrix`, `coo_matrix`
2. efficient for arithmetic operations (e.g. multiplication or inversion): `csc_matrix`(faster/efficient column slicing), `csr_matrix` (faster row slicing.) 

Typically, you may have to use multiple sparse matrix formats to get the job done. SciPy’s sparse module has really nice functions to convert one sparse matrix type to another.

`coo_matrix` has lots of useful functions including function to convert `coo_matrix` to other sparse matrices and also to dense matrix. 

```python
mat_coo = sparse.coo_matrix((data, (row_indices, col_indices)))

# to 2d-array
mat_coo.toarray()

# to convert coo matrix to CSC sparse matrix
mat_coo.tocsc()
```

### Creating Sparse Matrix from a Dense Matrix
```python
# data: numpy.ndarray
data_csr = sparse.csr_matrix(data)
```

### Comparison of data size
```python
# data size of numpy.ndarray
data_size = data.nbytes/(1024**2)

# data size of scipy.sparse
data_csr = sparse.csr_matrix(data)
data_csr_size = data_csr.data.size/(1024**2)
```

Introduction to Sparse Matrices in Python with SciPy <br>
https://cmdlinetips.com/2018/03/sparse-matrices-in-python-with-scipy/

## Set data type
`dtype=np.double` for real number and `dtype=complex` for complex number.

```python
sparse_hamiltonian_matrix = scipy.sparse.coo_matrix((
    values_list_ham, (row_list_ham, column_list_ham)),
    shape=(dim_basis, dim_basis), dtype=np.double).tocsc(copy=False)
```

```
Eigensystem[{{-1.116684387,0,0,0,0},{0,-0.3511901986746755,0,0,0.18128880821149604},{0,0,-0.5324790068861716,0,0},{0,0,0,-0.5324790068861716,0},{0,0.18128880821149604,0,0,-0.3511901986746756}]]
```