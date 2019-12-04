## Work in 1910.00129
### Error correcting methods
* [4, 2, 2] code
* readout error correction

#### Experiment
* hydrogen molecular ground energy
* end-to-end quantum-chemical calculation
* Error-detection code space ([4, 2, 2] code)
* 2 logical qubits in 4 physical qubits
* uses 2 ancillary qubits: one for initial state preparation and the other for `R_Y` gates
* facilitates a single bit-flip and phase-flip error
* readout error correction technique (Bayesian probabilistic model)
* Experimented on IBMQ 20-qubit Tokyo

## Work in 1807.10050
### Error correcting methods
* symmetry-QSE
* ancilla symmetry verification
* in-line symmetry verification
* bulk symmetry verification
* symmetry rotation

#### Experiment
* density matrix simulation

## Work in 1902.11258
### Error correcting methods
#### Experiment

## Work in 1903.05786
Decoding quantum errors with subspace expansions

### Error correcting code space
degenerate Code Hamiltonian 

#### Experiment
* Error correcting code space (e.g. [5, 1, 3] code)

### Projection with symmetry
* (e.g. up/down spin parity + non-local symmetry)

#### Idea
* projection to subspace that preserves symmetries
* find optimal linear combination of projector

#### Experiment
prepare ground state + depolarization for each qubit ()

## Future work
### Validation on simulator
* application to VQE (depolarization for each gate)
* relation with VQGO (1810.12745) and sampling
* choice of `S` (stabilizer generator set)
* comparison with Ref. [Low-cost error mitigation by symmetry verification: 1807.10050]
* comparison with error extrapolation method (Ref: IBM)
* [5, 1, 3] code for VQE (T-gate ?)

### Experiments on Rigetti machines

## References
Decoding quantum errors with subspace expansions <br>
Jarrod R. McClean, Zhang Jiang, Nicholas C. Rubin, Ryan Babbush, Hartmut Neven <br>
https://arxiv.org/abs/1903.05786

Hybrid Quantum-Classical Hierarchy for Mitigation of Decoherence and Determination of Excited States <br>
Jarrod R. McClean, Mollie E. Schwartz, Jonathan Carter, Wibe A. de Jong <br>
https://arxiv.org/abs/1603.05681

Computation of Molecular Spectra on a Quantum Processor with an Error-Resilient Algorithm <br>
https://journals.aps.org/prx/pdf/10.1103/PhysRevX.8.011021

Error-mitigated digital quantum simulation <br>
Sam McArdle, Xiao Yuan, Simon Benjamin <br>
https://arxiv.org/abs/1807.02467

Low-cost error mitigation by symmetry verification <br>
X. Bonet-Monroig, R. Sagastizabal, M. Singh, T.E. O'Brien <br>
https://arxiv.org/abs/1807.10050

Single-Shot Fault-Tolerant Quantum Error Correction <br>
Héctor Bombín <br>
https://journals.aps.org/prx/pdf/10.1103/PhysRevX.5.031043

A theory of single-shot error correction for adversarial noise <br>
Earl T. Campbell <br>
https://arxiv.org/abs/1805.09271