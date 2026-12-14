---
name: sdd-explore
description: Explorer un besoin flou avant de spécifier (brainstorming). Utiliser quand l'objectif, le périmètre ou les contraintes ne sont pas clairs. Produit proposal.md.
---

# Explorer

Objectif : transformer une idée en proposition claire, avant toute spécification ou ligne de code.

## Démarche

1. **Comprendre le contexte** : lire le code et les specs courantes concernées (`current/`) et, si utile, appliquer `sdd-consult` pour voir comment un autre projet a traité le sujet.
2. **Poser les questions une à la fois**, en privilégiant les choix fermés. Couvrir : problème, utilisateurs, contraintes, hors périmètre, critères de réussite.
3. **Proposer 2 ou 3 approches** avec avantages, inconvénients et une recommandation motivée.
4. **Valider** l'approche retenue avec l'utilisateur avant d'écrire.

## Artefact : `proposal.md`

Créer `SPEC-AAAAMMJJ-<nom>/proposal.md` (voir `using-misa-sdd` pour l'emplacement) :

```markdown
# <Titre>

## Pourquoi
Problème ou opportunité, en quelques phrases.

## Ce qui change
- Liste concise des changements de comportement.

## Hors périmètre
- Ce qui n'est volontairement pas traité.

## Impact
Capacités, composants et projets touchés.

## Approche retenue
Choix et alternatives écartées.

## Questions ouvertes
- ...
```

## Sortie

Aucune implémentation à cette étape. Terminer en proposant `sdd-specify`.
