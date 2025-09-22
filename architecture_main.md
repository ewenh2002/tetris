## Module `main.py` — Conception du point d’entrée

### Objectif du module et intégration dans le projet
`main.py` est le point d’entrée qui initialise `pygame`, configure la fenêtre, le rendu de l’interface (titres, zones Score/Next/Game Over), l’horloge, le timer de mise à jour et instancie `Game`. Il orchestre la boucle d’événements, traduit les entrées clavier en appels de méthodes de `Game`, déclenche la mise à jour régulière (chute de la pièce) via un événement minuterie, et effectue le rendu final (UI + grille + pièces). Toute la logique métier (collisions, scoring, verrouillage) reste dans `Game`/`Grid`/`Block`; `main.py` se concentre sur l’IHM, l’initialisation et le cycle de vie applicatif.

### Éléments initiaux et état local
- Initialisation `pygame` et création de la fenêtre `500x620` avec titre « Python Tetris ».
- Création des polices et surfaces de texte: « Score », « Next », « GAME OVER ».
- Définition des rectangles UI: `score_rect` et `next_rect` pour encadrer les panneaux latéraux.
- Création de l’horloge (`pygame.time.Clock`) pour plafonner le framerate à 60 FPS.
- Instanciation de `Game` (orchestrateur logique) et configuration d’un `USEREVENT` périodique (`GAME_UPDATE` toutes 200 ms).

### Boucle d’événements et interactions
- Fermeture: sur `pygame.QUIT`, libère `pygame` et `sys.exit()`.
- Clavier (`KEYDOWN`):
  - Si `game_over` est `True`, réinitialise la partie via `Game.reset()`.
  - Flèche gauche/droite: appel de `Game.move_left()` / `Game.move_right()` si la partie est active.
  - Flèche bas: `Game.move_down()` + incrément du score via `update_score(0, 1)` (descente manuelle récompensée).
  - Flèche haut: `Game.rotate()` si la partie est active.
- Timer (`GAME_UPDATE`): toutes 200 ms, déclenche `Game.move_down()` si la partie est en cours.

### Rendu et mise à jour d’écran
- Remplit le fond avec `Colors.dark_blue`.
- Affiche les libellés « Score » et « Next », dessine les panneaux (`score_rect`, `next_rect`) en `Colors.light_blue`.
- Affiche la valeur courante du score, centrée dans `score_rect`.
- Affiche « GAME OVER » lorsque `game.game_over` est vrai.
- Délègue le rendu de la grille et des pièces à `Game.draw(screen)`.
- Rafraîchit l’affichage (`pygame.display.update()`) et cadence la boucle (`clock.tick(60)`).

### Responsabilités (résumé)
- Gérer l’initialisation `pygame`, la fenêtre, les polices et l’UI statique.
- Traduire les événements utilisateur en appels aux méthodes de `Game`.
- Programmer la chute régulière via un `USEREVENT`.
- Composer le rendu final en combinant UI et dessin délégué à `Game`.
- Laisser la logique de jeu (état, collisions, score, verrouillage) aux modules dédiés.


