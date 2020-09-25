## IonQ Bacon-Shor code
Fault-Tolerant Operation of a Quantum Error-Correction Code, University of Maryland, Duke University, and Georgia Tech, https://arxiv.org/abs/2009.11482

### Brief history
- The first error correction code by P. Shor in 1995: Scheme for reducing decoherence in quantum computer memory, Peter W. Shor, https://journals.aps.org/pra/abstract/10.1103/PhysRevA.52.R2493
- Stable quantum memory by D. Bacon in 2005: Operator Quantum Error Correcting Subsystems for Self-Correcting Quantum Memories, D. Bacon, https://journals.aps.org/pra/abstract/10.1103/PhysRevA.73.012340
- Shor's code in the stabilizer formalism by D. Poulin: Stabilizer Formalism for Operator Quantum Error Correction, https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.95.230504
- FT scheme based on measuring the weight-two gauge operators by Panos Aliferis and Andrew Cross in 2006: Subsystem Fault Tolerance with the Bacon-Shor Code, https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.98.220502
- The 9 qubit Bacon-Shor with weight-2 gauges has a great pseudothreshold for a distance 3 code and concatenated Bacon-Shor with Steane syndrome checks has the best concatenated code threshold built from distance 3 codes.
- The bad news is that the `L^2` Bacon-Shor code does not have a threshold error  meaning that for any physical error rate there is an optimal L that leads to a minimal logical error rate. This is in contrast to the surface code where error always drops with L below threshold: Optimal Bacon-Shor codes, Napp and Preskill, https://arxiv.org/abs/1209.0794
- With the rise of topological codes and the unpopularity of concatenated codes, Bacon-Shor code was mostly ignored
- A notable exception is Ted Yoder's method for universal computation: Universal fault-tolerant quantum computation with Bacon-Shor codes, T. J. Yoder, https://arxiv.org/abs/1705.01686 
- Due to the challenge of intermediate measurements, Brown advocated for an ion chain that could hold all of the data qubits and enough syndrome qubits to measure the syndrome at once. Pre-flag qubits, this meant Steane `[[7,1,3]]`  took 7+4*6=31 qubits (6 GHZ states).
- Surface `[[9,1,3]]` took 9+8 qubits=17. Bacon-Shor `[[9,1,3]]` would take 9+12=21 measuring the weight-2 gauges. ( enforcing we get the X and Z info in one measurement.) Luming's and Brown's group chose to look at mapping the surface code to ions: Simulating the performance of a distance-3 surface code in a linear ion trap, https://iopscience.iop.org/article/10.1088/1367-2630/aab341
- Flag-qubits by T. J. Yoder and Isaac Kim :The surface code with a twist, https://quantum-journal.org/papers/q-2017-04-25-2/
- Flag-qubits by Rui Chao and Ben W. Reichardt: Quantum Error Correction with Only Two Extra Qubits, https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.121.050502
- We can directly measure weight-6 Bacon-Shor stabilizers with flags instead of measuring gauges. This meant we only needed 9+4=13 qubits to do Bacon-Shor `[[9,1,3]]`
- Bacon-Shor `[[9,1,3]]` with 13 ions outperformed Surface `[[9,1,3]]` with 17 ions for one error model: Direct measurement of Bacon-Shor code stabilizers, Muyuan Li, Daniel Miller, and Kenneth R. Brown, https://journals.aps.org/pra/abstract/10.1103/PhysRevA.98.050301
- Bacon-Shor `[[9,1,3]]` with 13 ions is often worked better than the surface code for short circuits: Logical Performance of 9 Qubit Compass Codes in Ion Traps with Crosstalk Errors, Debroy, Li, Huang, Brown, https://arxiv.org/abs/1910.08495 and Stabilizer Slicing: Coherent Error Cancellations in Low-Density Parity-Check Stabilizer Codes, https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.121.250502
- FT perspective that we could extend it to any size compass code. The careful ordering of stabilizer circuits for the rotated surface code can be derived from the gauges: Low-distance surface codes under realistic quantum noise, Yu Tomita and Krysta M. Svore, https://journals.aps.org/pra/abstract/10.1103/PhysRevA.90.062320
- Fault-tolerantly measure arbitrary size stabilizers with a bare syndrome qubit for the compass codes: 2D Compass Codes, https://journals.aps.org/prx/abstract/10.1103/PhysRevX.9.021041 and Fault-tolerant Compass Codes, https://journals.aps.org/pra/abstract/10.1103/PhysRevA.101.042312

Thread:
https://threadreaderapp.com/thread/1309496037447479297.html

### Videos
FTQT2020:
https://www.youtube.com/channel/UChAszLxkgasshZ5gNzsAPxg/videos

