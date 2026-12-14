---
name: openspec-ff-change
description: "Utiliser pour produire en une passe les artefacts de plan d’un changement OpenSpec clairement défini, sans toucher au code."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Planifier en une passe

Cette adaptation Misa non officielle reproduit le parcours accéléré du schéma OpenSpec v2.3.0 `spec-driven` en mode fichiers : elle produit tout le plan nécessaire puis s’arrête avant l’implémentation. Aucun CLI, test ou tâche cochée.

1. Vérifier que l’utilisateur demande explicitement un plan complet en une passe et que le besoin est suffisamment défini. Si non, explorer ou poser les questions manquantes; ne pas faire de suppositions structurantes.
2. Confirmer le root exact. Vérifier les consignes locales, `openspec/config.yaml` (`schema: spec-driven`), `specs/`, `changes/` et `changes/archive/`. Ne pas créer un root manquant. Tout schéma autre que `spec-driven`, store personnalisé ou lifecycle visible entraîne l’arrêt avant interprétation.
3. Lire les specs courantes concernées et tous les artefacts existants du changement. Choisir/confirmer le nom kebab-case unique et le dossier plat sous `changes/`. Établir la liste des fichiers exacts : `.openspec.yaml`, `proposal.md`, un delta par capability concernée, `design.md` uniquement si justifié, et `tasks.md`.
4. Présenter la liste des écritures et demander confirmation si la demande n’autorise pas déjà clairement ce lot. Avant chaque écriture, vérifier que le chemin normalisé est sous le root, sans traversal ni lien symbolique/jonction sortant; lire chaque cible et refuser collision ou écrasement. Toute suppression ou résolution de conflit demande une confirmation distincte.
5. Produire les artefacts : `.openspec.yaml` avec `schema: spec-driven` et `created: YYYY-MM-DD`; proposition avec exactement `Why`, `What Changes`, `Capabilities` (`New`, `Modified`) et `Impact`; deltas avec en-têtes ADDED/MODIFIED/REMOVED/RENAMED, `## Purpose` uniquement pour une nouvelle capability, `### Requirement`/`#### Scenario`, `WHEN`/`THEN`, bloc entier pour MODIFIED, `Reason`/`Migration` pour REMOVED, `FROM`/`TO` pour RENAMED. Ajouter un design seulement lorsque nécessaire, avec les sections standard `Context`, `Goals / Non-Goals`, `Decisions`, `Risks / Trade-offs`, `Migration Plan`, `Open Questions`. Terminer par des tâches ordonnées `- [ ] N.M` sous des titres `##` numérotés, chacune assortie d’un critère de vérification.
6. Préserver tout contenu non concerné, ne précocher aucune tâche et ne pas modifier le code. Effectuer une « validation manuelle finale » des renvois, exigences, scénarios, tâches et chemins; ne pas prétendre lancer `validate`. Rapporter les limites, puis s’arrêter avant toute implémentation.
