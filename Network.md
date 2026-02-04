# Réseau d'entreprise

Nom de domain : bardelingo.lab

## VLAN:

| Name       | Numéro |
| :--------- | :----- |
| MGM        | 10     |
| SERVER     | 20     |
| DMZ        | 30     |
| DATABASE   | 40     |
| Monitoring | 50     |
| MARKET     | 100    |
| DEV        | 110    |
| ADMIN      | 120    |
| FORMATEUR  | 130    |
| COMPTABLE  | 140    |
| GUEST      | 150    |

## Topologie logique

Cette topologie représente l'architecture réseau complète d'une infrastructure d'entreprise multi-sites, organisée autour d'une approche de sécurité en couches avec segmentation réseau stricte.

<img width="1051" height="577" alt="TopologieLogique" src="https://github.com/user-attachments/assets/d437114b-77c0-47bb-91b5-3773083daaef" />

---

## Architecture Backbone

### Connexion Internet et Périmètre

Le réseau est connecté à Internet via un **routeur principal (RT-01)** configuré avec :

- **Interface externe** : `193.190.64.64`
- **Interface interne** : `10.255.255.254`

Ce routeur achemine le trafic vers deux **firewalls redondants** qui assurent la sécurité périmétrique et la haute disponibilité :

| Équipement | Interface 1      | Interface 2      |
| ---------- | ---------------- | ---------------- |
| **FW-01**  | `10.255.252.253` | `10.255.10.254`  |
| **FW-02**  | `10.255.251.253` | `10.128.VIO.254` |

### Cœur de Réseau

Un **switch de niveau 3 (SW-L3-01)** forme le cœur du réseau :

- Interface externe : `10.255.254.253`
- Interface interne : `10.255.253.254`
- Autres interfaces : `10.255.254.253` / `10.255.255.254`

> **Rôle** : Ce switch assure le routage inter-VLAN et la distribution vers les différents segments réseau.

### Switches de Distribution

Deux **switches de niveau 2** connectés au switch L3 assurent la distribution locale :

| Switch       | Adresse IP    |
| ------------ | ------------- |
| **SW-L2-01** | `10.128.10.1` |
| **SW-L2-02** | `10.130.10.2` |

---

## Zone DMZ (DeMilitarized Zone)

La DMZ héberge les services exposés ou semi-exposés, isolés du réseau interne pour des raisons de sécurité.

**Sous-réseau** : `10.129.10.0/24`

### Serveurs en DMZ

| Serveur   | Adresse IP     | Fonction                                                                                                 |
| --------- | -------------- | -------------------------------------------------------------------------------------------------------- |
| **RP-01** | `10.129.10.1`  | **Reverse Proxy** - Point d'entrée pour les connexions externes vers les services web internes           |
| **PX-01** | `10.129.10.11` | **Proxy** - Serveur proxy pour filtrer et contrôler le trafic sortant                                    |
| **NS-01** | `10.129.10.21` | **Serveur DNS** - Résolution de noms pour les requêtes externes                                          |
| **DB-E**  | `10.129.10.31` | **Base de données externe** - Base de données accessible depuis l'extérieur (services publics)           |
| **RODC**  | `10.129.10.41` | **Read-Only Domain Controller** - Contrôleur de domaine en lecture seule pour authentification sécurisée |

> **Note de sécurité** : La DMZ agit comme une zone tampon entre Internet et le réseau interne, minimisant les risques en cas de compromission d'un service exposé.

---

## Segments Départementaux (Zone Utilisateurs)

Le réseau est organisé en **six segments départementaux** identifiés par code couleur. Chaque segment dispose de deux machines pour assurer la redondance.

### 1. Segment Marketing

**Sous-réseau** : `10.130.100.0/24`

| Machine   | Adresse IP       |
| --------- | ---------------- |
| **MK-01** | `10.130.100.101` |
| **MK-02** | `10.130.100.102` |

### 2. Segment Développement

**Sous-réseau** : `10.130.110.0/24`

| Machine   | Adresse IP       |
| --------- | ---------------- |
| **DV-01** | `10.130.110.101` |
| **DV-02** | `10.130.110.102` |

### 3. Segment Administration

**Sous-réseau** : `10.130.120.0/24`

| Machine   | Adresse IP       |
| --------- | ---------------- |
| **AD-01** | `10.130.120.101` |
| **AD-02** | `10.130.120.102` |

### 4. Segment Formateur

**Sous-réseau** : `10.128.130.0/24`

| Machine   | Adresse IP       |
| --------- | ---------------- |
| **FR-01** | `10.130.130.101` |
| **FR-02** | `10.130.130.102` |

### 5. Segment Comptable

