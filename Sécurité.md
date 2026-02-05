# Sécurité Layer 2 - Infrastructure Réseau

## Vue d'ensemble

La sécurité de la couche 2 protège notre infrastructure contre les attaques internes et les erreurs de configuration. Sept mécanismes sont implémentés sur les switches L2-01 et L2-02 pour sécuriser les VLANs de la User Zone (100-150).

## Mécanismes implémentés

| Mécanisme | Protection | Impact |
|-----------|------------|--------|
| **DHCP Snooping** | Faux serveurs DHCP | Bloque les réponses DHCP venant de ports utilisateurs |
| **DAI** | ARP Spoofing / MITM | Valide les trames ARP via la base DHCP Snooping |
| **BPDU Guard** | Boucles réseau | Désactive le port si un switch est branché |
| **DTP Disable** | VLAN Hopping | Empêche la négociation automatique de trunk |
| **Port Security** | MAC Flooding | Limite à 2 adresses MAC par port |
| **VLAN Natif 999** | VLAN Hopping | Isole le trafic non-tagué dans un VLAN poubelle |
| **CDP Disable** | Reconnaissance | Masque les informations du switch (modèle, IP, version) |

---

## 1. DHCP Snooping

**Problème** : Un utilisateur peut brancher un serveur DHCP pirate et distribuer de fausses IP.

**Solution** : Le switch bloque toutes les réponses DHCP sauf celles venant de l'uplink (port "trusted").

**Configuration** :
```bash
ip dhcp snooping
ip dhcp snooping vlan 100-150

interface GigabitEthernet0/1          # Uplink
  ip dhcp snooping trust
  
interface range FastEthernet 0/1-24   # Ports utilisateurs
  ip dhcp snooping limit rate 10      # Max 10 requêtes/seconde
```

**Bénéfice** : Crée une base de données IP/MAC utilisée par DAI.

---

## 2. DAI (Dynamic ARP Inspection)

**Problème** : ARP Spoofing permet à un attaquant d'intercepter le trafic (Man-in-the-Middle).

**Solution** : Le switch vérifie que les trames ARP correspondent aux associations IP/MAC de DHCP Snooping.

**Configuration** :
```bash
ip arp inspection vlan 100-150

interface GigabitEthernet0/1          # Uplink
  ip arp inspection trust
```

**Important** : DAI dépend de DHCP Snooping. Les deux doivent être activés sur les **mêmes VLANs**.

---

## 3. BPDU Guard

**Problème** : Un utilisateur branche un switch → boucle réseau → panne générale.

**Solution** : Le port se désactive immédiatement s'il reçoit une trame BPDU (protocole STP).

**Configuration** :
```bash
interface range FastEthernet 0/1-24
  spanning-tree bpduguard enable
```

**Récupération** : Après avoir retiré le switch, réactiver le port :
```bash
interface FastEthernet 0/5
  shutdown
  no shutdown
```

---

## 4. DTP Disable

**Problème** : Un attaquant négocie un trunk et accède à tous les VLANs (VLAN Hopping).

**Solution** : Désactiver la négociation automatique de trunk (DTP).

**Configuration** :
```bash
interface range FastEthernet 0/1-24
  switchport mode access
  switchport nonegotiate
```

---

## 5. Port Security

**Problème** : 
- MAC Flooding (saturation de la table CAM)
- Switches sauvages (plusieurs appareils non autorisés)

**Solution** : Limiter le nombre d'adresses MAC par port (max 2 = PC + téléphone IP).

**Configuration** :
```bash
interface range FastEthernet 0/1-24
  switchport port-security
  switchport port-security maximum 2
  switchport port-security violation shutdown
  switchport port-security mac-address sticky
```

**Récupération** : Si violation, réactiver manuellement le port (comme BPDU Guard).

---

## 6. VLAN Natif sécurisé

**Problème** : VLAN Hopping via Double Tagging (exploitation du VLAN natif par défaut = VLAN 1).

