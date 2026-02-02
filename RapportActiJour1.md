# Rapport d'activité - Groupe B (Jour 1)

Date : 2 Février 2026

Auteurs : Groupe B

## Planning de la journée

    08h30 - 09h00 : Présentation des consignes.

    09h00 - 13h30 : Conception du schéma réseau logique + configuration IP statique sur serveur.

    13h30 - 14h00 : Pause repas.

    14h00 - 14h30 : Finalisation de la conception du schéma réseau logique.

    14h30 - 15h00 : Présentation du schéma réseau logique.

    15h00 - 17h30 : Initialisation du développement (Stack Web) et configuration matériel.

## Présentation des consignes pour le projet

L'ensemble du groupe a assisté à la présentation de Mme Vroman afin d'appréhender les objectifs, les contraintes techniques et les livrables attendus pour ce projet.
Mise en place des outils de gestion de projet

Initialisation des environnements collaboratifs :

    GitHub : Création du dépôt pour le code source et la documentation.

    Discord/Clockify : Mise en place du suivi des tâches et de la communication interne.

## Infrastructure Réseau
Conception du schéma réseau logique et plan d'adressage : 
<img width="1920" alt="fossflow-export-2026-02-02T15_59_22 532Z" src="https://github.com/user-attachments/assets/b6ba8c52-73da-426c-99f9-13890143d6ce" />


Une équipe dédiée a travaillé sur l'architecture logique afin de garantir une segmentation robuste du réseau :

    Architecture Logique : Définition de la topologie hiérarchique, des passerelles par défaut et des protocoles de routage.

    Segmentation (VLAN) : Création de domaines de diffusion isolés (ex: Admin, Serveurs, Utilisateurs) pour sécuriser les flux de données.

    Plan d'Adressage IP : Utilisation du VLSM pour une gestion optimale des sous-réseaux IPv4.

Setup serveurs/routeurs/switchs

    Attribution d'une adresse IP statique sur le serveur principal.

    Configuration de base des équipements Cisco (Hostname, mot de passe Enable, configuration des interfaces).

## Développement Web (Stack)

Le projet utilise une architecture Inertia.js, liant un backend robuste à un frontend moderne :
Composants clés :

    Backend : Laravel 11 (PHP) pour la logique métier et l'API.

    Frontend : React + Vite pour une interface utilisateur réactive.

    Base de données : PostgreSQL (Self-hosted) pour la persistance des données.

    Temps Réel : Laravel Reverb pour les fonctionnalités WebSockets.

    Design : Tailwind CSS + shadcn/ui pour une interface moderne et accessible.
