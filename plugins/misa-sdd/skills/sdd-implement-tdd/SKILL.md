---
name: sdd-implement-tdd
description: Implémenter les tâches de tasks.md une par une en TDD (rouge, vert, refactorisation). Utiliser quand le plan est validé et que l'on passe au code.
---

# Implémenter en TDD

Principe : aucun code de production sans test qui échoue d'abord.

## Boucle, tâche par tâche

1. **Choisir** la prochaine tâche non cochée de `tasks.md` ; n'en traiter qu'une à la fois.
2. **Rouge** : écrire le test du scénario visé, l'exécuter et constater qu'il échoue pour la bonne raison.
3. **Vert** : écrire le code minimal qui fait passer ce test, sans anticiper.
4. **Refactoriser** : nettoyer en gardant les tests verts.
5. **Vérifier** : exécuter les tests du projet concernés (voir `sdd-verify`).
6. **Cocher** la tâche dans `tasks.md` avec la preuve (commande et résultat).

## Règles

- Si un test passe dès l'écriture, il ne prouve rien : le corriger.
- Ne pas modifier un test pour le faire passer ; corriger le code, ou revenir à la spec si elle est fausse.
- Rester dans le périmètre de la tâche : noter les idées hors périmètre dans `tasks.md` plutôt que de les coder.
- Respecter les conventions du projet et les instructions de langage déjà chargées (par exemple celles de `misa-conventions`, si présentes).
- Ne jamais modifier de fichiers de configuration sensibles ni de secrets.
- Si une tâche échoue de façon inattendue, appliquer `sdd-debug` au lieu de deviner.
- Si le code révèle une spec incomplète, arrêter, corriger le delta dans `specs/`, puis reprendre.

## Sortie

Quand toutes les tâches sont cochées, passer à `sdd-verify`.
