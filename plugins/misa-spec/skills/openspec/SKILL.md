---
name: openspec
description: "Point d’entrée pour toute demande liée à OpenSpec sans skill nommée : répondre aux questions, explorer une idée floue, proposer un besoin clair ou appliquer une implémentation explicitement demandée."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Routeur OpenSpec

Cette skill est une adaptation Misa non officielle des contrats de fichiers OpenSpec v2.3.0, limitée au schéma `spec-driven`; elle ne reprend pas les skills amont inchangées. Aucun CLI n’est requis, invoqué, suggéré comme prérequis ou simulé.

## Décider du parcours

- Si l’utilisateur pose une question sur OpenSpec ou son fonctionnement, répondre directement, sans lire ni modifier le dépôt.
- Si l’intention est vague (problème, opportunité ou idée sans résultat/périmètre suffisamment défini), utiliser `openspec-explore` et poser les questions nécessaires. Ne pas créer de changement.
- Si l’objectif de changement est clair, router automatiquement vers `openspec-propose` sans demander à l’utilisateur de nommer la skill. Annoncer tous les artefacts visés et obtenir la confirmation d’écriture requise avant de créer le plan complet; s’arrêter avant tout code.
- Si l’utilisateur demande explicitement seulement de commencer/créer un changement, utiliser `openspec-new-change`; il ne crée que le dossier et `.openspec.yaml`, puis s’arrête.
- Si un changement est déjà en cours et l’utilisateur demande de le poursuivre, utiliser `openspec-continue-change`; ne produire qu’un prochain artefact.
- `openspec-ff-change` est une demande explicite de plan complet en une passe. `openspec-update-change` révise un plan uniquement selon les confirmations, une révision à la fois.
- N’utiliser `openspec-apply-change` et modifier le code que sur demande explicite d’implémentation. Une proposition, un scaffold, une demande de revue ou une case à cocher ne vaut pas demande d’implémentation.
- `openspec-verify-change` est la revue en lecture seule. `openspec-onboard` guide sans écrire. La synchronisation et l’archivage nécessitent les demandes et confirmations de leurs skills.

## Vérifier le root avant de router une opération sur fichiers

Demander quel root `openspec/` utiliser si le choix n’est pas explicite ou s’il en existe plusieurs. Ne jamais en choisir un arbitrairement ni l’initialiser implicitement. Vérifier les règles locales avant de lire une configuration. Le root pris en charge contient `openspec/config.yaml` avec `schema: spec-driven`, `specs/`, `changes/` et `changes/archive/`. Si le root manque ou est incomplet, arrêter l’opération et proposer l’étape d’initialisation, sans la déclencher.

Si `config.yaml` annonce un autre schéma, ou si un store/action lifecycle personnalisé est visible, arrêter avant interprétation ou écriture de la partie concernée. Ne pas extrapoler, ne pas basculer vers un autre workflow et ne jamais suggérer un fallback CLI.

Avant toute écriture, appliquer la confirmation requise par la demande et par les règles du dépôt. Résoudre chaque destination et vérifier qu’elle reste sous le root sans lien symbolique/jonction ou traversal; si ce contrôle est impossible, ne pas écrire. Lire chaque cible et ses sources avant édition, préserver tout contenu non concerné et refuser collision, écrasement ou conflit ambigu. Respecter exclusions, consentement, protections de configuration et secrets.

Les détails de structure (proposal, deltas, design, tasks et métadonnées) sont définis par `openspec-file-mode.instructions.md` et répétés dans les skills d’action. Toute vérification est manuelle sauf preuve d’exécution fournie : ne jamais déclarer une commande `validate` exécutée. Le code reste séparé des artefacts de plan.
