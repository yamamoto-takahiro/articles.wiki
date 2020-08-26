# Overview
The simulation of quantum systems like molecules or materials is perhaps the most promising application for quantum computation algorithms, though an ongoing challenge is to design algorithms that can be run in a practical amount of time. 

The first algorithm for simulating this kind of time evolution on a quantum computer was proposed by Seth Lloyd in 1996. His algorithm expressed the Hamiltonian as a sum of simple terms `H_j` and then approximated the time evolution using the Lie-Trotter decomposition [Lloyd 1996]. Building on Lloyd’s approach, Aspuru-Guzik et al. later figured out how to estimate a molecule’s energy [Aspuru-Guzik et al. 2005], which is needed to calculate chemical reaction rates. There was a hitch, though: If `N` orbitals are needed to describe a molecule, then the number of terms in the Hamiltonian will scale as `N^4`. According to early estimates, the number of gates that a quantum computer would need to simulate the molecule would then scale as `N^10` [Whitfield et al. 2011, Wecker et  al. 2014]. Since most interesting systems — those that can’t already be simulated on classical computers — have an `N` of more than 100, the complexity of such a quantum simulation would be completely impractical.

One way to rein in the complexity is to use a more sophisticated sequence of exponentials. Quantum simulation algorithms like Lloyd’s split the total evolution time into many short time intervals. Normally these time intervals have to be very short to obtain an overall simulation that is sufficiently accurate, but Lie-Trotter-Suzuki decomposition provides similar accuracy with longer time intervals [Suzuki 1991]. Compared with other approaches, this decomposition involves a smaller number of time intervals for a fixed total evolution time, which means fewer exponentials and therefore fewer gates. Moreover, the complexity of the simulation scales more favorably with the total time or level of accuracy [Berry et al. 2006]. But the Lie-Trotter-Suzuki method still has the problem of a large number of terms in the Hamiltonian. And even though some of these terms may be small enough to omit, dropping too many would reduce the accuracy of a simulation.

Alternative models of simulation are linear combinations of unitaries [Berry et al. 2017] or quantum walks [Berry et al. 2012]. Another possibility is taking a cue from “quantum signal processing” (QSP) techniques [Low and Chuang 2017]. QSP is aperiodic, but instead of being random, QSP uses a sequence chosen by a sophisticated algorithm. This method gives the best possible complexity scaling in time and error. 

## References
[Lloyd 1996] S. Lloyd, “Universal quantum simulators,” Science 273, 1073 (1996). <br>
[Aspuru-Guzik et al. 2005] A. Aspuru-Guzik, A. D. Dutoi, P. J. Love, and M. Head-Gordon, “Simulated quantum computation of molecular energies,” Science 309, 1704 (2005). <br>
[Whitfield et al. 2011] J. D. Whitfield, J. Biamonte, and A. Aspuru-Guzik, “Simulation of electronic structure Hamiltonians using quantum computers,” Mol. Phys. 109, 735 (2011). <br>
[Wecker et  al. 2014] D. Wecker, B. Bauer, B. K. Clark, M. B. Hastings, and M. Troyer, “Gate-count estimates for performing quantum chemistry on small quantum computers,” Phys. Rev. A 90, 022305 (2014). <br>
[Suzuki 1991] M. Suzuki, “General theory of fractal path integrals with applications to many-body theories and statistical physics,” J. Math. Phys. 32, 400 (1991). <br>
[Berry et al. 2006] D. W. Berry, G. Ahokas, R. Cleve, and B. C. Sanders, “Efficient quantum algorithms for simulating sparse Hamiltonians,” Commun. Math. Phys. 270, 359 (2006). <br>
[Berry et al. 2017] D. W. Berry, A. M. Childs, R. Cleve, R. Kothari, and R. D. Somma, “Exponential improvement in precision for simulating sparse Hamiltonians,” Forum Math. Sigma 5, e8 (2017). <br>
[Berry et al. 2012] D. W. Berry and A. M. Childs, “Black-box Hamiltonian simulation and unitary implementation,” Quantum Inf. Comput. 12, 29 (2012). <br>
[Low and Chuang 2017] G. H. Low and I. L. Chuang, “Optimal Hamiltonian simulation by quantum signal processing,” Phys. Rev. Lett. 118, 010501 (2017).

# Lecture notes
Lecture Notes on Quantum Algorithms
Andrew M. Childs
https://www.cs.umd.edu/~amchilds/qa/qa.pdf
http://www.cs.umd.edu/class/spring2017/cmsc858Q/

