## Qiskit Ignis Overview
https://qiskit.org/documentation/ignis/overview.html

Ignis provides:
* circuits modules (e.g randomized benchmarking) and analysis tools that are used at IBM Q to generate lists of circuits (experiments) based on few input parameters

* fitting tools to analyze the results of these experiments which provide useful parameters on system noise
* filters that can be applied to results to mitigate noise (or error) on the results of independent experiments.

Circuits analysis tools provided:
* to understand and characterize the source of the noise and its impact on our devices. 
We do that through specialized circuits designed to amplify the effects of certain noises and by measuring the results of those experiments. 
* proper calibrations for noise mitigation (e.g. noise on the measurement outcomes)
* a mitigation filter for measurement noise.

## Features of Ignis 0.1
Characterization experiments to measure:
* stochastic noise parameters such as `T1`, `T2` and `T2*` (`T1Fitter`, `T2Fitter`, and `T2StarFitter`)
* device interaction parameters such as `ZZ`
* gate control errors such as error for the pulse and amplitude (`AmpCalFitter`, `AngleCalFitter`, `AmpCalCXFitter`, `AngleCalCXFitter`)
Documente:
https://qiskit.org/documentation/ignis/characterization.html

## Error model and noise characterization
Tutorial:
* https://github.com/Qiskit/qiskit-tutorials/blob/master/qiskit/ignis/hamiltonian_and_gate_characterization.ipynb
* https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/hamiltonian.ipynb
* https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/coherence-overview.ipynb

## Tomography
* https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/tomography-overview.ipynb
* https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/repetition_code.ipynb

## Error mitigation
* https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/measurement_error_mitigation.ipynb

Methods: <br>
`Extending the computational reach of a noisy superconducting quantum processor` <br>
Kandala, Temme, Corcoles, Mezzacapo, Chow, Gambetta <br>
https://arxiv.org/abs/1805.04492

`Error mitigation for short-depth quantum circuits` <br>
(Temme, Bravyi, and Gambetta) <br>
https://arxiv.org/abs/1612.02058

* Extrapolation to the zero noise limit by application of Richardson's deferred approach (under assumption of weak and time-constant noise)
* Cancelling of errors by resampling quasi-probability-distributed randomized circuits (tolerate stronger noise, but requires detailed knowledge of the noise model)

`Efficient Variational Quantum Simulator Incorporating Active Error Minimization` <br>
Ying Li and Simon C. Benjamin <br>
https://journals.aps.org/prx/abstract/10.1103/PhysRevX.7.021050

`Practical Quantum Error Mitigation for Near-Future Applicaitons` <br>
(Endo, Benjamin, and Li) <br>
https://journals.aps.org/prx/pdf/10.1103/PhysRevX.8.031027

Cancelling of errors by resampling quasi-probability-distributed randomized circuits (tolerate stronger noise, but requires detailed knowledge of the noise model)

`Decoding quantum errors with subspace expansions` <br>
(McClean et al.) <br>
https://arxiv.org/abs/1903.05786

`Computation of Molecular Spectra on a Quantum Processor with an Error-Resilient Algorithm` <br>
(Colless et al.) <br>
https://journals.aps.org/prx/pdf/10.1103/PhysRevX.8.011021

(At least)Partial mitigation of stochastic, incoherent errors (dephasing or amplitude damping) by quantum subspace expansion (QSE),

The complete linear-response expansion is able to mitigate incoherent errors for which the bare VQE algorithm is unable to compensate and produces a reduction in the energy estimate error of almost 2 orders of magnitude over the entire range.

`Application of sermonic marginal constraints to hybrid quantum algorithms` <br>
Rubin <br>

`Generalized canonical purification for density matrix minimization` <br>

The use of the idenpotency property of the density matrix and minimization algorithm for purifying the mixed state DM (due to the effect of noise)


`QVECTOR`
Johnson, Romero, ... ,AAG <br>