**Sous-réseau** : `10.130.140.0/24`

| Machine   | Adresse IP       |
| --------- | ---------------- |
| **CO-01** | `10.130.140.101` |
| **CO-02** | `10.130.140.102` |

### 6. Segment Guest/Invités

**Sous-réseau** : `10.130.150.0/24`

| Machine   | Adresse IP       |
| --------- | ---------------- |
| **GU-01** | `10.130.150.101` |
| **GU-02** | `10.130.150.102` |

> **Politique de sécurité** : Le segment Guest dispose de restrictions d'accès renforcées pour protéger le réseau interne.

---

## Zone Serveurs Applicatifs (Côté Droit)

Cette zone héberge les serveurs de production et applicatifs organisés par fonction.

### Serveurs de Base de Données

**Sous-réseau** : `10.128.40.0/24`

| Serveur   | Adresse IP    |
| --------- | ------------- |
| **DB-01** | `10.128.40.1` |
| **DB-02** | `10.128.40.2` |

### Serveurs Mixtes

**Sous-réseau** : `10.128.50.0/24`

| Serveur   | Adresse IP     | Type                   |
| --------- | -------------- | ---------------------- |
| **LK-01** | `10.128.50.1`  | Serveur applicatif     |
| **NM-01** | `10.128.50.11` | Serveur infrastructure |

### Serveurs Hyperviseur

**Sous-réseau** : `10.128.10.0/24`

| Serveur   | Adresse IP    |
| --------- | ------------- |
| **HP-01** | `10.128.10.1` |
| **HP-02** | `10.128.10.2` |

### Contrôleurs de Domaine

| Serveur   | Adresse IP     |
| --------- | -------------- |
| **AD-01** | `10.128.20.11` |
| **AD-02** | `10.128.20.12` |

### Serveurs Web

**Sous-réseau** : `10.128.20.0/24`

| Serveur   | Adresse IP    |
| --------- | ------------- |
| **WB-01** | `10.128.20.2` |
| **WB-02** | `10.128.20.1` |

---

## Principes de Sécurité

### Segmentation Réseau

Le réseau est divisé en plusieurs **zones de confiance** :

| Zone                  | Sous-réseau           | Description                           |
| --------------------- | --------------------- | ------------------------------------- |
| **DMZ**               | `10.129.10.0/24`      | Services exposés avec contrôle strict |
| **Serveurs Internes** | `10.128.10.0/24`      | Infrastructure critique               |
| **Départements**      | `10.128.100-150.0/24` | Segmentation par métier               |
| **Applicative**       | `10.128.20-60.0/24`   | Services de production                |

#### Avantages de la segmentation :

- Isolation des flux par VLAN
- Application de politiques de sécurité spécifiques par zone
- Limitation de la propagation des menaces
- Contrôle d'accès granulaire

### Points de Contrôle

#### Équipements de Sécurité

- **Firewalls redondants (FW-01/FW-02)** : Filtrage du trafic entrant/sortant avec haute disponibilité, contrôle des flux entre DMZ et réseau interne
- **Switch L3 central (SW-L3-01)** : Routage inter-VLAN contrôlé et point de convergence
- **Switches L2 (SW-L2-01/SW-L2-02)** : Distribution locale et segmentation VLAN

#### Services de Sécurité

- **Reverse Proxy (RP-01)** : Protection des services web et masquage de l'architecture interne
- **Proxy (PX-01)** : Filtrage du trafic sortant

### Haute Disponibilité

La redondance est assurée à plusieurs niveaux :

| Niveau                  | Équipements Redondants            |
| ----------------------- | --------------------------------- |
| **Périmètre**           | Firewalls (FW-01/FW-02)           |
| **Distribution**        | Switches L2 (SW-L2-01/SW-L2-02)   |
| **Active Directory**    | RODC en DMZ + RODC interne        |
| **Serveurs critiques**  | DB, AD, HP, WB (paires)           |
| **Postes utilisateurs** | Postes redondants par département |

---

## Réseau

ip public : 193.190.65.84

ip privé : 10.128.0.0/9

10.batiment(128).vlan.devicei

## Zone

Trusted zone
DMZ
User Zone

## Table d'adressage

