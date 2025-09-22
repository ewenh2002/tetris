## Module `grid.py` — Conception de la classe `Grid`

### Objectif du module et intégration dans le projet
`Grid` représente le plateau de Tetris sous forme d’une matrice d’entiers où chaque case contient l’ID d’un bloc (0 = vide, >0 = type de tétrimino). Le module encapsule toutes les opérations bas niveau sur cette matrice: vérification des bornes, test de vacuité, détection de lignes complètes, effacement et décalage des lignes, réinitialisation et rendu visuel. Il ne gère pas la logique des pièces (rotations, déplacements) ni la génération de nouvelles pièces: ces responsabilités appartiennent à `Block`/`blocks.py` et à l’orchestrateur `Game`. `Grid` est utilisé par `Game` pour valider la pose des tuiles d’une pièce et pour « verrouiller » une pièce dans la matrice. Le rendu (`draw`) consomme la palette fournie par `colors.py` et utilise `pygame` pour afficher l’état courant.

### Données internes et invariants
- `num_rows` = 20, `num_cols` = 10: dimensions fixes du plateau.
- `cell_size` = 30: taille d’une cellule en pixels pour le rendu.
- `grid`: liste 2D `num_rows x num_cols` d’entiers (ID de bloc). Invariant: valeurs dans `[0..7]` selon la palette de `Colors` (0 = vide).
- `colors`: tableau d’RGB aligné sur les IDs (indexation cohérente avec `Colors.get_cell_colors()`).

### API de la classe `Grid`

#### `print_grid()`
- Entrées: aucune.
- Sorties: aucune (effet: écrit une représentation texte sur la sortie standard).
- Effets de bord: I/O console uniquement.
- Usage: aide au debug; non utilisée par le rendu en production.

#### `is_inside(row: int, column: int) -> bool`
- Entrées: `row`, `column` (indices 0-based).
- Sortie: `True` si la position est dans les bornes du plateau, sinon `False`.
- Invariant: ne lit pas `grid` (ne dépend que des dimensions).
- Usage: validateur générique, appelé par `Game` pour s’assurer qu’une tuile reste dans le plateau.

#### `is_empty(row: int, column: int) -> bool`
- Entrées: `row`, `column` (supposés valides — pas de contrôle des bornes ici).
- Sortie: `True` si la case vaut 0, sinon `False`.
- Précondition: `is_inside(row, column)` doit être `True` avant l’appel (sinon IndexError possible).
- Usage: composant de la validation de collisions côté `Game`.

#### `is_row_full(row: int) -> bool`
- Entrées: `row` (0-based; supposé valide).
- Sortie: `True` si aucune cellule de la ligne ne vaut 0, sinon `False`.
- Logique: parcours séquentiel des colonnes; court-circuite dès qu’un 0 est trouvé.
- Complexité: O(num_cols) par appel.

#### `clear_row(row: int) -> None`
- Entrées: `row` (0-based; supposé valide).
- Sortie: aucune.
- Effets: remplace toutes les cellules de la ligne par 0.
- Usage: utilisé par `clear_full_rows` pour effacer les lignes complètes détectées.

#### `move_row_down(row: int, num_rows: int) -> None`
- Entrées: `row` (ligne source), `num_rows` (décalage vers le bas, >0).
- Sortie: aucune.
- Effets: copie la ligne `row` vers `row + num_rows`, puis met à 0 la ligne source.
- Préconditions: `row + num_rows` doit rester < `self.num_rows`.
- Usage: regroupe le décalage de plusieurs lignes après effacement(s) pour combler les vides.

#### `clear_full_rows() -> int`
- Entrées: aucune.
- Sortie: nombre de lignes effacées (int ≥ 0).
- Logique: itère de bas en haut; quand une ligne est pleine, l’efface et incrémente un compteur `completed`. Pour chaque ligne non pleine au-dessus d’au moins une ligne effacée, décale cette ligne vers le bas de `completed` via `move_row_down`.
- Propriétés: préserve l’ordre relatif des lignes non pleines; effectue un seul passage descendant.
- Complexité: O(num_rows × num_cols).

#### `reset() -> None`
- Entrées: aucune.
- Sortie: aucune.
- Effets: remet toutes les cellules de la matrice à 0.
- Usage: appelé par `Game.reset` pour démarrer une nouvelle partie.

#### `draw(screen: pygame.Surface) -> None`
- Entrées: `screen` (surface de rendu `pygame`).
- Sortie: aucune (effet: dessin sur l’écran fourni).
- Logique: pour chaque cellule, dessine un rectangle coloré en fonction de l’ID, avec un léger retrait pour voir les séparations.
- Dépendances: `pygame` (Rect, draw), `Colors` pour la palette.
- Couplage: purement visuel; ne modifie pas l’état logique.

### Rôles et responsabilités (résumé)
- Validation bas niveau (bornes, vacuité), effacement/décalage des lignes, rendu de la grille.
- Aucune gestion des mouvements/rotations de pièces: ces décisions sont prises dans `Game`/`Block`.
- Interface stable pour que `Game` puisse verrouiller les pièces et scorer après `clear_full_rows`.


