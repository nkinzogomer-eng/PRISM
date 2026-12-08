# PRISM 0.1.0 — Validation de référence

Date d’exécution : 2026-12-08  
HEAD testé : `fb111e3d9d3b29239c188f0ecc5409eab9471140`  
Environnement : Python 3.12.3, Linux 6.18.38, aarch64, worktree propre

## Tests unitaires

Commande :

```bash
python3 -m unittest discover -s tests -v
```

Résultat réel :

```text
Ran 73 tests in 3.011s
OK (expected failures=1)
```

L’échec attendu est le test de monde omis/misspecification documenté. Aucun échec inattendu.

## Installation offline et CLI

Commande :

```bash
python3 -m venv /tmp/prism-current-venv
/tmp/prism-current-venv/bin/python -m pip install --no-index --no-deps --no-build-isolation .
/tmp/prism-current-venv/bin/prism --help
```

Résultat : build wheel réussi, `prism-scm-0.1.0` installé, aide CLI exécutée avec succès. Aucun téléchargement de dépendance ou accès réseau requis.

## Expérience Phase 2

Commande :

```bash
python3 scripts/run_phase2_reference.py --runs 100 --outdir /tmp/prism-current-validation/phase2
```

Résultat : `status: PASS`, `runs_per_seeded_family: 100`. Les vérifications indépendantes et la préservation de l’optimum déclaré passent.

## Expérience Phase 3

Commande :

```bash
python3 scripts/run_phase3_controlled.py --runs 100 --outdir /tmp/prism-current-validation/phase3
```

Résultat : `status: PASS`, `runs_per_regime: 100`. Les ensembles de décisions, les vérificateurs indépendants et les coûts exacts déclarés passent dans les régimes contrôlés.

## Interprétation

Ces résultats valident le noyau fini, déterministe et model-relative. Ils ne valident pas une vérité externe, une autonomie générale, une efficacité cyber/DeFi, une performance portable ou un moteur structurel général.

## Évaluation

**CONDITIONALLY READY** pour intégration Aetherion via le contrat découplé de [`docs/aetherion-integration-contract.md`](../docs/aetherion-integration-contract.md), sous réserve que l’appelant respecte la portée `declared_hypothesis_class`, traite l’abstention comme une sortie normale et fournisse lui-même la persistance, le timeout et la gestion de disponibilité.
