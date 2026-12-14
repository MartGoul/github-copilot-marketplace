# misa-conventions

Instructions de développement Misa, appliquées automatiquement selon le type de fichier. Le plugin est indépendant de `misa-sdd` : les deux peuvent être installés ensemble.

## Installation

1. Enregistrer le marketplace `misa-marketplace` (voir [docs/operations/plugins-misa.md](../../docs/operations/plugins-misa.md)).
2. Installer `misa-conventions` depuis la vue des plugins ou **Chat: Install Plugin From Source**.

## Utilisation

Aucune commande à lancer : les règles se chargent selon le fichier sur lequel l'agent travaille.

| Fichier | Portée (`applyTo`) |
| --- | --- |
| `csharp-dotnet.instructions.md` | `**/*.cs` |
| `cqrs-application.instructions.md` | `**/*Application/**/*.cs` |
| `razor-pages-formulaires.instructions.md` | `**/Pages/Formulaires/**/*.{cshtml,cs}` |

Elles se trouvent dans `com.github.copilot/rules/`, avec leur frontmatter d'origine.

## Ajouter ou modifier une instruction

1. Ajouter ou modifier le fichier `*.instructions.md` dans `com.github.copilot/rules/`.
2. Incrémenter `version` dans `plugin.json` et dans le catalogue [.claude-plugin/marketplace.json](../../.claude-plugin/marketplace.json).
3. Ouvrir une pull request. Les équipes exécutent ensuite **Chat: Update Plugins**.

## Vérifier que les règles sont actives

1. Ouvrir un fichier `.cs` du dépôt applicatif.
2. Demander à l'agent : « Quelles instructions Misa s'appliquent à ce fichier ? »
3. La réponse doit citer `csharp-dotnet`, et `cqrs-application` pour un fichier sous un dossier `*Application`.

La prise en charge du frontmatter `applyTo` dans `com.github.copilot/rules/` n'est pas décrite dans la documentation consultée. Si les règles ne sont pas chargées, les convertir en skills.

## Dépannage

| Problème | Action |
| --- | --- |
| Les règles ne semblent pas appliquées | Exécuter **Chat: Update Plugins**, puis rouvrir le chat |
| Règles en double | Retirer les copies locales dans `.github/instructions` du dépôt applicatif |
