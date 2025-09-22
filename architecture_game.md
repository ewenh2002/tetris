## Module `game.py` — Conception de la classe `Game`

### Objectif du module et intégration dans le projet
`Game` orchestre la partie de Tetris: il maintient l’état courant (grille, pièce active, pièce suivante, score, fin de jeu), applique les actions du joueur (déplacements/rotation), valide et verrouille les pièces dans la `Grid`, calcule le score et déclenche les effets audio s’ils sont disponibles. Il s’appuie sur `Grid` pour les opérations de matrice (bornes, vacuité, nettoyage de lignes), sur `Block`/`blocks.py` pour la représentation/rotation/dessin des tétriminos, et sur `colors.py` indirectement via ces modules. `main.py` pilote la boucle d’événements et appelle les méthodes publiques de `Game`.

### État interne et invariants
- `grid: Grid` — plateau 20x10.
- `blocks: list[Block]` — « sac » courant de pièces non encore tirées (évite répétitions immédiates).
- `current_block: Block` — pièce contrôlée par le joueur.
- `next_block: Block` — prévisualisation; deviendra `current_block` au prochain verrouillage.
- `game_over: bool` — vrai si une nouvelle pièce ne peut pas être posée.
- `score: int` — total des points.
- `rotate_sound`, `clear_sound`: sons optionnels (`None` si absents), musique jouée en boucle si disponible.

### API de la classe `Game`

#### `__init__()`
- Entrées: aucune.
- Sortie: instance initialisée prête à jouer.
- Effets: instancie `Grid`, prépare le sac de pièces, tire `current_block` et `next_block`, initialise score/états, tente de charger les sons depuis `sounds/` (silence si non présent).

#### `update_score(lines_cleared: int, move_down_points: int) -> None`
- Entrées: nombre de lignes effacées (0..3) et points de déplacement vers le bas (accélération manuelle).
- Sortie: aucune.
- Logique: ajoute 100/300/500 points pour 1/2/3 lignes et ajoute le bonus `move_down_points`.
- Rôle: centraliser la politique de scoring, appelée après nettoyage de lignes et descente manuelle.

#### `get_random_block() -> Block`
- Entrées: aucune.
- Sortie: une instance de tétrimino aléatoire.
- Logique: si le sac est vide, le reconstitue avec les 7 pièces; choisit aléatoirement, l’enlève du sac et la retourne.
- Propriété: distribution plus uniforme que tirage avec remise.

#### `move_left() -> None` / `move_right() -> None`
- Entrées: aucune.
- Sortie: aucune.
- Logique: applique un déplacement horizontal de ±1 colonne à `current_block`; si hors-bornes ou collision détectée après le déplacement, annule (mouvement conservatif).
- Dépendances: `block_inside()` et `block_fits()` pour la validation.

#### `move_down() -> None`
- Entrées: aucune.
- Sortie: aucune.
- Logique: tente de descendre la pièce d’une ligne; si invalide, remonte d’une ligne et appelle `lock_block()`.
- Effet: déclenche potentiellement verrouillage/nettoyage/score et passage à la pièce suivante.

#### `lock_block() -> None`
- Entrées: aucune.
- Sortie: aucune.
- Logique: écrit l’ID de `current_block` dans `grid.grid` pour chacune de ses tuiles; passe `next_block` en `current_block` et tire une nouvelle `next_block`; appelle `grid.clear_full_rows()` et met à jour le score; joue `clear_sound` si lignes effacées; si la nouvelle `current_block` ne rentre pas, passe `game_over` à `True`.

#### `reset() -> None`
- Entrées: aucune.
- Sortie: aucune.
- Effets: réinitialise la grille, le sac de pièces, tire de nouvelles `current_block`/`next_block`, remet `score` à 0 et `game_over` à `False`.
- Usage: redémarrer une partie depuis `main.py`.

#### `block_fits() -> bool`
- Entrées: aucune.
- Sortie: `True` si toutes les tuiles de `current_block` pointent des cases vides dans la grille; sinon `False`.
- Logique: pour chaque tuile absolue, interroge `grid.is_empty(row, column)`.
- Précondition: les tuiles doivent être à l’intérieur; `block_inside()` est appelée en complément dans les mouvements/rotations.

#### `rotate() -> None`
- Entrées: aucune.
- Sortie: aucune.
- Logique: appelle `current_block.rotate()`; si hors-bornes ou collision, appelle `undo_rotation()` pour annuler; sinon joue `rotate_sound` si disponible.
- Rôle: fournir une rotation sûre, validée contre la grille.

#### `block_inside() -> bool`
- Entrées: aucune.
- Sortie: `True` si toutes les tuiles de `current_block` sont dans les bornes de la grille; sinon `False`.
- Logique: pour chaque tuile absolue, interroge `grid.is_inside(row, column)`.

#### `draw(screen: pygame.Surface) -> None`
- Entrées: surface `pygame`.
- Sortie: aucune.
- Logique: dessine la grille puis `current_block`; dessine `next_block` dans le panneau latéral avec un offset (légèrement différent pour `OBlock` et `IBlock` afin d’uniformiser l’aperçu).
- Effets: rendu visuel uniquement.

### Responsabilités clés (résumé)
- Gérer l’état de jeu, la sélection pseudo-uniforme des pièces, la validation des actions joueur, le verrouillage et le scoring.
- Déléguer: collisions/bornes/rendu cellule à `Grid`, géométrie/rendu tuile à `Block`, boucle d’événements/UI à `main.py`.


