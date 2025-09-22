## Module `block.py` — Conception de la classe `Block`

### Objectif du module et intégration dans le projet
`Block` est la classe de base abstraite (non formellement abstraite en Python, mais conceptuellement) pour les tétriminos. Elle encapsule l’état commun et les comportements partagés: positionnement relatif des tuiles, gestion des rotations cycliques, déplacement (offset ligne/colonne) et rendu d’une pièce. Les pièces concrètes (`LBlock`, `JBlock`, `IBlock`, `OBlock`, `SBlock`, `TBlock`, `ZBlock`) définissent uniquement leurs géométries par état de rotation via un dictionnaire `cells`. `Game` pilote les instances de `Block` (déplacements, rotations, verrouillage) et délègue à `Grid` la validation des collisions et l’intégration dans la matrice. `Colors` fournit la palette selon l’`id` de la pièce pour le rendu.

### Données internes et invariants
- `id: int` — identifiant unique du type de bloc (1..7), utilisé pour la couleur et la grille.
- `cells: dict[int, list[Position]]` — pour chaque état de rotation, liste des tuiles en coordonnées relatives (0,0 comme origine de la pièce).
- `cell_size: int = 30` — taille pixel d’un carré pour le rendu.
- `row_offset: int` et `column_offset: int` — décalage absolu appliqué aux positions relatives.
- `rotation_state: int` — index courant dans `cells`; évolue circulairement.
- `colors: list[RGB]` — palette indexée par `id` fournie par `Colors.get_cell_colors()`.
- Invariant: `rotation_state` ∈ `[0 .. len(cells)-1]`.

### API de la classe `Block`

#### `__init__(id: int)`
- Entrées: `id` (doit correspondre à une entrée valide de la palette/carte d’ID).
- Sortie: instance correctement initialisée.
- Effets: initialise les structures (`cells` vide par défaut), offsets à 0, état de rotation à 0, palette.
- Note: les sous-classes doivent ensuite remplir `self.cells` et effectuer un `move` initial pour le spawn.

#### `move(rows: int, columns: int) -> None`
- Entrées: `rows`, `columns` (déplacements relatifs en cellules; positifs, négatifs ou nuls).
- Sortie: aucune.
- Effets: incrémente `row_offset` et `column_offset` par les valeurs fournies.
- Rôle: translation de la pièce sur la grille logique (sans validation); `Game` vérifie ensuite la validité via `Grid`.

#### `get_cell_positions() -> list[Position]`
- Entrées: aucune.
- Sortie: liste de `Position` absolues après application des offsets actuels.
- Logique: part de `self.cells[self.rotation_state]`, additionne `row_offset`/`column_offset` à chaque position relative et retourne une nouvelle liste.
- Usage: base pour le rendu (`draw`) et pour la validation de collisions dans `Game`.

#### `rotate() -> None`
- Entrées: aucune.
- Sortie: aucune.
- Effets: passe à l’état de rotation suivant; si on dépasse le dernier, revient à 0 (cycle).
- Note: la validation (collisions/bornes) n’est pas faite ici; `Game` peut appeler `undo_rotation` si la rotation est invalide.

#### `undo_rotation() -> None`
- Entrées: aucune.
- Sortie: aucune.
- Effets: revient à l’état de rotation précédent; si on est avant le premier, passe au dernier (cycle inverse).
- Rôle: annuler une rotation qui viole les contraintes détectées par `Game`/`Grid`.

#### `draw(screen: pygame.Surface, offset_x: int, offset_y: int) -> None`
- Entrées: `screen` (surface `pygame`), `offset_x`, `offset_y` (décalage pixel pour placer la grille dans la fenêtre).
- Sortie: aucune.
- Logique: pour chaque tuile retournée par `get_cell_positions`, calcule un rectangle pixel: `(offset_x + col*cell_size, offset_y + row*cell_size, cell_size-1, cell_size-1)` et le dessine avec la couleur `colors[self.id]`.
- Effets: rendu visuel uniquement; ne modifie pas l’état logique de la pièce.
- Couplage: dépend de `pygame` pour le dessin; dépend de `Colors` pour la palette.

### Rôles et responsabilités (résumé)
- Centraliser le comportement commun des tétriminos: déplacement, rotation, positions absolues, rendu.
- Laisser la définition de la géométrie aux sous-classes et la validation/gestion des collisions à `Game`/`Grid`.
- Fournir une API simple et stable utilisée par l’orchestrateur du jeu et le moteur d’affichage.


