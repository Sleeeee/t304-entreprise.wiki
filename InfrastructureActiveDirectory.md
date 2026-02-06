# 📘 Documentation Technique - Infrastructure Active Directory

**Projet :** Bardelingo Lab  
**Date :** 06/02/2026  
**Domaine :** `bardelingo.lab`

## 🏗️ Vue d'ensemble
* **Serveur AD Principal :** `AD-01` (10.128.20.1)
* **Serveur RODC (DMZ) :** `RODC-01` (10.129.210.31)
* **Firewall :** OPNsense

---

## I. Architecture des Services Réseau (Infrastructure)

### 1. Synchronisation Temporelle (NTP Sécurisé)
Mise en place d'une architecture en "Tiering" pour limiter les flux entre DMZ et Trusted.
* **Flux :** Clients DMZ ➔ RODC ➔ AD-01 ➔ Internet.
* **Configuration DNS :** Alias CNAME `ntp.bardelingo.lab` pointant vers l'IP du RODC.
* **RODC :** Activation du serveur NTP via Registre (`Enabled=1`).
* **Clients Linux :** Configuration `systemd-timesyncd` ciblant `ntp.bardelingo.lab`.

### 2. Résolution de Noms (DNS Chaining)
Cloisonnement du trafic DNS pour empêcher la DMZ d'interroger directement le Trusted.
* **Clients DMZ :** Utilisent le RODC comme unique serveur DNS.
* **RODC :** Configure un *Forwarder* vers AD-01 (`10.128.20.1`).
* **Pare-Feu :** Règle stricte autorisant uniquement `RODC -> AD-01` (Port 53).

### 3. Distribution IP (DHCP Relay)
Architecture traversant 3 zones (Client ➔ Switch L2 ➔ Switch L3 ➔ Firewall ➔ AD).
* **Serveur DHCP :** Hébergé sur AD-01 (`10.128.20.1`).
* **Relais DHCP (Layer 3) :** Configuré sur le Switch L3 (Gateway) via :
    `ip helper-address 10.128.20.1`
* **Pare-Feu (OPNsense) :**
    * Autorisation UDP 67 (L3 vers AD).
    * **Route Statique** ajoutée pour le retour des paquets vers les VLANs (`10.129.0.0/16`).
* **Sécurité Layer 2 (Switch Access) :**
    * Activation sur l'Uplink (Trunk) : `ip dhcp snooping trust`
    * Compatibilité Windows : `no ip dhcp snooping information option`

---

## II. Organisation Active Directory

### 1. Structure des OUs (Organizational Units)
Création d'une racine dédiée pour isoler la production des dossiers par défaut.

* 📂 **bardelingo.lab**
    * 📂 **Bardelingo_Corp** (Racine de gestion)
        * 📂 **Direction**
            * 📁 *Utilisateurs*
            * 📁 *Ordinateurs*
        * 📂 **IT**
        * 📂 **Administratif**
        * 📂 **Secretariat**
        * 📂 **Web**
        * 📂 **Invites**

### 2. Groupes de Sécurité
* **Convention :** `GG_NomDepartement` (Global Group).
* **Règle :** Chaque utilisateur est membre de `Domain Users` **ET** de son groupe métier (ex: `GG_IT`).

---

## III. Gestion des Fichiers et Permissions

### 1. Arborescence Dossiers Partagés
* **Racine Physique :** `C:\Partages`
* **Partage SMB :**
    * Nom : `Partages`
    * Permissions Partage : `Domain Users` = **Full Control**.
* **Sécurité NTFS :** Héritage désactivé à la racine pour filtrage strict.

### 2. Matrice des Droits (Security Permissions)

| Dossier | Groupe Propriétaire (Modify) | Accès Direction (Modify/Read) | Accès Public |
| :--- | :--- | :--- | :--- |
| `\Administratif` | `GG_Admin` | `GG_Direction` | ❌ |
| `\Commun` | - | - | `Domain Users` (Modify) |
| `\Direction` | `GG_Direction` | - | ❌ |
| `\Doc_IT` | `GG_IT` | `GG_Direction` (Read Only) | ❌ |
| `\IT` | `GG_IT` | `GG_Direction` | ❌ |
| `\Secretariat` | `GG_Secretariat` | `GG_Direction` | ❌ |
| `\Web` | `GG_Web` | `GG_Direction` | ❌ |

### 3. Dossiers Personnels (Home Directories)
* **Emplacement :** `C:\HomeDirs` (Partagé pour Domain Users).
* **Configuration AD :** Onglet *Profile* > Connecter `Z:` vers `\\AD-01\HomeDirs\%username%`.
* **Automatisation :** Création automatique et droits exclusifs gérés par Windows.
* **Exception :** L'OU `Invites` n'a pas de lecteur Z:.

---

## IV. Connectivité Serveur (Accès Web)

Pour sécuriser le serveur AD (Zone Trusted), l'accès direct au web est interdit.

1.  **Passerelle par défaut :** AD-01 pointe vers l'interface Trusted du Firewall (`10.128.20.254`).
2.  **Proxy :** Windows configuré pour utiliser le Proxy Linux en DMZ (Port 3128/8080).
3.  **Flux Firewall :** Règle autorisant `AD-01 -> Proxy Linux`.