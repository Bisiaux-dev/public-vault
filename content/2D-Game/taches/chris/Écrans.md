---
title: Écrans
tags: [2d-game, dev, taches]
equipe: ["[[Chris]]"]
---

Le moteur LibGDX, les entrées, le rendu et les écrans du jeu (pattern State).

Retour : [[2D-Game/taches/chris/index|Tâches de Chris]] · [[2D-Game/ideas/pierre/Bullet hell roguelike - UML|UML]] §3.1, §5.1

- [x] Renommer `MyFirstLibGDXGame` en `BulletHellGame`, et `GameScreen` en `PlayingScreen`
- [x] Chaque écran étend `BaseScreen` (codée dans le [[2D-Game/taches/commun/Socle|socle]]) et redéfinit `update()` et `draw()`
- [x] `InputHandler` (étend `InputAdapter`) et l'enum `Action`
- [x] `Renderer` : `SpriteBatch`, planches de sprites (`assets/sprites/`, à la place d'un atlas), HUD (PV, numéro du boss, dashs, score)
- [x] Écrans : `MainMenuScreen`, `ShipSelectScreen`, `PlayingScreen`, `PauseScreen`, `RewardScreen`, `EditorScreen` et `GameOverScreen` (`ShopScreen` retiré le 2026-11-24 avec la méta-progression)
- [x] Transitions entre écrans comme dans le diagramme d'états (UML §5.1)
- [x] Tests : `InputHandler` associe bien les touches aux actions ; `wasPressed()` n'est vrai qu'une frame
