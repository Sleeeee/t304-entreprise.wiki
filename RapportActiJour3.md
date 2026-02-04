# Rapport d'activité - Groupe B (Jour 3)

Date : 4 Février 2026

Auteurs : Groupe B

## Planning de la journée

    08h30 - 10h30 : Finalisation de la configuration du VPN et tests de connectivité + finalisation Proxmox.

    10h30 - 11h00 : Réunion de l'équipe pour faire le point sur l'avancement des tâches et planifier la suite.

    11h00 - 13h00 : Configuration des VMs des services, finalisation du Firewall, ajout d'utilisateurs pour le VPN.

    13h00 - 14h00 : Pause repas.

    14h00 - 17h30 : Configuration des VMs des services et diagramme de flux.

## Infrastructure VPN - Finalisation

### Tests de connectivité et validation

La matinée a commencé par la finalisation de la configuration du VPN OpenVPN mis en place la veille. Nous avons effectué des tests supplémentaires pour valider son fonctionnement.

Les certificats clients ont été générés et distribués aux utilisateurs qui auront besoin d'accéder au VPN. Nous avons documenté la procédure de connexion pour faciliter le déploiement auprès des futurs utilisateurs.

## Infrastructure de Virtualisation - Finalisation Proxmox

### Configuration finale du cluster

Nous avons finalisé la configuration du cluster Proxmox qui avait été réinstallé la veille.

## Réunion d'équipe - Point d'avancement (10h30 - 11h00)

Nous avons organisé une réunion pour faire le bilan des tâches accomplies depuis le début du projet. L'infrastructure de base (réseau, VPN, virtualisation) étant maintenant opérationnelle, nous avons pu nous concentrer sur la planification des services à déployer.

Les priorités pour la suite de la journée ont été définies : finalisation du firewall, configuration des VMs pour les différents services (web, base de données, etc.) et création du diagramme de flux pour documenter l'architecture.

Chaque membre de l'équipe a reçu des tâches précises en fonction de ses compétences et de l'avancement global du projet.

## Déploiement des Services

### Configuration des VMs des services

Nous avons commencé à déployer les machines virtuelles qui hébergeront les différents services de l'infrastructure. Pour chaque service, nous avons créé une VM dédiée avec les ressources appropriées (CPU, RAM, stockage).

Les VMs ont été configurées avec les systèmes d'exploitation nécessaires. La configuration réseau de chaque VM a été effectuée en fonction du VLAN auquel elle appartient.

### Finalisation du Firewall

Les règles de pare-feu ont été affinées pour correspondre exactement aux besoins de l'infrastructure. Nous avons créé des règles spécifiques pour chaque service :

Autorisation du trafic web (HTTP/HTTPS) vers les serveurs web uniquement depuis les VLANs autorisés.

Les règles pour le VPN ont été ajustées pour permettre les connexions entrantes sur le port OpenVPN et autoriser le trafic des clients VPN vers les ressources internes selon leur niveau d'autorisation.

### Gestion des utilisateurs VPN

Nous avons créé les comptes utilisateurs pour l'accès VPN. Chaque utilisateur a reçu un certificat client unique généré par l'autorité de certification OpenVPN.

Une documentation utilisateur a été rédigée avec les instructions de connexion et les bonnes pratiques de sécurité à respecter lors de l'utilisation du VPN.

## Documentation et Modélisation

### Création du diagramme de flux

L'après-midi a été consacrée en partie à la création d'un diagramme de flux détaillé de l'infrastructure. Ce diagramme illustre tous les flux de données entre les différents composants du système :

Le flux des requêtes HTTP/HTTPS depuis Internet jusqu'aux serveurs web en passant par le firewall. Les communications entre les serveurs web et la base de données PostgreSQL. Les connexions VPN entre les deux sites et l'accès des utilisateurs distants aux ressources internes.

Ce diagramme servira de référence pour comprendre l'architecture globale et facilitera la maintenance et les évolutions futures du système.

### Poursuite de la configuration des services

En parallèle, nous avons continué la configuration des VMs des services. Nous avons commencer à mettre en place la partie Web sur les VMs. Le proxy et reverse proxy, etc...


## Bilan de la journée

Cette troisième journée a permis de consolider l'infrastructure de base et de commencer le déploiement des services applicatifs. Le VPN est maintenant pleinement opérationnel et les premières VMs de services sont en place.

Les tâches prioritaires pour le jour 4 incluront la finalisation de la configuration des services et de la sécurité, ainsi que la mise en place des outils de monitoring pour assurer la surveillance continue de l'infrastructure.