---
name: openspec-apply-change
description: "Utiliser uniquement sur demande explicite d’implémentation d’un changement OpenSpec planifié, pour réaliser le code tâche par tâche."
license: "MIT (adaptation ; voir THIRD-PARTY-NOTICES.md)"
compatibility: "Adaptation file-based du schéma standard spec-driven, sans CLI OpenSpec requis ni invoqué."
metadata:
  maintainer: misa
  upstream: OpenSpec
  upstream_version: "2.3.0"
  adaptation: file-based, localisation française, non officielle
---

# Appliquer un changement

Seule skill autorisée à modifier du code. Cette adaptation Misa non officielle est limitée au schéma OpenSpec v2.3.0 `spec-driven`; aucun CLI, fallback ou validation automatisée prétendue.

## Préconditions

1. Exiger une demande explicite d’implémentation, et non une simple demande de proposition, de revue, de vérification ou de synchronisation. Confirmer le root et le changement à appliquer.
2. Vérifier les règles locales, exclusions et limites de sécurité. Lire `openspec/config.yaml` seulement si les règles le permettent et confirmer `schema: spec-driven`; arrêter si autre schéma, store personnalisé ou lifecycle visible.
3. Lire `.openspec.yaml`, `proposal.md`, tous les deltas, le `design.md` s’il existe et `tasks.md`. Vérifier les préconditions, l’ordre et les dépendances des tâches. Une tâche déjà cochée sans preuve disponible est « cochée, preuve non disponible — non vérifiée »; ne pas la tenir pour accomplie.
4. Lire les fichiers de code directement nécessaires à la tâche. Avant toute modification, présenter et confirmer les fichiers/dossiers visés si la demande n’autorise pas clairement le périmètre exact. Ne pas étendre le scope à une nouvelle capacité ou tâche sans confirmation.

## Exécution contrôlée

- Suivre `tasks.md` dans l’ordre des groupes `##` et des cases `N.M`, une tâche à la fois. Ne commencer la suivante qu’après clôture démontrée de la tâche courante.
- Avant chaque écriture, résoudre le chemin et vérifier qu’il est sous le dépôt autorisé, qu’il ne passe pas par un lien/jonction hors périmètre, qu’il ne vise ni secret, ni donnée sensible, ni configuration protégée, et que les règles locales autorisent la modification. En cas d’impossibilité de vérifier, s’arrêter.
- Préserver les comportements legacy et les fichiers hors périmètre. Ne pas écraser de changements existants; lire les cibles et intégrer uniquement les changements confirmés. Collision, conflit ou ambiguïté sur une exigence entraîne un arrêt et une question.
- Après une tâche, présenter une preuve réellement disponible : différence de code, résultat de vérification réellement observée ou preuve fournie par l’utilisateur. Ne pas inventer ni prétendre lancer des tests. Modifier sa case en `- [x]` uniquement si la preuve satisfait son critère; sinon laisser `- [ ]` et expliquer ce qui manque. La modification de `tasks.md` est elle-même limitée à cette case.
- Si l’étape de vérification nécessite une commande, un accès ou une autorisation non disponibles, ne pas la simuler et ne pas cocher la tâche. Expliquer le blocage et s’arrêter avant la tâche suivante.

**Validation manuelle par tâche :** comparer la preuve disponible au critère explicite de la tâche, contrôler le diff et vérifier que les autres cases/contenus sont inchangés. Cette revue n’équivaut pas à un test automatisé.

S’arrêter immédiatement en cas d’ambiguïté, de demande hors périmètre ou de contrainte prioritaire. À la fin, rapporter les tâches traitées, preuves, cases modifiées et validations manuelles; aucune commande `validate` n’est lancée ou suggérée.
