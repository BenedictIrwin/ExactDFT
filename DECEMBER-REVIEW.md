# Exact density functionals for model systems

Benedict W. J. Irwin · Vitrify Labs · 17 December 2026

These twelve papers collect results by physical system. Each gives the model, the derivations and checks on the formulas. Some results prove conjectures in the earlier [ExactDFT papers](README.md), while others extend known models or recover benchmark values. Literature priority remains open.

We used [Vitrify Exact Learning](https://arxiv.org/abs/2611.30886) to search exact sequences for recurrences. Each paper identifies the quantities tested and distinguishes checks on special cases from proofs for the full model. The harmonic trap and Hubbard papers also draw on the examples of soft Coulomb states and lattice Green functions in [Gems, Issue 1](https://arxiv.org/abs/2611.38958).

## Filled shells and droplets

| System | Paper | Main result |
|---|---|---|
| Planar hydrogen | [Hartree and exchange energies of a filled shell of two-dimensional hydrogen](hydrogen-2d/mixed/planar-shells.pdf) | An oscillator projection proves the finite exchange sum and gives the logarithmic correction to the uniform-disc Hartree limit. |
| Landau levels | [Recurrences and the exchange edge of filled Landau-level droplets](landau-level/hartree-fock/landau-energies.pdf) | The lowest-level recurrences follow from angular integrals. The first edge correction is independent of the fixed cyclotron index. |

## Harmonic systems

| System | Paper | Main result |
|---|---|---|
| Gaussian fragments | [The correlation free energy of coupled Gaussian fragments](gaussian-fragments/thermal-functional/thermal-fragments.pdf) | Fixing the marginal variances determines the equilibrium covariance and reveals a change of sign in the correlation entropy. |
| Two-electron trap | [Recovering the pair density and correlation energy of a two-electron harmonic trap](trapped-pair/exact-functional/trap-inversion.pdf) | The density at known trap frequency determines the positive relative orbital. Smooth examples show how noise affects the inversion. |
| Harmonic Fermi gas | [Density moments and correlation in a harmonically interacting Fermi gas](harmonic-fermions/exact-functional/harmonic-fermions.pdf) | One scalar equation gives the minimum at fixed second moment. The excitation gap bounds the energy cost of changing the density profile. |

## Lattices

| System | Paper | Main result |
|---|---|---|
| Hubbard pairs | [The two-electron density functional on graphs, rings and cubic lattices](hubbard/exact-functional/hubbard-pairs.pdf) | The correlation energy is a negative sum of squares at positive site densities. At uniform density, a spectral equation yields the binding thresholds. |
| Lattice gas | [Finite-temperature occupation functionals on trees and cycles](lattice-gas/thermal-functional/thermal-occupations.pdf) | At zero hopping, two-site functions suffice on trees. Closing a cycle changes the inverse response even at half filling. |

## Interacting systems on spheres and tori

| System | Paper | Main result |
|---|---|---|
| Spherium | [The uniform-density functional of two Coulomb electrons on a sphere](spherium/exact-functional/spherium.pdf) | A tridiagonal eigenproblem selects the nodeless polynomial states. Their moments bound the energy between solvable radii. |
| Periodic singlets | [Exact exchange and correlation for prescribed singlet densities on a torus](periodic-singlet/exact-functional/periodic-singlets.pdf) | A constructed pair interaction gives negative correlation at a prescribed density while leaving the external field unchanged. |
| Sutherland ring | [Exact nonuniform densities and energies of polarised fermions on a ring](sutherland/exact-functional/sutherland-ring.pdf) | At fixed inverse-square coupling, a first-harmonic field produces densities that saturate a bound in terms of two moments. |

## Strict correlation

These papers minimise the interaction at fixed density in the infinite-coupling limit.

| System | Paper | Main result |
|---|---|---|
| Line and circle | [Strictly correlated electrons on a line and a circle](line/strict-correlation/line-correlation.pdf) | Counting particles in intervals gives the indirect energy, equality conditions and the directions in which the periodic minimum stays constant. |
| Coulomb pair | [Response and stability of the strictly correlated Coulomb pair](general/strict-correlation/coulomb-transport.pdf) | A square gives the radial second variation. Finite displacements of the optimal partner determine bounds on the excess energy. |