## Randomized benchmarking:
* Tools to general one- and two-qubit random Clifford sequences in parallel
* Analysis of the data to determine average gate error (TODO: 要確認)
https://qiskit.org/documentation/ignis/randomized_benchmarking.html
https://qiskit.org/documentation/ignis/quantum_volume.html

## State and Process Tomography:
* Ignis tools generate all the required circuits given the circuit-under-test by appending and prepending new sets of gates
* Tools to analyze the output of these circuits to reconstruct the state/process (TODO: 手法要確認)
https://qiskit.org/documentation/ignis/tomography.html

## Measurement Error Mitigation:
* Tools to generate the circuits and analysis to construct a measurement calibration (TODO: 手法要確認)
* Filter object that can be applied to results to mitigate measurement errors (TODO: 手法要確認)
https://qiskit.org/documentation/ignis/measurement_calibration.html


Noise that causes
* a qubit to decay from the state `|1>` to `|0>` (the time for this to occur is known as the T1 time)
* a loss of contrast when the qubit is in the superposition state (this is known as the T2 time)

To mitigate some sources of noise, such as T1 and T2, requires improvements at the device level.

Other sources of noise, for example unwanted interactions, can be mitigated through better qubit pulse sequences. This can be accomplished through our OpenPulse framework (Qiskit Open Pulse , not yet available). 

Ref:
`Qiskit Ignis: A Framework for Characterizing and Mitigating Noise in Quantum Devices` <br>
https://medium.com/qiskit/qiskit-ignis-a-framework-for-characterizing-and-mitigating-noise-in-quantum-devices-691d0459cab9

## Quantum Volume
Tutorial on QV
* https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/QV_overview.ipynb

## Randomized benchmarking 
RB is a procedure where random sequences of Clifford gates are applied to the qubit and the decay of qubit population in the ground state versus the number of gates is a simple way to measure gate error. 
This is the same procedure used at IBM Q to report our gate errors. 

It measures the error per Clifford gate or `EPC`, which is the error averaged over all input quantum states. 
Ignis provides tools to convert from the Clifford error to the gate error. (TODO: 手法要確認)

Tutorial on RB: 
* https://github.com/Qiskit/qiskit-tutorials/blob/master/qiskit/ignis/randomized_benchmarking.ipynb
* https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/RB_overview.ipynb

```python
# generate a set of RB circuits. 
# the circuits are specified by the number of Clifford gates in each circuit 
# and by the number of different random realization of each sequence length.
vec_len = numpy.arange(1,200,20)
rb_circs, xdata = randomized_benchmarking_seq(vec_len, nseeds=5, rb_pattern=[[0,1]])

# run on a device (we run each seed as individual experiments)
job = qiskit.execute(rb_circs[0], backend=my_backend)

# put the data into a fitter object
rbfit = RBFitter(job.result(), xdata, rb_opts[‘rb_pattern’])

# repeat this for each seed, adding the data to the fitter
rbfit.add_data(job.result())

# get the plot
```


