## Module `position.py` — Conception de la classe `Position`

### Objectif du module et intégration dans le projet
`Position` fournit un type minimal pour représenter une coordonnée discrète sur la grille: une ligne (`row`) et une colonne (`column`). Ce type rend explicite l’intention là où des tuples `(r, c)` seraient moins lisibles. Il est utilisé par `Block` et par les classes concrètes de `blocks.py` pour décrire les cellules composant un tétrimino dans chacun de ses états de rotation. `Game` récupère ensuite ces positions absolues (après offset) pour valider collisions et limites via `Grid`. Le module n’a aucune dépendance à `pygame` et ne contient aucune logique métier; il sert de brique de données simple et réutilisable.

### Données internes et invariants
- `row: int` — index de ligne (0-based) sur la grille logique.
- `column: int` — index de colonne (0-based) sur la grille logique.
- Invariants attendus côté appelant: `row >= 0`, `column >= 0` et, pour l’accès grille, `row < Grid.num_rows`, `column < Grid.num_cols` (vérifiés ailleurs, pas ici).

### API de la classe `Position`

#### `__init__(row: int, column: int)`
- Entrées: `row`, `column` (entiers, indices 0-based).
- Sortie: instance avec attributs assignés.
- Effets: aucun effet de bord; simple stockage des champs.
- Validation: aucune vérification interne des bornes/valeurs; les contrôles sont effectués par `Grid`/`Game`.

### Considérations de conception
- Simplicité volontaire: pas d’opérations (égalité/hash) pour rester légère; peut être enrichie si besoin (par ex. utilisation en sets/dicts).
- Neutralité: aucune connaissance de la taille de la grille ni de `pygame`.
- Lisibilité: clarifie les transformations appliquées par `Block` (offsets, rotations) en manipulant des objets plutôt que des tuples anonymes.
- Sérialisation: triviale si ajout d’I/O; actuellement non nécessaire.


