---
name: openspec-update-change
description: "Utiliser pour actualiser les artefacts de plan d’un changement OpenSpec existant après évolution du besoin ou découverte de nouvelles contraintes."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Actualiser un changement

Cette adaptation Misa non officielle révise uniquement les artefacts de plan OpenSpec v2.3.0 `spec-driven`. Elle ne modifie jamais le code et n’utilise aucun CLI.

1. Exiger une demande explicite de mise à jour. Confirmer root et changement; vérifier `config.yaml` (`schema: spec-driven`), `.openspec.yaml`, et les règles locales. Ne pas créer un root/changement absent. Arrêter si schéma, store ou lifecycle personnalisé est visible.
2. Lire l’intégralité des artefacts du changement et les specs courantes directement concernés. Résumer les faits nouveaux et leur effet sur `proposal.md`, les deltas, `design.md` conditionnel et `tasks.md`. Préserver les exigences/scénarios, décisions, tâches et sections non concernés.
3. Préparer une seule révision atomique à la fois : indiquer le fichier, les sections exactes, le texte visé et les conséquences. Ne pas appliquer automatiquement toutes les révisions d’un lot. Demander une confirmation explicite pour la révision courante, sauf si l’utilisateur a déjà autorisé sans ambiguïté cette modification précise.
4. Après confirmation, vérifier que les destinations restent sous le root, sans lien/jonction sortant; lire la cible à nouveau. Éditer localement sans remplacer le fichier entier. Refuser conflit, écrasement ou suppression non confirmée. Pour un ajout de fichier, vérifier qu’il n’existe pas déjà.
5. Garder les formes contractuelles : proposition avec exactement `Why`, `What Changes`, `Capabilities` (`New`/`Modified`), `Impact`; deltas ADDED/MODIFIED/REMOVED/RENAMED, `Purpose` seulement pour nouvelle capability, blocs MODIFIED complets, `Reason`/`Migration` et `FROM`/`TO`; design conditionnel et sections standard; tâches `- [ ] N.M` numérotées. Ne pas cocher de tâche par simple mise à jour du plan.
6. Après cette unique révision, effectuer une validation manuelle des renvois et de la préservation des contenus non touchés, rapporter la modification et s’arrêter. Attendre la confirmation suivante avant toute autre révision. Ne pas prétendre avoir lancé `validate`.

Respecter le consentement, les exclusions, les secrets et les restrictions locales sur les fichiers de configuration.
