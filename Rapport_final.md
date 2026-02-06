# Rapport final - Groupe B

## 1. Introduction

Ce document synthétise les travaux réalisés lors de la semaine de projet du 02 au 06 février 2026. L'objectif était de concevoir, déployer et sécuriser une infrastructure réseau d'entreprise complète supportant une plateforme d'apprentissage de langues (SaaS). Le projet couvre l'interconnexion réseau (LAN/WAN), la virtualisation, la sécurité en profondeur (L2 & périmétrique) et le développement d'une stack logicielle moderne.

---

## 2. Organisation et Gestion de Projet

Le groupe a été structuré avec des rôles définis pour assurer la couverture de tous les aspects techniques et organisationnels : cf. à la [charte](https://github.com/Sleeeee/t304-entreprise/wiki/Charte)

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

<img width="763" height="502" alt="topoPhysique" src="https://github.com/user-attachments/assets/6f87a8d9-0717-45eb-9814-0b3e30b857ec" />

### 3.2 Adressage et Routage

* **IP Publique :** `193.190.65.84` sur l'interface F0/0 du routeur RT-01.
* **Routage Interne :** Assuré par le Switch L3 (L3-01) qui gère le routage inter-VLAN et l'accès vers le Firewall (FW-01).
* **VPN Site-to-Site :** Déploiement d'OpenVPN pour interconnecter les sites et permettre l'accès distant sécurisé.

Pour voir la table d'adressage, voir la [Topologie](https://github.com/Sleeeee/t304-entreprise/wiki/Network)

---

## 4. Firewall

### 4.1 OPNsense

La plus grosse problématique que l'on est rencontré avec le firewall est la découverte de celui-ci. On a perdu du temps à essayer de le prendre en main, ses différentes interfaces et fonctionnalités.

### 4.2 Firewall externe

Pour ce firewall, on a pas rencontré de problème pour le configurer.

Voici les différentes règles du firewall externe des différentes interfaces :

DMZ externe :

<img width="1573" height="526" alt="fw_dmz_ext" src="https://github.com/user-attachments/assets/0fc02a54-042c-4258-9dde-8b8d6021aa85" />

DMZ interne :

<img width="1573" height="526" alt="fw_dmz_int" src="https://github.com/user-attachments/assets/f67386ce-8b43-4a66-b5bc-d6c303cdb591" />

WAN :

<img width="1573" height="526" alt="fw_wan" src="https://github.com/user-attachments/assets/0f436d8c-823c-4b83-bcd9-b2ed3f6739d9" />

LAN :

<img width="1573" height="526" alt="fw_lan" src="https://github.com/user-attachments/assets/1ea279f4-99b9-4752-9ace-4204e11fe1c1" />

IPSEC :

<img width="1565" height="362" alt="fw_ipsec" src="https://github.com/user-attachments/assets/0c8394b7-cde1-4fa7-9fca-8c1a876fad16" />

OPENVPN_SERVER :

<img width="1565" height="362" alt="fw_openvpn" src="https://github.com/user-attachments/assets/d907733f-267c-408b-8a85-c353e8f82e6f" />

### 4.2 Firewall interne

Le gros problème qu'on a eu avec ce firewall interne était qu'on avait oublié de rajouter une route dans le firewall externe.

Voici les différentes règles du firewall interne des différentes interfaces :

JUMP :

<img width="1567" height="549" alt="fw_jump" src="https://github.com/user-attachments/assets/b73dcf50-c315-4962-8836-1cdf48949464" />

LAN :

<img width="1574" height="327" alt="fw_int_lan" src="https://github.com/user-attachments/assets/9a782f6a-fc1a-46cf-a015-a94099ea5755" />

MONITORING :

<img width="1574" height="327" alt="fw_monit" src="https://github.com/user-attachments/assets/fa9421db-9796-4307-97b1-4c136646c194" />

SERVER :
<img width="1574" height="327" alt="fw_serv" src="https://github.com/user-attachments/assets/37067b6b-bc6d-45ec-9502-247d8a76d3d6" />

WAN :

<img width="1574" height="475" alt="fw-int_wan" src="https://github.com/user-attachments/assets/7353aad6-8fd3-4067-89bc-109c64e92fb5" />


### 5.1 OpenVPN

Au début, on avait un seul certificat qui posait problème quand on voulait se connecter à plusieurs. Soit la bande passante était limitée soit on se faisait déconnecter très souvent. Maintenant, chaque membre du groupe qui en a besoin possède son propre certificat ce qui a réglé nos problèmes de VPN.

Paramètres de configuration pour le tunnel :

<img width="902" height="795" alt="vpn_config1" src="https://github.com/user-attachments/assets/4674adb5-2364-45ac-95d8-1c410f156c00" />

<img width="904" height="797" alt="vpn_config2" src="https://github.com/user-attachments/assets/c523e9f1-2787-4419-97da-0d770b6f6d17" />

<img width="892" height="799" alt="vpn_config3" src="https://github.com/user-attachments/assets/db084046-03c7-4b20-8dd4-05486b55729b" />

On a rencontré un problème avec notre vpn au début car l'ip interne de la nat static pour le vpn n'était pas la bonne.

    ip nat inside source static udp 10.255.255.253 1194 interface f0/0 1194
    
### 5.2 IPSEC 

La phase 1 et 2 sont up mais on a rencontré plusieurs problèmes. Au début, on arrivait à accéder au management mais on ne pouvait faire que des ping et le SSL était bloqué. Maintenant, on n'arrive plus à accéder au management, seul la phase 1 et 2 sont toujours up.

Paramètres de configuration pour la connection :

<img width="1567" height="798" alt="ipsec_connections1" src="https://github.com/user-attachments/assets/6617f0c3-3131-4741-87aa-d84da80a1b80" />

<img width="1561" height="639" alt="ipsec_connections2" src="https://github.com/user-attachments/assets/ae6b815f-2dfc-4e72-a3e3-c83207649a83" />

Paramètres pour l'authentification local, remote et de l'enfant :

<img width="898" height="454" alt="local_authentification" src="https://github.com/user-attachments/assets/765e8de0-20f3-485d-81cf-203907315ee6" />

<img width="898" height="454" alt="remote_authentification" src="https://github.com/user-attachments/assets/1dc54805-78a6-4060-9361-8be13a0f412b" />

<img width="899" height="776" alt="children" src="https://github.com/user-attachments/assets/eee47375-c8b7-4dc7-9cc9-e585640ada13" />

---

## 6. Sécurité et Défense en Profondeur

### 6.1 Sécurité de la Couche 2 (Switching)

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

### 6.2 Sécurité Périmétrique et Flux

* **Proxy Web :** Tout le trafic HTTP/HTTPS utilisateur passe par un Proxy Squid explicite (`10.128.30.11`) situé en DMZ.
* **Bastion (Jump Server) :** L'administration des serveurs se fait exclusivement via SSH vers les serveurs de rebond (VLAN 40).
* **Reverse Proxy :** Un serveur (RP-01) en DMZ protège les serveurs Web internes pour l'accès E-Commerce public.

---

## 7. Infrastructure Système & Virtualisation

### 7.1 Virtualisation (Proxmox)

Le cluster est constitué de deux nœuds physiques (HP-01 et HP-02).

* **Incident J2 :** Suite à une défaillance critique du cluster, une réinstallation complète des hyperviseurs Proxmox VE a été effectuée lors de la deuxième journée.
* **État final :** Suite aux conseils de Monsieur Schalkwijk, nous avons décidé de ne plus faire de cluster vu que l'on utilise que deux hyperviseurs.

### 7.2 Services Déployés

* **Active Directory :** Contrôleurs de domaine (AD-01/02) en zone Trusted avec un RODC (Read-Only Domain Controller) en DMZ pour la résolution DNS sécurisée.
* **Monitoring :** Stack de supervision incluant Zabbix et Grafana, collectant les métriques via SNMP et agents.

---

## 8. Stack Applicative (SaaS "Bard & Lingo")

L'application d'apprentissage repose sur une architecture "Monolithe Moderne" favorisant la performance et la maintenance.

### 8.1 Technologies Clés

* **Backend :** **Laravel 11** (PHP), choisi pour sa maturité et ses fonctionnalités intégrées (Auth, ORM, Queues).
* **Frontend :** **React** + **Vite**, couplé à **Inertia.js** pour éviter la complexité d'une API REST séparée tout en gardant une expérience SPA.
* **Base de Données :** **PostgreSQL** (Self-hosted), utilisé pour sa gestion avancée du JSON et ses performances analytiques.
* **Temps Réel :** **Laravel Reverb** (WebSockets) pour les fonctionnalités interactives (Leaderboards, notifications).
* **UI/UX :** Tailwind CSS et composants **shadcn/ui**.

### 8.2 Modélisation des Données

Le schéma de base de données gère les entités complexes liées à l'apprentissage : Utilisateurs, Cours, Modules, Leçons, Exercices et Progression (Tracking).

---

## 9. Chronologie du Projet

| Jour | Réalisations Majeures |
| --- | --- |
| **J1** | Analyse des consignes, conception du schéma logique et plan d'adressage (VLSM), setup initial Git/Clockify. |
| **J2** | Configuration Firewall & Switch L3. **Gestion de crise :** Réinstallation complète des Proxmox suite au crash. Début implémentation VPN. |
| **J3** | Finalisation du VPN (certificats clients), déploiement des VMs de services (Web, DB), modélisation des flux. |
| **J4** | Sécurisation avancée (L2 Security, GPO), scripting AD, mise en place du Monitoring et finalisation de la documentation. |

---

## 10. Conclusion

Le projet "Bard & Lingo" a permis de mettre en œuvre une infrastructure résiliente et sécurisée. Malgré l'incident majeur sur la couche de virtualisation au Jour 2, l'équipe a su réagir pour livrer une architecture fonctionnelle respectant les exigences de segmentation, de sécurité (L2/L3) et de services applicatifs modernes.