## Literature in course projects
Efficient quantum algorithms for simulating sparse Hamiltonians <br>
D. W. Berry, G. Ahokas, R. Cleve, B. C. Sanders <br>
https://arxiv.org/abs/quant-ph/0508139

Elucidating Reaction Mechanisms on Quantum Computers <br>
M. Reiher, N. Wiebe, K. M Svore, D. Wecker, M. Troyer <br>
https://arxiv.org/abs/1605.03590

Exponentially more precise quantum simulation of fermions in second quantization <br>
R. Babbush, D. W. Berry, I. D. Kivlichan, A. Y. Wei, P. J. Love and A. Aspuru-Guzik <br>
https://iopscience.iop.org/article/10.1088/1367-2630/18/3/033032

Hamiltonian Simulation by Qubitization <br>
G. H. Low, I. L. Chuang <br>
https://dx.doi.org/10.22331/q-2019-07-12-163

# Literature
The universe as quantum computer <br>
Seth Lloyd <br>
https://arxiv.org/abs/1312.4455

Universal Quantum Simulators <br>
Seth Lloyd <br>
https://science.sciencemag.org/content/273/5278/1073 <br>
http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.654.7909&rep=rep1&type=pdf

Simulation of Many-Body Fermi Systems on a Universal Quantum Computer <br>
Daniel S. Abrams, Seth Lloyd <br>
https://arxiv.org/abs/quant-ph/9703054

The Bravyi-Kitaev transformation for quantum computation of electronic structure <br>
Jacob T. Seeley, Martin J. Richard, Peter J. Love <br>
https://arxiv.org/abs/1208.5986

A Comparison of the Bravyi−Kitaev and Jordan−Wigner Transformations for the Quantum Simulation of Quantum
Chemistry <br>
Andrew Tranter, Peter J. Love, Florian Mintert, and Peter V. Coveney <br>
https://pubs.acs.org/doi/pdf/10.1021/acs.jctc.8b00450

Elucidating reaction mechanisms on quantum computers <br>
Markus Reiher, Nathan Wiebe, Krysta M. Svore, Dave Wecker, and Matthias Troyer <br>
https://www.pnas.org/content/early/2017/06/30/1619152114 <br>
https://www.pnas.org/content/pnas/early/2017/06/30/1619152114.full.pdf

Supplementary Information for “Elucidating Reaction Mechanisms on Quantum Computers” <br>
https://www.pnas.org/content/pnas/suppl/2017/07/01/1619152114.DCSupplemental/pnas.1619152114.sapp.pdf
Memoir:
- focused on a 108 qubit active space
- detrmined roughly 10^14 T gates would be required
- if implemented in the surface code using gates with 10^-3 error rates, 14 qubitseconds of spacetime volume is required 
- at those rate, just distilling the magic states need would require over 4 million qubitdecades (4 million qubits running for a decade or a billion qubits running for two weeks)

- Structure 1: total spin 0, charge 3, active electrons 54, active orbitals 54
- Structure 2: total spin 3/2, charge 0, active electrons 65, active orbitals 57
- Basis set: def2-TZVP Ahlrichs triple-zeta basis set plus polarization functions on all atoms (effective core potential for Mo, which takes care of all scalar-relativistic effects)

Methods : QPE with Trotter-Suzuki expansion for time-evolution
- Serial: 
- Nesting: parallelize rotations (taking terms that commute with each otherin the Hamiltonian and grouping them together so they can be executed simultaneously)
- PAR: parallelize rotations that can reduce T-depth without changing the ordering of therms in the Trotter-Suzuki decomposition

Choose errors arise from: 
1. systematic error in Trotter-Suzuki decomposition
2. statistical error tolerance for QPE
3. statistical error in synthesizing rotations from Clifford and T gates

such that minimizing T-gate complexity 

The Trotter Step Size Required for Accurate Quantum Simulation of Quantum Chemistry <br>
David Poulin, M. B. Hastings, Dave Wecker, Nathan Wiebe, Andrew C. Doherty, Matthias Troyer <br>
https://arxiv.org/abs/1406.4920

Improved Fault-Tolerant Quantum Simulation of Condensed-Phase Correlated Electrons via Trotterization <br>
Ian D. Kivlichan, Craig Gidney, Dominic W. Berry, Nathan Wiebe, Jarrod McClean, Wei Sun, Zhang Jiang, Nicholas Rubin, Austin Fowler, Alán Aspuru-Guzik, Hartmut Neven, and Ryan Babbush <br>
https://quantum-journal.org/papers/q-2020-07-16-296/

