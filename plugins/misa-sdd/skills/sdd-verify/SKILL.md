---
name: sdd-verify
description: Vérifier avec des preuves avant de déclarer un travail terminé (build, tests, couverture des scénarios, erreurs). Utiliser avant tout message de fin, de commit ou de revue.
---

# Vérifier avant de conclure

Règle : aucune affirmation de réussite sans une commande exécutée dans cette session et son résultat lu.

## Démarche

1. **Compiler** la solution ou le projet concerné et lire le résultat complet.
2. **Exécuter les tests** : d'abord ceux du changement, puis la suite complète du projet.
3. **Vérifier les diagnostics** : erreurs et avertissements introduits par le changement.
4. **Tracer la couverture** : pour chaque scénario des specs du changement, nommer le test qui le couvre. Un scénario sans test est un écart.
5. **Relire `tasks.md`** : toutes les tâches sont cochées, avec preuve.
6. **Vérifier le périmètre** : seuls les fichiers prévus sont modifiés, sans secret ni configuration sensible touchée.

## Rapport

Fournir un tableau court :

| Contrôle | Commande ou source | Résultat |
| --- | --- | --- |
| Build | `dotnet build` | OK / échec |
| Tests | `dotnet test` | N réussis, N échoués |
| Scénarios couverts | specs vs tests | N/N |

## Règles

- Ne pas écrire « devrait fonctionner » ni « probablement » : exécuter ou déclarer que ce n'est pas vérifié.
- Un test ignoré, supprimé ou désactivé pour passer est un échec de la vérification.
- Si une commande ne peut pas être exécutée, le dire explicitement et indiquer ce qui reste non vérifié.

## Sortie

Si tout est prouvé, proposer `sdd-review`. Sinon, lister les écarts et revenir à `sdd-implement-tdd` ou `sdd-debug`.
