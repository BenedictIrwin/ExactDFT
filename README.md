# ExactDFT

**Exact results for density functionals, found by reverse engineering them from exact numbers.**

A density functional assigns an energy to a whole electron density. Approximate functionals (LDA, PBE, SCAN, B97, LYP, range-separated hybrids) are usually evaluated numerically on a grid, and the exact functional is known only for a few model systems. This repository collects working papers that go the other way. We compute long runs of high-precision numbers, such as a functional's energy on a family of densities, a moment of its integrand or a sequence of two-electron integrals, and [Vitrify Exact Learning](https://arxiv.org/abs/2611.30886) works backwards from them to the differential equation, recurrence or closed form that produces them. Each result is then checked on values it was not shown and, where possible, derived by hand.

Every paper states what is proved, what is computed exactly and what is checked numerically, and what the earlier literature already had. The *status* column gives the result of our literature search when the paper was written: **new** means a partial search found no earlier statement of the result; **known** means the result, or its main input, is in the literature and the paper adds a new form, a check or a correction.

## Layout

Papers are filed by the system the density describes, then by the level of theory:

    <system>/<level of theory>/<result>.pdf
    <system>/mixed/<result>.pdf          results that combine several functionals on one density
    general/<level of theory>/<result>.pdf   results for a class of densities or for any density

The density model (LCAO, promolecule, Heitler–London, frozen determinant) is part of the result's name. A new system, functional or result adds a folder or a file without moving the existing ones.

| System | Levels of theory |
|---|---|
| [hydrogen](#hydrogen-atom) | PBE, SCAN, B97, short-range LDA, Hartree–Fock integrals |
| [hydrogenic-ions](#hydrogen-like-and-helium-like-ions) | relativistic LDA, LYP |
| [rydberg-atoms](#rydberg-atoms) | Hartree–Fock integrals |
| [h2plus](#h₂) | mixed: LSDA exchange and Thomas–Fermi |
| [h2](#h₂-1) | mixed: LSDA exchange, Thomas–Fermi and von Weizsäcker |
| [closed-shell-pairs](#closed-shell-atom-pairs) | mixed: Gordon–Kim |
| [hubbard](#hubbard-chains) | exact functional |
| [general](#general) | short-range LDA, exact functional |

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
| Mixed: LSDA exchange, Thomas–Fermi, von Weizsäcker | [Exchange, Thomas–Fermi and von Weizsäcker energies of the H₂ promolecule and Heitler–London densities in closed form](h2/mixed/promolecule-and-heitler-london.pdf) | new | 29 Nov 2026 |
| Mixed: LSDA exchange, Thomas–Fermi, von Weizsäcker | [The H₂ triplet and the Eckart open-shell two-electron atoms](h2/mixed/triplet-and-eckart-atoms.pdf) | new | 29 Nov 2026 |

The Eckart paper also covers H⁻, He and Li⁺-like atoms, which share its Appell F₁ function with the H₂ triplet.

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

