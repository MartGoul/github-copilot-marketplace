# misa-spec

Plugin francophone pour **VS Code avec GitHub Copilot**, proposant des workflows OpenSpec en **mode fichiers**. Il adapte les formats et contrats du schéma standard `spec-driven` d’OpenSpec v2.3.0 ; il ne s’agit pas des skills amont inchangées ni d’une intégration officielle. Le CLI OpenSpec n’est ni requis, ni installé, ni invoqué. Le plugin reste indépendant de la flotte d’agents existante.

## Installation

Le catalogue Copilot est `.github/plugin/marketplace.json` et référence le plugin sous `./plugins/misa-spec`.

1. Publiez le dépôt Git qui contient ce catalogue et le dossier du plugin.
2. Dans VS Code, lancez **Chat: Add Plugin Marketplace** depuis la palette de commandes et saisissez `organisation/depot#branche` (ou l’URL Git acceptée).
3. Ouvrez la marketplace de plugins, recherchez `misa-spec`, puis installez-le.

Le réglage utilisateur `chat.plugins.marketplaces` accepte également une source GitHub au format `organisation/depot#branche`. Cette installation Copilot n’utilise pas le catalogue Claude.

## Utilisation

Décrivez naturellement votre besoin OpenSpec; il n’est pas nécessaire de déclarer le plugin à chaque message. Le routeur `/openspec` répond aux questions de fonctionnement, lance l’exploration pour une idée encore floue et sélectionne automatiquement `openspec-propose` lorsque l’objectif de changement est clair. Il annonce les fichiers concernés et demande la confirmation requise avant de les créer. L’implémentation du code reste séparée et exige une demande explicite. Les commandes de workflow sont également disponibles, notamment `/openspec-propose` et les skills spécialisées listées dans `skills/`.

Le routeur ne crée jamais le root `openspec/`. Si aucun root n’existe, demandez explicitement `/openspec-init` ou créez-le vous-même avant de poursuivre.

## Structure reconnue

Pour le schéma standard uniquement :

- `openspec/config.yaml` contient `schema: spec-driven` ;
- `openspec/specs/<capability>/spec.md` contient les spécifications courantes ;
- chaque changement est un dossier plat unique sous `openspec/changes/<change-name>/`, avec `.openspec.yaml` (`schema: spec-driven`, `created: YYYY-MM-DD`), `proposal.md`, `tasks.md`, des deltas `specs/<capability>/spec.md` et `design.md` seulement si nécessaire ;
- l’archive suit `openspec/changes/archive/YYYY-MM-DD-name/`.

Lors de l’initialisation manuelle, les dossiers vides `specs/` et `changes/archive/` reçoivent les fichiers `.gitkeep` standards pour être conservés par Git.

Les titres, structures de proposition, deltas, design et tâches suivent les contrats v2.3.0, adaptés en français sans reproduire les textes amont. Les fichiers optionnels ne sont pas inventés au-delà de l’étape demandée. Les artefacts existants sont lus avant toute édition ; les sections et scénarios hors périmètre sont préservés. Une collision, un écrasement ou une destination hors root est refusé. Toute écriture respecte le consentement explicite et les règles locales prioritaires.

## Mode fichier et limites

Les opérations sont des lectures et éditions directes de fichiers sous le root OpenSpec choisi. Les revues manuelles sont nommées comme telles ; aucune validation automatisée n’est prétendue et aucun workflow ne lance ni ne suggère `validate`. Le CLI n’est jamais requis, invoqué ou simulé.

Seul le schéma standard `spec-driven` est pris en charge. Les schémas personnalisés, stores et actions de cycle de vie ne sont pas interprétés. Si un signal correspondant est visible, le plugin avertit et s’arrête sur la partie concernée plutôt que de deviner. Il ne lit pas de configuration sensible ou douteuse et respecte les règles prioritaires du dépôt, les exclusions, les autorisations et les protections de configuration/secrets.

Les workflows séparent strictement planification et code : `propose` produit les seuls artefacts de plan puis s’arrête ; `apply` est le seul workflow qui modifie le code, tâche par tâche et avec preuve avant de cocher ; `verify` reste en lecture seule. Les règles détaillées se trouvent dans `com.github.copilot/rules/openspec-file-mode.instructions.md` et chaque `skills/<name>/SKILL.md`.

## Différence avec `misa-sdd`

`misa-spec` suit les noms, formats et contrats de workflow OpenSpec, adaptés à des opérations directes sur fichiers. `misa-sdd` reste un workflow Misa distinct, avec ses propres artefacts, règles et cycle de vie. Ce plugin ne remplace ni ne fusionne `misa-sdd`.

## Provenance

Adaptation et localisation Misa des formats/workflows publiés avec OpenSpec v2.3.0, sous licence MIT. Les skills source amont sont dépendantes du CLI ; ce plugin n’en reprend pas les textes longs et ne se présente pas comme leur distribution officielle. Voir `THIRD-PARTY-NOTICES.md` pour l’attribution et la licence.
