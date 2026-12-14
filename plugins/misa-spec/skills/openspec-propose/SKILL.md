---
name: openspec-propose
description: "Utiliser quand le besoin de changement OpenSpec est clair et qu’il faut rédiger sa proposition et son plan sans implémenter le code."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Proposer un changement

Cette skill rédige en une passe l’intégralité du plan du changement pour le schéma standard OpenSpec v2.3.0 `spec-driven`, selon l’adaptation Misa non officielle en mode fichiers. Elle est planning-only : aucun code, test, tâche cochée ou CLI.

## Sélection avant écriture

1. S’assurer que la demande décrit un changement assez clair. Si objectifs ou périmètre restent ambigus, passer par `openspec-explore` et s’arrêter avant le plan complet.
2. Faire confirmer le root exact. Vérifier les règles locales, puis le root standard : `openspec/config.yaml` avec `schema: spec-driven`, ainsi que `specs/`, `changes/` et `changes/archive/`. Si absent, ne pas le créer; proposer l’étape d’initialisation. Si schéma/store/lifecycle personnalisé est visible, arrêter l’interprétation concernée.
3. Lire la proposition/conception/deltas/tâches déjà présents pour le changement, les specs courantes liées et les artefacts nécessaires au nommage. Choisir un nom kebab-case unique pour un dossier plat directement sous `changes/`.
4. Déterminer et annoncer exactement toutes les destinations à créer : `.openspec.yaml`, `proposal.md`, les deltas `specs/<capability>/spec.md`, `design.md` seulement si nécessaire, et `tasks.md`. Résoudre chaque chemin, vérifier l’absence de collision, l’absence de lien sortant et le confinement au root. Si le changement existe déjà, la tâche devient une reprise/révision ciblée, pas un écrasement. Demander confirmation couvrant le lot exact si la demande n’autorise pas déjà clairement ces écritures.

## Produire le plan complet

Après confirmation, écrire directement les fichiers sans outil OpenSpec :

- `.openspec.yaml` contient `schema: spec-driven` et `created: YYYY-MM-DD` (date fournie par le contexte).
- `proposal.md` contient exactement les sections `## Why`, `## What Changes`, `## Capabilities` (avec `### New` et `### Modified`) et `## Impact`. Les titres sont conservés en anglais; la rédaction peut être en français. Nommer les capabilities concernées et leurs changements sans ajouter de section à la proposition.
- Pour chaque capability concernée, produire le delta sous `specs/<capability>/spec.md`. Utiliser les en-têtes `## ADDED Requirements`, `## MODIFIED Requirements`, `## REMOVED Requirements` et/ou `## RENAMED Requirements`. N’ajouter `## Purpose` que pour une nouvelle capability. Chaque entrée est `### Requirement: <nom>` avec les scénarios `#### Scenario: <nom>` décrits par `WHEN` et `THEN`. Une exigence modifiée reprend le bloc complet et tous ses scénarios. Un retrait indique explicitement `Reason` et `Migration`; un renommage indique `FROM` et `TO`. Ne pas inventer d’exigence existante : lire la spec courante.
- `design.md` est conditionnel. Le créer seulement si décisions, interfaces, architecture, risques ou migration justifient un document dédié; lorsqu’il existe, utiliser par défaut `## Context`, `## Goals / Non-Goals`, `## Decisions`, `## Risks / Trade-offs`, `## Migration Plan` et `## Open Questions`.
- `tasks.md` est créé après les specs et, s’il existe, le design. Grouper les tâches sous des titres numérotés `## 1. ...`; chaque tâche a la forme `- [ ] 1.1 ...` et un critère de vérification observable. Les tâches sont ordonnées, assez petites pour être suivies séparément et reliées aux exigences/scénarios. Ne précocher aucune tâche.

Préserver les artefacts et sections non concernés. Refuser toute collision, écrasement ou suppression. Effectuer et nommer une « validation manuelle finale » de la structure, des renvois proposition/specs/design/tasks, des critères et des chemins; ne pas prétendre exécuter `validate`. S’arrêter après le plan complet et donner le résumé des fichiers créés, des risques et des validations manuelles. Pour le code, attendre une demande distincte d’implémentation.
