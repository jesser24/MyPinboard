<p align="center"><img src="assets/icons/icon-128.png" width="96" alt="Icône MyPinboard"></p>
<h1 align="center">MyPinboard</h1>
<p align="center">Un presse-papiers visuel pour Windows, accessible depuis le bord de l’écran.</p>

![Bibliothèque en thème sombre](docs/images/bibliotheque-sombre.png)

> Les captures viennent de l’aperçu navigateur avec des données de démonstration. Le rendu Windows (Acrylic, Mica) peut différer.

## Fonctionnalités

- **Capture** de textes, liens, images, fichiers et dossiers copiés.
- **Languette latérale** : un clic ouvre le panneau ; on peut aussi y glisser un fichier.
- **Bibliothèque** : collections, favoris, épingles, étiquettes et actions groupées.
- **Recherche** et palette de commandes (`Ctrl+K`).
- **Confidentialité** : stockage local, pause de la capture, applications exclues.
- **Personnalisation** : thème, couleur d’accent, transparence, position de la languette et animations.

## Aperçu

### Panneau rapide
![Panneau rapide](docs/images/panneau.png)

### Thème clair
![Bibliothèque en thème clair](docs/images/bibliotheque-claire.png)

### Apparence
![Réglages d’apparence](docs/images/appearance.png)

### Languette
![Réglages de la languette](docs/images/toggle.png)

### Animations
![Réglages des animations](docs/images/animations.png)

## Raccourcis

| Raccourci | Action |
|---|---|
| `Win+Alt+S` | Ouvrir ou fermer le panneau |
| `Win+Alt+P` | Mettre la capture en pause |
| `Win+Alt+C` | Capturer le presse-papiers |
| `Ctrl+F` | Rechercher |
| `Ctrl+K` | Palette de commandes |
| `Entrée` | Copier l’élément |
| `Suppr` / `Ctrl+Z` | Supprimer / annuler |

## Architecture

```mermaid
flowchart LR
  UI["Interface React + TypeScript"] <--> T["Tauri 2"]
  T <--> C["Cœur Rust : capture, déduplication, base de données"]
  C <--> W["Presse-papiers Windows"]
```

## Développement

Prérequis : Node.js, Rust et les [prérequis Tauri](https://v2.tauri.app/start/prerequisites/).

```bash
npm install
npm run tauri dev   # application
npm test            # tests unitaires
```

## Documentation

[Architecture](docs/ARCHITECTURE.md) · [Journal de développement](docs/DEVLOG.md) · [Rapport de tests](docs/TEST_REPORT.md) · [Tests manuels](docs/MANUAL_TESTS.md) · [Licence](LICENSE)
