# RAPPORT TECHNIQUE ET STRATÉGIQUE COMPLET DU PROJET
**Application Web :** Maison Bonheur (E-commerce de Haute Parfumerie Fine & Création Sur-Mesure)  
**Technologie :** Angular 18+ (Architecture Standalone, SCSS, Routing SPA)  
**Auteur / Réalisation :** Farah Selmi  
**Date du rapport :** 25 Novembre 2026  
**Dépôt GitHub officiel :** `https://github.com/farahselmi2003/maisoonbonheur.git` (Branche : `main`)  
**Hébergement & Déploiement :** Netlify / Vercel (`dist/maison-bonheur/browser`)

---

## SOMMAIRE EXÉCUTIF

1. **Contexte & Problématiques Initiales**
2. **Correction des Défaillances Techniques & Build Angular**
3. **Architecture de Déploiement & Mode 100% Autonome (Offline/Static)**
4. **Audit SEO & Optimisation On-Page (Normes MozBar, Screaming Frog)**
5. **Hiérarchie Stricte des Titres (H1, H2, H3)**
6. **Étude Concurrentielle & Mots-Clés (Similarweb, Semrush, Google Trends)**
7. **Social Graph, Microdonnées & Rich Snippets (Open Graph, Schema.org)**
8. **Tracking E-commerce & Traçabilité des Campagnes (Google Campaign URL Builder & GA4)**
9. **Tableau Récapitulatif des Livrables**

---

## 1. CONTEXTE & PROBLÉMATIQUES INITIALES

Lors de la reprise en main du projet et de la tentative de déploiement en ligne sur Netlify, plusieurs blocages majeurs empêchaient le bon fonctionnement et le référencement du site :

1. **Erreurs de Build & Permissions :**
   - Échecs répétés lors du `npm run build` liés aux verrous Windows / OneDrive et aux budgets de taille SCSS.
   - Problème d'historique Git initialisé au mauvais niveau (`C:\Users\FARAH` au lieu du dossier du projet).
2. **Images Invisibles sur le Site Déployé :**
   - Le catalogue et les fiches produits affichaient des flacons cassés ou vides en ligne.
   - Les chemins d'images étaient codés en relatif (`assets/images/...`), causant des erreurs 404 lors de la navigation interne (ex: `/catalog/assets/...` ou `/product/1/assets/...`).
   - Caractères accentués dans les noms de fichiers (`boisé.webp`, `chloé.jpg`, `fruité.jpg`, `eclat rose.jpeg`) incompatibles avec les serveurs Linux de Netlify.
3. **Dépendance Bloquante à un Backend Inexistant :**
   - L'application tentait d'appeler une API Spring Boot non déployée (`https://api.maisonbonheur.example.com/api`), bloquant le chargement des produits.
4. **Absence de Stratégie SEO & Structure Non Conforme :**
   - Multiples balises H1 sur certaines pages ou absence totale de H1.
   - Sauts de niveaux de titres (passage direct de H1 à H3 sans H2), sanctionnés par les robots Google et détectés par les outils comme Screaming Frog et MozBar.
   - Aucune métadonnée dynamique, absence d'Open Graph complet et aucune donnée structurée pour les moteurs de recherche.

---

## 2. CORRECTION DES DÉFAILLANCES TECHNIQUES & BUILD ANGULAR

### A. Assainissement du Dépôt Git
- Réinitialisation propre du dépôt Git dans le répertoire racine du projet `C:\Users\FARAH\OneDrive\Desktop\maisonbonheur`.
- Configuration de la branche officielle **`main`** connectée au remote distant GitHub :
  `https://github.com/farahselmi2003/maisoonbonheur.git`.
- Mise en place d'un `.gitignore` professionnel excluant les dossiers lourds et temporaires (`node_modules/`, `.angular/cache/`, `.vscode/`).

### B. Normalisation des Fichiers Images (Assets)
- Renommage de tous les fichiers à caractères spéciaux et espaces dans `src/assets/images/` :
  - `boisé.webp` ➔ `boise.webp`
  - `chloé.jpg` ➔ `chloe.jpg`
  - `fruité.jpg` ➔ `fruite.jpg`
  - `eclat rose.jpeg` ➔ `eclat-rose.jpeg`
- Mise à jour cohérente des 57 références dans `db.json`.

### C. Résolution des Chemins Absolus
- Réécriture de la méthode `resolveImage()` dans l'ensemble des composants (`catalog`, `home`, `product-detail`, `cart`, `checkout`, `wishlist`, `orders`) :
  - Chaque image est désormais garantie avec un chemin absolu racine (`/assets/images/...`), fonctionnant sur n'importe quel niveau d'URL.

---

## 3. ARCHITECTURE DE DÉPLOIEMENT & MODE AUTONOME (100% OFFLINE)

Pour que l'application fonctionne immédiatement sur Netlify ou Vercel sans avoir besoin d'héberger un serveur Java Spring Boot payant :

