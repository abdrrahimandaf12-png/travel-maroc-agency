# Travel Maroc Agency

Projet de site web pour une agence de voyage au Maroc, construit avec **WordPress** et **WooCommerce**.

> 🚧 **Projet en cours** — ce dépôt contient pour l'instant la base du projet (README et `.gitignore` WordPress). Le thème, les plugins et le contenu seront ajoutés au fur et à mesure.

## Objectif

Mettre en ligne un site vitrine et de réservation pour une agence de voyage :

- présentation des destinations et des circuits ;
- catalogue de voyages et d'offres avec WooCommerce ;
- formulaire de contact et demande de devis ;
- gestion du contenu depuis l'administration WordPress.

## Stack technique

| Élément | Choix |
|---|---|
| CMS | WordPress |
| E-commerce | WooCommerce |
| Front-end | Thème WordPress personnalisé (à venir) |
| Base de données | MySQL / MariaDB |
| Serveur local | XAMPP (Apache + MySQL) |

## Structure prévue

```text
travel-maroc-agency/
├── wp-content/
│   ├── themes/            ← thème personnalisé
│   ├── plugins/           ← extensions spécifiques
│   └── uploads/           ← médias (ignorés par Git)
├── .gitignore             ← ignore le cœur WordPress, wp-config.php, uploads…
└── README.md
```

## Prérequis

- WordPress 6.x
- WooCommerce
- PHP 8.0+
- MySQL 8 ou MariaDB 10.4+
- XAMPP (ou équivalent)

## Installation

1. Installer WordPress et WooCommerce dans le répertoire web (XAMPP).
2. Placer le thème et les plugins de ce dépôt dans `wp-content/`.
3. Créer le fichier `wp-config.php` (non versionné, ignoré par `.gitignore`).
4. Activer le thème et les plugins depuis l'administration WordPress.

## Licence

MIT — voir [`LICENSE`](LICENSE).
