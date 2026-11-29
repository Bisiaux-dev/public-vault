---
title: 06 - Qualité (tests, CI, Javadoc)
tags: [2d-game, tests, ci]
equipe: ["[[Pierre]]", "[[Chris]]"]
---

Retour : [[2D-Game/index|2D Game]]

## Tests

- [x] Ajouter JUnit 5 au module `core` (`core/build.gradle`)
- [x] Tests unitaires du combat
- [x] Tests unitaires des effets des objets
- [x] Tests unitaires des conditions de victoire et de défaite
- [x] Tests unitaires des comportements des ennemis et des déplacements

## Automatisation

- [x] Lancer les tests automatiquement (script ou pipeline GitHub Actions avec `./gradlew test` à chaque push) : `.github/workflows/ci.yml` (tests + build du `.jar`). *Bloqué côté GitHub le 2026-11-29 : facturation Actions de l'organisation à régler ; les mêmes commandes passent en local.*
- [ ] Mesurer la couverture (plugin Gradle `jacoco`) et l'afficher dans la CI
- [ ] Fixer un seuil minimal de couverture

## Documentation

- [ ] Écrire la Javadoc de toutes les classes et méthodes importantes
- [ ] Générer la Javadoc (`./gradlew javadoc`)
- [x] Écrire un README complet : présentation, installation, lancement, contrôles, architecture
