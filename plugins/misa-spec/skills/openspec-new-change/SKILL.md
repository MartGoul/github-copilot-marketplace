---
name: openspec-new-change
description: "Utiliser lorsqu’on demande de commencer un nouveau changement OpenSpec et qu’il faut confirmer son périmètre avant la création des artefacts."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Nouveau changement

Cette adaptation Misa non officielle reproduit uniquement le scaffold de changement du schéma OpenSpec v2.3.0 `spec-driven`. Aucun CLI n’est requis ou utilisé.

## Sélection et contrôles

1. Confirmer le root exact avec l’utilisateur. Il doit déjà exister et contenir `openspec/config.yaml` avec `schema: spec-driven`, `openspec/specs/`, `openspec/changes/` et `openspec/changes/archive/`. Ne jamais initialiser le root ici.
2. Lire les règles locales applicables et inspecter les changements existants nécessaires à la sélection du nom. En cas de schéma autre que `spec-driven`, store ou lifecycle personnalisé visible, s’arrêter sans interpréter.
3. Déterminer un nom unique en kebab-case pour un dossier directement sous `openspec/changes/` (pas de sous-dossier intermédiaire). Vérifier que le dossier et ses deux seules destinations sont absents. Préparer l’inventaire et demander confirmation explicite avant d’écrire.
4. Résoudre les destinations; vérifier qu’elles restent dans le root choisi, sans traversal ni lien symbolique/jonction sortant. Si le contrôle est impossible ou si une collision apparaît, s’arrêter sans écrire.

## Écriture après confirmation

Créer le dossier plat `openspec/changes/<nom>/` et uniquement son fichier `.openspec.yaml` contenant :

```yaml
schema: spec-driven
created: YYYY-MM-DD
```

Remplacer `YYYY-MM-DD` par la date ISO fournie par le contexte. Ne pas créer `proposal.md`, `design.md`, `tasks.md`, de répertoire `specs/`, ni aucun artefact supplémentaire. Ne pas modifier de fichier existant, ne pas écraser une cible et ne pas toucher au code.

**Validation manuelle du scaffold :** vérifier le chemin plat et unique, les deux seules créations prévues, `schema: spec-driven`, la date ISO, et l’absence d’autres artefacts ou modifications.

S’arrêter après le scaffold. Indiquer que la première étape suivante est de rédiger `proposal.md` (par `openspec-propose` si le besoin est déjà clair, ou d’abord `openspec-explore` s’il reste flou). Ne pas exécuter cette étape dans le même parcours. Respecter autorisation, exclusions et restrictions locales, notamment les interdictions de configuration.
