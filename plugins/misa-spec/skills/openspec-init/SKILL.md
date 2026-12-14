---
name: openspec-init
description: "Utiliser seulement lorsque l’utilisateur demande explicitement d’initialiser manuellement un root OpenSpec absent en mode fichier."
license: "MIT (adaptation Misa ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Skill Misa non officielle, file-based pour le schéma standard spec-driven ; aucun CLI requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Initialiser manuellement OpenSpec

Skill Misa non officielle : elle adapte le scaffold de la racine OpenSpec v2.3.0, schéma `spec-driven`, au mode fichiers. Elle ne modifie aucun fichier existant et n’utilise aucun CLI.

## Procédure

1. N’agir que si l’utilisateur demande explicitement l’initialisation. Choisir avec lui le dossier parent qui contiendra `openspec/`; ne jamais déduire le root à partir du premier dossier trouvé.
2. Examiner les règles locales applicables aux configurations. La configuration `openspec/config.yaml` est une configuration OpenSpec spécifique, mais toute interdiction locale prioritaire s’applique. Si elle est interdite, ne pas écrire et afficher seulement le bloc prêt à copier ci-dessous.
3. Inspecter les destinations exactes et tout contenu déjà présent. Expliquer le plan et demander une confirmation explicite couvrant le root et les éléments à créer. Une demande initiale d’initialisation seule n’autorise pas encore l’écriture.
4. Après confirmation, vérifier une dernière fois que chaque destination est nouvelle, que le root exact est sous le dossier parent choisi et qu’aucun lien symbolique/jonction ne redirige hors de celui-ci. Si le contrôle est impossible, si un fichier à créer existe déjà, ou si un schéma non standard est visible, s’arrêter sans écrire.
5. Créer `openspec/config.yaml` avec `schema: spec-driven`, les répertoires standard `openspec/specs/`, `openspec/changes/` et `openspec/changes/archive/`, ainsi que les fichiers `.gitkeep` standards dans `openspec/specs/` et `openspec/changes/archive/` pour que les dossiers vides restent versionnés. Ne créer aucun exemple, changement, `proposal.md`, `.openspec.yaml` ni artefact supplémentaire. Ne jamais remplacer ni éditer un fichier existant.
6. S’arrêter. Rapporter précisément le root et les éléments créés, ainsi que les contrôles manuels effectués. Ne pas enchaîner vers la création d’un changement.

Destination à créer manuellement : `openspec/config.yaml`. Extrait prêt à copier uniquement lorsque les règles locales interdisent à l’agent d’écrire cette configuration :

```yaml
schema: spec-driven
```

Ne pas contourner une interdiction locale, même si l’utilisateur a demandé l’initialisation. Respecter exclusions, secrets et limites du dépôt. Si un store, un autre schéma ou une action lifecycle personnalisée est visible, expliquer que l’adaptation ne le prend pas en charge et arrêter; aucun fallback spéculatif.
