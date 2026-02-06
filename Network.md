# Réseau d'entreprise

- Nom de domain interne: `bardelingo.lab`
- Nom de domain externe: `bardelingo.be`

## Réseau :

- **ip public** : 193.190.65.84

- **ip privé** : 10.128.0.0/9

## Topologie logique

Cette topologie représente l'architecture réseau complète d'une infrastructure d'entreprise multi-sites, organisée autour d'une approche de sécurité en couches avec segmentation réseau stricte.

<img width="1051" height="577" alt="TopologieLogique" src="https://github.com/user-attachments/assets/d437114b-77c0-47bb-91b5-3773083daaef" />

## Topologie physique

Cette topologie représente le déploiement physique de l'infrastructure réseau, montrant les équipements matériels réels (routeurs, pare-feu, switchs L2/L3, hyperviseurs) et leurs interconnexions. Elle illustre comment les zones logiques sont reliées via les dispositifs de routage et de commutation, avec les liaisons physiques entre les deux sites de l'entreprise.

<img width="1051" height="577" alt="TopologiePhysique" src="Images/topoPhysique.png" />

---

## ZONE :

- **User Zone**

- **Hyperviseur Zone**

- **Trusted Zone**

- **DMZ**

### User Zone :

- **Network** -> 10.129.VlanId.0/24

- **Gateway** -> 10.129.VlanId.254

| Name      | VlanId |  Description   |
| :-------- | :----- | :------------: |
| MGM       | 10     |   Management   |
| MARKET    | 100    |   Marketing    |
| DEV       | 110    |  Developpeur   |
| ADMIN     | 120    | Administrateur |
| FORMATEUR | 130    |   Formateur    |
| COMPTABLE | 140    |   Comptable    |
| GUEST     | 150    |     Invité     |

### Hyperviseur Zone :

- **Network** -> 10.131.**10**.0/24

- **Gateway** -> 10.131.10.254

| Name | VlanId | Description |
| :--- | :----- | :---------: |
| HYP  | 310    | Management  |

### Trusted Zone :

- **Network** -> 10.128.VlanId.0/24

- **Gateway** -> 10.128.VlandId.254

| Name       | VlanId |  Description  |
| :--------- | :----- | :-----------: |
| SERVER     | 20     |    Serveur    |
| MONITORING | 30     | Sureveillance |
| JUMP       | 40     |   Ski Jump    |

### DMZ :

- **Network** -> 10.129.**10**.0/24

- **Gateway** -> 10.129.**10**.254

## Table d'adressage

| Device name | interface                  |       adresse ip | masque | destinataire   |
| :---------: | :------------------------- | ---------------: | :----- | :------------- |
|   -RT-01-   | -------------------------- | ---------------- | ------ | -------------- |
|             | F0/0                       |  `193.190.65.84` | /28    |                |
|             | F0/1                       | `10.255.255.254` | /24    | FW-01 _LAN1_   |
|   -FW-01-   | -------------------------  |  --------------- | ------ | ------------   |
|             | LAN1                       | `10.255.255.253` | /24    | RT-01 _F0/1_   |
|             | LAN2                       | `10.255.254.254` | /24    | L3-01          |
|             | LAN3                       |            TRUNK |        | HP-02          |
|             | VLAN DMZ interne           | `10.129.220.254` | /24    |                |
|             | VLAN DMZ externe           | `10.129.210.254` | /24    |                |
|             | OpenVPN                    |   `10.192.110.1` | /24    | VPN / VLAN DEV |
|   -L3-01-   | -------------------------  |  --------------- | ------ | ------------   |
|             | F0/1                       | `10.255.254.253` | /24    | FW-01 _LAN2_   |
|             | F0/2                       |            TRUNK |        | L2-01          |
|             | F0/3                       |            TRUNK |        | L2-02          |
|             | F0/4                       | `10.255.253.254` | /24    | HP-01 / FW-02  |
|             | F0/23                      |  ACCESS VLAN 310 |        | HP-02          |
|             | F0/24                      |  ACCESS VLAN 310 |        | HP-01          |
|             | VLAN 310                   |  `10.131.10.254` | /24    |                |
|             | VLAN User Zone             | `10.130.VId.254` | /24    |                |
|   -L2-01-   | -------------------------  |  --------------- | ------ | ------------   |
|             | VLAN 10                    |    `10.130.10.1` | /24    |                |
|             | F0/24                      |  ACCESS VLAN 100 |        |                |
|   -L2-02-   | -------------------------  |  --------------- | ------ | ------------   |
|             | VLAN 10                    |    `10.130.10.2` | /24    |                |
|   -HP-01-   | -------------------------  |  --------------- | ------ | ------------   |
|             | nic0                       |    `10.131.10.1` | /24    | L3-01          |
|             | nic3                       |            TRUNK |        | L3-01          |
|             | Hyperviseur Zone           |  `10.128.VId.xx` | /24    |                |
|   -AD-01-   | -------------------------  |    `10.128.20.1` | /24    |                |
|   -AD-02-   | -------------------------  |    `10.128.20.2` | /24    |                |
|   -ZB-01-   | -------------------------  |    `10.128.30.1` | /24    |                |
|  -JMP-01-   | -------------------------  |    `10.128.40.1` | /24    |                |
|   -HP-02-   | -------------------------  |  --------------- | ------ | ------------   |
|             | eno0                       |    `10.131.10.2` | /24    | L3-01          |
|             | eno3                       |            TRUNK |        | FW-01          |
|             | Hyperviseur Zone           |  `10.129.VId.xx` | /24    |                |
|             | Default Gateway            |   `10.129.0.254` |        |                |
|  -RODC-01-  | -------------------------  |  `10.128.210.31` | /24    |                |
|  -WEB-01-   | -------------------------  |  `10.129.210.21` | /24    |                |
|   -DB-01-   | -------------------------  |   `10.129.220.1` | /24    |                |
| -PROXY-01-  | -------------------------  |   `10.129.210.1` | /24    |                |
|   -RP-01-   | -------------------------  |  `10.129.210.11` | /24    |                |
|   -FW-02-   | -------------------------  |  --------------- | ------ | ------------   |
|             | LAN1                       | `10.128.VId.254` | /24    |                |
|             | LAN2                       | `10.255.253.253` | /24    |                |

