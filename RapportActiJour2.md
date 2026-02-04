# Rapport d'activité - Groupe B (Jour 2)

Date : 3 Février 2026

Auteurs : Groupe B

## Planning de la journée

    08h30 - 10h30 : Suite des tâches de la veille, Firewall, switch L3, VMs AD, ...

    10h30 - 11h00 : Réunion de l'équipe pour plannifier les tâches restantes + choix des technologies pour les services.

    11h00 - 13h00 : Début du VPN, Réinstallation des proxmox.

    13h00 - 14h00 : Pause repas.

    14h00 - 15h30 : Suite du VPN et des proxmoxs.

    15h30 - 16h00 : Réunion de l'équipe pour faire le point sur l'avancement des tâches.

    16h00 - 17h30 : Finalisation du VPN et des proxmoxs.

## Infrastructure Réseau

### Configuration du Firewall et Switch Layer 3

Nous avons poursuivi la configuration des équipements critiques du réseau. Le firewall a été configuré pour permettre la connexion au VPN par la suite.

Le Switch Layer 3 a été configuré pour le routage inter-VLAN. Nous avons paramétré les interfaces et activé le routage IP. Ensuite, nous avons vérifié la connectivité entre les différents segments réseau et ajusté les routes statiques.

### Mise en place de l'Active Directory

Nous avons déployé les machines virtuelles pour les contrôleurs de domaine sur l'infrastructure Proxmox. L'installation de Windows Server s'est déroulée sans problème.

Il faudra malheureusement réinstaller les proxmoxs plus tard dans la journée, mais les VMs AD fonctionnaient correctement.

## Réunion d'équipe - Planification et Choix Technologiques

Nous avons organisé une session de coordination pour définir les priorités et les technologies à implémenter. Lors de cette réunion, nous avons identifié les tâches critiques restantes et les avons attribuées aux différents membres de l'équipe.

Nous avons également validé définitivement les technologies qui seront utilisées pour les services web, la base de données et les outils de monitoring. Le planning a été ajusté pour tenir compte de l'avancement réel du projet et des imprévus rencontrés.

## Infrastructure de Virtualisation

### Réinstallation des serveurs Proxmox

Suite à des problèmes liés au cluster, nous avons pris la décision de réinstaller les hyperviseurs Proxmox.

Nous avons ensuite effectué une installation propre de Proxmox VE sur les serveurs physiques. Le paramétrage réseau (adresses IP, passerelles) a été réalisé. Nous avons configuré le stockage local et partagé pour les VMs.

## Infrastructure VPN

### Mise en place du VPN Site-to-Site

Nous avons commencé la configuration de la solution VPN pour interconnecter les deux sites.

Le choix de la solution VPN s'est porté sur OpenVPN. Nous avons installé et configuré OpenVPN et tester la connectivité depuis nos clients.


## Point d'avancement et Finalisation

### Réunion de suivi (15h30 - 16h00)

Nous avons fait un point d'étape pour évaluer les progrès réalisés durant la journée. Nous avons passé en revue l'avancement de chaque tâche (Firewall, VPN, Proxmox) et discuté des obstacles rencontrés.

Les problèmes techniques ont été identifiés et nous avons défini des solutions pour les résoudre. Nous avons également redistribué certaines tâches pour optimiser l'efficacité de l'équipe.

### Finalisation (16h00 - 17h30)

La dernière phase de la journée a été consacrée à la finalisation des différentes tâches.

La configuration du cluster Proxmox a été finalisée. Nous avons mis à jour la documentation technique avec toutes les configurations réalisées durant la journée.