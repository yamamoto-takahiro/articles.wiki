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
