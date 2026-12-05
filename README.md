# Caloréa — Site vitrine WordPress

TP WordPress (BUT MMI 2) : site vitrine de **Caloréa**, association de prévention et de sensibilisation aux troubles du comportement alimentaire (TCA).

> Slogan : *Avançons vers la guérison tous ensemble*

## Pages du site

| Page | Contenu |
|---|---|
| Accueil | Présentation, approche, cheminement des box, événements, dernières actualités |
| À propos | Histoire, objectifs et valeurs de l'association |
| Nos activités | Événements, ateliers, box Caloréa, galerie photo |
| Actualités | Agenda et 2 articles (conférence solidaire, journée au lycée) |
| Contact | Coordonnées, réseaux sociaux, formulaire (nom et prénom, e-mail, objet, message), plan d'accès |

Menu de navigation et pied de page personnalisés (logo, liens, coordonnées, réseaux sociaux).

## Outils

- WordPress installé en local avec **Local**
- Thème **Astra** (en-tête, pied de page, couleurs, polices)
- **Elementor** (mise en page des pages)
- **Contact Form 7** (formulaire de contact)
- **Yoast SEO** (référencement)

Charte graphique : vert `#4f8d0a`, brun `#6a5024`, crème `#e4f3c1` — polices Homemade Sausage (titres) et Poppins (textes).

## Contenu du dépôt

- `wp-content/` : thème, extensions et médias du site
- `base-de-donnees/calorea.sql` : export de la base de données (pages, articles, menu, réglages)
- `captures/` : captures d'écran des étapes de réalisation

## Installation

1. Installer WordPress (ou créer un site avec Local), puis remplacer son dossier `wp-content/` par celui du dépôt.
2. Importer `base-de-donnees/calorea.sql` dans la base de données.
3. Si l'adresse n'est pas `http://localhost:10018` :
   `wp search-replace 'http://localhost:10018' 'http://nouvelle-adresse'`
4. Définir un mot de passe administrateur (compte `calorea`) :
   `wp user update calorea --user_pass='nouveau-mot-de-passe'`