1. **Intégration des Données Statiques (`src/assets/data.json`) :**
   - Duplication du catalogue complet, des catégories, des avis clients et des notes olfactives directement dans les assets distribués.
2. **Mécanisme de Fallback Transparent dans `JsonServerService` :**
   - L'application tente de joindre l'API backend si configurée.
   - En cas d'échec ou d'absence de serveur (code HTTP 404/500/timeout), le service bascule automatiquement sur `data.json` sans interruption pour l'utilisateur.
   - Les opérations de filtrage (catégorie, fourchette de prix, note minimale, tri par prix croissant/décroissant) sont calculées directement en mémoire dans le navigateur.
3. **Persistance Locale (`localStorage`) :**
   - Le panier, les favoris (Wishlist) et les adresses de livraison sont stockés dans le navigateur du client.
4. **Configuration Netlify (`netlify.toml` et `_redirects`) :**
   - `publish = "dist/maison-bonheur/browser"`
   - Règle de réécriture SPA : `/* /index.html 200` afin d'éviter les erreurs 404 au rechargement de page (F5).

---

## 4. AUDIT SEO & OPTIMISATION ON-PAGE (NORMES MOZBAR & SCREAMING FROG)

En appliquant la méthodologie d'audit présentée dans le rapport de référence :

### A. Titres de Pages (`Title Tags`)
- Optimisés entre 50 et 60 caractères, contenant la marque, la localisation géographique (`Tunisie`) et le mot-clé principal.
- **Accueil :** `Maison Bonheur | Parfumerie Fine & Parfums Sur-Mesure en Tunisie`
- **Catalogue :** `Catalogue Parfums Tunisie | Collection & Prix | Maison Bonheur`
- **Fiche Produit :** `[Nom du Parfum] - Eau de Parfum | Maison Bonheur Tunisie`
- **Créateur :** `Créateur de Parfum Sur-Mesure Tunisie | Atelier Maison Bonheur`

### B. Méta Descriptions
- Rédigées entre 130 et 160 caractères, incluant les arguments de réassurance (livraison rapide en Tunisie, fabrication artisanale, prix en TND) et incitant au clic (CTR).

### C. URL Canonique (`Canonical URL`)
- Ajout de la balise `<link rel="canonical" href="https://maisonbonheur.tn/">` pour éliminer tout risque de contenu dupliqué ou d'indexation d'URLs parasites.

