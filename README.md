# 🎨 Projets d'intégration Web — HTML5 & CSS3

Ce dépôt regroupe plusieurs travaux pratiques et exercices d'intégration web réalisés en **HTML5** et **CSS3** pur (sans framework), inspirés des formations et TP de **Grafikart**.

L'objectif de ce portfolio d'apprentissage est de maîtriser la mise en page moderne, l'architecture CSS, le responsive design et les bonnes pratiques d'accessibilité.

---

## 📁 Structure du dépôt

```text
grafikart_tp_creer_une_carte_produit/
├── botanic/          # Mise en page, reset CSS, calques et transformations
├── brightlab/        # Landing page moderne avec variables CSS, grilles et système de couleurs
├── Brightlabde0/     # Version étendue / itération de la page Brightlab
└── fiasco/           # Site vitrine multi-pages pour un restaurant (Accueil, Menu, Contact)
```

---

## 🚀 Présentation des projets

### 1. `brightlab/` & `Brightlabde0/` — Page vitrine & Design System
Intégration d'une page d'accueil moderne et épurée comprenant :
* **Navigation responsive :** En-tête adaptatif passant d'une disposition verticale sur mobile à une barre horizontale sur grand écran.
* **Section Hero & Formulaire :** Mise en page centrée sur la typographie et stylisation d'un formulaire d'inscription à la newsletter avec gestion des états `:focus`.
* **Grille de cartes produits :** Utilisation de **CSS Grid** (`grid-template-columns`) pour afficher les cartes produits de manière fluide selon la taille de l'écran.
* **Palette de couleurs (Design Tokens) :** Centralisation des couleurs dans `:root` (`--color-bg`, `--color-accent`, `--color-surface`, etc.) et affichage visuel de la charte graphique.
* *Note : `Brightlabde0/` constitue une version complémentaire / enrichie du travail réalisé sur `brightlab/`.*

### 2. `fiasco/` — Site multi-pages « Le Fiasco »
Création d'un site web complet pour un restaurant articulé autour de trois pages reliées entre elles :
* `index.html` : Page d'accueil avec bannière visuelle et présentation de l'établissement.
* `menu.html` : Présentation structurée de la carte et des plats.
* `contact.html` : Page d'informations pratiques et de prise de contact.
* `img/` : Gestion des ressources graphiques locales (bannière et photographies culinaires).

### 3. `botanic/` — Laboratoire CSS & Mise en page
Dossier d'expérimentation regroupant plusieurs exercices ciblés sur les fondamentaux du CSS :
* `index.html` & `style.css` / `header.css` : Structuration d'une page complète et découpage modulaire des feuilles de style.
* `reset.html` & `reset.css` : Compréhension et application d'un *CSS Reset* pour uniformiser le rendu entre les différents navigateurs.
* `layers.html` & `layers.css` : Gestion de l'empilement et des niveaux de profondeur (`z-index`, positionnement).
* `transform.html` & `transform.css` : Manipulation géométrique des éléments avec la propriété CSS `transform`.

---

## 🛠️ Compétences techniques mobilisées

* **HTML5 sémantique :** Utilisation pertinente des balises `<header>`, `<nav>`, `<section>`, `<article>` et `<footer>`.
* **CSS Moderne :** Variables CSS (`:root` / `var()`), **Flexbox**, **CSS Grid**, pseudo-classes (`:hover`, `:focus`, `:nth-child`) et unités relatives (`rem`).
* **Responsive Design :** Approche *Mobile-First* avec requêtes médias (`@media (min-width: ...)`).
* **Organisation & Versioning :** Structuration multi-dossiers et suivi des modifications avec **Git**.

---

## 💻 Lancer les projets en local

Aucune installation ou dépendance n'est requise :

1. Clone ou télécharge ce dépôt sur ton ordinateur.
2. Ouvre le dossier dans **Cursor** ou **Visual Studio Code**.
3. Ouvre le fichier `index.html` du projet souhaité directement dans ton navigateur (ou via l'extension **Live Server**).