On Trotter error 
- [9] D. Wecker, B. Bauer, B. K. Clark, M. B. Hastings, and M. Troyer, Phys. Rev. A 90, 022305 (2014). 
- [12] D. Poulin, M. B. Hastings, D. Wecker, N. Wiebe, A. C. Doherty, and M. Troyer, Quantum Info. Comput. 15, 361 (2015) 
- [13] J. R. McClean, R. Babbush, P. J. Love, and A. Aspuru-Guzik, The Journal of Physical Chemistry Letters 5, 4368 (2014). 
- [14] R. Babbush, J. McClean, D. Wecker, A. Aspuru-Guzik, and N. Wiebe, Phys. Rev. A 91, 022311 (2015). 

On optimizing the implementation of Trotter steps 
- [15] M. B. Hastings, D. Wecker, B. Bauer, and M. Troyer, Quantum Info. Comput. 15, 1 (2015). 
- [16] F. Motzoi, M. Kaicher, and F. Wilhelm, Physical review letters 119, 160503 (2017). 

cost was brought down to an empirically observed O(N6) scaling, which would likely be even lower using the techniques of:
- [17] M. Motta, E. Ye, J. R. McClean, Z. Li, A. J. Minnich, R. Babbush, and G. K.-L. Chan, arXiv preprint arXiv:1808.02625 (2018). 
- [18] E. Campbell, Phys. Rev. Lett. 123, 070503 (2019). 


Quantum computing enhanced computational catalysis <br>
Vera von Burg, Guang Hao Low, Thomas Häner, Damian S. Steiger, Markus Reiher, Martin Roetteler, Matthias Troyer <br>
https://arxiv.org/abs/2007.14460

Quantum Simulation of Electronic Structure with Linear Depth and Connectivity <br>
Ian D. Kivlichan, Jarrod McClean, Nathan Wiebe, Craig Gidney, Alán Aspuru-Guzik, Garnet Kin-Lic Chan, and Ryan Babbush <br>
https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.120.110501 <br>
https://arxiv.org/abs/1711.04789

Low rank representations for quantum simulation of electronic structure <br>
Mario Motta, Erika Ye, Jarrod R. McClean, Zhendong Li, Austin J. Minnich, Ryan Babbush, Garnet Kin-Lic Chan <br>
https://arxiv.org/abs/1808.02625

Qubitization of Arbitrary Basis Quantum Chemistry Leveraging Sparsity and Low Rank Factorization <br>
Dominic W. Berry, Craig Gidney, Mario Motta, Jarrod R. McClean, and Ryan Babbush <br>
https://quantum-journal.org/papers/q-2019-12-02-208/pdf/
* FeMoco resource estimation with:
  - RWSWT orbitals 
  - LLDUC orbitals: N = 152 (1809.10307)
* basis set for LLDUC orbitals: 
  - `TZP-DKH` (Douglas-Kroll-Hess) basis for Fe, S, and Mo
  - `def2-SVP` basis for C, H, O, and N

Methods:
formalism was generated by the block encoding or "qubitization", where one can take the Hamiltonian to be a LCU and use quantum signal processing to obtain Hamiltonian evolution
(for quantum chemistry we are typically interested in the eigenvalues of the Hamiltonian. In that case, instead of performing the Hamiltonian evolution, one can instead consider performing phase estimation on a single step from the qubitization formalism Tjos step corresponds to expressing the Hamiltonian as a LCU using wwo PREPARE operations and one SELECT operation)
- perform phase estimation directly on a quantum walk generated using qubitization (block encoding) oracles
- designed to simulate Hamiltonian in the linear combinations of unitaries querry model
- make heavy use of: 
  - the unitary iteration techniqe 
  - QROM based states preparattion
  - coherent alias sampling techniqe

leveraging the spare nature of the Coulomb operator using
- a low rank representation
- lower the cost of qubitization by leveraging unstructured sparsity (truncation form)

- dirty ancilla (limit the number of ancilla qubits): 2x10^13 Toffoli gates 
- allow a large number of ancilla: 2.3x10^11 for RWSWT orbitals or 8.4x10^10 for LLDUC orbitals (the cost in terms of T gates will be four times as large)
- combined with the 24 qubitsecond space time volume for distilling a CCZ state, at 10^-3 error rates we still require about 3 megaqubitweeks of spacetime volue (or 3 million qubitweeks) of state distillation


