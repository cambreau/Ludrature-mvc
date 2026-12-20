<img src="./.github/assets/banner.svg" alt="Ludrature — Boutique de jeux et de livres · PHP MVC" width="100%" />

<p align="center">
  <a href="https://cambreau.github.io/fr/projects/"><img alt="Voir sur mon portfolio" src="https://img.shields.io/badge/Voir%20sur%20mon%20portfolio-f2b632?labelColor=17566a&style=for-the-badge" /></a>
</p>

## À propos

Boutique en ligne de jeux et de livres, construite avec une architecture MVC en PHP et des gabarits Twig. Travail pratique de session du cours PHP MVC 3.

## Fonctionnalités

- Catalogue et fiches produits
- Inscription et connexion des clients
- Rôles client et administrateur
- Ajout, modification et suppression de produits
- Tableau de bord administrateur
- Export du profil utilisateur en PDF (Dompdf)

## Technologies

<img alt="PHP" src="https://img.shields.io/badge/PHP-17566a?style=flat-square&logo=php&logoColor=f2b632" /> <img alt="Twig" src="https://img.shields.io/badge/Twig-17566a?style=flat-square&logo=symfony&logoColor=f2b632" /> <img alt="Dompdf" src="https://img.shields.io/badge/Dompdf-17566a?style=flat-square&logo=adobeacrobatreader&logoColor=f2b632" /> <img alt="Composer" src="https://img.shields.io/badge/Composer-17566a?style=flat-square&logo=composer&logoColor=f2b632" /> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-17566a?style=flat-square&logo=mysql&logoColor=f2b632" /> <img alt="CSS" src="https://img.shields.io/badge/CSS-17566a?style=flat-square&logo=css&logoColor=f2b632" />

## Lancer le projet

Prérequis : PHP 8, Composer, un serveur Apache (le routage passe par `.htaccess`) et MySQL.

```bash
composer install
```

Renseignez ensuite les accès à votre base de données MySQL dans `config.php`, puis servez le dossier avec Apache.

---

<sub>Projet réalisé dans le cadre de l'AEC Conception et programmation de sites Web du Collège de Maisonneuve (2025).<br />Camille Breau · <a href="https://cambreau.github.io">Portfolio</a> · <a href="https://www.linkedin.com/in/camille-breau/">LinkedIn</a></sub>
