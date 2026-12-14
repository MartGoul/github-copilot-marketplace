---
name: openspec-archive-change
description: "Utiliser lorsqu’on demande d’archiver un changement OpenSpec individuel déjà terminé ou dont l’incomplétude doit être arbitrée."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Archiver un changement

Cette adaptation Misa non officielle archive un changement du schéma OpenSpec v2.3.0 `spec-driven` par déplacement de fichiers. Aucun CLI, root implicite ou suppression par remplacement.

1. Exiger une demande explicite d’archivage et confirmer le root et le changement exact. Vérifier les règles locales, `config.yaml` (`schema: spec-driven`) et `.openspec.yaml`; arrêter si la structure est personnalisée.
2. Lire tous les artefacts du changement, les tâches, les deltas et les specs courantes concernées. Évaluer la complétude : présence et cohérence de la proposition, des deltas, du design lorsqu’il est justifié, des tâches numérotées et critères, état des cases et preuves accessibles. Ne pas assimiler une case cochée sans preuve à une tâche vérifiée. Signaler clairement les éléments incomplets et demander s’il faut compléter, archiver malgré l’incomplétude ou annuler; ne pas déplacer avant réponse.
3. Annoncer chaque delta à synchroniser et ses effets précis sur les specs actuelles. Demander explicitement « synchroniser les deltas avant archivage : oui ou non ? ». Si oui, suivre `openspec-sync-specs`; résoudre ses conflits et confirmations de suppression avant de continuer. Si non, préserver les specs courantes et signaler que les deltas resteront non synchronisés dans l’archive.
4. Construire la destination `openspec/changes/archive/YYYY-MM-DD-<nom>/`, où la date vient du contexte fourni. Vérifier qu’elle n’existe pas et que source/destination restent dans le root sans lien/jonction sortant. Lire le contenu à déplacer. En cas de collision, conflit, chemin incertain ou impossibilité de déplacer sans risque, arrêter sans écraser et sans solution de contournement destructive.
5. Présenter l’état de complétude, le choix de synchronisation, les chemins source/destination et le contenu du déplacement; demander une confirmation explicite couvrant le déplacement exact. Après confirmation seulement, déplacer le dossier entier, sans modifier les artefacts ni supprimer/écraser une cible. Si l’utilisateur choisit de compléter ou si une confirmation manque, s’arrêter.
6. S’arrêter après le déplacement et rapporter l’archive, l’état de sync et la validation manuelle de complétude/chemin réellement faite. Ne jamais prétendre avoir exécuté `validate`.
