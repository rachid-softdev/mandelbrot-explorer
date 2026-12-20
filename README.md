# Mandelbrot Explorer

Exploration interactive des nombres complexes / Interactive exploration of complex numbers.

Application monopage (single HTML file) pour visualiser la suite de Mandelbrot : z(n+1) = z(n)² + c.

A single-file web app to visualize the Mandelbrot sequence: z(n+1) = z(n)² + c.

---

## Aperçu / Preview

| Thème sombre (Français) | Thème clair (Anglais) |
|-------------------------|-----------------------|
| ![Dark mode FR](./screenshots/dark-fr.png) | ![Light mode EN](./screenshots/light-en.png) |

> Les captures d'écran ci-dessus sont à ajouter dans le dossier `screenshots/`. Ouvrez `index.html` dans votre navigateur, puis prenez une capture dans chaque thème/langue.

---

## Fonctionnalités / Features

- 🎨 **Thème clair / sombre** — basculez avec l'icône soleil/lune en haut de page. Mémorisé dans le navigateur.
- 🌐 **Bilingue FR / EN** — sélecteur de langue avec drapeaux SVG (France 🇫🇷, États-Unis + Royaume-Uni 🇺🇸🇬🇧 collés). Toutes les interfaces sont traduites.
- 📐 **Plan complexe interactif** — déplacez-vous (cliquer-glisser) et zoomez (molette ou pincer sur tactile).
- 🎯 **Contrôles** — partie réelle / imaginaire de `c`, nombre maximal d'itérations, vitesse de lecture.
- 🧮 **Calcul étape par étape** — suivez chaque itération de z, le module au carré et la conclusion (divergence ou borne).
- 📜 **Historique** — liste complète des valeurs de z calculées.
- 📱 **Responsive** — s'adapte aux écrans de bureau et mobiles.

---

## Démarrage rapide / Quick start

Aucune installation requise. Aucun framework (pas de Next.js, React, etc.).

```bash
# Ouvrez simplement le fichier HTML
open index.html
# ou double-cliquez sur index.html depuis votre explorateur de fichiers
```

1. Ouvrez `index.html` dans n'importe quel navigateur moderne.
2. Choisissez la langue (FR / EN) et le thème (clair / sombre) en haut de page.
3. Ajustez le nombre complexe `c` avec les curseurs.
4. Cliquez sur **Étape suivante** ou **Lecture automatique** pour voir la suite évoluer.
5. Déplacez et zoomez sur le plan complexe avec la souris ou le tactile.

---

## Structure du projet

```
mandelbrot-explorer/
├── index.html        # Application complète (HTML + CSS + JS, tout-en-un)
├── LICENSE           # Licence MIT
├── README.md         # Ce fichier
└── screenshots/      # Captures d'écran à ajouter (dark-fr.png, light-en.png)
```

---

## Captures d'écran à ajouter

Ajoutez ces deux images dans le dossier `screenshots/` :

1. **`screenshots/dark-fr.png`** — application en thème sombre, langue française.
2. **`screenshots/light-en.png`** — application en thème clair, langue anglaise.

Exemple de nomenclature attendue :

```
screenshots/
├── dark-fr.png
└── light-en.png
```

---

## Référence / Reference

- [Ensemble de Mandelbrot — Wikipédia (fr)](https://fr.wikipedia.org/wiki/Ensemble_de_Mandelbrot)
- [Mandelbrot set — Wikipedia (en)](https://en.wikipedia.org/wiki/Mandelbrot_set)

---

## Licence

Ce projet est sous licence [MIT](./LICENSE).

---

## Auteur

Fait avec ❤️ en HTML/CSS/JS pur — une seule page, zéro dépendance.
