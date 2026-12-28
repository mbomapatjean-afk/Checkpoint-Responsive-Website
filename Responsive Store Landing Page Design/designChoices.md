# Choix de Conception - Page d'Accueil Responsive

Ce document décrit les principaux choix de conception effectués lors du développement de la page d'accueil de la boutique.

## 1. Structure HTML Sémantique
- Utilisation de balises HTML5 sémantiques (`<header>`, `<nav>`, `<section>`, `<footer>`) pour améliorer l'accessibilité et le référencement (SEO).
- Organisation claire en sections : Accueil (Hero), Produits, À propos (footer) et Contact.

## 2. Mise en Page et Mise en Forme (CSS)
- **Flexbox :** Utilisé pour la barre de navigation et le contenu du pied de page afin d'aligner facilement les éléments de manière flexible.
- **CSS Grid :** La grille de produits utilise `display: grid` avec `repeat(auto-fit, minmax(250px, 1fr))`. Cela permet un alignement automatique des produits sans avoir besoin de définir manuellement le nombre de colonnes pour chaque taille d'écran.
- **Typographie :** Choix d'une police sans-serif moderne ('Segoe UI') pour une lisibilité optimale sur les interfaces numériques.

## 3. Design Responsif
- Approche axée sur la flexibilité : utilisation de pourcentages et d'unités relatives (`rem`, `vh`) pour les espacements et les tailles.
- **Media Queries :** Implémentation de points de rupture (ex: 768px) pour transformer le menu de navigation horizontal en un menu mobile vertical "burger" activable via JavaScript.

## 4. Expérience Utilisateur et Interactivité
- **Effets au Survol (Hover) :**
    - Zoom sur les produits (`translateY`) et sur les logos (`scale(1.1)`) pour donner une sensation de profondeur et d'interactivité.
    - Transitions fluides (`0.3s ease`) pour une navigation agréable.
- **Navigation Collante (Sticky Header) :** L'en-tête reste visible en haut de la page lors du défilement pour un accès rapide au menu.

## 5. Palette de Couleurs
- Base neutre (#f4f4f4 et #fff) pour mettre en valeur les images des produits.
- Couleur d'accentuation vive (#ff4757 - corail/rouge) utilisée pour les boutons d'appel à l'action (CTA) et les liens actifs, attirant l'attention de l'utilisateur.
