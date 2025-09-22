## Module `blocks.py` — Conception des tétriminos concrets

### Objectif du module et intégration dans le projet
Ce module déclare les 7 classes concrètes de tétriminos (`LBlock`, `JBlock`, `IBlock`, `OBlock`, `SBlock`, `TBlock`, `ZBlock`) en héritant de la classe de base `Block`. Chaque classe fournit la description géométrique de la pièce sous forme d’un dictionnaire `cells` qui mappe un état de rotation à une liste de positions relatives (`Position`). Le module n’implémente aucune logique de collision ni de rendu: ces responsabilités sont gérées par `Game` et `Block`. `Game` instancie ces classes, en sélectionne aléatoirement et délègue les déplacements/rotations à l’API de `Block`, puis vérifie l’intégration avec `Grid`. Les IDs affectés aux pièces assurent la correspondance avec la palette de `Colors` et les valeurs stockées dans la matrice de `Grid`.

### Convention commune à toutes les classes
- Héritage: `class XBlock(Block)`.
- `__init__`: appelle `super().__init__(id=K)` avec un ID unique (1..7), initialise `self.cells` pour 4 (ou 1) états, puis effectue un `self.move(r, c)` pour le positionnement initial (spawn).
- `self.cells`
  - Clés: états de rotation `0,1,2,3` (ou seulement `0` pour `OBlock`).
  - Valeurs: listes de `Position(row, column)` relatives à l’origine de la pièce.
- Entrées de l’init: aucune externe; tout est déterministe.
- Sorties: instance prête avec géométrie et offset de spawn.
- Logique spécifique: choix des formes par rotation et ajustements d’offset pour un spawn centré/aligné.

### `LBlock`
- ID: 1.
- `__init__`: définit 4 rotations; forme en « L » classique.
- `self.move(0, 3)`: spawn horizontalement centré.
- Rotations: alternent entre base couchée et versions pivotées; chaque état conserve 4 tuiles.
- Entrées/Sorties: aucune/IHM non concernée; construit `cells` et offsets.
- Usage: `Game` s’appuie sur `Block.get_cell_positions` pour la collision et le rendu.

### `JBlock`
- ID: 2.
- `__init__`: 4 rotations; miroir de `LBlock`.
- `self.move(0, 3)`: spawn centré.
- Rotations: symétriques à celles de L mais inversées; couverture de 4 orientations.
- Particularité: distribution des tuiles pour maintenir compacité à la rotation.

### `IBlock`
- ID: 3.
- `__init__`: 4 rotations; ligne de 4 tuiles.
- `self.move(-1, 3)`: l’offset en ligne négatif ajuste le spawn (pièce haute et large).
- Rotations: horizontal (états 0 et 2) et vertical (1 et 3) avec translations adaptées.
- Remarque: nécessite souvent un décalage de spawn différent pour rester visible/centré.

### `OBlock`
- ID: 4.
- `__init__`: 1 seule rotation (carré 2x2) car rotation symétrique.
- `self.move(0, 4)`: léger décalage en colonnes pour centrage visuel.
- Invariance: forme identique sous rotation, simplifiant la gestion.

### `SBlock`
- ID: 5.
- `__init__`: 4 rotations; forme en zig « S ».
- `self.move(0, 3)`: spawn centré.
- Rotations: alternent orientations horizontales et verticales avec chevauchements internes contrôlés.

### `TBlock`
- ID: 6.
- `__init__`: 4 rotations; forme en « T » avec pivot central.
- `self.move(0, 3)`: spawn centré.
- Rotations: couvrent haut, droite, bas, gauche; la case centrale sert de pivot implicite.

### `ZBlock`
- ID: 7.
- `__init__`: 4 rotations; forme en zig « Z » (miroir de `SBlock`).
- `self.move(0, 3)`: spawn centré.
- Rotations: symétriques à `SBlock` mais inversées latéralement.

### Notes de conception
- Les positions dans `cells` sont minimales et lisibles; pas de logique impérative ici.
- Les offsets de spawn (`move`) sont choisis empiriquement pour un centrage initial cohérent.
- La validation des rotations et déplacements est déléguée à `Game`/`Grid` (pas de vérification ici).
- Les IDs doivent rester stables pour conserver la correspondance couleurs/grille.
- L’ajout d’un nouveau bloc suit le même pattern: définir `cells` et appliquer un `move` initial.


