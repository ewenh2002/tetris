## Module `colors.py` — Conception de la classe `Colors`

### Objectif du module et intégration dans le projet
`Colors` centralise la palette de couleurs utilisée par le rendu de la grille et des pièces. Il expose des constantes RGB nommées pour l’UI et fournit une méthode de fabrique `get_cell_colors` qui retourne un tableau indexé par l’ID de cellule/bloc. Ainsi, `Grid` et `Block` peuvent traduire un identifiant logique (0 = vide, 1..7 = type de bloc) en une couleur affichable sans dupliquer la configuration. Le module ne dépend d’aucune autre librairie et ne gère aucune logique de rendu; il sert d’unique source de vérité pour la palette, garantissant cohérence visuelle et facilité d’évolution (thèmes, accessibilité).

### Données internes et invariants
- Attributs de classe RGB (tuples d’entiers 0..255): `dark_grey`, `green`, `red`, `orange`, `yellow`, `purple`, `cyan`, `blue`, `white`, `dark_blue`, `light_blue`.
- Invariant: chaque tuple contient exactement 3 entiers dans [0, 255].
- Convention d’indexation: l’index 0 de la palette renvoyée par `get_cell_colors` correspond au fond (vide), puis 1..7 aux types de blocs.

### API de la classe `Colors`

#### `get_cell_colors() -> list[tuple[int, int, int]]` (méthode de classe)
- Entrées: aucune.
- Sortie: une liste ordonnée de tuples RGB, de longueur 8, dont l’ordre est: `[dark_grey, green, red, orange, yellow, purple, cyan, blue]`.
- Rôle: fournir la table de correspondance ID -> couleur utilisée par `Grid.draw` (pour colorer les cellules selon leur ID) et `Block.draw` (pour colorer les tuiles d’une pièce via son `id`).
- Logique: renvoie directement une liste composée des attributs de classe; pas d’état mutable ni de calcul dynamique.
- Invariants consommés: l’ID 0 doit toujours mapper sur `dark_grey` (fond de la grille), les IDs 1..7 sur des couleurs distinctes et stables pour chaque type de tétrimino.
- Effets de bord: aucun (fonction pure). La liste retournée peut être lue sans précaution; éviter de la modifier in-place côté appelant.

### Utilisation typique dans le projet
- `Grid.__init__`: stocke `self.colors = Colors.get_cell_colors()` pour colorer chaque cellule lors du rendu.
- `Block.__init__`: stocke `self.colors = Colors.get_cell_colors()` pour colorer la pièce selon son `id` lors de `draw`.
- UI: `dark_blue` et `light_blue` sont utilisés par l’interface (panneaux Score/Next, fond), tandis que `white` sert au texte (dans `main.py`).

### Notes de conception
- Séparation des préoccupations: configuration des couleurs isolée de la logique de grille et de pièce.
- Stabilité des IDs: changer l’ordre de `get_cell_colors` impacte tout le rendu; à modifier avec prudence.
- Extensibilité: pour des thèmes, on peut fournir un second ensemble de constantes ou une fabrique paramétrée.
- Neutralité: pas de dépendance à `pygame` ni au reste du moteur; module purement déclaratif.


