---
name: sdd-review
description: Revue de code d'un changement terminé, par rapport à sa spécification, à la sécurité et aux conventions. Utiliser après sdd-verify, avant fusion ou archivage.
---

# Revoir

Objectif : un regard critique et factuel sur le diff, en lecture seule, avant la fusion.

## Démarche

1. Lire `proposal.md`, les deltas de `specs/` et `tasks.md`, puis le diff complet.
2. Passer les axes suivants et noter chaque constat avec fichier et ligne.

## Axes de revue

- **Conformité** : chaque exigence et scénario est implémenté ; rien n'est ajouté hors périmètre.
- **Tests** : ils décrivent le comportement, échouent sans le code, ne dépendent pas de l'ordre ni de l'environnement.
- **Sécurité** : validation des entrées, injection, XSS, contrôle d'accès, gestion des erreurs sans fuite d'information, absence de secret ou de chaîne de connexion dans le code.
- **Robustesse** : cas limites, valeurs nulles, ressources libérées, accès asynchrones corrects.
- **Lisibilité et conventions** : noms, taille des méthodes, cohérence avec le code voisin, conventions du projet et instructions de langage chargées.
- **Compatibilité** : pas de rupture pour le code existant non visé.

## Rapport

Classer les constats :

- **Bloquant** : à corriger avant fusion (bug, faille, exigence manquante).
- **Important** : à corriger ou à justifier.
- **Suggestion** : amélioration facultative.

Terminer par un verdict : approuvé, approuvé avec réserves, ou à corriger.

## Règles

- Ne pas modifier le code pendant la revue ; proposer, puis corriger après accord.
- Chaque constat explique le risque et propose une correction.
- Si la revue demande des corrections, repasser par `sdd-implement-tdd` puis `sdd-verify`.

## Sortie

Une fois approuvé, proposer `sdd-archive`.
