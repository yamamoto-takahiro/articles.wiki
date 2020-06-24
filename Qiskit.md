* Aqua
  - Components
    - Optimizers: https://qiskit.org/documentation/apidoc/qiskit.aqua.components.optimizers.html
    - NLopt Algorithms: https://nlopt.readthedocs.io/en/latest/NLopt_Algorithms/#controlled-random-search-crs-with-local-mutation


# QasmSimulator 
* statevector
* stabilizer (also https://qiskit.org/documentation/stubs/qiskit.quantum_info.Clifford.html#qiskit.quantum_info.Clifford)
* extended_stabilizer 
* matrix_product_state

https://qiskit.org/documentation/locale/ja_JP/tutorials/advanced/aer/7_matrix_product_state_method.html

# Chemistry
https://qiskit.org/documentation/apidoc/qiskit_chemistry.html

## Components
### Initial States 
#### HartreeFock
https://qiskit.org/documentation/stubs/qiskit.chemistry.components.initial_states.HartreeFock.html#qiskit.chemistry.components.initial_states.HartreeFock

### Variational Forms 
#### UCCSD
https://qiskit.org/documentation/stubs/qiskit.chemistry.components.variational_forms.UCCSD.html#qiskit.chemistry.components.variational_forms.UCCSD

* method_doubles: conventional ucc, singlet ucc, singlet ucc full, pair ucc
* shallow_circuit_concat: indicate whether to use shallow (cheap) mode for circuit concatenation
* same_spin_doubles

## Chemistry Drivers
https://qiskit.org/documentation/apidoc/qiskit.chemistry.drivers.html#module-qiskit.chemistry.drivers
basis set
methods:
RHF, 
ROHF, 
UHF

## Hamiltonian
https://qiskit.org/documentation/stubs/qiskit.chemistry.core.Hamiltonian.html#qiskit.chemistry.core.Hamiltonian
### z2symmetry_reduction

### transformation
full or particle_hole

### qubit_mapping 
Jordan Wigner
Parity
Bravyi-Kitaev
Bravyi-Kitaev Superfast

## Algorithms
### VQE
https://qiskit.org/documentation/stubs/qiskit.aqua.algorithms.VQE.html#qiskit.aqua.algorithms.VQE

###  VQEAdapt
The Adaptive VQE algorithm.
https://qiskit.org/documentation/stubs/qiskit.chemistry.algorithms.VQEAdapt.html#qiskit.chemistry.algorithms.VQEAdapt

### QEomVQE
https://qiskit.org/documentation/stubs/qiskit.chemistry.algorithms.QEomVQE.html

### QEomEE
QEomEE algorithm (classical)

## Variational Forms (Ansatz)
https://qiskit.org/documentation/apidoc/qiskit.aqua.components.variational_forms.html#module-qiskit.aqua.components.variational_forms

## Optimizers
https://qiskit.org/documentation/apidoc/qiskit.aqua.components.optimizers.html#module-qiskit.aqua.components.optimizers

### Local optimizers
https://qiskit.org/documentation/apidoc/qiskit.aqua.components.optimizers.html#local-optimizers
* ADAM Adam and AMSGRAD optimizer.
* AQGD Analytic Quantum Gradient Descent (AQGD) optimizer.
* CG Conjugate Gradient optimizer.
* COBYLA Constrained Optimization By Linear Approximation optimizer.
* L_BFGS_B Limited-memory BFGS Bound optimizer.
* GSLS Gaussian-smoothed Line Search.
* NELDER_MEAD Nelder-Mead optimizer.
* NFT Nakanishi-Fujii-Todo algorithm.
* P_BFGS Parallelized Limited-memory BFGS optimizer.
　Uses scipy.optimize.fmin_l_bfgs_b. For further detail, 
　please refer to https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.fmin_l_bfgs_b.html
* POWELL Powell optimizer.
* SLSQP Sequential Least SQuares Programming optimizer.
* SPSA Simultaneous Perturbation Stochastic Approximation (SPSA) optimizer.
* TNC Truncated Newton (TNC) optimizer.

### Global optimizers
https://qiskit.org/documentation/apidoc/qiskit.aqua.components.optimizers.html#global-optimizers

# Channels
* Choi (Choi-matrix representation of a Quantum Channel)
* SuperOp (Superoperator representation of a quantum channel.)
* Kraus (Kraus representation of a quantum channel.)
* Stinespring (Stinespring representation of a quantum channel.)
* Chi (Pauli basis Chi-matrix representation of a quantum channel.)
* PTM (Pauli Transfer Matrix (PTM) representation of a Quantum Channel.)

* diamond_norm

# Circuit Library
## InnerProduct 
* Returns a circuit to compute the inner product of 2 n-qubit registers.
* Uses CZ gates

## N-local circuits
### NLocal
https://qiskit.org/documentation/stubs/qiskit.circuit.library.NLocal.html#qiskit.circuit.library.NLocal

The structure of the n-local circuit are alternating rotation and entanglement layers. 

* rotation_blocks: The blocks used in the rotation layers
* entanglement_blocks: The blocks used in the entanglement layers
* entanglement: The indices specifying on which qubits the input blocks act

### TwoLocal
https://qiskit.org/documentation/stubs/qiskit.circuit.library.TwoLocal.html#qiskit.circuit.library.TwoLocal

The two-local circuit is a parameterized circuit consisting of alternating rotation layers and entanglement layers.

* rotation_blocks: The blocks used in the rotation layers
* entanglement_blocks: The blocks used in the entanglement layers
* entanglement: The indices specifying on which qubits the input blocks act
* entanglement strategies: full, linear, circular, sca

### EfficientSU2
https://qiskit.org/documentation/stubs/qiskit.circuit.library.EfficientSU2.html#qiskit.circuit.library.EfficientSU2

The hardware efficient SU(2) 2-local circuit.

* su2_gates
* entanglement

### ExcitationPreserving
https://qiskit.org/documentation/stubs/qiskit.circuit.library.ExcitationPreserving.html#qiskit.circuit.library.ExcitationPreserving

The ExcitationPreserving circuit preserves the ratio of |00⟩, |01⟩+|10⟩, and |11⟩ states. 

* entanglement: Specifies the entanglement structure

### RealAmplitudes
https://qiskit.org/documentation/stubs/qiskit.circuit.library.RealAmplitudes.html#qiskit.circuit.library.RealAmplitudes

* entanglement

QuantumCircuit.inverse (Invert this circuit.)
QuantumCircuit.mirror (Mirror the circuit by reversing the instructions.)

## Gates
* RZZGate
* CSWAPGate
* Permutation
* GMS (Global Molmer-Sorensen gate)

https://qiskit.org/documentation/stubs/qiskit.circuit.library.GMS.html#qiskit.circuit.library.GMS

## Boolean Logic Circuits

## Arithmetic Circuits

## IntegerComparator
https://qiskit.org/documentation/stubs/qiskit.circuit.library.IntegerComparator.html#qiskit.circuit.library.IntegerComparator

## PauliFeatureMap

## GraphState

## Diagona


# Transpiler