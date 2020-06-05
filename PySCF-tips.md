# Convergence
## SCF convergence improvement
* SCF convergence is improved by using quadratic convergence (e.g. Newton-Raphson)
* Gaussian https://www.hpc.co.jp/chem/software/gaussian/gaussian_nyumon/crib11/
* Newton-Raphson method costs O(N^5) while normal SFC methods cost O(N^4) or proctically O(N^2 - N^3)
* Density fitting reduce O(N^5) refactor dramatically

Combination of density fitting and Newton-Raphson method improve convergence of SCF in practical manner.

## Options in PySCF
* run with quadratic convergence by `fast_newton` function, see [example](https://github.com/pyscf/pyscf/blob/master/examples/scf/12-fast_newton.py)
* original definition is [here](https://github.com/pyscf/pyscf/blob/master/pyscf/scf/addons.py#L848)
* call NR method directly as in [example](https://github.com/pyscf/pyscf/blob/master/pyscf/soscf/newton_ah.py#L761)

## Convergence check
`scf.RHF.conv_check`

`SCF_converges[index] = mf.converged` See [ref](https://github.com/QunaSys/miscellaneous/blob/master/Nakagawa/SCF_for_QM7/SCF_qm7.py#L52)