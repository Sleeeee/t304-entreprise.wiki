# Réseau d'entreprise

- Nom de domain interne: ```bardelingo.lab```
- Nom de domain externe: ```bardelingo.be```

## Réseau :

- **ip public** : 193.190.65.84

- **ip privé** : 10.128.0.0/9

## Topologie logique

Cette topologie représente l'architecture réseau complète d'une infrastructure d'entreprise multi-sites, organisée autour d'une approche de sécurité en couches avec segmentation réseau stricte.

<img width="1051" height="577" alt="TopologieLogique" src="https://github.com/user-attachments/assets/d437114b-77c0-47bb-91b5-3773083daaef" />

---

## ZONE :
- **User Zone**

- **Hyperviseur Zone**

- **Trusted Zone**

- **DMZ**

### User Zone :

- **Network** -> 10.129.VlanId.0/24

- **Gateway** -> 10.129.VlanId.254

| Name       | VlanId | Description    |
| :--------- | :----- | :------------: |
| MGM        | 10     | Management     |
| MARKET     | 100    | Marketing      |
| DEV        | 110    | Developpeur    |
| ADMIN      | 120    | Administrateur |
| FORMATEUR  | 130    | Formateur      |
| COMPTABLE  | 140    | Comptable      |
| GUEST      | 150    | Invité         |

### Hyperviseur Zone :

- **Network** -> 10.131.**10**.0/24

- **Gateway** -> 10.131.10.254

| Name       | VlanId | Description    |
| :--------- | :----- | :------------: |
| HYP        | 310    | Management     |

### Trusted Zone :

- **Network** -> 10.128.VlanId.0/24

- **Gateway** -> 10.128.VlandId.254

| Name       | VlanId | Description    |
| :--------- | :----- | :------------: |
| SERVER     | 20     | Serveur        |
| MONITORING | 30     | Sureveillance  |
| JUMP       | 40     | Ski Jump       |

### DMZ :

- **Network** -> 10.129.**10**.0/24

- **Gateway** -> 10.129.**10**.254

Il n'y a pas de vlan dans la DMZ, c'est un seul subnet (*C'est la faute a Mathéo*)


## Table d'adressage

| Device name | interface                 | adresse ip       | masque | destinataire   |
| :---------- | :------------------------ | ---------------: | :----- | :------------- |
| RT-01       | F0/0                      | `193.190.65.84`  | /28    |                |
|             | F0/1                      | `10.255.255.254` | /24    | FW-01          |
| ----------- | ------------------------- | ---------------  | ------ | ------------   |
| FW-01       | LAN1                      | `10.255.255.253` | /24    | RT-01          |
|             | LAN2                      | `10.255.254.254` | /24    | L3-01          |
|             | LAN3                      | TRUNK            |        | HP-02          |
|             | VLANs DMZ                 | `10.129.VID.254` | /24    |                |
|             | OpenVPN                   | `10.192.110.1`   | /24    | VPN / VLAN DEV |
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
| HP-02       | eno0                      | `10.131.10.2`    | /24    | L3-01          |
|             | eno3                      | TRUNK            |        | FW-01          |
|             | machine des VLANs Trusted | `10.128.ID.xx`   | /24    |                |
|             | Default Gateway           | `10.128.0.254`   |        |                |
