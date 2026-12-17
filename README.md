# ExactDFT

**Exact results for density functionals, found by reverse engineering them from exact numbers.**

A density functional assigns an energy to a whole electron density. Approximate functionals (LDA, PBE, SCAN, B97, LYP, range-separated hybrids) are usually evaluated numerically on a grid, and the exact functional is known only for a few model systems. This repository collects working papers that go the other way. We compute long runs of high-precision numbers, such as a functional's energy on a family of densities, a moment of its integrand or a sequence of two-electron integrals, and [Vitrify Exact Learning](https://arxiv.org/abs/2611.30886) works backwards from them to the differential equation, recurrence or closed form that produces them. Each result is then checked on values it was not shown and, where possible, derived by hand.

Every paper states what is proved, what is computed exactly and what is checked numerically, and what the earlier literature already had. The *status* column gives the result of our literature search when the paper was written: **new** means a partial search found no earlier statement of the result; **known** means the result, or its main input, is in the literature and the paper adds a new form, a check or a correction.

The [17 December 2026 collection](DECEMBER-REVIEW.md) brings together twelve papers on exact functionals for model systems. It includes proofs of the planar exchange sum and the lowest Landau level recurrences. Literature priority for this collection remains open.

## Layout

Papers are filed by the system the density describes, then by the level of theory:

    <system>/<level of theory>/<result>.pdf
    <system>/mixed/<result>.pdf          results that combine several functionals on one density
    general/<level of theory>/<result>.pdf   results for a class of densities or for any density

The density model (LCAO, promolecule, Heitler–London, frozen determinant) is part of the result's name. A new system, functional or result adds a folder or a file without moving the existing ones.

