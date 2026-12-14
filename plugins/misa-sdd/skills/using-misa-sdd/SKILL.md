---
name: using-misa-sdd
description: Point d'entrée du workflow SDD Misa. Utiliser dès qu'un utilisateur décrit une fonctionnalité, un changement, un correctif ou demande de spécifier, planifier, implémenter, vérifier, revoir ou archiver. Choisit l'étape adaptée et fixe l'emplacement des artefacts.
---

# Workflow SDD Misa

Workflow hybride : la discipline de travail vient de Superpowers (brainstorming, plan, TDD, débogage, vérification, revue) et les artefacts viennent d'OpenSpec (proposition, deltas de specs, tâches, archive). Aucun CLI n'est requis : l'agent crée et valide les fichiers lui-même.

## Choisir l'étape

| Situation | Skill |
| --- | --- |
| Besoin flou, idée à explorer | `sdd-explore` |
| Besoin clair, à formaliser | `sdd-specify` |
| Spec validée, à découper | `sdd-plan` |
| Tâches prêtes, à coder | `sdd-implement-tdd` |
| Bug ou échec inattendu | `sdd-debug` |
| Avant de dire « terminé » | `sdd-verify` |
| Code terminé, à relire | `sdd-review` |
| Changement vérifié, à clôturer | `sdd-archive` |
| Consulter un autre projet | `sdd-consult` |

Annoncer en une phrase l'étape retenue, puis suivre la skill correspondante. Si le changement est trivial (faute de frappe, renommage local), ne pas lancer le workflow complet.

## Emplacement des artefacts

Les spécifications sont centralisées dans `Misa.Knowledge`, jamais dans le dépôt applicatif.

1. **Projet** : nom exact du dossier racine du dépôt ouvert, avec sa casse (par exemple `Scp.PortailAnonyme`).
2. **Racine de `Misa.Knowledge`** :
   - utiliser le dossier nommé `Misa.Knowledge` s'il fait partie du workspace ;
   - sinon lire `knowledgePath` dans `~/.misa-sdd.json` ;
   - sinon demander le chemin une seule fois et proposer de l'enregistrer dans ce fichier.
3. **Dossier du projet** : `<Misa.Knowledge>/projects/<projet>/specifications/`. S'il n'existe pas, demander une confirmation avant de le créer.

Structure :

```text
specifications/
  SPEC-AAAAMMJJ-<nom-kebab>/
    proposal.md
    design.md                      (si nécessaire)
    specs/<capacité>/spec.md       (deltas ADDED / MODIFIED / REMOVED)
    tasks.md
  current/<capacité>/spec.md       (état courant)
  archive/SPEC-AAAAMMJJ-<nom>/     (changements terminés)
```

Si `Misa.Knowledge` est introuvable, s'arrêter et le dire : ne pas écrire les artefacts dans le dépôt applicatif.

## Règles communes

- Demander une seule confirmation avant d'écrire les fichiers d'un changement, puis avancer étape par étape.
- Un dossier `SPEC-...` par changement : ne jamais modifier le dossier d'un autre changement.
- Ne jamais lire, copier ou écrire de secrets : `.env*`, `appsettings*.json`, `web.config`, `app.config`, chaînes de connexion, tokens, clés.
- Respecter les conventions du projet (instructions chargées, `.editorconfig`) sans les réécrire.
- Rédiger les artefacts en français, de façon concise.
- Ne rien affirmer sans preuve : citer le test, la commande ou le fichier qui le démontre.