---

## Diagramme de flux

<img width="1305,5" height="824" alt="image" src="https://github.com/user-attachments/assets/2de203c8-d894-48fa-9306-3ed32a2c30e3" />

### Explication des flux

**JAUNE**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Monitoring Hyperviseurs | 10.128.20.x(ZB-01 Zabbix) | / | 10.128.10.11 / .12(AD-02) | SNMP(UDP 161) | Le serveur de supervision Zabbix (Trusted Zone) collecte les métriques de performance directement sur les active directory (Zone dédiée). |

**ROSE CLAIR**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Administration (Accès Jump SSH) | 10.128.120.x(VLAN Admin) | /(Routage Inter-Zone) | 10.128.20.x : 22(Jump Servers JP-01/02) | SSH(TCP 22) | Les administrateurs réseau se connectent depuis leur VLAN vers les serveurs de rebond (Bastion) via les switchs (L2/L3) et le pare-feu pour gérer l'infrastructure de manière sécurisée. |

**BLEU FONCÉ**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Accès Fichiers Partagés (SMB) | 10.128.100.x(VLAN Users/Market) | / | 10.128.20.11 : 445(AD-01/02 Trusted) | SMB(TCP 445) | Les utilisateurs accèdent aux dossiers partagés hébergés directement sur les contrôleurs de domaine. Les droits d'accès sont contrôlés par l'AD. |

**ORANGE**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Accès Métier (Formateurs vers BDD) | 10.128.130.x(VLAN Formateur) | / | 10.128.30.1 : 443(RP-01 / Web) | HTTPS(+ SQL backend) | Les formateurs accèdent à l'application web. En arrière-plan, le serveur Web interroge la base de données (DB-E) pour afficher les données de formation. |

**ROUGE**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Navigation Web Users (Via Proxy) | VLANs Users(10.128.100.x - 150.x) | Non-Transparente(Proxy Explicite) | 10.128.30.11 : 3128(PROXY-01 / Squid) | TCP 3128(Squid) | Tout le trafic Internet sortant des utilisateurs est intercepté par le Proxy Squid en DMZ pour le filtrage des URL et la sécurité. |

**CYAN**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Collecte Logs/Metrics (Scraping) | 10.128.20.21 (GF-01 / Alloy) | / | 10.128.30.10 : 12345(WEB-01 / Agent) | HTTP(TCP) | Le serveur Alloy central (GF-01) initie la connexion vers l'agent du serveur Web pour récupérer (scraper) les logs et métriques. |

**VERT**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Accès Client E-Commerce | Internet : Publique | DNAT(Port Forwarding) | 10.128.30.1 : 443(RP-01 Reverse Proxy) | HTTPS(Chiffré) | Le pare-feu redirige les clients externes vers le Reverse Proxy. Le serveur Web réel reste masqué et protégé en DMZ. |

**VIOLET**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Réplication AD (Unidirectionnelle) | 10.128.20.11 / .12(AD-01/02 Trusted) | / | 10.128.30.41 : 135/389(RODC DMZ) | RPC / LDAP | Les contrôleurs principaux poussent les mises à jour vers le RODC (Read-Only) en DMZ. Le flux est initié depuis la zone de confiance vers la DMZ. |

**ROSE (Foncé)**
| Nom du Flux | Source (IP : Port) | Traversée (NAT ?) | Destination (IP : Port) | Protocole | Justification Technique |
|---|---|---|---|---|---|
| Gestion Hyperviseurs (Via Bastion) | 10.128.20.x (Jump Servers JP-01) | / (Routage Inter-Zone) | 10.128.10.x : 443(Hyperviseurs) | HTTPS(Web UI) | Une fois connecté au Jump Server, l'administrateur ouvre un navigateur web sur le serveur de rebond pour accéder à l'interface de gestion (GUI) des hyperviseurs physiques. |
