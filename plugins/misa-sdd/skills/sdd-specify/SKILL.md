---
name: sdd-specify
description: Rédiger les spécifications d'un changement sous forme de deltas (ADDED, MODIFIED, REMOVED) avec exigences et scénarios Given/When/Then. Utiliser quand le besoin est clair et doit être formalisé.
---

# Spécifier

Objectif : décrire le comportement attendu de façon testable, sous forme de deltas par capacité.

## Démarche

1. Lire `proposal.md` du changement et, pour chaque capacité touchée, la spec courante `current/<capacité>/spec.md` si elle existe.
2. Découper par **capacité** (un comportement cohérent, nommé en kebab-case).
3. Pour chaque capacité, créer `specs/<capacité>/spec.md` dans le dossier du changement.
4. Valider avec la checklist ci-dessous, puis faire relire par l'utilisateur.

## Format d'un delta

```markdown
# <Capacité>

## ADDED Requirements

### Requirement: <Nom court>
Le système DOIT <comportement observable>.

#### Scenario: <Nom du cas>
- **Given** <contexte>
- **When** <action>
- **Then** <résultat observable>

## MODIFIED Requirements

### Requirement: <Nom existant, identique à la spec courante>
<Texte complet de l'exigence après modification.>

#### Scenario: ...

## REMOVED Requirements

### Requirement: <Nom existant>
Raison du retrait.
```

Pour une capacité nouvelle, n'utiliser que `ADDED`. Pour `MODIFIED`, reprendre le texte complet de l'exigence, pas seulement la différence.

## Checklist de validation (manuelle)

- Chaque exigence a au moins un scénario.
- Les verbes sont normatifs (DOIT, NE DOIT PAS) et le résultat est observable.
- Les noms des exigences `MODIFIED` et `REMOVED` existent dans la spec courante.
- Aucun nom d'exigence n'est dupliqué dans une capacité.
- Aucun détail d'implémentation (classe, table, bibliothèque) : ils vont dans `design.md`.
- Chaque scénario peut devenir un test.

## Design (facultatif)

Créer `design.md` seulement si le changement touche plusieurs composants, introduit une dépendance ou comporte un choix technique non évident : contexte, décisions et alternatives, risques, plan de migration.

## Sortie

Terminer en proposant `sdd-plan`.