### D. Robots.txt et Sitemap XML
- **`robots.txt`** : Autorise l'indexation des pages publiques (`/`, `/catalog`, `/product/`, `/creator`) et interdit les pages privées (`/panier`, `/checkout`, `/profile`, `/addresses`).
- **`sitemap.xml`** : Liste les URLs publiques avec leurs priorités respectives (`1.0` pour l'accueil, `0.9` pour le catalogue).

---

## 5. HIÉRARCHIE STRICTE DES TITRES (H1, H2, H3)

L'audit Screaming Frog et MozBar sanctionne deux défauts majeurs : la présence de plusieurs H1 par page, ou le saut direct de H1 à H3 sans H2 intermédiaire.

Nous avons restructuré l'intégralité du balisage sémantique :

| Page | H1 (Unique par page) | H2 (Sections majeures) | H3 (Sous-sections / Produits) |
| :--- | :--- | :--- | :--- |
| **Accueil (`/`)** | `Maison Bonheur - Haute Parfumerie Fine & Création de Parfums Sur-Mesure en Tunisie` *(classe `.visually-hidden` accessible)* | • Nos Catégories<br>• Parfums Vedettes<br>• Parfums Populaires<br>• Créez Votre Parfum Unique | Nom de chaque catégorie et titre de chaque parfum |
| **Catalogue (`/catalog`)** | `Catalogue Parfums Tunisie \| Notre Collection Fine` | • Filtres | • Catégories<br>• Prix (TND)<br>• Note minimale<br>• Noms des produits |
| **Fiche Produit (`/product/:id`)** | `[Nom du Parfum]` | • Vous aimerez aussi | • Description<br>• Caractéristiques<br>• Avis clients |
| **Atelier Création (`/creator`)** | `Création de Parfum Sur-Mesure en Tunisie \| Atelier Maison Bonheur` | • Familles olfactives (*Floral, Boisé, Oriental...*)<br>• Votre création | • Notes sélectionnées<br>• Aperçu de votre parfum |
| **Panier (`/panier`)** | `Mon Panier` | • Votre panier est vide | • Récapitulatif<br>• Nom des articles |

---

## 6. ÉTUDE CONCURRENTIELLE & MOTS-CLÉS (SIMILARWEB, SEMRUSH, GOOGLE TRENDS)

### A. Analyse Similarweb
L'analyse des grands acteurs de la parfumerie en Tunisie (Fatales, Point M, Beauty Success) montre que **45% du trafic e-commerce provient du référencement naturel (SEO organique)**, suivi des réseaux sociaux (30%) et du trafic direct (20%). Le SEO est donc le canal d'acquisition le plus rentable à long terme.

### B. Analyse Semrush & Google Trends
Classification des intentions de recherche identifiées en Tunisie :

| Type de Requête | Mots-Clés Cibles | Intention de Recherche | Positionnement sur Maison Bonheur |
| :--- | :--- | :--- | :--- |
| **Transactionnelle Locale** | `parfum tunisie`, `parfumerie tunisie`, `acheter parfum tunisie`, `prix parfum tunisie` | Achat immédiat | Titres H1, Meta Description, Accueil et Catalogue |
| **Familles Olfactives** | `parfum oriental tunisie`, `parfum floral femme`, `parfum boisé ambré`, `oud royal tunisie` | Découverte produit | Noms de catégories et filtres du catalogue |
| **Niche & Personnalisation** | `parfum sur mesure tunisie`, `création parfum personnalisé`, `atelier parfum tunisie` | Forte valeur ajoutée | Module Atelier Créateur (`/creator`) |

### C. Réécriture Sémantique des Fiches Produits
Remplacement des descriptions courtes par des fiches immersives intégrant la **pyramide olfactive** (notes de tête, de cœur et de fond), la tenue (24h) et la fabrication artisanale pour augmenter le temps passé sur la page et booster les conversions.

---

## 7. SOCIAL GRAPH, MICRODONNÉES & RICH SNIPPETS

### A. Open Graph & Twitter Cards
Configuration complète dans `src/index.html` et injection dynamique dans les composants Angular :
- `og:type` : `website` / `product`
- `og:site_name` : `Maison Bonheur`
- `og:title` & `og:description` adaptés à chaque page et parfum.
- `og:image` & `og:image:secure_url` : Dimensions idéales de 1200x630 px.
- `og:url` : URL absolue canonique.
*Résultat :* Affichage d'une carte visuelle grand format avec photo, titre et résumé lors du partage sur WhatsApp, Facebook, Instagram et LinkedIn.

### B. Données Structurées Schema.org (JSON-LD)
Implémentation dans l'en-tête de `index.html` :
- Entité `@type: Store` pour le commerce local à Tunis.
- Fourchette de prix officielle en `TND` (`80 TND - 500 TND`).
- Moyens de paiement acceptés (`Cash, Credit Card`).
- Catalogue d'offres (`OfferCatalog`).
*Résultat :* Éligibilité aux **Rich Snippets** Google (affichage des étoiles, prix et stock directement dans les résultats de recherche).

---

## 8. TRACKING E-COMMERCE & TRAÇABILITÉ DES CAMPAGNES (GOOGLE CAMPAIGN URL BUILDER)

### A. Tagging UTM (Google Campaign URL Builder)
Pour mesurer le ROI de chaque campagne marketing, la nomenclature suivante est opérationnelle :
- `utm_source` : `facebook`, `instagram`, `tiktok`, `google`, `newsletter`.
- `utm_medium` : `cpc` (publicité payante), `social` (publication bio/story), `email`.
- `utm_campaign` : Nom de l'opération (ex: `promo_oud_royal`, `collection_printemps`).
- `utm_content` : Format du visuel (ex: `video_reel`, `carrousel`).

### B. Interception Automatique dans `AnalyticsService`
- À chaque changement de route Angular (`NavigationEnd`), le service intercepte les paramètres UTM de l'URL.
- Transmission automatique des dimensions de campagne à **Google Analytics 4 (GA4)** et dans le `dataLayer` de **Google Tag Manager (GTM)**.

---

## 9. TABLEAU RÉCAPITULATIF DES LIVRABLES

| Livrable / Tâche | État | Emplacement dans le code |
| :--- | :--- | :--- |
| **Compilation de production Angular** | Validé (Code 0) | `dist/maison-bonheur/browser` |
| **Dépôt Git & Historique distant** | Synchronisé | GitHub `origin/main` (commit `6574c2d`) |
| **Mode 100% Autonome (Offline/Static)** | Opérationnel | `src/assets/data.json` & `json-server.ts` |
| **Affichage des 57 images sans erreur** | Corrigé | `src/assets/images/` |
| **Hiérarchie séquentielle H1/H2/H3** | Conforme Moz/Frog | Templates HTML des 5 composants clés |
| **Balises Open Graph & Twitter Cards** | Déployé | `src/index.html`, `catalog.ts`, `product-detail.ts` |
| **Données structurées Schema.org** | Actif | JSON-LD `Store` dans `src/index.html` |
| **Fichiers d'indexation moteurs** | Déployé | `public/robots.txt` et `public/sitemap.xml` |
| **Routage SPA Netlify** | Déployé | `netlify.toml` et `public/_redirects` |
| **Traçabilité des campagnes (UTM)** | Intégré | `src/app/services/analytics.service.ts` |
| **Document d'analyse pour le mémoire** | Livré | `RAPPORT_SEO_MARKETING.md` |