## Misc
TODO:
* `Error Mitigation for Short-Depth Quantum Circuits` (https://arxiv.org/abs/1612.02058)
* `Extending the computational reach of a noisy superconducting quantum processor` (https://arxiv.org/abs/1805.04492)
* `Practical Quantum Error Mitigation for Near-Future Applications` (https://arxiv.org/abs/1712.09271)

`Qiskit: Randomized Benchmarking` <br>
https://github.com/Qiskit/qiskit-tutorials/blob/master/qiskit/ignis/randomized_benchmarking.ipynb

`Quantum Tomography Overview` <br>
https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/tomography-overview.ipynb

`Tensor networks and graphical calculus for open quantum systems` <br>
https://arxiv.org/abs/1111.6950



`qiskit.providers.aer.noise package` <br>
https://qiskit.org/documentation/autodoc/qiskit.providers.aer.noise.html

`qiskit.providers.aer.noise.errors.standard_errors module`
https://qiskit.org/documentation/autodoc/qiskit.providers.aer.noise.errors.standard_errors.html

```python
import numpy as np
import matplotlib.pyplot as plt

import qiskit
from qiskit.providers.aer.noise.errors.standard_errors import coherent_unitary_error
from qiskit.providers.aer.noise import NoiseModel

from qiskit.ignis.characterization.hamiltonian import ZZFitter, zz_circuits

from qiskit.ignis.characterization.gates import (AmpCalFitter, ampcal_1Q_circuits, 
                                                 AngleCalFitter, anglecal_1Q_circuits, 
                                                 AmpCalCXFitter, ampcal_cx_circuits, 
                                                 AngleCalCXFitter, anglecal_cx_circuits)

# Set the simulator 
# Add a rotation error
err_unitary = np.zeros([2,2],dtype=complex)
angle_err = 0.1
for i in range(2):
    err_unitary[i,i] = np.cos(angle_err)
    err_unitary[i,(i+1) % 2] = np.sin(angle_err)
err_unitary[0,1] *= -1.0

error = coherent_unitary_error(err_unitary)
noise_model = NoiseModel()
noise_model.add_all_qubit_quantum_error(error, 'u2')

# Run the simulator
backend = qiskit.Aer.get_backend('qasm_simulator')
shots = 500
backend_result1 = qiskit.execute(circs, backend,
                                shots=shots, noise_model=noise_model).result()
```

```python
# Set the simulator 
# Add a rotation error on CX
# only if the control is in the excited state
err_unitary = np.eye(4,dtype=complex)
angle_err = 0.15
for i in range(2):
    err_unitary[2+i,2+i] = np.cos(angle_err)
    err_unitary[2+i,2+(i+1) % 2] = -1j*np.sin(angle_err)

error = coherent_unitary_error(err_unitary)
noise_model = NoiseModel()
noise_model.add_nonlocal_quantum_error(error, 'cx', [1,0], [0,1])

# Run the simulator
backend = qiskit.Aer.get_backend('qasm_simulator')
shots = 1500
backend_result1 = qiskit.execute(circs, backend,
                                shots=shots, noise_model=noise_model).result()
```

## Measurement error mitigation
```python
# Import general libraries (needed for functions)
import numpy as np
import time

# Import Qiskit classes
import qiskit 
from qiskit import QuantumRegister, QuantumCircuit, ClassicalRegister, Aer
from qiskit.providers.aer import noise
from qiskit.tools.visualization import plot_histogram

# Import measurement calibration functions
from qiskit.ignis.mitigation.measurement import (complete_meas_cal,
                                                       CompleteMeasFitter, MeasurementFilter)
```

## Quantum volume
```python
#Import general libraries (needed for functions)
import numpy as np
import matplotlib.pyplot as plt

#Import Qiskit classes classes
import qiskit
from qiskit.providers.aer.noise import NoiseModel
from qiskit.providers.aer.noise.errors.standard_errors import depolarizing_error, thermal_relaxation_error

#Import the qv function.
import qiskit.ignis.verification.quantum_volume as qv

# qubit_lists: list of list of qubit subsets to generate QV circuits
qubit_lists = [[0,1,3],[0,1,3,5],[0,1,3,5,7],[0,1,3,5,7,10]]
# ntrials: Number of random circuits to create for each subset
ntrials = 50

qv_circs, qv_circs_nomeas = qv.qv_circuits(qubit_lists, ntrials)

# pass the first trial of the nomeas through the transpiler to illustrate the circuit
qv_circs_nomeas[0] = qiskit.compiler.transpile(qv_circs_nomeas[0], basis_gates=['u1','u2','u3','cx'])

# The Unitary is an identity (with a global phase)
backend = qiskit.Aer.get_backend('statevector_simulator')
ideal_results = []
for trial in range(ntrials):
    print('Simulating trial %d'%trial)
    ideal_results.append(qiskit.execute(qv_circs_nomeas[trial], backend=backend).result())

qv_fitter = qv.QVFitter(qubit_lists=qubit_lists)
qv_fitter.add_statevectors(ideal_results)

noise_model = NoiseModel()
p1Q = 0.002
p2Q = 0.02
noise_model.add_all_qubit_quantum_error(depolarizing_error(p1Q, 1), 'u2')
noise_model.add_all_qubit_quantum_error(depolarizing_error(2*p1Q, 1), 'u3')
noise_model.add_all_qubit_quantum_error(depolarizing_error(p2Q, 2), 'cx')
#noise_model = None

backend = qiskit.Aer.get_backend('qasm_simulator')
basis_gates = ['u1','u2','u3','cx'] # use U,CX for now
shots = 1024
exp_results = []
for trial in range(ntrials):
    print('Running trial %d'%trial)
    exp_results.append(qiskit.execute(qv_circs[trial], basis_gates=basis_gates, backend=backend, noise_model=noise_model, backend_options={'max_parallel_experiments': 0}).result())
```
https://github.com/Qiskit/qiskit-tutorials/blob/master/community/ignis/QV_overview.ipynb

`大規模量子計算機の実用化における統計的課題`
http://www.kurims.kyoto-u.ac.jp/~kyodo/kokyuroku/contents/pdf/2018-01.pdf

## Software to perform tomography
`pyGSTi`
A python implementation of Gate Set Tomography
http://www.pygsti.info

## Documents
pyQuil <br>
* pure-state, mixed-state
* coherent error, incoherent error
* toy model of incoherent error (interaction with env.) and Krause operator
* noisy gate simulation (repeated execution)
* amplitude damping, dephasing of CZ-gate and Z-moments for Bell-state, decoherence
* readout error (classical readout bit-flip error, T1-readout error)
http://docs.rigetti.com/en/stable/noise.html

Grove (Histogram based Tomography) <br>
https://grove-docs.readthedocs.io/en/latest/tomography.html#introduction
* ‘super-ket’ notation
* readout fidelity (confusion rate matrix)
* state tomography
* process tomography (Choi-matrix)
* Fidelity (Bures-angle, trace distance, diamond distance)

Universal Quantum Gate Set Approaching Fault-Tolerant Thresholds with Superconducting Qubits <br>
https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.109.060501

Gate set tomography and beyond (Slide) <br>
Blume-Kohout <br>
https://www.osti.gov/servlets/purl/1345878
* gate fidelity (diamond distance)

## Error mitigation methods
`Extending the computational reach of a noisy superconducting quantum processor` <br>
Kandala, Temme, Corcoles, Mezzacapo, Chow, Gambetta <br>
https://arxiv.org/abs/1805.04492

`Error mitigation for short-depth quantum circuits` <br>
(Temme, Bravyi, and Gambetta) <br>
https://arxiv.org/pdf/1612.02058.pdf
* Extrapolation to the zero noise limit by application of Richardson's deferred approach (under assumption of weak and time-constant noise)
* Cancelling of errors by resampling quasi-probability-distributed randomized circuits (tolerate stronger noise, but requires detailed knowledge of the noise model)

`Efficient Variational Quantum Simulator Incorporating Active Error Minimization` <br>
Ying Li and Simon C. Benjamin <br>

`Practical Quantum Error Mitigation for Near-Future Applicaitons` <br>
(Endo, Benjamin, and Li) <br>
https://journals.aps.org/prx/pdf/10.1103/PhysRevX.8.031027



`Hardware-efficient Variational Quantum Eigensolver for Small Molecules and Quantum Magnets` <br>
(Kandala et al.) <br>

`Decoding quantum errors with subspace expansions` <br>
(McClean et al.) <br>

`Computation of Molecular Spectra on a Quantum Processor with an Error-Resilient Algorithm` <br>
(Colless et al.) <br>
https://journals.aps.org/prx/pdf/10.1103/PhysRevX.8.011021

`Application of sermonic marginal constraints to hybrid quantum algorithms` <br>
Rubin <br>

`Generalized canonical purification for density matrix minimization` <br>

`QVECTOR`
Johnson, Romero, ... ,AAG <br>