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

Tutorial:
https://github.com/Qiskit/qiskit-tutorials/blob/master/qiskit/ignis/hamiltonian_and_gate_characterization.ipynb

Randomized benchmarking:
* Tools to general one- and two-qubit random Clifford sequences in parallel
* Analysis of the data to determine average gate error (TODO: 要確認)
https://qiskit.org/documentation/ignis/randomized_benchmarking.html
https://qiskit.org/documentation/ignis/quantum_volume.html

State and Process Tomography:
* Ignis tools generate all the required circuits given the circuit-under-test by appending and prepending new sets of gates
* Tools to analyze the output of these circuits to reconstruct the state/process (TODO: 手法要確認)
https://qiskit.org/documentation/ignis/tomography.html

Measurement Error Mitigation:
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

## Randomized benchmarking 
RB is a procedure where random sequences of Clifford gates are applied to the qubit and the decay of qubit population in the ground state versus the number of gates is a simple way to measure gate error. 
This is the same procedure used at IBM Q to report our gate errors. 

It measures the error per Clifford gate or `EPC`, which is the error averaged over all input quantum states. 
Ignis provides tools to convert from the Clifford error to the gate error. (TODO: 手法要確認)

Tutorial on RB: 
https://github.com/Qiskit/qiskit-tutorials/blob/master/qiskit/ignis/randomized_benchmarking.ipynb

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