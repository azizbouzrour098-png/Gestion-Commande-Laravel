# Système de Gestion des Commandes

Application web complète pour la gestion des commandes, 
réalisée avec Laravel 10 et une interface moderne basée sur 
Bootstrap 5.

## Objectif du projet

Mettre en place une plateforme permettant de gérer efficacement les commandes, les clients et les produits, avec suivi des statistiques et contrôle du stock.


## fonctionalité 

 + Système d’authentification sécurisé (inscription / connexion)
 + Gestion complète des commandes (CRUD)
 + Consultation détaillée des commandes
 + Ajout dynamique de produits à une commande
 + Mise a jour automatique du stock
 + Confirmation avant suppression
 + Tableau de bord avec statistiques avancées
 + Pagination des résultats (10 éléments par page)


# Technologies utilisées

| Partie           | Outils               |
| ---------------- | -------------------- |
| Backend          | PHP 8.2 / Laravel 10 |
| Frontend         | Bootstrap 5          |
| Base de données  | MySQL                |
| Authentification | Laravel Breeze       |


# Modélisation de la base de données

### Tables principales :

* clients *
  + Contient les informations des clients (nom, email, téléphone...)

* produits *
 + Liste des produits avec prix et stock

* commandes *
 + Enregistre les commandes passées par les clients

* details_commandes *
 + Table pivot li katrbet commandes b produits

### Statuts disponibles :

 + `en_attente`
 + `validee`
 + `expediee`
 + `annulee`


Modifier les informations :

```env
DB_DATABASE=commandes
DB_USERNAME=root
DB_PASSWORD=
```

### 4. GENERATION de la clé

```bash
php artisan key:generate
```

### 5. Migration + Seeders

```bash
php artisan migrate --seed
```

### 6. Lancer l’application

```bash
php artisan serve
```

##  Routes importantes

| Méthode | Endpoint             | Rôle                          |
| ------- | -------------------- | ----------------------------- |
| GET     | /commandes           | Afficher toutes les commandes |
| GET     | /commandes/create    | Ajouter une commande          |
| POST    | /commandes           | Sauvegarder                   |
| GET     | /commandes/{id}      | Voir détails                  |
| GET     | /commandes/{id}/edit | Modifier                      |
| PUT     | /commandes/{id}      | Mettre à jour                 |
| DELETE  | /commandes/{id}      | Supprimer                     |
| GET     | /dashboard           | Statistiques                  |

---

## apercu de l'application

###  Authentification

Interface simple avec email + mot de passe
Option "remember me" disponible

---

### Liste des commandes

* Tableau dynamique avec pagination
* Affichage : client, date, statut, total
* Actions rapides (voir / modifier / supprimer)

---

###  Création d'une commande

+ Sélection du client
+ Ajout de produits
+ Vérification du stock
+ Calcul automatique du prix total



### Détails d’une commande

* Informations complètes du client
* Produits commandés avec quantités
* Total calculé automatiquement



### Tableau de bord

* Nombre total de commandes
* Chiffre d’affaires global
* Classement des clients
* Produits les plus vendus

---

##  Données de démonstration

Les seeders génèrent automatiquement :

*  10 clients
*  5 produits
*  Plusieurs commandes variées
*  Simulation des statuts et du stock


##  Statistiques disponibles

* Total des commandes
* Chiffre d’affaires global
* Commandes par client
* Produits les plus rentables
* Répartition selon le statut



##  Interface utilisateur

* Design responsive (mobile & desktop)
* Navigation claire et intuitive
* Alertes visuelles (succès / erreur)
* Badges pour les statuts
* Mise en forme des montants



##  Sécurité

* Authentification obligatoire
* Protection CSRF
* Validation des données
* Transactions sécurisées pour les commandes


##  Optimisations

* Utilisation des relations Eloquent
* Chargement optimisé avec `with()`
* Pagination intégrée
* Réduction des requêtes SQL

## Bouzrour Aziz 