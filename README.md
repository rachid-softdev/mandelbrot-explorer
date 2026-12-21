# Mandelbrot Explorer

Exploration interactive des nombres complexes / Interactive exploration of complex numbers.

Application monopage (single HTML file) pour visualiser la suite de Mandelbrot : z(n+1) = z(n)² + c.

A single-file web app to visualize the Mandelbrot sequence: z(n+1) = z(n)² + c.

**Démo en ligne / Live demo :** https://rachid-softdev.github.io/mandelbrot-explorer/

---

## Aperçu / Preview

| Thème sombre (Français) | Thème clair (Anglais) |
|-------------------------|-----------------------|
| ![Dark mode FR](./screenshots/apercu-sombre-fr.png) | ![Light mode EN](./screenshots/apercu-clair-en.png) |

### Scénarios des captures

**Thème sombre — Français** : L'utilisateur a choisi le thème sombre et la langue française. Le curseur de la partie réelle est réglé sur −0.59 et celui de la partie imaginaire sur −0.85, soit `c = −0.59 − 0.85i`. Après 4 itérations, le module dépasse 2 (`|z|² = 5.7248895`) : le point s'échappe et la suite diverge. Le panneau de calcul affiche la formule de récurrence, la valeur de `z`, le module au carré et la conclusion ; l'historique complet contient les 4 valeurs calculées et la barre d'état indique la position du curseur (`−0.5831 ; 0.8800`).

**Thème clair — Anglais** : L'utilisateur a basculé en thème clair et en anglais. Le nombre complexe est réglé sur `c = −0.25 + 0.85i`. Après 15 itérations, le point reste dans le disque de rayon 2 (`|z|² = 0.9996109`) : la suite est encore bornée. L'interface affiche « Complex number c », « Real part », « Imaginary part », « Next step », « Auto play », etc. Le plan complexe (zoom 1.00×) montre la trajectoire, le cercle de rayon 2 en pointillés et le point courant ; l'historique complet contient les 15 valeurs calculées et la barre d'état indique la position du curseur (`0.5831 ; −0.6000`).

---

## Fonctionnalités / Features

- 🎨 **Thème clair / sombre** — basculez avec l'icône soleil/lune en haut de page. Mémorisé dans le navigateur.
- 🌐 **Bilingue FR / EN** — sélecteur de langue avec drapeaux SVG (France 🇫🇷, États-Unis + Royaume-Uni 🇺🇸🇬🇧 collés). Toute l'interface est traduite.
- 📐 **Plan complexe interactif** — déplacez-vous (cliquer-glisser), zoomez (molette, boutons + / −, pincer sur tactile) et cadrez la trajectoire ou revenez à la vue initiale.
- 🎯 **Contrôles** — partie réelle / imaginaire de `c`, nombre maximal d'itérations, vitesse de lecture.
- 🧮 **Calcul étape par étape** — suivez chaque itération de z, la formule de récurrence, le module au carré et la conclusion (divergence ou borne).
- 📜 **Historique complet** — liste de toutes les valeurs de z calculées.
- 🧭 **Barre d'état** — position du curseur, centre de la vue, itération courante, zoom, avec astuces d'utilisation.
- 📱 **Responsive** — s'adapte aux écrans de bureau et mobiles.

---

## Démarrage rapide / Quick start

Aucune installation requise. Aucun framework (pas de Next.js, React, etc.).

- **En ligne :** ouvrez directement la [démo](https://rachid-softdev.github.io/mandelbrot-explorer/).
- **Archive :** téléchargez la dernière version zippée depuis les [releases GitHub](https://github.com/rachid-softdev/mandelbrot-explorer/releases).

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
├── .nojekyll                # Désactive Jekyll pour GitHub Pages
├── index.html               # Application complète (HTML + CSS + JS, tout-en-un)
├── LICENSE                  # Licence MIT
├── README.md                # Ce fichier
└── screenshots/             # Captures d'écran réelles
    ├── apercu-sombre-fr.png # Thème sombre, français
    └── apercu-clair-en.png  # Thème clair, anglais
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
