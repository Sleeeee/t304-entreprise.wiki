# Rapport final - Groupe B

## 1. Introduction

Ce document synthétise les travaux réalisés lors de la semaine de projet du 02 au 06 février 2026. L'objectif était de concevoir, déployer et sécuriser une infrastructure réseau d'entreprise complète supportant une plateforme d'apprentissage de langues (SaaS). Le projet couvre l'interconnexion réseau (LAN/WAN), la virtualisation, la sécurité en profondeur (L2 & périmétrique) et le développement d'une stack logicielle moderne.

---

## 2. Organisation et Gestion de Projet

Le groupe a été structuré avec des rôles définis pour assurer la couverture de tous les aspects techniques et organisationnels : cf. à la [charte](Charte.md)

## 3. Architecture Réseau

### 3.1 Topologie et Zones

L'infrastructure utilise le domaine interne `bardelingo.lab` et externe `bardelingo.be`. Le réseau est segmenté en quatre zones logiques distinctes pour garantir l'isolation des flux :

1. **User Zone (10.129.x.0/24) :** Héberge les postes clients répartis par métier (VLAN 100 Marketing, 110 Dev, 120 Admin, etc.).
2. **Trusted Zone (10.128.x.0/24) :** Zone de confiance pour les serveurs critiques (VLAN 20 Serveurs, VLAN 30 Monitoring, VLAN 40 Jump).
3. **Hyperviseur Zone (10.131.10.0/24) :** VLAN 310 dédié à la gestion des hyperviseurs physiques (HP-01, HP-02).
4. **DMZ (10.129.10.0/24) :** Zone exposée contenant les services accessibles depuis l'extérieur (Reverse Proxy, RODC), constituée d'un subnet unique.

### Topologie logique

<img width="1051" height="577" alt="TopologieLogique" src="https://github.com/user-attachments/assets/d437114b-77c0-47bb-91b5-3773083daaef" />

### Topologie physique

<img width="1051" height="577" alt="TopologiePhysique" src="topoPhysique.png" />

### 3.2 Adressage et Routage

* **IP Publique :** `193.190.65.84` sur l'interface F0/0 du routeur RT-01.
* **Routage Interne :** Assuré par le Switch L3 (L3-01) qui gère le routage inter-VLAN et l'accès vers le Firewall (FW-01).
* **VPN Site-to-Site :** Déploiement d'OpenVPN pour interconnecter les sites et permettre l'accès distant sécurisé.

---

## 4. Firewall et VPN

### 4.1 OPNsense + règles

La plus grosse problématique que l'on est rencontré avec le firewall est la découverte de celui-ci. On a perdu du temps à essayer de le prendre en main, ses différentes interfaces et fonctionnalités.

Voici les différentes règles firewall des différentes interfaces :

DMZ externe :

<img width="1051" height="577" alt="TopologiePhysique" src="Images/fw_dmz_ext.png" />

DMZ interne :

<img width="1051" height="577" alt="TopologiePhysique" src="Images/fw_dmz_int.png" />

WAN :

<img width="1051" height="577" alt="TopologiePhysique" src="Images/fw_wan.png" />

### 4.2 OpenVPN

Paramètres de configuration pour le tunnel :

<img width="1051" height="577" alt="TopologiePhysique" src="Images/vpn_config1.png" />

<img width="1051" height="577" alt="TopologiePhysique" src="Images/vpn_config2.png" />

<img width="1051" height="577" alt="TopologiePhysique" src="Images/vpn_config3.png" />

L'ip interne de la nat static pour le vpn qui n'était pas la bonne.


    ip nat inside source static udp 10.255.255.253 1194 interface f0/0 1194
    
### 4.3 IPSEC 

<img width="1051" height="577" alt="TopologiePhysique" src="Images/ipsec_connections1.png" />



---

## 5. Sécurité et Défense en Profondeur

### 5.1 Sécurité de la Couche 2 (Switching)

Pour protéger le réseau contre les attaques locales (ARP Spoofing, MITM, VLAN Hopping), sept mécanismes de sécurité ont été implémentés sur les switches d'accès (L2-01, L2-02) :

