---
name: sdd-archive
description: Archiver un changement terminé en fusionnant ses deltas dans les specs courantes. Utiliser quand le code est vérifié, revu et fusionné.
---

# Archiver

Objectif : faire de la spec du changement la nouvelle vérité du projet, puis ranger le dossier du changement.

## Prérequis

- `sdd-verify` passé et `sdd-review` approuvé.
- Toutes les tâches de `tasks.md` sont cochées.
- Faire l'archivage dans une branche et une pull request courtes et séparées, pour limiter les conflits sur `current/`.

## Démarche

1. Confirmer avec l'utilisateur le changement à archiver.
2. Pour chaque `specs/<capacité>/spec.md` du changement :
   - **ADDED** : ajouter l'exigence dans `current/<capacité>/spec.md` (créer le fichier si la capacité est nouvelle, avec un titre et une courte introduction) ;
   - **MODIFIED** : remplacer le texte de l'exigence du même nom ;
   - **REMOVED** : supprimer l'exigence du même nom.
3. Contrôler la spec courante obtenue : pas de doublon, pas d'exigence orpheline, chaque exigence garde ses scénarios.
4. Déplacer le dossier `SPEC-AAAAMMJJ-<nom>/` vers `archive/` sans le modifier.
5. Résumer : capacités mises à jour, exigences ajoutées, modifiées et retirées.

## Règles

- Si un nom d'exigence `MODIFIED` ou `REMOVED` est introuvable dans la spec courante, s'arrêter et signaler l'écart au lieu de deviner.
- Ne jamais supprimer un changement : il va dans `archive/`.
- Ne pas toucher aux dossiers d'autres changements en cours.
