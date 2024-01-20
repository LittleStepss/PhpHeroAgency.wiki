# Wiki du projet PhpHeroAgency

## Table des matières

1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Utilisation](#utilisation)
4. [Structure du projet](#structure-du-projet)


## Introduction

PhpHeroAgency est une application web développée pour une agence spéciale de super héros. L'objectif de cette application est de simplifier la gestion des super héros et des entités associées (pouvoirs, gadgets, ville, etc.).

## Installation

Pour installer et configurer le projet sur votre machine locale, suivez les étapes suivantes :

1. Clonez le dépôt
2. Installez les dépendances avec `composer install`
3. Copiez le fichier `.env.example` en `.env` et configurez votre base de données
4. Lancez les migrations avec `php artisan migrate`
5. Lancez le serveur avec `php artisan serve`
6. Dans le dossier Frontend lancez la commande `go run main.go`

## Utilisation

Ouvrez votre navigateur et accédez à `http://localhost:8080` pour commencer à utiliser l'application.

## Structure du projet

Le projet suit la structure standard d'un projet Laravel :

- `app/` : contient le code source de l'application, y compris les modèles, les contrôleurs et les fournisseurs de services.
- `database/` : contient les fichiers de migration et de seeding de la base de données.
- `resources/` : contient les vues, les fichiers de langue et les assets compilés.
- `routes/` : contient toutes les routes de l'application.
- `tests/` : contient les tests unitaires et de fonctionnalité.
![image](https://github.com/LittleStepss/PhpHeroAgency/assets/99460074/604f1b72-5115-48aa-bcea-8e1132743c26)
