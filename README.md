# 🐕 Élevage Excellence — Site Web Premium

Site web professionnel pour un élevage premium de bergers allemands en France.  
Design élégant, 100% responsive, statique et prêt à déployer sur GitHub + Vercel.

---

## 📋 Description du projet

**Élevage Excellence** est un site vitrine et de vente en ligne pour un élevage de bergers allemands LOF. Il a été conçu pour :

- Présenter l'élevage, les reproducteurs et les chiots disponibles
- Permettre la réservation en ligne via un formulaire modal
- Inspirer confiance grâce à un design haut de gamme

### ✨ Fonctionnalités

- Navigation sticky avec effet blur au scroll
- Hero section animée avec badge social proof
- Section "Pourquoi nous choisir" avec 4 cartes
- Présentation de l'élevage avec statistiques animées
- Fiches reproducteurs (mâle + 2 femelles)
- Catalogue chiots avec filtre par sexe et modal de réservation
- Galerie photo CSS masonry avec overlays
- Témoignages clients
- FAQ accordéon JS
- Formulaire de contact avec validation
- Footer complet avec mentions légales
- Menu burger mobile fonctionnel
- Toast de confirmation après envoi de formulaire

---

## 🛠️ Technologies utilisées

| Technologie | Usage |
|---|---|
| **HTML5 sémantique** | Structure (nav, main, section, article, footer) |
| **CSS3 pur** | Design, animations, responsive (dans `<style>`) |
| **JavaScript Vanilla** | Toutes les interactions (dans `<script>`) |
| **Google Fonts CDN** | Playfair Display + DM Sans |
| **Intersection Observer API** | Scroll reveal & compteurs animés |

**Aucune dépendance NPM.** Fonctionne en `file://` et `http://`.

---

## 🚀 Déploiement GitHub + Vercel (pas à pas)

### Étape 1 — Préparer les fichiers

Assurez-vous d'avoir ces 3 fichiers :
```
elevage-excellence/
├── index.html
├── vercel.json
└── README.md
```

### Étape 2 — Créer un dépôt GitHub

1. Allez sur [github.com](https://github.com) et connectez-vous
2. Cliquez sur **"New repository"** (bouton vert en haut à droite)
3. Nommez le dépôt : `elevage-excellence`
4. Choisissez **Public** (requis pour Vercel gratuit)
5. Cliquez **"Create repository"**

### Étape 3 — Pousser les fichiers sur GitHub

**Via l'interface GitHub (sans Git) :**
1. Dans votre dépôt vide, cliquez **"uploading an existing file"**
2. Glissez-déposez vos 3 fichiers
3. Cliquez **"Commit changes"**

**Via Git en ligne de commande :**
```bash
cd elevage-excellence
git init
git add .
git commit -m "🚀 Initial commit - Élevage Excellence"
git branch -M main
git remote add origin https://github.com/VOTRE_USERNAME/elevage-excellence.git
git push -u origin main
```

### Étape 4 — Connecter Vercel

1. Allez sur [vercel.com](https://vercel.com) et créez un compte (gratuit)
2. Cliquez **"Add New Project"**
3. Cliquez **"Import Git Repository"**
4. Sélectionnez votre dépôt `elevage-excellence`
5. **Ne changez rien** dans les paramètres (Vercel détecte automatiquement le site statique)
6. Cliquez **"Deploy"**

⏱️ Le déploiement prend 30 secondes. Votre site est en ligne !

### Étape 5 — Domaine personnalisé (optionnel)

Dans Vercel > votre projet > **Settings > Domains** :
1. Cliquez **"Add Domain"**
2. Entrez votre domaine (ex: `elevage-excellence.fr`)
3. Suivez les instructions pour configurer vos DNS

---

## 🎨 Personnalisation

### Changer les couleurs

Dans `index.html`, modifiez les variables CSS dans `:root` :

```css
:root {
  --primary: #1a2332;      /* Bleu nuit profond */
  --accent: #c9a84c;       /* Or champagne */
  --accent-light: #e8c97a; /* Or clair */
  --bg: #f8f6f1;           /* Fond blanc cassé */
}
```

### Changer les textes et informations

Recherchez et remplacez dans `index.html` :

| Texte à remplacer | Par |
|---|---|
| `Élevage Excellence` | Votre nom d'élevage |
| `Marie et Thomas Beaumont` | Vos prénoms et nom |
| `123 Route de la Campagne` | Votre adresse |
| `76000 Rouen, Normandie` | Votre ville et région |
| `+33 (0)6 12 34 56 78` | Votre numéro |
| `contact@elevage-excellence.fr` | Votre email |

### Changer les prix

Recherchez `1 200 €` et remplacez par votre tarif.

### Modifier un chiot

Chaque chiot est une `<article class="chiot-card">`. Modifiez :
- Le `data-sex` : `"male"` ou `"femelle"`
- Le nom dans `<h3 class="chiot-name">`
- Le statut : classe `disponible`, `reserve` ou `vendu`
- La couleur de l'avatar CSS dans le `style=""` du `.chiot-photo`

### Ajouter une vraie image de chiot

Remplacez le bloc `.chiot-photo` par :
```html
<div class="chiot-photo" style="background:#eee;">
  <img src="chemin/vers/image.jpg" alt="Nom du chiot" style="width:100%;height:100%;object-fit:cover;">
  <span class="chiot-status disponible">Disponible</span>
</div>
```

---

## 📁 Structure des fichiers

```
elevage-excellence/
│
├── index.html          ← Site complet (HTML + CSS + JS)
├── vercel.json         ← Configuration Vercel (headers sécurité, routes)
└── README.md           ← Ce fichier
```

---

## ♿ Accessibilité

- Balises ARIA sur tous les éléments interactifs
- Navigation clavier complète (Tab, Escape)
- Focus visible sur tous les éléments focusables
- Contraste WCAG AA respecté
- Rôles sémantiques (dialog, region, alert)
- Textes alternatifs sur tous les éléments visuels

---

## 📱 Responsive Design

| Largeur | Layout |
|---|---|
| `< 480px` | Mobile : 1 colonne, menu burger |
| `480px – 768px` | Tablette petite : 2 colonnes |
| `768px – 1024px` | Tablette : 2-3 colonnes |
| `> 1024px` | Desktop : 3-4 colonnes |

---

## 📄 Licence

MIT License — Libre d'utilisation, modification et distribution.

```
Copyright (c) 2025 Élevage Excellence

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

---

*Développé avec ❤️ pour les passionnés de bergers allemands.*
