---
name: openspec-sync-specs
description: "Utiliser quand les deltas d’un changement OpenSpec doivent être fusionnés dans les specs courantes, sur demande de synchronisation."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Synchroniser les specs

Cette adaptation Misa non officielle fusionne des deltas du schéma OpenSpec v2.3.0 `spec-driven` dans les specs courantes, directement sur fichiers. Elle ne modifie ni le code ni l’archive et n’utilise aucun CLI.

**Étape 1 — Cible et schéma.** Exiger une demande explicite de synchronisation; confirmer le root et le changement source. Vérifier les règles locales, `openspec/config.yaml` (`schema: spec-driven`), `.openspec.yaml`, les deltas et les specs courantes. Si schéma/store/lifecycle personnalisé est visible, arrêter sans interpréter.

**Étape 2 — Analyse.** Lire en entier chaque spec cible et les deltas à fusionner. Établir pour chaque élément ADDED, MODIFIED, REMOVED ou RENAMED la source, la cible, la règle de fusion et les conflits potentiels. Si plusieurs versions ou interprétations existent, demander avant toute écriture.

**Étape 3 — Fusionner intelligemment, jamais par remplacement complet :**

- ADDED : ajouter l’exigence et ses scénarios sans dupliquer une exigence équivalente;
- MODIFIED : remplacer le bloc entier de l’exigence ciblée, scénarios compris, après vérification de son identité;
- REMOVED : préparer le retrait conformément au delta et à `Reason`/`Migration`;
- RENAMED : préserver le contenu et effectuer le renommage exact `FROM`/`TO` sans créer une seconde copie.

Dans tous les cas, conserver les autres sections, exigences, scénarios, ordre logique et conventions du fichier.

**Étape 4 — Suppressions.** Si l’opération retirerait la dernière exigence d’une spec ou la dernière capability, arrêter la fusion sur cette suppression, exposer les conséquences et demander une confirmation explicite avant de modifier. Ne pas supprimer de fichier/capability par déduction. Les deux cas conditionnels de suppression de specs sont spéculatifs : les signaler comme tels et demander confirmation distincte, en nommant les chemins exacts. Si la confirmation n’est pas donnée, préserver le contenu et le fichier.

**Étape 5 — Édition sûre.** Avant chaque édition, confirmer le périmètre autorisé, relire la cible, vérifier confinement au root et absence de lien symbolique/jonction sortant. Refuser collision, écrasement ou chemin incertain. Modifier uniquement les specs nécessaires.

**Étape 6 — Revue manuelle.** Vérifier exigences/scénarios préservés, delta appliqué une fois, cohérence des renvois et absence de perte hors périmètre. Rapporter exactement les modifications et les retraits confirmés. Ne pas archiver, ne pas cocher de tâches et ne jamais prétendre lancer `validate`.
