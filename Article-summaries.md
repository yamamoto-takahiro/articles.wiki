## Qubitization of Arbitrary Basis Quantum Chemistry Leveraging Sparsity and Low Rank Factorization 
D. W. Berry, C. Gidney, M. Motta, J. R. McClean, and R. Babbush <br>
https://quantum-journal.org/papers/q-2019-12-02-208/
* estimation of Toffolis complexity for simulation of FeMoco (Fe7MoS9C)
* second quantization with MO basis (152 spin-orbitals active space by LLDUC or 108 by RWSWT)
* low-rank tensor factorization of the Coulomb operator
* sparse
* phase estimation with LCU
* QROM based state preparation
* surface code with d=31 (spacetime volume of the factory is 2,000 * 12 * 6 physical qubits times 170 microseconds which equals roughly 24 qubitseconds)

Estimation:
- Dirty ancillae: 437 physical qubits/O(2e13) Toffolis
- Exploiting sparsity in the Coulomb operator: 2903 physical qubits/O(8e10) Toffolis/about 3 megaqubitweeks

Refs:
- phase estimation [8] on quantum walk [41]
- Hamiltonian simulation on LCU query model [42, 54]
- [22, 23]
- QROM based state preparation [8, 44]

[8] R. Babbush, C. Gidney, D. W. Berry, N. Wiebe, J. McClean, A. Paler, A. Fowler, and
H. Neven, [Physical Review X 8, 041015 (2018)](https://journals.aps.org/prx/abstract/10.1103/PhysRevX.8.041015).  <br>
[22] D. W. Berry, M. Kieferov´a, A. Scherer, Y. R. Sanders, G. H. Low, N. Wiebe, C. Gidney, and
R. Babbush, npj Quantum Information 4, 22 (2018).  <br>
[23] D. Poulin, A. Y. Kitaev, D. Steiger, M. Hastings, and M. Troyer, Physical Review Letters
121, 010501 (2017).  <br>
[41] M. Szegedy, in 45th Annual IEEE Symposium on Foundations of Computer Science (IEEE,
2004) pp. 32–41.  <br>
[42] A. M. Childs and N. Wiebe, Quantum Information and Computation 12, 901 (2012).  <br>
[44] G. H. Low, V. Kliuchnikov, and L. Schaeffer, arXiv:1812.00954 (2018).  <br>
[54] D. W. Berry, A. M. Childs, R. Cleve, R. Kothari, and R. D. Somma, in STOC ’14 Proceedings
of the 46th Annual ACM Symposium on Theory of Computing (2014) pp. 283–292.  <br>


## Universal Quantum Simulators
Seth Lloyd <br>
```
Feynman's 1982 conjecture, that quantum computers can be programmed to simulate 
any local quantum system, is shown to be correct.
```
* Discussion on classical and quantum simulation of local quantum system
* Efficiency of local quantum system simulation (closed and open systems)
* Error and computational time estimation via Trotter-Suzkuki expansion

## Challenges and Opportunities of Near-Term Quantum Computing Systems
Corcoles, Kandala, Javadi-Abhari, McClure, Cross, Temme, Nation, Steffen, Gambetta <br>
https://arxiv.org/abs/1910.02894
* IBM hardwares (architecture and stuff)
* Summaries on `OpenPulse`, `OpenQASM`, `Qiskit`
* `CNOT` error distributions and device topologies for each device
* `ibmq_boeblingen` error map

## IonQ publishes new benchmarks for quantum computation
https://ionq.com/news/march-21-2019-new-benchmarks <br>
* benchmarks using the `Bernstein-Vazirani` algorithm and the `Hidden Shift` algorithm
* IonQ has solved for all possible 1024 hidden numbers with 11-qubit machine
* for `Bernstein-Vazirani` identified the correct answer in a single attempt 78% of the time in total with 500 trials
* for `Hidden Shift` it found the correct answer in a single attempt in 35% of its trials 
* `Hidden Shift` algorithm requires between 35 and 50 quantum logic gates, including 10 two-qubit gates

## CES 2020: IBM and Daimler teaming up for a quantum leap in battery tech
https://www.cnet.com/roadshow/news/ibm-daimler-ces-2020-quantum-computer-solid-state-batteries-lithium-sulfur/

* Solid-state batteries are, in theory, likely to be lighter and more compact, more energy-dense, faster charging and likely be safer than traditional ones
* IBM and Daimler modeled the behavior of three different lithium-containing molecules with quantum computers
* They simulated ground states of lithium-containing molecules to better understand the energy storage and discharge properties that manufacturers are looking for in batteries. 
* Research concluded that lithium-sulfur batteries would be more powerful, longer-lasting and cheaper than today's lithium-ion cells.