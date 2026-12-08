# Contrat d’intégration Aetherion — PRISM 0.1.0

## Statut et périmètre

Ce contrat expose le noyau PRISM 0.1.0 comme un composant local, déterministe et borné. Il ne transforme pas PRISM en agent autonome, scanner cyber, moteur DeFi ou service réseau. La version de référence auditée est la branche `release/prism-reference-0.1.0-aetherion-contract`, issue de `finalization/prism-complete` au commit `fb111e3d9d3b29239c188f0ecc5409eab9471140`.

Aetherion doit pouvoir désactiver PRISM ou remplacer cet adaptateur sans modifier CIEL et sans dépendance circulaire. PRISM ne reçoit aucune permission Aetherion et ne peut pas exécuter d’action externe.

## Interfaces disponibles

### Interface Python locale

Les contrats principaux sont :

- `prism.reference.FiniteProblem(hypotheses, observations)` ;
- `prism.reference.FiniteProblem.initial_state()` ;
- `prism.reference.FiniteProblem.apply(state, observation_id, value)` ;
- `prism.reference.certified_stop(problem, state)` ;
- `prism.reference.abstain(problem, state, reason)` ;
- `prism.verifier.verify_certificate(problem, certificate)` ;
- `prism.adaptive.run_adaptive(generated, selector)` pour le runner adaptatif borné.

Les modèles sont des dataclasses immuables ou des objets contrôlés par le noyau. Une intégration doit traiter les exceptions `ValueError`, `KeyError` et les résultats `ABSTAIN`/`INVALID_INSTANCE` comme des sorties métier explicites, jamais comme un succès implicite.

### Interface CLI JSON offline

Commande de décision :

```bash
python -m prism run problem.json --evidence '{"observation_id":"value"}'
```

Commande de vérification :

```bash
python -m prism verify-certificate problem.json certificate.json
```

La CLI n’utilise ni réseau, ni LLM, ni service persistant. Elle retourne du JSON structuré et un code non nul lorsque la décision ne peut pas être certifiée ou que l’entrée est invalide.

## Entrée `problem.json`

```json
{
  "hypotheses": [
    {
      "id": "h1",
      "observations": {"a": "0", "b": "1"},
      "decision": "accept"
    }
  ],
  "observations": [
    {"id": "a", "cost": 1.0},
    {"id": "b", "cost": 2.0}
  ]
}
```

Garanties d’entrée : les hypothèses et observations doivent être non vides, les identifiants uniques, chaque hypothèse doit déclarer toutes les observations, et les coûts doivent être des nombres finis non négatifs. Les booléens, chaînes et structures ne sont pas coercés en coûts.

## Sortie de décision

La sortie comprend notamment :

- `status` : `CERTIFIED_DECISION`, `ABSTAIN` ou `INVALID_INSTANCE`/`ERROR` ;
- `decision` si et seulement si elle est certifiée ;
- `certificate` avec hypothèses compatibles, évidence et portée ;
- `state.evidence` et `state.compatible_hypotheses` ;
- `state.cost` par composant ;
- `reason` pour abstention ou rejet.

Une certification signifie seulement que la décision est invariante sur la classe finie d’hypothèses déclarée et que le certificat a été recalculé par le vérificateur. Elle ne prouve pas que cette classe contient la réalité externe.

## Vérification et confiance

Aetherion doit transmettre le problème déclaré et le certificat reçu à `verify_certificate` ou à la commande `verify-certificate`. Il ne doit pas accepter un champ `decision` seul comme preuve. Les contrôles vérifient notamment les identifiants, doublons, observations autorisées, compatibilité recomputée et invariance de décision.

Le champ de portée est `declared_hypothesis_class`. Toute autre portée doit être rejetée.

## Dépendances et défaillance

PRISM 0.1.0 n’a pas de dépendance runtime obligatoire et peut être installé offline. L’adaptateur Aetherion doit prévoir :

- absence du paquet : fonctionnalité PRISM indisponible, Aetherion continue en mode dégradé ;
- erreur d’entrée : rejet structuré et journalisation par Aetherion ;
- `ABSTAIN` : clarification, collecte d’évidence ou décision externe contrôlée ;
- certificat invalide : rejet et incident de validation ;
- dépassement de temps du processus CLI : terminaison contrôlée par Aetherion, sans interpréter l’absence de sortie comme succès.

PRISM ne persiste pas d’état général, ne reprend pas une mission et ne déclenche pas de permission. Le checkpoint et la reprise relèvent de l’orchestrateur appelant.

## Coûts et déterminisme

Les coûts PRISM sont des unités abstraites déclarées par l’adaptateur. Ils ne doivent pas être additionnés à des secondes, dollars, énergie ou tokens sans calibration explicite. Pour une entrée donnée et un ordre d’évidence donné, le noyau de référence est déterministe ; le temps mur est un diagnostic dépendant de la machine.

## Limites acceptées pour 0.1.0

Sont hors contrat : graphes structurels généraux, composition universelle de transformations, invalidation/checkpoint général, sémantique probabiliste, validation de systèmes externes, efficacité cyber/DeFi et revendication de supériorité universelle.

## Compatibilité Aetherion

Le contrat est un fichier documentaire et un adaptateur à écrire côté Aetherion. Il n’ajoute aucune importation Aetherion dans PRISM et ne crée aucune dépendance vers CIEL. Les deux systèmes peuvent être indisponibles indépendamment.
