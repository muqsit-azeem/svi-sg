# Sound Value Iteration for Stochastic Games: Benchmarks

Benchmark models used in the experimental evaluation of

> M. Azeem, J. Křetínský, M. Weininger. *Sound Value Iteration for Simple Stochastic Games* (journal version).
> Extended version of the GandALF 2025 paper, EPTCS 428, doi:[10.4204/EPTCS.428.4](https://doi.org/10.4204/EPTCS.428.4).

Permanent link: <https://w3id.org/svi-sg>

## Contents

All models are in the [PRISM-games](https://www.prismmodelchecker.org/games/) language.

### `models/real/` (case studies)

| Model | Files | Properties used |
|---|---|---|
| cdmsn | `cdmsn.prism`, `cdmsn.props` | all |
| cloud | `cloud_5.prism`, `cloud_6.prism`, `cloud.props` | all |
| mdsm | `mdsm.prism`, `mdsm.props` | 1, 2 |
| team-form | `team-form-3.prism`, `team-form-4.prism`, `team-form.props` | all |
| AV | `AV10_10.prism`, `AV15_15.prism`, `AV.props` | 1, 3 |
| charlton | `charlton.prism`, `charlton.props` | 1, 2 |
| dice | `dice50.prism`, `dice.props` | 1 |
| hallway | `hallway10_10.prism`, `hallway.props` | 1, 2 |
| adt | `adt-infect.prism`, `adt-infect.props` | 2 |

### `models/handcrafted/` (handcrafted models)

| Model | Files | Parameters used |
|---|---|---|
| haddad-monmege (hm) | `haddad-monmege-SG.pm`, `haddad-monmege.prctl` | `N=5,10,20,30`, `p=0.5` |
| BigMec | `BigMec.prism`, `BigMec.props` | `N=100,1000` |
| ManyMecs | `ManyMecs.prism`, `ManyMecs.props` | `N=100,1000` |
| dice50MEC | `dice50MEC.prism`, `dice.props` | property 1 |

Example invocation with PRISM-games:

```
prism models/handcrafted/BigMec.prism models/handcrafted/BigMec.props -const N=100
```

## Sources

The models in `models/real/` and `models/handcrafted/` are taken from the benchmark collection at
<https://github.com/MWeininger/Algorithms-For-Stochastic-Games> (MIT License, see `LICENSE`).

- cdmsn, cloud, mdsm, team-form, charlton, dice and adt are distributed with PRISM-games 3
  or available on the [PRISM-games case-study website](https://www.prismmodelchecker.org/games/casestudies.php).
- AV and hallway are the models used in [arXiv:2005.04018](https://arxiv.org/abs/2005.04018).
- haddad-monmege is the adversarial model for value iteration from Haddad and Monmege (TCS 2018).
- BigMec, ManyMecs and dice50MEC are handcrafted models with end components.
  dice50MEC prepends the dice model with a single end component.

### `models/mdp/` (MDP benchmarks)

The MDP benchmarks are from the Quantitative Verification Benchmark Set (QVBS),
<https://qcomp.org/benchmarks/>, copied from <https://github.com/ahartmanns/qcomp>
(folder `benchmarks/mdp/`, without the JANI files) under the
[CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/) license.
The models are consensus, csma, firewire, firewire_abst, firewire_dl, ij, pacman, philosophers-mdp,
pnueli-zuck, rabin, wlan, wlan_dl, zeroconf and zeroconf_dl.
Each folder contains an `index.json` with the original authors, references and parameters.
The same models are also part of the replication package by T. Quatmann,
doi:[10.5281/zenodo.7695316](https://doi.org/10.5281/zenodo.7695316).

Please cite the original sources when using these models.
