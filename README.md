# BeniStock Pro

Application web de gestion commerciale conçue comme projet de portfolio.

## Fonctionnalités
- Tableau de bord : chiffre d'affaires, valeur du stock, clients et alertes.
- Catalogue produits : références uniques, prix d'achat/vente, seuils et ajustements de stock.
- Répertoire clients : création, modification, recherche.
- Ventes : validation des quantités et déduction automatique du stock.
- Factures : historique, aperçu et impression / enregistrement PDF via le navigateur.
- Rapports : ventes par mode de paiement, meilleures ventes, panier moyen et marge brute estimée.
- Export CSV des produits et ventes.
- Sauvegarde/restauration des données au format JSON.
- Paramètres d'entreprise pour personnaliser les factures.
- Interface responsive en français.

## Lancer l'application
Aucune installation n'est nécessaire :
1. Télécharger ou cloner ce dépôt.
2. Ouvrir `index.html` dans Chrome, Edge ou Firefox.
3. Utiliser les données de démonstration ou saisir vos propres données.

## Publier avec GitHub Pages
1. Créer un dépôt GitHub, par exemple `benistock-pro`.
2. Ajouter `index.html`, `README.md` et `.gitignore`.
3. Dans **Settings → Pages**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Enregistrer. GitHub publiera le site statique.

## Technologies
- HTML5
- CSS3 (responsive)
- JavaScript natif (ES6+)
- Web Storage API (`localStorage`)
- Blob / File API pour les exports

## Architecture et limites
Cette version est un prototype front-end fonctionnel, adapté à une démonstration de portfolio. Les données sont stockées dans le navigateur courant. Il n'y a pas encore de serveur, d'authentification, de base de données centralisée, de gestion multi-utilisateur, de sauvegarde cloud ni de contrôle d'accès. Pour une exploitation commerciale réelle, prévoir un backend sécurisé, une base de données relationnelle, des tests, des sauvegardes serveur et une gestion des rôles.

## Scénario de démonstration
1. Ouvrir **Produits & stock** et modifier un produit.
2. Ouvrir **Clients** et ajouter un client.
3. Créer une vente depuis **Ventes**.
4. Vérifier que le stock a diminué.
5. Ouvrir **Factures** puis imprimer ou enregistrer en PDF.
6. Consulter **Rapports**, exporter un CSV et tester la sauvegarde JSON.

## Auteur
Béni Sungu Tutonda — Développeur en Génie Informatique.