For more information on LLDUC orbitals, see: <br>
The electronic complexity of the ground-state of the FeMo cofactor of nitrogenase as relevant to quantum simulations <br>
Z. Li, J. Li, N. S. Dattani, C. J. Umrigar, G. K-L Chan <br>
https://arxiv.org/abs/1809.10307

For Douglas-Kroll-Hess approximation, see <br>
Sec 16.4 of Introduction to Relativistic Quantum Chemistry, Dyall and Faegri

Quantum algorithm for systems of linear equations with exponentially improved dependence on precision <br>
Andrew M. Childs, Robin Kothari, Rolando D. Somma <br>
https://epubs.siam.org/doi/10.1137/16M1087072 <br>
https://arxiv.org/abs/1511.02306

Hamiltonian Simulation by Qubitization <br>
Guang Hao Low and Isaac L. Chuang <br>
https://quantum-journal.org/papers/q-2019-07-12-163/pdf/

Encoding Electronic Spectra in Quantum Circuits with Linear T Complexity <br>
Ryan Babbush, Craig Gidney, Dominic W. Berry, Nathan Wiebe, Jarrod McClean, Alexandru Paler, Austin Fowler, and Hartmut Neven <br>
https://journals.aps.org/prx/pdf/10.1103/PhysRevX.8.041015 <br>
https://journals.aps.org/prx/abstract/10.1103/PhysRevX.8.041015

About universal quantum simulation <br>
Barry C. Sanders, <br>
http://www.ncts.ncku.edu.tw/phys/qis/120213/files/0213-Barry_C_Sanders.pdf

From quantum simulation to quantum algorithms for linear algebra <br>
Andrew Childs <br>
https://www.csm.ornl.gov/workshops/ascrqcs2015/documents/childs.pdf

Faster ground state preparation and high-precision ground energy estimation with fewer qubits <br>
Yimin Ge, J. Tura, J.I. Cirac <br>
https://qutech.nl/wp-content/uploads/2018/02/m8-Yimin-Ge-monday_ge.pdf

Random Compiler for Fast Hamiltonian Simulation <br>
Earl Campbell <br>
https://physics.aps.org/featured-article-pdf/10.1103/PhysRevLett.123.070503

Direct application of the phase estimation algorithm to find the eigenvalues of the Hamiltonians <br>
Ammar Daskin, Sabre Kais <br>
https://www.chem.purdue.edu/kais/docs/publications/2018/Direct_application_of_phase_estimation.pdf

Is the Universe Actually a Giant Quantum Computer? <br>
http://cmsw.mit.edu/angles/2015/is-the-universe-actually-a-giant-quantum-computer/

## FeMoco
### RWSWT (2017)
https://www.microsoft.com/en-us/research/blog/problems-will-solve-quantum-computer/
a quantum computer can be employed to reveal reaction mechanisms in complex chemical systems, using the open problem of biological nitrogen fixation in nitrogenase as an example.

Today, we spend approximately 3 percent of the world’s total energy output on making fertilizer. This relies on a process developed in the early 1900s that is extremely energy intensive—the reaction gas required is taken from natural gas, which is in turn required in very large amounts. However, we know that a tiny anaerobic bacteria in the roots of plants performs this same process every day at very low energy cost using a specific molecule—nitrogenase.


Efficiently capturing carbon (to combat global warming) is in the same class of problem. The search for high-temperature superconductors is another example.

### AAAS 2020 (K. Svore)
The FeMoco molecule is found in tiny organisms that help fix nitrogen in the soil to provide natural fertilizer to plants. If scientists could better understand FeMoco chemistry and “if we could mimic what these organisms are doing in the soil industrially, we could help reduce 3% to 5% of the world’s natural gas consumption that goes to artificial fertilizer production,” 

Understanding even the lowest energy state of FeMoco, however, is beyond the capabilities of even the world’s fastest supercomputer. It would take that computer longer than the lifetime of the universe to make the necessary calculations, where a quantum computer may someday be able to perform the calculations in days or weeks, she said.

A quantum algorithm written in 2012 for FeMoco would have required 30,000 years of calculation. With steps to test and improve the algorithm, Svore said, researchers managed to bring that run time down to one and a half days by 2015.

https://www.aaas.org/news/why-do-we-want-quantum-computer

## Synthesis of quantum circuits
Exact and approximate synthesis of quantum circuits <br>
https://www.mathstat.dal.ca/~selinger/newsynth/