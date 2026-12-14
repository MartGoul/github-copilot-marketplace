---
name: openspec-continue-change
description: "Utiliser pour reprendre un changement OpenSpec existant et produire son unique prochain artefact manquant ou à compléter."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Continuer un changement

Cette adaptation Misa non officielle suit le flux de fichiers du schéma OpenSpec v2.3.0 `spec-driven`. `continue` est planning-only et ne traite qu’un seul prochain artefact par invocation; aucun CLI, code ou tâche cochée.

1. Confirmer le root et le changement ciblés. Vérifier les règles locales, la présence de `openspec/config.yaml` avec `schema: spec-driven`, et les répertoires standard. Un root absent/incomplet ne se crée pas ici. Arrêter si un schéma, store ou lifecycle personnalisé est visible.
2. Lire tous les artefacts du changement sélectionné et les specs courantes directement liées. Vérifier `.openspec.yaml` (`schema: spec-driven`, `created: YYYY-MM-DD`), `proposal.md`, les deltas, le `design.md` éventuel et `tasks.md` selon leur présence. Ne pas interpréter un autre cycle de vie.
3. Déterminer un unique prochain artefact, dans l’ordre logique : métadonnées manquantes si le dossier existant est autrement standard; proposition; delta de spec nécessaire; design uniquement si justifié; tâches après specs et design. Si plusieurs deltas sont requis, choisir le prochain selon l’ordre explicite du plan ou demander lequel prioriser. Si `.openspec.yaml` manque, employer la date ISO fournie par le contexte. Ne pas en produire plusieurs dans cette invocation.
4. Présenter l’artefact choisi, les destinations exactes et les éventuelles modifications locales. Lire toute cible existante. Pour une création, refuser une collision; pour une édition, ne modifier que les sections confirmées et préserver le reste. Vérifier confinement au root et absence de lien symbolique/jonction sortant. Si le choix, le périmètre ou le contrôle de chemin est ambigu, demander et s’arrêter.
5. Après consentement explicite couvrant cette étape, créer ou compléter ce seul artefact. Appliquer les formats contractuels : proposition avec `Why`, `What Changes`, `Capabilities` (`New`/`Modified`), `Impact`; deltas avec en-têtes ADDED/MODIFIED/REMOVED/RENAMED, `Purpose` seulement pour nouvelle capability, blocs complets pour MODIFIED, `Reason`/`Migration` pour REMOVED et `FROM`/`TO` pour RENAMED; design conditionnel et sections standard; tâches `- [ ] N.M` numérotées avec critères vérifiables. Utiliser `.openspec.yaml` minimal standard seulement si c’est l’unique artefact suivant.
6. S’arrêter après cette création/édition et résumer l’étape suivante. Effectuer une validation manuelle de l’unique artefact, de ses métadonnées et de son alignement aux artefacts lus. Ne pas dérouler le reste du plan ni toucher au code. Ne pas prétendre avoir exécuté `validate`. Respecter exclusions, consentement, sécurité et restrictions de configuration.
