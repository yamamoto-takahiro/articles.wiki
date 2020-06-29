# Basis set

`Introduction to Computational Chemistry, 3rd Edition` <br>
by Frank Jensen

`WaveFun.com` <br>
https://www.wavefun.com/support/sp_compfaq/BasisSetFAQ.html

基底関数の選び方【量子化学計算】<br>
https://computational-chemistry.com/top/blog/2015/11/11/select_basis_set/

`Pople 型基底関数` <br>
https://computational-chemistry.com/top/blog/2017/01/11/pople-style-basis-sets/

`Constructing molecular orbitals from atomic orbitals` <br>
https://chem.libretexts.org/Bookshelves/Inorganic_Chemistry/Book%3A_Inorganic_Chemistry_(Wikibook)/Chapter_02%3A_Molecular_Orbital_Theory/2.01%3A_Constructing_molecular_orbitals_from_atomic_orbitals

# Thouless theorem
Proof of the Thouless Theorem <br>
https://joshuagoings.com/assets/Thouless_theorem.pdf

# H-chain
H-chain: the homogeneous (i.e., equispaced), linear, and periodic chain of Hydrogen atoms 
* the simplest physical system described by the one-band, periodic, one-dimensional (1D) Hubbard Hamiltonian
* its solution predicts the H-chain to be always a Mott-Hubbard (i.e., a strongly correlated) insulator
* intensively studied to benchmark ab initio approaches to strong electronic correlation
* not directly observable due to the well known Peierls’ instability.

## strongly/weakly correlated regimes
* strongly correlated regime (for interatomic distances, a, larger than a certain critical distance, a_c) the ground state of the finite H-chains is characterized by a huge degeneracy of the natural orbitals, which leads to an almost uniform natural orbital population, narrowly dispersed around 1. 
* weakly correlated regime (a < ac) for which already the restricted Hartree-Fock reference—that yields either doubly occupied of empty natural orbital—is quite accurate.

Refs:
* Strong electronic correlation in the Hydrogen chain: a variational Monte Carlo study, L. Stella, C. Attaccalite, S. Sorella, A. Rubio, https://arxiv.org/abs/1110.1746
* Peierls Instability, https://blogs.umass.edu/tsedrakyan/files/2019/03/Peierls.pdf

# Z-matrix
Z-matrix format
http://www.chem.cmu.edu/courses/09-560/docs/msi/quantum/B_Utilities.html

# Fluorescence and Phosphorescence
`Franck-Condon principle` <br>
https://chem.libretexts.org/Bookshelves/Physical_and_Theoretical_Chemistry_Textbook_Maps/Map%3A_Physical_Chemistry_for_the_Biosciences_(Chang)/14%3A_Spectroscopy/14.7%3A_Fluorescence_and_Phosphorescence


# Radical
open shell, 
singlet, 
organic molecules, 
radical, 
Heisenberg model

Organic Radical <br>
https://www.sciencedirect.com/topics/chemistry/organic-radical

17.1: Structure and reactivity of radical species <br>
https://chem.libretexts.org/Bookshelves/Organic_Chemistry/Book%3A_Organic_Chemistry_with_a_Biological_Emphasis_(Soderberg)/17%3A_Radical_reactions/17.1%3A_Structure_and_reactivity_of_radical_species

Ferromagnetism of Organic Radical Crystals <br>
https://iopscience.iop.org/article/10.1143/JJAP.33.5718/pdf

# Hamiltonian reduction using structure of Coulomb potential
## 2-body interaction terms of Hamiltonian
1. 8-fold symmetry in `h_{ps, qr}` ensures use of Cholesky decomposition
2. partial basis rotation of `a^*_p a_s` to `U^* lambda_i U` using Thouless theorem
   - QR decomposition with Givens rotations for gate implimatation

## doublet terms of UCCSD operators
1. 4-fold symmetry in amplitude `t_{ab, ij}` and use of SVD reduces terms O(N^4) to O(N^3)

Ref:
Low rank representations for quantum simulation of electronic structure <br>
M. Motta, E. Ye, J. R. McClean, Z. Li, A. J. Minnich, R. Babbush, G. Chan <br>
https://arxiv.org/abs/1808.02625

Qubitization of Arbitrary Basis Quantum Chemistry Leveraging Sparsity and Low Rank Factorization <br>
D. W. Berry, C. Gidney, M. Motta, J. R. McClean, and R. Babbush <br>
https://quantum-journal.org/papers/q-2019-12-02-208/

# Low rank decomposition of two-electron integrals
## Density fitting approximations
### Theory
Ref:
Density-Fitting Approximations to the Electron Repulsion Integrals <br>
C. David Sherrill <br>
http://vergil.chemistry.gatech.edu/notes/df.pdf

16 Density fitting approximations <br>
https://www.molpro.net/info/release/doc/quickstart/node35.html <br>

### Implementation
http://pyscf.org/pyscf/_modules/pyscf/df/incore.html <br>
https://sunqm.github.io/pyscf/_modules/pyscf/df/incore.html <br>

# Derivatives
## Analytical derivatives
Derivatives and Properties <br>
Trygve Helgaker <br>
http://folk.uio.no/helgaker/talks/MWM16_DerivativesProperties.pdf

## `PySCF`
Analytical nuclear gradients <br>
https://sunqm.github.io/pyscf/grad.html

# Packages
* Q-Chem (https://www.q-chem.com/)
* Molpro (https://www.molpro.net/)
* OpenMolcas (https://comp.chem.umn.edu/openmolcas/)