<<<<<<< HEAD
| Device name | interface                 | adresse ip       | masque | destinataire   |
| ----------- | ------------------------- | ---------------- | ------ | -------------- |
| RT-01       | F0/0                      | `193.190.65.84`  | /28    |                |
|             | F0/1                      | `10.255.255.254` | /24    | FW-01          |
| ----------- | ------------------------- | ---------------  | ------ | ------------   |
| FW-01       | LAN1                      | `10.255.255.253` | /24    | RT-01          |
|             | LAN2                      | `10.255.254.254` | /24    | L3-01          |
|             | LAN3                      | TRUNK            |        | HP-02          |
|             | VLANs DMZ                 | `10.129.VID.254` | /24    |                |
|             | OPNVPN                    | `10.192.110.1`   | /24    | VPN / VLAN DEV |
| ----------- | ------------------------- | ---------------  | ------ | ------------   |
| L3-01       | F0/1                      | `10.255.254.253` | /24    | FW-01          |
|             | F0/2                      | TRUNK            |        | L2-01          |
|             | F0/3                      | TRUNK            |        | L2-02          |
|             | F0/4                      | `10.255.253.254` | /24    | HP-01 / FW-02  |
|             | F0/23                     | ACCESS VLAN 310  |        | HP-02          |
|             | F0/24                     | ACCESS VLAN 310  |        | HP-01          |
|             | VLAN 310                  | `10.131.10.254`  | /24    |                |
|             | VLAN User Zone            | `10.130.VID.254` | /24    |                |
| ----------- | ------------------------- | ---------------  | ------ | ------------   |
| L2-01       | VLAN 10                   | `10.130.10.1`    | /24    |                |
|             | F0/24                     | ACCESS VLAN 100  |        |                |
| ----------- | ------------------------- | ---------------  | ------ | ------------   |
| L2-02       | VLAN 10                   | `10.130.10.2`    | /24    |                |
| ----------- | ------------------------- | ---------------  | ------ | ------------   |
| HP-01       | nic0                      | `10.131.10.1`    | /24    | L3-01          |
|             | nic3                      | TRUNK            |        | L3-01          |
|             | machine des VLANs Trusted | `10.128.ID.xx`   | /24    |                |
| ----------- | ------------------------- | ---------------  | ------ | ------------   |
| HP-02       | nic0                      | `10.131.10.2`    | /24    | L3-01          |
|             | nic3                      | TRUNK            |        | FW-01          |
|             | machine des VLANs Trusted | `10.128.ID.xx`   | /24    |                |
|             | Default Gateway           | `10.128.0.254`   |        |                |
=======
| Device name | interface                 | adresse ip      | masque | destinataire   |
| ----------- | ------------------------- | --------------- | ------ | -------------- |
| RT-01       | F0/0                      | 193.190.65.84   | /28    |                |
|             | F0/1                      | 10.255.255.254  | /24    | FW-01          |
| ----------- | ------------------------- | --------------- | ------ | ------------   |
| FW-01       | LAN1                      | 10.255.255.253  | /24    | RT-01          |
|             | LAN2                      | 10.255.254.254  | /24    | L3-01          |
|             | LAN3                      | TRUNK           |        | HP-02          |
|             | VLANs DMZ                 | 10.129.VID.254  | /24    |                |
|             | OPNVPN                    | 10.192.110.1    | /24    | VPN / VLAN DEV |
| ----------- | ------------------------- | --------------- | ------ | ------------   |
| L3-01       | F0/1                      | 10.255.254.253  | /24    | FW-01          |
|             | F0/2                      | TRUNK           |        | L2-01          |
|             | F0/3                      | TRUNK           |        | L2-02          |
|             | F0/4                      | 10.255.253.254  | /24    | HP-01 / FW-02  |
|             | F0/23                     | ACCESS VLAN 310 |        | HP-02          |
|             | F0/24                     | ACCESS VLAN 310 |        | HP-01          |
|             | VLAN 310                  | 10.131.10.254   | /24    |                |
|             | VLAN User Zone            | 10.130.VID.254  | /24    |                |
| ----------- | ------------------------- | --------------- | ------ | ------------   |
| L2-01       | VLAN 10                   | 10.130.10.1     | /24    |                |
|             | F0/24                     | ACCESS VLAN 100 |        |                |
| ----------- | ------------------------- | --------------- | ------ | ------------   |
| L2-02       | VLAN 10                   | 10.130.10.2     | /24    |                |
| ----------- | ------------------------- | --------------- | ------ | ------------   |
| HP-01       | nic0                      | 10.131.10.1     | /24    | L3-01          |
|             | nic3                      | TRUNK           |        | L3-01          |
|             | machine des VLANs Trusted | 10.128.ID.xx    | /24    |                |
| ----------- | ------------------------- | --------------- | ------ | ------------   |
| HP-02       | eno0                      | 10.131.10.2     | /24    | L3-01          |
|             | eno3                      | TRUNK           |        | FW-01          |
|             | machine des VLANs Trusted | 10.128.ID.xx    | /24    |                |
|             | Default Gateway           | 10.128.0.254    |        |                |
>>>>>>> 295605925c62ac6f5a42fa6b2a9b7a0b973fbf18
