---
name: openspec-onboard
description: "Utiliser pour guider un développeur dans un premier cycle OpenSpec complet, avec explications et pauses de confirmation à chaque étape."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Découvrir OpenSpec par un changement réel

Cette adaptation Misa non officielle conserve l’objectif pédagogique d’`openspec-onboard` v2.3.0 : guider l’utilisateur à travers un cycle réel, en mode fichiers et sans CLI. Ne pas simuler de commande ni prétendre lancer une validation automatisée.

## Parcours guidé

1. **Préflight et choix.** Vérifier les règles locales et demander le root si absent/ambigu. Si aucun root standard `spec-driven` n’existe, expliquer que `/openspec-init` est facultatif et s’arrêter; ne jamais initialiser implicitement. Avec un root valide, repérer en lecture seule de petites améliorations observables ou demander le sujet à l’utilisateur. Si le sujet est trop vaste, proposer de le découper sans le forcer.
2. **Explorer.** Examiner uniquement les éléments nécessaires et autorisés du code/specs/tests. Montrer brièvement ce qui est trouvé, clarifier le résultat voulu et le périmètre, puis proposer un petit changement réel. S’arrêter à cette étape et attendre l’accord de poursuivre.
3. **Créer le changement.** Après l’accord, lancer le flux `openspec-new-change` pour le scaffold seul. Respecter ses contrôles, sa confirmation, les chemins et la métadonnée `.openspec.yaml`. Montrer le nom, le chemin et la structure. S’arrêter et demander si l’utilisateur veut rédiger la proposition.
4. **Rédiger et revoir le plan.** Avancer un artefact à la fois avec `openspec-continue-change`, dans l’ordre proposition, deltas de specs, design si justifié, puis tâches. Montrer chaque brouillon avant écriture et attendre l’approbation; une confirmation ne couvre que l’artefact annoncé. Si l’utilisateur préfère produire le plan complet en lot, utiliser `openspec-propose` et demander une confirmation couvrant ses destinations exactes. Utiliser les contrats v2.3.0 et les règles locales. Le plan complet ne modifie pas le code. S’arrêter avec l’état et demander explicitement si l’utilisateur veut commencer l’implémentation.
5. **Implémenter.** Ne lancer `openspec-apply-change` qu’après une demande explicite d’implémentation et l’autorisation requise. Suivre une tâche à la fois, preuve avant case cochée; s’arrêter aux blocages et respecter tous les prérequis, exclusions et restrictions du dépôt.
6. **Vérifier et archiver.** Après implémentation, proposer `openspec-verify-change` en lecture seule. N’archiver que si l’utilisateur le demande; suivre `openspec-archive-change` qui demande le choix de synchronisation des deltas et la confirmation du déplacement. Ne jamais archiver automatiquement.
7. **Récapituler.** Résumer uniquement les phases réellement effectuées, les fichiers et preuves vérifiables, ce qui reste et la prochaine skill possible. Ne pas déclarer achevée ou archivée une étape non exécutée.

Chaque création/modification doit respecter les confirmations prévues par les workflows appelés; `/openspec-onboard` n’accorde pas à lui seul une autorisation générale d’écriture ou de code. Les schémas personnalisés, stores et actions lifecycle sont hors support : s’ils sont visibles, arrêter l’étape concernée et expliquer la limite au lieu de deviner.
