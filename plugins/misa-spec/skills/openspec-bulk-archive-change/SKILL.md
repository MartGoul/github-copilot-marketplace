---
name: openspec-bulk-archive-change
description: "Utiliser pour préparer l’archivage de plusieurs changements OpenSpec lorsque l’utilisateur en sélectionne explicitement la liste."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Archiver plusieurs changements

Cette adaptation Misa non officielle archive en lot des changements OpenSpec v2.3.0 `spec-driven`. Sélection humaine obligatoire; aucun CLI ni root implicite.

1. Demander à l’utilisateur la liste manuelle explicite des noms de changements. Ne jamais proposer une sélection automatique basée sur l’âge, l’état des cases ou la complétude; ne jamais sélectionner tous les changements par défaut. Confirmer le root et chaque nom demandé.
2. Vérifier les règles locales et le schéma `spec-driven`; lire tous les artefacts de chaque changement sélectionné, les specs actuelles liées et les destinations d’archive prévues. Aucun fichier ne doit être écrit à ce stade.
3. Pour l’ensemble complet, analyser avant toute écriture : complétude (y compris preuves des tâches cochées), deltas à synchroniser, conflits sémantiques entre changements, suppressions potentielles, collisions de noms/destinations datées, limites de chemin et liens/jonctions sortants. La date de destination vient du contexte fourni. Si une seule sélection est ambiguë, si un conflit reste non résolu ou si un chemin n’est pas sûr, suspendre tout le lot; ne pas archiver partiellement.
4. Annoncer pour chaque changement l’état, les deltas proposés et les destinations exactes. Demander un choix explicite de synchronisation (oui/non, pour les éléments nommés), sans encore écrire. Préparer les fusions et résoudre tous les conflits avant l’autorisation. Les retraits de dernière exigence/capability ou cas spéculatifs de suppression demandent une confirmation explicite distincte. Ne pas continuer tant que tous les conflits ne sont pas résolus.
5. Présenter un récapitulatif unique de la liste finale, des synchronisations, des déplacements et des risques. Demander une seule confirmation groupée explicite couvrant exactement toutes les écritures prévues. Après cette confirmation, revérifier toutes les destinations, le confinement au root et la capacité à réaliser tout le lot sans écrasement ni écriture partielle. Si ce n’est pas garanti, arrêter avant toute écriture.
6. Après la confirmation groupée seulement, appliquer les synchronisations acceptées selon `openspec-sync-specs`, puis déplacer chaque dossier entier vers `openspec/changes/archive/YYYY-MM-DD-<nom>/`. Ne jamais écraser, renommer arbitrairement, supprimer ou contourner une collision. Si une destination change ou devient occupée avant la première écriture, arrêter le lot; ne pas choisir une autre destination sans confirmation.
7. Terminer en rapportant chaque déplacement/sync et la validation manuelle de complétude, des conflits et des destinations. Ne pas prétendre avoir lancé `validate`. Si le schéma, un store ou un lifecycle personnalisé est visible, arrêter l’interprétation du lot concerné plutôt que d’inventer un fallback.
