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