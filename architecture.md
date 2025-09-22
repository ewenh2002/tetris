## Architecture du projet

### `main.py`
- Point d’entrée de l’application; initialise `pygame` et la fenêtre.
- Configure les polices, les surfaces de texte (Score, Next, Game Over).
- Définit les zones UI (`score_rect`, `next_rect`) et la taille de l’écran.
- Crée l’horloge et l’instance `Game` qui contient toute la logique du jeu.
- Enregistre un timer (`GAME_UPDATE`) pour faire tomber la pièce à intervalle régulier.
- Boucle d’événements: gère fermeture, appuis clavier et tick du timer.
- Redirige les actions (gauche/droite/bas/rotation) vers les méthodes de `Game`.
- Met à jour le score lors des déplacements vers le bas.
- Dessine l’arrière-plan, les panneaux d’UI, le score et appelle `game.draw`.
- Rafraîchit l’affichage et limite la boucle à 60 FPS.

### `game.py`
- Orchestration de la partie: état global, pièces courante/suivante, score et fin de jeu.
- Charge optionnellement les sons/musique depuis `sounds/` (désactivés si absents).
- Gère la file de pièces en pseudo-sacs: sélection aléatoire sans répétitions immédiates.
- Fait bouger la pièce (gauche/droite/bas) en validant collisions et limites.
- Verrouille la pièce quand elle ne peut plus descendre et génère la suivante.
- Efface les lignes pleines via `Grid.clear_full_rows` et met à jour le score.
- Gère la rotation avec validation; joue les sons si disponibles.
- Détecte l’état de game over quand une nouvelle pièce ne peut pas être placée.
- Permet de réinitialiser entièrement l’état pour relancer une partie.
- Dessine la grille, la pièce active et la prévisualisation de la pièce suivante.

### `grid.py`
- Représente le plateau de jeu: matrice 20x10 d’IDs de cellules.
- Fournit des helpers: `is_inside`, `is_empty`, `is_row_full`.
- Implémente l’effacement d’une ligne (`clear_row`) et la descente de blocs au-dessus.
- Algorithme de nettoyage: parcourt de bas en haut, compte les lignes complètes.
- Décale plusieurs lignes d’un coup via `move_row_down` en utilisant le compteur.
- Réinitialise la grille à zéro pour une nouvelle partie (`reset`).
- Conserve une palette de couleurs indexée par ID via `Colors`.
- Méthode `draw`: rend chaque cellule avec son coloris correspondant.
- Détermine visuellement les bordures de cellules via des rectangles `pygame.Rect`.
- Indépendante de la logique de pièces; manipule uniquement des IDs de bloc.

### `block.py`
- Classe de base des pièces (tétriminos) avec un `id` et des états de rotation.
- Stocke `cells`: dictionnaire état->liste de positions relatives.
- Gère les décalages globaux (`row_offset`, `column_offset`) et la taille d’une cellule.
- Méthodes de mouvement incrémental en lignes/colonnes.
- `get_cell_positions` retourne les positions absolues en appliquant les offsets.
- `rotate`/`undo_rotation` parcourent circulairement les états définis.
- `draw` rend chaque tuile de la pièce avec la couleur associée à l’ID.
- Ne connaît pas la grille; la collision est gérée par `Game`/`Grid`.
- Centralise les aspects communs à tous les tétriminos concrets.
- Facilite l’extension ou l’ajustement de comportements partagés.

### `blocks.py`
- Définit les 7 tétriminos concrets: L, J, I, O, S, T, Z.
- Chaque classe hérite de `Block` et renseigne ses formes par rotation.
- Les formes sont des listes de `Position` relatives pour chaque état.
- Positionne la pièce initiale via `move` pour un spawn cohérent.
- `IBlock` et `OBlock` ont des ajustements de spawn spécifiques (alignements).
- Encapsule la donnée de configuration; aucune logique de collision ici.
- Permet un ajout facile de nouvelles variantes si nécessaire.
- Utilisé par `Game` pour créer et alterner les pièces.
- Garantit l’unicité des `id` pour le mapping des couleurs et de la grille.
- Reste purement déclaratif, favorisant la lisibilité et la maintenance.

### `position.py`
- Structure minimale qui encapsule une position (ligne, colonne).
- Sert de type simple pour décrire les tuiles d’un tétrimino.
- Utilisée dans `Block`, `blocks.py` et la logique de rendu.
- Évite d’utiliser des tuples nus, rendant le code plus clair.
- Favorise la lisibilité des transformations (offsets, rotations).
- Peut être étendue ultérieurement (égalité, hashing) si besoin.
- Ne contient aucune logique métier; pure donnée.
- Indépendante de `pygame` et de la grille.
- Facilite les conversions entre coordonnées relatives et absolues.
- Simple et volontairement légère pour rester performante.

### `colors.py`
- Centralise la palette de couleurs utilisée par la grille et les pièces.
- Expose des constantes RGB nommées pour la cohérence visuelle.
- `get_cell_colors` retourne un tableau indexé par `id` de bloc (0 = fond).
- Évite la duplication des couleurs dans plusieurs modules.
- Permet d’ajuster facilement le thème du jeu.
- Utilisé par `Grid.draw` et `Block.draw` pour la coloration.
- Fournit aussi des couleurs d’UI (ex. bleu clair/foncé).
- Sans dépendance à `pygame`, ce n’est qu’un réservoir de valeurs.
- Rend le mappage couleur->ID explicite et stable.
- Base pour l’accessibilité/skins si on souhaite étendre.

### `README.md`
- Document d’accueil décrivant le projet, ses fonctionnalités et l’installation.
- Explique rapidement le gameplay, les contrôles et l’objectif.
- Donne les commandes d’installation de `pygame` et de lancement (à adapter ici à `main.py`).
- Sert de point d’entrée pour les contributeurs et utilisateurs.
- Peut être mis à jour pour refléter les changements (sons optionnels, chemins relatifs).
- Liste les crédits et sources de sons.
- Fournit un aperçu pour comprendre rapidement le scope du projet.
- Non lié à l’exécution; pure documentation.
- Utile pour contextualiser l’architecture globale et les décisions.
- Complémentaire à ce fichier `architecture.md` pour une vue d’ensemble.


