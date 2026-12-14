---
name: openspec-explore
description: "Utiliser pour explorer un problème, une opportunité ou une idée OpenSpec encore ambiguë avant de définir un changement."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Explorer une idée

Cette skill est l’étape de découverte de l’adaptation Misa non officielle des contrats OpenSpec v2.3.0 `spec-driven`. Elle ne crée ni ne modifie aucun fichier, ne touche pas au code et ne requiert ni ne suggère le CLI.

## Exploration

1. Clarifier le problème observé, les personnes ou systèmes concernés, le résultat attendu, les contraintes, les critères de réussite et les éléments explicitement hors périmètre. Poser des questions ciblées; ne pas poser à nouveau une question déjà résolue.
2. Distinguer faits, hypothèses, options et décisions encore ouvertes. Ne pas transformer une proposition ou une préférence non confirmée en exigence.
3. Si l’utilisateur demande une exploration du dépôt, confirmer le root choisi et vérifier les consignes/exclusions avant toute lecture. Ne lire que les specs et changements pertinents. Le root attendu comporte `openspec/config.yaml` (`schema: spec-driven`), `specs/`, `changes/` et `changes/archive/`.
4. Si le root manque, est ambigu ou n’est pas le schéma standard, ne pas créer, sélectionner ni interpréter de structure par défaut. Expliquer la limite et demander la décision nécessaire. Un signal de store ou lifecycle personnalisé entraîne l’arrêt de la partie concernée.
5. Restituer un résumé de découverte : problème, résultat, périmètre, capacités probablement nouvelles/modifiées, contraintes, critères d’acceptation, risques, inconnues et questions restantes. Effectuer une validation manuelle de cohérence entre le résultat demandé, le périmètre et les critères; indiquer si l’information suffit à proposer un changement.

Lorsque l’intention devient claire, suggérer `openspec-propose`; ne l’exécuter que si la demande de proposition est explicite ou confirmée. Pour une simple réponse à une question, répondre sans lancer ce workflow. Respecter consentement, exclusions, règles locales et données sensibles.
