---
applyTo: "projects/*/specifications/openspec/**/*"
---

# OpenSpec spec-driven — adaptation Misa en mode fichiers

Cette instruction décrit une adaptation Misa non officielle des formats et contrats OpenSpec v2.3.0, schéma `spec-driven` seulement. Elle ne distribue pas les skills amont inchangées. Toutes les opérations se font directement sur les fichiers. Le CLI OpenSpec ne doit jamais être installé, invoqué, suggéré comme prérequis ou simulé. Ne jamais prétendre avoir lancé `validate` ou une autre validation automatisée ; annoncer seulement les contrôles réellement faits, en distinguant revue manuelle et preuve d’exécution fournie.

## Routage par intention

- Une question sur le fonctionnement répond sans écrire. Une question sans rapport OpenSpec est traitée normalement.
- Une idée floue passe par `openspec-explore`; pour un objectif de changement clair, router automatiquement vers `openspec-propose` sans demander à l’utilisateur de nommer la skill. Annoncer tous les artefacts visés et obtenir la confirmation d’écriture requise avant de créer le plan complet.
- `openspec-new-change` crée seulement le scaffold et s’arrête. `openspec-propose` rédige tout le plan en une passe puis s’arrête. `openspec-continue-change` ne produit qu’un seul prochain artefact. `openspec-ff-change` produit tout le plan puis s’arrête avant le code.
- `openspec-update-change` prépare puis applique uniquement les révisions expressément confirmées, une à la fois. Ces cinq parcours sont planning-only : ils ne modifient jamais le code.
- `openspec-apply-change` ne peut pas réaliser d’implémentation dans ce mode : toute tâche qui nécessite de créer ou modifier du code dans le dépôt applicatif doit s’arrêter avant l’écriture et signaler cette limite. `openspec-verify-change` est strictement en lecture seule.
- `openspec-sync-specs` fusionne les deltas dans les specs courantes sans archiver. `openspec-archive-change` et `openspec-bulk-archive-change` déplacent des changements seulement après les contrôles et confirmations décrits par leurs skills. `openspec-onboard` guide en lecture seule. `openspec-init` initialise uniquement après demande et confirmation explicites.

## Centralisation et résolution des chemins

- Toutes les spécifications et opérations OpenSpec sont centralisées dans `Misa.Knowledge`, jamais dans le dépôt applicatif. Cela comprend les propositions, deltas, tâches, changements et archives.
- `<projet>` est le nom physique exact, casse comprise, du dossier racine du dépôt applicatif ouvert dans le workspace (par exemple `Scp.PortailAnonyme`). Ne pas le déduire d’un nom de solution, d’un identifiant logique ou d’un autre dossier, et ne jamais normaliser sa casse.
- Résoudre la racine `Misa.Knowledge` dans cet ordre : (1) utiliser le dossier nommé exactement `Misa.Knowledge` présent dans le workspace ; (2) s’il n’y en a pas, lire `knowledgePath` dans `~/.misa-sdd.json` ; (3) si ce chemin est absent ou inutilisable, demander une seule fois à l’utilisateur le chemin de `Misa.Knowledge` et proposer qu’il l’enregistre lui-même dans ce fichier. Ne pas modifier automatiquement `~/.misa-sdd.json`. En cas de plusieurs racines correspondantes ou de chemin ambigu, arrêter et demander une clarification plutôt que choisir arbitrairement.
- Le dossier central des spécifications est `<Misa.Knowledge>/projects/<projet>/specifications/`. S’il n’existe pas, demander une confirmation explicite avant de le créer. Toutes les opérations OpenSpec restent ensuite sous son root `openspec/`, soit `<Misa.Knowledge>/projects/<projet>/specifications/openspec/` ; ne pas utiliser un root `openspec/` ailleurs.
- Il est impossible, dans ce mode, de créer ou modifier quoi que ce soit dans le dépôt applicatif, quel qu’en soit le type. Si une opération demanderait d’y écrire, arrêter avant toute écriture et signaler cette limite.

## Root reconnu et limites de schéma