| System | Levels of theory |
|---|---|
| [hydrogen](#hydrogen-atom) | PBE, RPBE, B86b, SCAN, B97, short-range LDA, Hartree–Fock integrals, mixed |
| [hydrogenic-ions](#hydrogen-like-and-helium-like-ions) | relativistic LDA, LDA correlation, PBE, LYP, mixed |
| [rydberg-atoms](#rydberg-atoms) | Hartree–Fock integrals |
| [h2plus](#h₂) | mixed: LSDA exchange and Thomas–Fermi |
| [h2](#h₂-1) | exact functional, mixed: LSDA exchange, Thomas–Fermi and von Weizsäcker |
| [h3plus](#h₃) | exact functional |
| [h4](#h₄) | exact functional |
| [o2](#o₂-so-and-s₂) | exact functional for O₂, SO and S₂ |
| [benzene](#benzene) | exact functional |
| [halogens](#f₂-clf-and-cl₂) | all-electron STO-3G density functional |
| [closed-shell-pairs](#closed-shell-atom-pairs) | mixed: Gordon–Kim |
| [hubbard](#hubbard-chains) | exact functional |
| [hydrogen-2d](#two-dimensional-hydrogen) | mixed: exact exchange, Hartree, 2D LDA |
| [hookes-atom, hookes-atom-2d](#hookes-atom) | Hartree and exact exchange |
| [harmonic-oscillator, -1d, -2d](#harmonic-oscillators) | Thomas–Fermi, Hartree and exact exchange, mixed |
| [landau-level](#landau-levels) | mixed |
| [spherical-box](#spherical-box) | mixed |
| [general](#general) | short-range LDA, exact functional, mixed |

## Hydrogen atom

| Level | Paper | Status | Date |
|---|---|---|---|
| PBE | [A closed form for the PBE exchange energy of the hydrogen atom](hydrogen/pbe/pbe-exchange.pdf) | new | 25 Nov 2026 |
| SCAN | [SCAN meta-GGA exchange energy of the hydrogen atom as a hypergeometric function of its parameter a₁](hydrogen/scan/scan-exchange.pdf) | new | 26 Nov 2026 |
| B97 | [The gradient moments of B97-type exchange for the hydrogen atom as one hypergeometric function](hydrogen/b97/b97-gradient-moments.pdf) | new | 26 Nov 2026 |
| Short-range LDA | [The short-range LDA exchange energy of the hydrogen atom as a hypergeometric function](hydrogen/sr-lda/short-range-lda-exchange.pdf) | new | 25 Nov 2026 |
| Hartree–Fock integrals | [Hydrogen's Slater integrals at large n: a classical limit, no odd powers and a logarithm](hydrogen/hartree-fock/slater-integrals-large-n.pdf) | new | 1 Dec 2026 |

PBE exchange of hydrogen is a trilogarithm in κ and μ, −0.30594056823331 Ha at PBE's constants. SCAN's value is a ₃F₃ of a₁ and lies 1.485 μHa above the exact −5/16 Ha; the a₁ that gives −5/16 exactly is 4.948698694711. The PBE and short-range LDA results appeared in [Gems, Issue 1](https://arxiv.org/abs/2611.38958).

## Hydrogen-like and helium-like ions

| Level | Paper | Status | Date |
|---|---|---|---|
| Relativistic LDA | [Relativistic local exchange of hydrogen-like ions as generalised hypergeometric functions](hydrogenic-ions/relativistic-lda/relativistic-local-exchange.pdf) | new | 27 Nov 2026 |
| LYP | [LYP correlation energy of two-electron ions: the local term as a trilogarithm and the high-density limit](hydrogenic-ions/lyp/lyp-correlation.pdf) | new | 26 Nov 2026 |

Both use nonrelativistic Slater 1s densities, so the relativistic forms are exact for the functional on that density, not for the atom.

## Rydberg atoms

| Level | Paper | Status | Date |
|---|---|---|---|
| Hartree–Fock integrals | [A Rydberg electron outside a 1s core: every coefficient of its penetration and exchange in Bessel functions](rydberg-atoms/hartree-fock/core-penetration-and-exchange.pdf) | new | 1 Dec 2026 |

## H₂⁺

| Level | Paper | Status | Date |
|---|---|---|---|
| Mixed: LSDA exchange, Thomas–Fermi | [LSDA exchange and Thomas–Fermi kinetic energy of the H₂⁺ LCAO density in closed form](h2plus/mixed/lsda-exchange-and-thomas-fermi.pdf) | new | 26 Nov 2026 |

## H₂

| Level | Paper | Status | Date |
|---|---|---|---|
| Exact functional | [The cost of freezing the density of a stretched hydrogen molecule](h2/exact-functional/frozen-density-dispersion.pdf) | priority open | 17 Dec 2026 |
| Exact functional, two orbitals | [An exact two-orbital Coulomb functional for the hydrogen molecule and helium hydride ion](h2/exact-functional/two-orbital-coulomb.pdf) | priority open | 17 Dec 2026 |
| Mixed: LSDA exchange, Thomas–Fermi, von Weizsäcker | [Exchange, Thomas–Fermi and von Weizsäcker energies of the H₂ promolecule and Heitler–London densities in closed form](h2/mixed/promolecule-and-heitler-london.pdf) | new | 29 Nov 2026 |
| Mixed: LSDA exchange, Thomas–Fermi, von Weizsäcker | [The H₂ triplet and the Eckart open-shell two-electron atoms](h2/mixed/triplet-and-eckart-atoms.pdf) | new | 29 Nov 2026 |

The Eckart paper also covers H⁻, He and Li⁺-like atoms, which share its Appell F₁ function with the H₂ triplet.

## H₃⁺

| Level | Paper | Status | Date |
|---|---|---|---|
| Exact functional, three orbitals | [A corner in the density functional of triangular H₃⁺ and a change of sign in its electric response](h3plus/exact-functional/triangle.pdf) | priority open | 17 Dec 2026 |

## H₄

| Level | Paper | Status | Date |
|---|---|---|---|
| Exact functional, four orbitals | [Three changes of spin in the density functional of square H₄](h4/exact-functional/square.pdf) | priority open | 17 Dec 2026 |

## O₂, SO and S₂

| Level | Paper | Status | Date |
|---|---|---|---|
| Exact functional, six electrons in four fixed π orbitals | [Spin and the density functional of a six-electron π shell in O₂, SO and S₂](o2/exact-functional/oxygen.pdf) | priority open | 17 Dec 2026 |

## Benzene

| Level | Paper | Status | Date |
|---|---|---|---|
| Exact functional, six π orbitals on the Kekulé density disc | [The density functional between the two Kekulé structures of benzene](benzene/exact-functional/benzene.pdf) | priority open | 17 Dec 2026 |

## F₂, ClF and Cl₂

| Level | Paper | Status | Date |
|---|---|---|---|
| Exact ensemble functional in STO-3G, all electrons (pp. 4–5) | [Cusps inside the density domain of chlorine monofluoride and chlorine](halogens/exact-functional/halogens.pdf) | priority open | 17 Dec 2026 |

## Closed-shell atom pairs

| Level | Paper | Status | Date |
|---|---|---|---|
| Mixed: Gordon–Kim (Thomas–Fermi, LDA exchange) | [Gordon–Kim energies of closed-shell atom pairs with unequal Slater exponents in closed form](closed-shell-pairs/mixed/gordon-kim-energies.pdf) | new | 30 Nov 2026 |

He₂, Li⁺–He, Be²⁺–He, Li⁺₂ and He–H⁻, for the promolecule and the frozen-determinant density, compared with the exact Pauli kinetic repulsion.

## Hubbard chains

| Level | Paper | Status | Date |
|---|---|---|---|
| Exact functional | [Exact learning of density functionals: Hubbard dimer and trimer, Hartree and PBE exchange](hubbard/exact-functional/learning-density-functionals.pdf) | dimer known; trimer new | 30 Nov 2026 |

The recovered polynomial equations are in the same folder: [two-site](hubbard/exact-functional/hubbard_2_sites.txt), [symmetric three-site](hubbard/exact-functional/hubbard_3_sites.txt) and [full three-site dual](hubbard/exact-functional/trimer_dual.txt). The paper also recovers the Hartree kernel and PBE exchange enhancement from integrated energies as calibrations.

## Hydrogen atom, more functionals

| Level | Paper | Status | Date |
|---|---|---|---|
| RPBE | [The RPBE exchange energy of the hydrogen atom as an incomplete gamma function](hydrogen/rpbe/rpbe-exchange.pdf) | value known; form probably known | 9 Dec 2026 |
| B86b | [The B86b exchange energy of the hydrogen atom in closed form](hydrogen/b86b/b86b-exchange.pdf) | new | 9 Dec 2026 |
| Mixed: GGA exchange | [Exchange energies of the hydrogen atom for the PBE, RPBE and SOGGA families in closed form](hydrogen/mixed/gga-exchange-family.pdf) | new forms of known values | 10 Dec 2026 |
| Mixed: meta-GGA exchange | [MS0, MS1, MS2 and MVS meta-GGA exchange of the hydrogen atom in closed form](hydrogen/mixed/meta-gga-exchange.pdf) | new forms of known values | 10 Dec 2026 |
| Mixed: kinetic GGAs | [Kinetic GGA energies of the hydrogen atom as inverse tangent integrals](hydrogen/mixed/kinetic-gga.pdf) | value known; form new | 9 Dec 2026 |
| Mixed: every GGA | [One Mellin–Barnes formula for the GGA energies of the hydrogen atom](hydrogen/mixed/gga-mellin-barnes.pdf) | standard method; the unification is new | 10 Dec 2026 |

RPBE exchange of hydrogen is −0.311187932264154 Ha and B86b −0.308901557072783 Ha. The family paper covers PBE, revPBE, PBEsol, XPBE, PBEfe, PBEmol, RPBE, SOGGA and SOGGA11, and gives PBEmol's μ as an exact root, 0.27583183887714557706. The Mellin–Barnes paper gives one residue formula for ∫t²e^(−at)(1 + xe^t)^(−p) dt, which covers the hydrogen GGA papers.

## Hydrogen-like and helium-like ions, more functionals

| Level | Paper | Status | Date |
|---|---|---|---|
| LDA correlation | [LDA correlation energies of exponential densities as polylogarithms at the roots of each functional](hydrogenic-ions/lda-correlation/exponential-density-polylogarithms.pdf) | new form | 9 Dec 2026 |
| PBE | [The high-density limits of PBE correlation for one- and two-electron ions in closed form](hydrogenic-ions/pbe/pbe-correlation-high-density-limit.pdf) | new form; value known approximately | 9 Dec 2026 |
| LYP | [The LYP gradient terms of two-electron ions through Tricomi's confluent hypergeometric function](hydrogenic-ions/lyp/lyp-gradient-terms.pdf) | new form | 10 Dec 2026 |
| Mixed: LSDA exchange, Thomas–Fermi | [LSDA exchange and Thomas–Fermi energies of hydrogenic orbital densities, and their thin-shell and Rydberg limits](hydrogenic-ions/mixed/orbital-densities.pdf) | elementary forms; limits probably new | 10 Dec 2026 |
| Mixed: Hartree, exact exchange, LSDA, Thomas–Fermi | [Hartree, exact exchange, LSDA exchange and Thomas–Fermi energies of a filled hydrogenic shell](hydrogenic-ions/mixed/filled-shells.pdf) | probably new | 10 Dec 2026 |

The LDA correlation paper covers PW92, VWN5, Hedin–Lundqvist, Wigner, Chachiyo and PZ81 on any density n₀e^(−βr). As ζ → ∞, PBE correlation of 1s² tends to −0.0478948225911 Ha and of 1s to −0.0058925007298 Ha. The LYP paper reproduces helium's −0.0438847786045984176198 Ha.

## Two-dimensional hydrogen

| Level | Paper | Status | Date |
|---|---|---|---|
| Mixed: exact exchange, Hartree, 2D LDA, Thomas–Fermi | [Exact exchange, Hartree and local functionals of filled shells of two-dimensional hydrogen](hydrogen-2d/mixed/filled-shells.pdf) | exchange sum fitted and checked on shells 26–34, not proven; probably new | 10 Dec 2026 |

## Hooke's atom

| Level | Paper | Status | Date |
|---|---|---|---|
| Hartree, exact exchange | [The Hartree energy of Hooke's atom in closed form](hookes-atom/hartree-fock/hartree-energy.pdf) | new closed form of a known number | 10 Dec 2026 |
| Hartree, exact exchange | [Hartree energy of the two-dimensional Hooke's atom in closed form](hookes-atom-2d/hartree-fock/hartree-energy.pdf) | probably new | 10 Dec 2026 |

For the exact k = 1/4 state, J = 1.03025039126029917532 Ha, with arctan √2. Both papers also treat the second exact state (ω = 1/10 in 3D, ω = 1/6 in 2D). For a two-electron singlet the exact exchange is −J/2.

## Harmonic oscillators

| System | Level | Paper | Status | Date |
|---|---|---|---|---|
| 1D | Thomas–Fermi | [The Thomas–Fermi kinetic energy of the filled one-dimensional oscillator](harmonic-oscillator-1d/thomas-fermi/filled-levels.pdf) | recurrence fitted, not proven; probably new | 10 Dec 2026 |
| 1D | Hartree, exact exchange | [Hartree and exact exchange of the filled one-dimensional oscillator with the linear kernel](harmonic-oscillator-1d/hartree-fock/linear-kernel.pdf) | probably new | 10 Dec 2026 |
| 2D | Mixed | [Hartree, exact exchange and LDA exchange of filled shells of the two-dimensional oscillator](harmonic-oscillator-2d/mixed/filled-shells.pdf) | probably new | 10 Dec 2026 |
| 3D | Mixed | [Hartree, exact exchange, LSDA exchange and Thomas–Fermi energies of a filled oscillator shell](harmonic-oscillator/mixed/filled-shells.pdf) | probably new | 10 Dec 2026 |
| 1D, 2D, 3D | Mixed: contact interaction | [First-order contact interaction energy of filled oscillator shells in one, two and three dimensions](harmonic-oscillator/mixed/contact-interaction.pdf) | 2D closed-shell result known; the rest probably new | 10 Dec 2026 |

The filled-shell energies are finite sums derived from Mehler's kernel, with recurrences, generating functions in complete elliptic integrals and large-N expansions whose constants are identified to 20 digits or more. In the 3D, 2D and 2D-hydrogen shells the exchange logarithm comes with γ + 6 log 2 or γ + 4 log 2.

## Landau levels

| Level | Paper | Status | Date |
|---|---|---|---|
| Mixed: Hartree, exact exchange, 2D LSDA | [Hartree and exact exchange of the filled lowest-Landau-level droplet](landau-level/mixed/filled-droplet.pdf) | recurrences checked to N = 160, not proven; probably new | 10 Dec 2026 |

The ν = 1 droplet of N electrons has E_x = −√(π/8)N + (√2/2π)N^(1/2) + …, and 2D LSDA exchange tends to 16/(3π^(3/2)) = 0.9578 of exact. The paper also treats the Landau levels n = 1 to 6.

## Spherical box

| Level | Paper | Status | Date |
|---|---|---|---|
| Mixed: self-energy, LSDA exchange, Thomas–Fermi | [Self-energy, LSDA exchange and Thomas–Fermi energy of s states in a spherical box](spherical-box/mixed/s-states.pdf) | probably new | 10 Dec 2026 |

## Hubbard chains and rings

| Level | Paper | Status | Date |
|---|---|---|---|
| Exact functional | [Exact density functionals of two electrons on Hubbard chains and rings](hubbard/exact-functional/chains-and-rings.pdf) | new | 9 Dec 2026 |

The exact functionals of symmetric 4-, 5- and 6-site chains are polynomials of degree 20, 34 and 48 in F, and of 3- to 6-site rings of degree 10, 28, 40 and 78. They are in the same folder: [4](hubbard/exact-functional/hubbard_4_sites.txt), [5](hubbard/exact-functional/hubbard_5_sites.txt) and [6 sites](hubbard/exact-functional/hubbard_6_sites.txt); rings of [3](hubbard/exact-functional/ring_3.txt), [4](hubbard/exact-functional/ring_4.txt), [5](hubbard/exact-functional/ring_5.txt) and [6](hubbard/exact-functional/ring_6.txt) sites.

## General, more results

| Level | Paper | Status | Date |
|---|---|---|---|
| Mixed: self-energy, LSDA exchange | [Self-energy and LSDA exchange of highly excited s states in power-law potentials, and of oscillator circular states](general/mixed/excited-s-states.pdf) | elementary; constants probably new | 10 Dec 2026 |

## General

Results for a class of densities rather than one system.

| Level | Paper | Status | Date |
|---|---|---|---|
| Short-range LDA | [Short-range LDA exchange of the densities n₀e^(−ar^p): a hypergeometric family and a non-D-finite Gaussian case](general/sr-lda/power-law-densities.pdf) | new | 26 Nov 2026 |
| Exact functional | [Searching for a continuum Coulomb correlation functional](general/exact-functional/continuum-coulomb-correlation.pdf) | new bounds | 30 Nov 2026 |
| Exact functional | [Correlation bounds for nonspherical two-electron densities](general/exact-functional/nonspherical-two-electron-bounds.pdf) | new bounds | 30 Nov 2026 |
| Exact functional | [The Coulomb functional on overlapping two-electron densities](general/exact-functional/overlapping-two-electron-densities.pdf) | new | 30 Nov 2026 |
| Exact functional | [Exact functionals for coupled fragments](general/exact-functional/coupled-fragments.pdf) | new | 30 Nov 2026 |
| Exact functional | [A convergent fixed-density functional and connected Coulomb dispersion at every finite order](general/exact-functional/connected-coulomb-dispersion.pdf) | new | 30 Nov 2026 |
| Exact functional | [A two-variable calibration for the radial two-electron Lieb–Oxford constant](general/exact-functional/radial-lieb-oxford.pdf) | new | 1 Dec 2026 |

The Lieb–Oxford paper fixes the radial two-electron constant to seven decimal places, 1.701363854561 < Λ ≤ 1.701363865.

