---
name: openspec-verify-change
description: "Utiliser pour vérifier par lecture un changement OpenSpec, sa cohérence avec les specs et l’état déclaré des tâches, sans rien modifier."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Vérifier un changement

Revue strictement en lecture seule de l’adaptation Misa non officielle des contrats OpenSpec v2.3.0 `spec-driven`. Aucun CLI, test, écriture ou commande de validation.

**Étape 1 — Cible.** Confirmer le root et le changement visés. Consulter les exclusions et règles de lecture locales. Si l’utilisateur n’a pas identifié le root ou si plusieurs sont possibles, demander lequel utiliser.

**Étape 2 — Structure.** Vérifier les éléments lisibles : `openspec/config.yaml` (`schema: spec-driven`), `.openspec.yaml` (`schema: spec-driven`, `created: YYYY-MM-DD`), proposition, deltas, design optionnel, tâches et specs courantes pertinentes. Lire uniquement les fichiers nécessaires. Si le schéma diffère ou si un store/lifecycle personnalisé est visible, arrêter l’interprétation de la partie concernée et signaler la limite.

**Étape 3 — Revue manuelle de conformité :**

- `proposal.md` contient exactement `Why`, `What Changes`, `Capabilities` avec `New`/`Modified`, et `Impact`;
- chaque delta emploie les en-têtes ADDED/MODIFIED/REMOVED/RENAMED; `Purpose` n’apparaît que pour une nouvelle capability; exigences et scénarios utilisent `### Requirement`, `#### Scenario`, `WHEN` et `THEN`;
- chaque MODIFIED reprend l’exigence et tous ses scénarios complets; REMOVED documente `Reason` et `Migration`; RENAMED documente `FROM` et `TO`;
- le design, s’il est justifié, suit les sections standard; `tasks.md` vient après specs/design, comporte des groupes `##` numérotés et des cases `- [ ] N.M` avec critères vérifiables;
- objectifs, capacités, deltas, scénarios, tâches et impact sont cohérents; les conflits avec les specs courantes, les exigences manquantes, tâches non couvertes et risques sont listés.

**Étape 4 — Preuves.** Rapporter chaque tâche cochée sans preuve accessible comme « cochée, preuve non disponible — non vérifiée ». Une case cochée n’est pas à elle seule une preuve d’exécution. Distinguer preuves réellement fournies/observées, contrôles manuels et éléments impossibles à vérifier.

**Étape 5 — Rapport.** Présenter les constats avec chemins et sections, gravité/priorité et recommandations; ne pas corriger les écarts, cocher une case, synchroniser ou archiver. Ne jamais dire qu’un outil `validate` ou un test a été exécuté sans preuve réelle; ne pas suggérer le CLI comme étape requise.

Respecter les exclusions et règles de sécurité. Ne pas lire ni restituer secrets ou données sensibles.