Ken Brown - Compass Codes: Theory and Practice
https://www.youtube.com/watch?v=U8CRWzuQils

## IBMQ Qiskit Ignis
Benchmarking near-term devices with quantum error correction, James R Wootton, https://iopscience.iop.org/article/10.1088/2058-9565/aba038

### References therein:
Topic and surface codes
- [19] Fault-tolerant quantum computation by anyons, Kitaev A Y 2003 Ann. Phys. 303 2 (PDF)
- [20] Topological quantum memory, Dennis E, Kitaev A, Landahl A and Preskill J, 2002 J. Math. Phys. 43 4452 (PDF)
- [24] Proof of Finite Surface Code Threshold for Matching, Austin G. Fowler, 2012 Phys. Rev. Lett. 109 180502, https://arxiv.org/abs/1206.0800

2D color codes
- [21] Topological Quantum Distillation, Bombin H and Martin-Delgado M A, 2006 Phys. Rev. Lett. 97 180501, https://arxiv.org/abs/quant-ph/0605138
- [22] Decoding color codes by projection onto surface codes, Delfosse N, 2014 Phys. Rev. A 89 012317, https://arxiv.org/abs/1308.6207

Matching codes 
- [23] A family of stabilizer codes for D(ℤ2) anyons and Majorana modes, Wootton J R 2015 J. Phys. A: Math. Theor. 48 215302, https://arxiv.org/abs/1501.07779

Decodoku
[28] Wootton J R 2017 Getting the public involved in quantum error correction (arXiv:1712.09649)

## IBM Q: heavy-hexagon lattice and heavy-hexagon codes
https://www.ibm.com/blogs/research/2020/09/hardware-aware-quantum/

* allowed frequencies for the superconducting qubits are fixed and narrow
* a greater number of assigned frequencies lowers the success rate to fabricate chips due to inevitable random fluctuations during fabrication
* cross-resonance (CR) gates are best matched to a layout where qubits are located on the vertices of a low-degree graph
* IBM’s current device topology implements a heavy-hexagon lattice, where qubits are located on the nodes and edges of each hexagon
* each qubit has either two or three neighbors, meaning the graph has vertices of degree-2 or -3. 
* only three different frequency assignments are necessary, as opposed to a square lattice, which naturally requires at least five different frequencies
* heavy-hexagon lattice also greatly reduces crosstalk errors since only qubits on the edges of the lattice need to be driven by CR drive tones
* two new classes of codes on IBM-Q: 
  - heavy-hexagon codes implemented on a heavy-hexagon lattice 
  - heavy-square surface codes implemented on a heavy-square lattice.
* heavy-hexagon codes require a 4-body syndrome measurement
* we split the central vertex into two vertices, inserting auxiliary qubits for each, and successfully reduce the graph to degree-3
* by adding another vertex (qubit) in the middle, we can measure the 4-body syndrome on the heavy-hexagon lattice with a mixture of degree-3 and -2 vertices
* two extra qubits now function as so-called flag qubits, which can be used to significantly suppress error propagation in the measurement circuit
* heavy-hexagon code belongs to a family of subsystem codes that is a hybrid of the surface code and the Bacon-Shor code

Reference <br>
C. Chamberland, G. Zhu, T. J. Yoder, J. B. Hertzberg, and A. W. Cross, Topological and Subsystem Codes on Low-Degree Graphs with Flag Qubits, Phys. Rev. X 10, 011022 (2020). <br>
https://journals.aps.org/prx/abstract/10.1103/PhysRevX.10.011022


## Others
honeycomb color codes error code
Tricolored lattice gauge theory with randomness: fault tolerance in topological color codes <br>
https://oaktrust.library.tamu.edu/bitstream/handle/1969.1/182910/document-1.pdf?sequence=1&isAllowed=y

How to factor 2048 bit RSA integers in 8 hours using 20 million noisy qubits <br>
Craig Gidney, Martin Ekerå <br>
https://arxiv.org/abs/1905.09749

A fault-tolerant non-Clifford gate for the surface code in two dimensions <br>
Benjamin J. Brown <br>
https://advances.sciencemag.org/content/advances/6/21/eaay4929.full.pdf

Novel Error Correction Code Opens a New Approach to Universal Quantum Computing <br>
https://spectrum.ieee.org/tech-talk/computing/software/novel-error-correction-code-opens-a-new-approach-to-universal-quantum-computing#.XtbICDoPPuk.twitter

State preservation by repetitive error detection in a superconducting quantum circuit <br>
https://www.nature.com/articles/nature14270

Demonstration of a quantum error detection code using a square lattice of four superconducting qubits <br>
https://www.nature.com/articles/ncomms7979.pdf
