```python
        n_qubits = 2
        qubit_transformation = jordan_wigner

        fermionic_hamiltonian = FermionOperator('0^ 0', 1.0) + FermionOperator('1^ 1', 1.0)
        fermionic_hamiltonian += FermionOperator('1^ 0', 0.5) + FermionOperator('0^ 1', 0.5)
        
        qubit_hamiltonian = qubit_transformation(fermionic_hamiltonian)
        ground_state = QuantumState(n_qubits) # |00>
        gs_vec = ground_state.get_vector() # numpy.darray
        p = 0
        q = 1
        excite_op = FermionOperator("{:}^ {:}^".format(p, q), 1.0) # |11>
        qubit_excite_op = qubit_transformation(excite_op)
        # Map an operator to a sparse matrix.
        # If the input is not a QubitOperator, the Jordan-Wigner Transform is used.
        excite_op_matrix = get_sparse_operator(qubit_excite_op, n_qubits=n_qubits)
        excited_state_vec = excite_op_matrix.dot(gs_vec)
        qubit_hamiltonian_matrix = get_sparse_operator(qubit_hamiltonian, n_qubits=n_qubits)
        print(qubit_hamiltonian_matrix)
        # diagonal state
        # openfermion.utils.expectation(operator, state)

        # off-diagonal
        psi1 = qubit_hamiltonian_matrix.dot(excited_state_vec)
        psi2 = excited_state_vec
        elem = inner_product(psi1, psi2)
        print('elem={}'.format(elem)) # exp: 2

        elem = inner_product(psi1, gs_vec)
        print('elem={}'.format(elem)) # exp: 0

        # get_linear_qubit_operator_diagonal(qubit_operator, n_qubits=None)
        # openfermion.utils.expectation_computational_basis_state(operator, computational_basis_state)

        # openfermion.utils.LinearQubitOperator(qubit_operator, n_qubits=None)
        # openfermion.utils.Davidson(linear_operator, linear_operator_diagonal, options=None)

        # openfermion.transforms.get_sparse_operator(operator, n_qubits=None, trunc=None, hbar=1.0)
        # Map an operator to a sparse matrix.

        # If the input is not a QubitOperator, the Jordan-Wigner Transform is used.

```