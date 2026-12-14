---
description: "À utiliser lors de la création ou du refactoring de conditions C#. Simplifier les gardes indépendantes, regrouper les alternatives cohérentes et commenter les intentions non évidentes."
applyTo: "**/*.cs"
---
# Lisibilité des conditions C#

- Préférer des clauses de garde distinctes et sur une seule ligne lorsque chaque critère indépendant reste clair isolément.
- Garder ensemble les alternatives qui expriment une règle cohérente; ne pas extraire une méthode uniquement pour déplacer une condition.
- Préserver l’ordre d’évaluation et le comportement existant lors de la simplification.
- Ajouter un commentaire seulement si la justification ou l’invariant de protocole/sécurité n’est pas évident. Expliquer pourquoi il importe, sans reformuler le prédicat.
