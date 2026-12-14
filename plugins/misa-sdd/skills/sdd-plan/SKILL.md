---
name: sdd-plan
description: Découper un changement spécifié en tâches courtes, ordonnées et vérifiables dans tasks.md. Utiliser quand les specs sont validées et avant d'écrire du code.
---

# Planifier

Objectif : produire `tasks.md`, une liste de tâches que l'on peut exécuter une à la fois, chacune avec sa preuve.

## Démarche

1. Relire `proposal.md`, les deltas de `specs/` et `design.md`.
2. Repérer dans le code les fichiers à créer ou modifier ; ne pas supposer, lire.
3. Découper en tâches de quelques minutes à une heure, **chacune reliée à un scénario** de la spec.
4. Ordonner pour que le système reste compilable et testable après chaque tâche.
5. Faire valider le plan avant d'implémenter.

## Format de `tasks.md`

```markdown
# Tâches — <Titre>

## 1. <Groupe>
- [ ] 1.1 <Action précise> — fichiers : `chemin/Fichier.cs` — couvre : <Requirement / Scenario>
  - Test : <nom du test à écrire>
  - Preuve : <commande ou constat attendu>
- [ ] 1.2 ...

## 2. Vérification finale
- [ ] 2.1 Build et tests complets verts
- [ ] 2.2 Chaque scénario de la spec a un test
```

## Règles

- Une tâche = un comportement testable, pas « implémenter le module ».
- Écrire le nom des fichiers et des tests prévus.
- Pas de tâche sans lien avec une exigence ; une exigence sans tâche est un oubli.
- Signaler les dépendances entre tâches et les risques.

## Sortie

Terminer en proposant `sdd-implement-tdd`.
