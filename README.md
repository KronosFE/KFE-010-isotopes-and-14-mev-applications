# KFE-010: The Medical-Isotope Mission of a Compact Spherical-Tokamak Breeder: Mo-99, Targeted-Alpha Emitters, and Byproduct Isotope Co-Production on a 14 MeV Neutron Source

- **Paper:** [10.5281/zenodo.24546756](https://doi.org/10.5281/zenodo.24546756)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The public record of the isotope-production and materials-qualification missions of Hyperion, a compact spherical-tokamak breeder. From a frozen operating point (85.04 MW, Q = 3.076, source strength 3.01e19 n/s, first-wall fast flux 7.0e14 n/cm2/s), a first-wall natural-Mo target delivers a fission-free molybdenum-99 route at 1,981 Ci per 100 g after 14 days (near the 2,041 Ci saturation), a genuine fusion-spectrum materials-qualification volume of 21.6 L at 10 dpa/fpy (315x IFMIF, 630x IFMIF-DONES), and scoped targeted-alpha and byproduct isotope routes. All outputs are booked as capability. Public baseline only: no financial, supply-chain, or intellectual-property content, and no net-electricity claim.

## What is in this repository

| Path | Contents |
|---|---|
| [`the-medical-isotope-mission-of-a-compact-spherical-tokamak.pdf`](the-medical-isotope-mission-of-a-compact-spherical-tokamak.pdf) | The paper, print-clean PDF |
| [`the-medical-isotope-mission-of-a-compact-spherical-tokamak.html`](the-medical-isotope-mission-of-a-compact-spherical-tokamak.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-010%20%E2%80%94%20isotopes-and-14-mev-applications/the-medical-isotope-mission-of-a-compact-spherical-tokamak.html)) |
| [`KFE-010_package/`](KFE-010_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-010_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-010_LICENSE-DATA`](KFE-010_package/KFE-010_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-010_package
sh KFE-010_verify.sh       # check every file against its SHA-256 checksum
sh KFE-010_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-010_REPRODUCE.md`](KFE-010_package/KFE-010_REPRODUCE.md).
Provenance and validation: [`KFE-010_PROVENANCE.md`](KFE-010_package/KFE-010_PROVENANCE.md).
Field definitions: [`KFE-010_DATA_DICTIONARY.md`](KFE-010_package/KFE-010_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *The Medical-Isotope Mission of a Compact Spherical-Tokamak Breeder: Mo-99, Targeted-Alpha Emitters, and Byproduct Isotope Co-Production on a 14 MeV Neutron Source*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546756

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
