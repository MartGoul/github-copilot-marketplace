# misa-sdd

Workflow de développement piloté par les spécifications pour Misa. Il combine la discipline de [Superpowers](https://github.com/obra/superpowers) (brainstorming, plan, TDD, débogage, vérification, revue) et les artefacts d'[OpenSpec](https://github.com/Fission-AI/OpenSpec) (proposition, deltas de specs, tâches, archive), tous deux sous licence MIT. Les skills sont rédigées en interne ; aucun CLI, npm ni téléchargement n'est nécessaire.

## Prérequis

- Le marketplace `misa-marketplace` est enregistré dans VS Code (voir [docs/operations/plugins-misa.md](../../docs/operations/plugins-misa.md)).
- Le dossier `Misa.Knowledge` est dans le workspace, ou son chemin est défini dans `~/.misa-sdd.json` (voir plus bas).

## Installation

1. Ouvrir la vue des plugins de VS Code (ou la commande **Chat: Install Plugin From Source**).
2. Choisir `misa-sdd` dans `misa-marketplace`, puis l'installer.
3. Dans le chat, taper `/using-misa-sdd` : si la skill répond, le plugin est actif.

## Démarrage rapide

Ouvrir le dépôt applicatif et ajouter `Misa.Knowledge` au workspace. Dans le chat en mode agent, décrire le besoin :

```text
Je veux ajouter l'export CSV des demandes dans le portail. Utilise le workflow SDD.
```

Le workflow avance par étapes. L'agent demande une confirmation avant d'écrire les fichiers d'un changement.

| Étape | Ce que vous dites | Résultat |
| --- | --- | --- |
| 1. Explorer | « Explore ce besoin : `<description>` » | `proposal.md` |
| 2. Spécifier | « Spécifie ce changement » | `specs/<capacité>/spec.md` (ADDED / MODIFIED / REMOVED) |
| 3. Planifier | « Découpe en tâches » | `tasks.md` |
| 4. Implémenter | « Implémente les tâches en TDD » | Code et tests dans le dépôt applicatif |
| 5. Vérifier | « Vérifie avant de conclure » | Preuves : tests, commandes, fichiers |
| 6. Revoir | « Fais la revue du code » | Remarques classées par gravité |
| 7. Archiver | « Archive ce changement » | Fusion dans `current/`, dossier déplacé dans `archive/` |

Cas particuliers :

- Bug ou échec inattendu : « Débogue ceci : `<symptôme>` » (`sdd-debug`).
- Consulter un autre projet, en lecture seule : « Consulte les specs du projet `<nom>` » (`sdd-consult`).
- Changement trivial (faute de frappe, renommage local) : le workflow complet n'est pas nécessaire.

Les skills peuvent aussi être invoquées directement avec `/` suivi de leur nom, par exemple `/sdd-explore`.

## Skills

| Skill | Rôle |
| --- | --- |
| `using-misa-sdd` | Point d'entrée, emplacement des artefacts |
| `sdd-explore` | Explorer, produire `proposal.md` |
| `sdd-specify` | Deltas de specs (ADDED / MODIFIED / REMOVED) |
| `sdd-plan` | Découper en `tasks.md` |
| `sdd-implement-tdd` | Implémenter en TDD |
| `sdd-debug` | Déboguer par cause racine |
| `sdd-verify` | Prouver avant de conclure |
| `sdd-review` | Revue de code |
| `sdd-archive` | Fusionner les deltas dans `current/` |
| `sdd-consult` | Consulter un autre projet (lecture seule) |

## Où vont les artefacts

Dans `Misa.Knowledge/projects/<projet>/specifications/`, où `<projet>` est le nom exact du dossier du dépôt ouvert. La racine de `Misa.Knowledge` est détectée dans le workspace, sinon lue dans `~/.misa-sdd.json` :

```json
{ "knowledgePath": "D:/dotnet2018/DPTI/Misa.Knowledge" }
```

## Bonnes pratiques

- Une branche Git et un dossier `SPEC-...` par changement, pour éviter les conflits entre équipes.
- Archiver dans une pull request courte et séparée.
- Ne jamais demander à l'agent de lire ou d'écrire des secrets (`.env*`, `appsettings*.json`, `web.config`, chaînes de connexion).
- Les artefacts sont rédigés en français.

## Dépannage

| Problème | Action |
| --- | --- |
| `/using-misa-sdd` introuvable | Vérifier l'installation, puis exécuter **Chat: Update Plugins** |
| « `Misa.Knowledge` introuvable » | Ajouter le dossier au workspace ou créer `~/.misa-sdd.json` |
| Mauvais nom de projet | Le nom est celui du dossier racine du dépôt ouvert, avec sa casse exacte |

## Mise à jour

Modifier les skills, incrémenter `version` dans `plugin.json` et dans le catalogue [.claude-plugin/marketplace.json](../../.claude-plugin/marketplace.json), puis ouvrir une pull request. Les équipes exécutent ensuite **Chat: Update Plugins**.