**Solution** : Changer le VLAN natif vers un VLAN "poubelle" (999) qui n'est utilisé nulle part.

**Configuration** :
```bash
vlan 999
  name NATIVE_DEAD

interface GigabitEthernet0/1          # Trunk vers L3-01
  switchport trunk native vlan 999
```

**Critique** : Le même VLAN natif (999) doit être configuré sur **L3-01** aussi, sinon erreur "native VLAN mismatch".

---

## 7. CDP Disable

**Problème** : CDP diffuse des infos sensibles (modèle switch, version IOS, IP management, VLAN natif).

**Solution** : Désactiver CDP sur les ports utilisateurs (garder actif sur uplinks pour le troubleshooting).

**Configuration** :
```bash
interface range FastEthernet 0/1-24
  no cdp enable
```

---

## Configuration type d'un port utilisateur

Voici toutes les sécurités appliquées sur un port utilisateur (ex: Fa0/5, VLAN 100) :

```bash
interface FastEthernet 0/5
  description Marketing_User_Port
  
  switchport mode access
  switchport access vlan 100
  switchport nonegotiate                          # DTP Disable
  
  spanning-tree bpduguard enable                  # BPDU Guard
  
  switchport port-security                        # Port Security
  switchport port-security maximum 2
  switchport port-security violation shutdown
  switchport port-security mac-address sticky
  
  ip dhcp snooping limit rate 10                  # DHCP Rate Limit
  
  no cdp enable                                   # CDP Disable
exit
```

---

## Configuration de l'uplink (vers L3-01)

L'uplink a une configuration **différente** (port de confiance) :

```bash
interface GigabitEthernet0/1
  description Uplink_L3-01
  
  switchport mode trunk
  switchport trunk native vlan 999
  switchport trunk allowed vlan 10,100-150
  
  ip dhcp snooping trust                          # Trust DHCP
  ip arp inspection trust                         # Trust ARP
  
  # CDP reste actif (pas de "no cdp enable")
  # BPDU Guard non activé
  # Port Security non activé
exit
```

---

## Commandes de vérification

```bash
# Vérifier DHCP Snooping
show ip dhcp snooping
show ip dhcp snooping binding

# Vérifier DAI
show ip arp inspection

# Vérifier Port Security
show port-security
show port-security interface Fa0/5

# Vérifier les ports en erreur
show interfaces status err-disabled

# Vérifier les trunks et VLAN natif
show interfaces trunk

# Vérifier STP et BPDU Guard
show spanning-tree summary
```

---

## Dépannage rapide

### Port désactivé (err-disabled)

**Causes** : Port Security, BPDU Guard, DHCP violation

**Solution** :
1. Identifier la cause : `show interfaces Fa0/5 status`
2. Retirer l'équipement problématique
3. Réactiver : `shutdown` puis `no shutdown`

### Pas d'adresse IP (clients)

**Cause** : Uplink pas "trusted" pour DHCP Snooping

**Solution** : Vérifier `ip dhcp snooping trust` sur l'uplink

### Native VLAN mismatch

**Cause** : VLAN natif différent des deux côtés du trunk

**Solution** : Configurer VLAN 999 aussi sur L3-01

---

## Interdépendances

- **DAI dépend de DHCP Snooping** (même VLANs)
- **DTP Disable + VLAN Natif 999** = protection complète contre VLAN Hopping
- **Port Security + BPDU Guard** = protection physique

---

## Résumé : Défense en profondeur

Ces 7 mécanismes créent plusieurs couches de sécurité :

1. **Niveau protocole** : DHCP Snooping, DAI, DTP Disable
2. **Niveau physique** : Port Security, BPDU Guard
3. **Niveau isolation** : VLAN Natif sécurisé
4. **Niveau information** : CDP Disable

Un attaquant devrait contourner plusieurs mécanismes simultanément pour réussir une attaque, ce qui est considérablement plus difficile.

---