# Speaker
Dr. Ping Yeh（Google Santa Barbara, Software Engineer）<br>
https://www.icepp.s.u-tokyo.ac.jp/collaboration/seminar.html

# Intro
* Skepticism of QC (Dyakonov, ...)
* OSS (OpenFermion, Cirq)
* Application (Chemistry, Optimization, Shor's algorithm)
* Computation model (quantum circuit)
* Challenge (Analogue controll, decoherence)
* FTQC
* Physicals systems for QC (Quantum Computer Roadmap)

# Superconducting qubits
* LC circuit
* SHO
* Leakage problem
* Non-linear inductor (Josephson junction)
* Layout of transmon qubits
* Fabrication
* Aluminum superconductor の利点 (superconducting gap of 82 GHz)
* Readout resonator
* Wiring & electronic engineering
* HW stack

# Bootstrapping, Calibration & Experiment
* Rabi oscillations
* Readout
* Ramsey fringes
* RB
* ORBIT

# Quantum Computational Supremacy について
* Random circuit + sampling
* XEB (arXiv:1608.00263)
* Classical simulation について (arXiv:1905.00444)

# Q&A
Q. XEB で error を depolarizing で仮定しているが, coherent error が考慮されてないのでは?
A. Pauli error で十分現実のエラーをモデルできている

Q. プログラムの実行にどのくらいの時間がかかるのか?
A. Randomized benchmarking (5000 times) を一回実行するのにかかるのは 1 sec くらい