| Mécanisme | Fonctionnalité |
| --- | --- |
| **DHCP Snooping** | Bloque les serveurs DHCP illégitimes et construit une base de confiance. |
| **Dynamic ARP Inspection (DAI)** | Valide les trames ARP pour empêcher le spoofing. |
| **BPDU Guard** | Désactive automatiquement un port si un switch non autorisé y est connecté. |
| **DTP Disable** | Empêche la négociation de trunk (protection VLAN Hopping). |
| **Port Security** | Limite le nombre d'adresses MAC par port (Max 2) et utilise le mode "sticky". |
| **VLAN Natif (999)** | Isolation du trafic non tagué dans un VLAN "poubelle" non routé. |
| **CDP Disable** | Masque les informations sensibles du matériel Cisco sur les ports utilisateurs. |

### 5.2 Sécurité Périmétrique et Flux

* **Proxy Web :** Tout le trafic HTTP/HTTPS utilisateur passe par un Proxy Squid explicite (`10.128.30.11`) situé en DMZ.
* **Bastion (Jump Server) :** L'administration des serveurs se fait exclusivement via SSH vers les serveurs de rebond (VLAN 40).
* **Reverse Proxy :** Un serveur (RP-01) en DMZ protège les serveurs Web internes pour l'accès E-Commerce public.

---

## 6. Infrastructure Système & Virtualisation

### 6.1 Virtualisation (Proxmox)

Le cluster est constitué de deux nœuds physiques (HP-01 et HP-02).

* **Incident J2 :** Suite à une défaillance critique du cluster, une réinstallation complète des hyperviseurs Proxmox VE a été effectuée lors de la deuxième journée.
* **État final :** Le cluster est opérationnel et héberge l'ensemble des VMs de service et d'administration.

### 6.2 Services Déployés

* **Active Directory :** Contrôleurs de domaine (AD-01/02) en zone Trusted avec un RODC (Read-Only Domain Controller) en DMZ pour la résolution DNS sécurisée.
* **Monitoring :** Stack de supervision incluant Zabbix et Grafana, collectant les métriques via SNMP et agents.

---

## 7. Stack Applicative (SaaS "Bard & Lingo")

L'application d'apprentissage repose sur une architecture "Monolithe Moderne" favorisant la performance et la maintenance.

### 7.1 Technologies Clés

* **Backend :** **Laravel 11** (PHP), choisi pour sa maturité et ses fonctionnalités intégrées (Auth, ORM, Queues).
* **Frontend :** **React** + **Vite**, couplé à **Inertia.js** pour éviter la complexité d'une API REST séparée tout en gardant une expérience SPA.
* **Base de Données :** **PostgreSQL** (Self-hosted), utilisé pour sa gestion avancée du JSON et ses performances analytiques.
* **Temps Réel :** **Laravel Reverb** (WebSockets) pour les fonctionnalités interactives (Leaderboards, notifications).
* **UI/UX :** Tailwind CSS et composants **shadcn/ui**.

### 7.2 Modélisation des Données

Le schéma de base de données gère les entités complexes liées à l'apprentissage : Utilisateurs, Cours, Modules, Leçons, Exercices et Progression (Tracking).

---

## 8. Chronologie du Projet

| Jour | Réalisations Majeures |
| --- | --- |
| **J1** | Analyse des consignes, conception du schéma logique et plan d'adressage (VLSM), setup initial Git/Clockify. |
| **J2** | Configuration Firewall & Switch L3. **Gestion de crise :** Réinstallation complète des Proxmox suite au crash. Début implémentation VPN. |
| **J3** | Finalisation du VPN (certificats clients), déploiement des VMs de services (Web, DB), modélisation des flux. |
| **J4** | Sécurisation avancée (L2 Security, GPO), scripting AD, mise en place du Monitoring et finalisation de la documentation. |

---

## 9. Conclusion

Le projet "Bard & Lingo" a permis de mettre en œuvre une infrastructure résiliente et sécurisée. Malgré l'incident majeur sur la couche de virtualisation au Jour 2, l'équipe a su réagir pour livrer une architecture fonctionnelle respectant les exigences de segmentation, de sécurité (L2/L3) et de services applicatifs modernes.
