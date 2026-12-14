---
name: sdd-consult
description: Consulter, en lecture seule, les specs, décisions et changements archivés d'un autre projet (par exemple « comment a-t-on fait dans le projet Y »). Utiliser quand l'utilisateur demande de s'inspirer d'un autre projet.
---

# Consulter un autre projet

Les specs de tous les projets sont dans `Misa.Knowledge/projects/<projet>/`. Aucun clonage du dépôt de l'autre projet n'est nécessaire.

## Démarche

1. Retrouver la racine de `Misa.Knowledge` (voir `using-misa-sdd`).
2. Résoudre le projet demandé par son nom de dossier exact sous `projects/`. S'il y a un doute, lister les projets disponibles et demander.
3. Chercher en priorité dans :
   - `specifications/current/` : comportement actuel ;
   - `specifications/archive/` : `proposal.md` et `design.md` des changements passés ;
   - `decisions/`, `architecture/`, `patterns/` si présents.
4. Utiliser des recherches ciblées par mots-clés, puis lire seulement les fichiers pertinents.
5. Faire une synthèse courte avec références (chemin et section), puis revenir au travail sur le projet courant.

## Règles

- **Lecture seule** : ne jamais modifier le projet consulté.
- Ne jamais lire de secrets : `.env*`, `appsettings*.json`, `web.config`, chaînes de connexion, tokens.
- Distinguer clairement ce qui provient de l'autre projet et ce qui est une recommandation pour le projet courant.
- Si l'information n'existe pas dans `Misa.Knowledge`, le dire : ne pas deviner à partir du code d'un dépôt non ouvert.
