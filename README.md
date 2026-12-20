# Mandelbrot Explorer

Exploration interactive des nombres complexes / Interactive exploration of complex numbers.

Application monopage (single HTML file) pour visualiser la suite de Mandelbrot : z(n+1) = z(n)² + c.

A single-file web app to visualize the Mandelbrot sequence: z(n+1) = z(n)² + c.

---

## Aperçu / Preview

| Thème sombre (Français) | Thème clair (Anglais) |
|-------------------------|-----------------------|
| ![Dark mode FR](./screenshots/dark-fr.svg) | ![Light mode EN](./screenshots/light-en.svg) |

### Scénarios des captures

**Thème sombre — Français** : L'utilisateur a choisi le thème sombre et la langue française. Le curseur de la partie réelle est réglé sur -0.59 et celui de la partie imaginaire sur -0.85. Après 7 itérations, le point z reste dans le disque de rayon 2 (|z|² = 1.4523), la suite est encore bornée. L'historique affiche les deux premières valeurs de z.

**Thème clair — Anglais** : L'utilisateur a basculé en thème clair et en anglais. Même configuration de c (-0.59 - 0.85i) et 7 itérations. L'interface affiche "Complex number c", "Real part", "Imaginary part", "Next step", "Auto play", etc. Le plan complexe affiche la trajectoire, le cercle de rayon 2 et le point actuel.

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
└── screenshots/      # Captures d'écran
    ├── dark-fr.svg   # Thème sombre, français
    └── light-en.svg  # Thème clair, anglais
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
