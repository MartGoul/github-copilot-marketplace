---
name: sdd-debug
description: Débogage systématique d'un bug, d'un test en échec ou d'un comportement inattendu. Utiliser avant de proposer un correctif, pour trouver la cause racine plutôt que deviner.
---

# Déboguer

Règle : pas de correctif sans cause racine identifiée.

## Démarche

1. **Reproduire** : obtenir un échec fiable (test, commande, étapes). Sans reproduction, ne pas corriger.
2. **Lire l'erreur en entier** : message, pile d'appels, fichier et ligne. Ne pas survoler.
3. **Réduire** : isoler le plus petit cas qui échoue ; vérifier ce qui a changé récemment.
4. **Formuler une hypothèse** à la fois, du type « X échoue parce que Y », et la tester par une observation (log temporaire, point d'arrêt, test ciblé), pas par un changement au hasard.
5. **Corriger la cause**, pas le symptôme, avec un test de non-régression écrit d'abord (voir `sdd-implement-tdd`).
6. **Confirmer** : le test échoue sans le correctif, passe avec, et les autres tests restent verts.

## Garde-fous

- Après deux hypothèses infirmées, prendre du recul : relire le code concerné, remettre en question les suppositions.
- Ne pas empiler plusieurs changements à la fois : on ne saurait plus lequel a corrigé.
- Retirer les traces de diagnostic temporaires avant de conclure.
- Si le bug vient d'une spec fausse ou ambiguë, corriger la spec dans `specs/` d'abord.
- Ne pas contourner un contrôle de sécurité ni ignorer un test pour « passer ».

## Sortie

Résumer : symptôme, cause racine, correctif, test de non-régression. Passer ensuite à `sdd-verify`.