- Travailler uniquement sous le root `<Misa.Knowledge>/projects/<projet>/specifications/openspec/` résolu selon les règles ci-dessus. Ne jamais utiliser un autre root, ni créer implicitement le root `openspec/`. S’il n’existe pas, expliquer l’initialisation et attendre la demande explicite de l’utilisateur.
- Le root standard contient `config.yaml` avec `schema: spec-driven`, `specs/`, `changes/` et `changes/archive/`. Lire seulement les éléments nécessaires et autorisés. La configuration et les métadonnées OpenSpec ne sont utilisables que si les règles locales les autorisent ; une interdiction locale prioritaire l’emporte.
- Chaque nouveau changement est un dossier plat et unique `changes/<nom-kebab-case>/` avec `.openspec.yaml` contenant exactement les métadonnées minimales `schema: spec-driven` et `created: YYYY-MM-DD`. Les artefacts de changement sont `proposal.md`, les deltas `specs/<capability>/spec.md`, `design.md` si nécessaire, et `tasks.md`.
- L’archive utilise `changes/archive/YYYY-MM-DD-<nom>/`. La date vient du contexte fourni, jamais d’une supposition sur l’horloge de la machine.
- Ne reconnaître que le schéma par défaut. Si un schéma différent, un store personnalisé ou une action de lifecycle est visible, arrêter avant d’interpréter ou modifier la partie concernée. Ne pas inventer de fallback ni déduire une sémantique personnalisée.

## Contrats de rédaction v2.3.0

- `proposal.md` contient les sections `Why`, `What Changes`, `Capabilities` (sous-sections `New` et `Modified`) et `Impact`, sans sections additionnelles de proposition. Les titres contractuels restent exactement écrits ainsi ; le contenu peut être en français.
- Un delta de spec utilise les en-têtes `ADDED Requirements`, `MODIFIED Requirements`, `REMOVED Requirements` et/ou `RENAMED Requirements`. `## Purpose` ne figure que pour une nouvelle capability. Chaque bloc conserve `### Requirement: ...`, puis ses scénarios `#### Scenario: ...` avec des clauses `WHEN` et `THEN`. Une modification reprend le bloc complet de l’exigence et de ses scénarios, pas seulement la différence. Un retrait documente `Reason` et `Migration`; un renommage documente `FROM` et `TO`.
- Un `design.md` est conditionnel. Lorsqu’il est utile, il suit les sections `Context`, `Goals / Non-Goals`, `Decisions`, `Risks / Trade-offs`, `Migration Plan` et `Open Questions` ; ne pas créer un design artificiel pour un changement trivial.
- `tasks.md` vient après les specs et le design lorsqu’il existe. Utiliser des cases non cochées `- [ ] N.M ...`, groupées sous des titres `##` numérotés (`## 1. ...`), avec un critère de vérification observable pour chaque tâche. Ne cocher qu’après preuve disponible.

## Sécurité des fichiers et consentement

Avant toute écriture, confirmer que le root exact est choisi, que l’action et les destinations sont couvertes par le consentement utilisateur, et que les règles locales, exclusions et restrictions de sécurité permettent l’opération. Ne jamais créer implicitement un root ou un changement. Résoudre chaque destination et vérifier qu’elle demeure sous le root, sans traversal, lien symbolique/jonction ou redirection hors root. Si cette vérification est impossible, s’arrêter sans écrire.

Lire chaque fichier concerné avant édition ; préserver les sections hors périmètre. Refuser toute collision de création, tout écrasement, toute cible existante non lue, tout conflit ambigu et toute destination hors root. Les éditions intentionnelles d’un artefact existant sont limitées aux passages confirmés et conservés autour du changement ; elles ne justifient jamais le remplacement aveugle d’un fichier. Ne pas exposer de secrets ou données sensibles. Ne pas modifier une configuration protégée : si les règles locales l’interdisent, arrêter. Pour `openspec-init`, fournir alors le seul extrait de configuration prêt à copier et ne pas contourner l’interdiction.

Toute suppression d’exigence, de capability ou de fichier de spec est signalée avant action. Les deux cas conditionnels de suppression de specs sont spéculatifs : les présenter comme tels, nommer exactement les cibles et demander une confirmation explicite séparée ; ne pas inférer d’autres suppressions ni les effectuer implicitement.

## Vérification honnête

Les contrôles sont des revues manuelles, nommées comme telles : structure et métadonnées attendues, conformité des titres/blocs, cohérence proposition-specs-tâches, couverture des scénarios, chemins et collisions. Aucun workflow ne lance ni ne suggère la commande `validate`. Pour `verify`, une tâche cochée sans preuve accessible est rapportée « cochée, preuve non disponible — non vérifiée », jamais déclarée exécutée.
