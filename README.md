# 🖥️ Homelab Proxmox

### Infrastructure virtualisée, Active Directory et supervision

**Projet personnel** · **Auteur :** [Mehdi Lemaire](https://github.com/MehdiUI) · **Dernière mise à jour :** novembre 2026 · **Statut :** ✅ Terminé

Ce projet reproduit, dans un environnement virtualisé, les principaux composants d'un système d'information d'entreprise : Proxmox VE, Active Directory, pfSense, des VLAN et la supervision avec Zabbix.

> **Compétences mises en œuvre :** administration systèmes, gestion d'un annuaire, segmentation réseau, supervision et diagnostic d'incidents.

---

## 🎯 Objectif du projet

- Un **hyperviseur** Proxmox VE pour héberger plusieurs machines virtuelles
- Un **contrôleur de domaine** Windows Server avec Active Directory, DNS et DHCP
- Un **serveur Linux** Ubuntu Server pour les services applicatifs et la supervision
- Un **pare-feu** pfSense avec segmentation réseau (VLAN)
- Une **supervision centralisée** avec Zabbix
- L'**analyse du trafic réseau** avec Wireshark

## 🏗️ Architecture du lab

```text
                    ┌─────────────────────────────┐
                    │        PROXMOX VE           │
                    │      (hyperviseur)          │
                    │   192.168.1.100 (mgmt)      │
                    └──────────────┬──────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
       ┌──────▼──────┐      ┌──────▼──────┐      ┌──────▼──────┐
       │  pfSense    │      │  DC01       │      │ SRV-Ubuntu  │
       │  (firewall) │      │(AD/DNS/DHCP)│      │(Zabbix/Nginx│
       │             │      │             │      │             │
       └──────┬──────┘      └─────────────┘      └─────────────┘
              │
       (Routage inter-VLAN)
```

### Plan d'adressage

| Machine | Rôle | Adresse IP | VLAN |
|---|---|---|---:|
| Proxmox | Hyperviseur | `192.168.1.100` | — |
| pfSense | Pare-feu | `192.168.10.254` | — |
| DC01 (Windows Server) | AD / DNS / DHCP | `192.168.10.10` | 10 |
| SRV-Ubuntu (Zabbix) | Services Linux / supervision | `192.168.20.10` | 20 |

## 🧱 Stack technique

| Composant | Rôle | Version |
|---|---|---|
| **Proxmox VE** | Hyperviseur | 8.x |
| **Windows Server** | Active Directory, DNS, DHCP | 2022 |
| **Ubuntu Server** | Services Linux, Zabbix | 22.04 LTS |
| **pfSense** | Pare-feu, routage, VLAN | 2.7.x |
| **Zabbix** | Supervision | 7.x |
| **Wireshark** | Analyse de trafic | Dernière version |

## ✅ Avancement du projet

### Couche 1 — Fondations

- [x] Installation de Proxmox VE
- [x] Configuration réseau de l'hyperviseur
- [x] Création d'une VM **Ubuntu Server** (services de base)
- [x] Création d'une VM **Windows Server**
- [x] Installation et configuration d'**Active Directory**
- [x] Création d'utilisateurs, groupes et unités d'organisation (OU)

### Couche 2 — Services Windows

- [x] Configuration du **DNS** sur le contrôleur de domaine
- [x] Configuration du **DHCP** avec une plage d'adresses
- [x] Gestion des **droits sur les partages de fichiers** (ACL)
- [x] Création de **GPO** pour le mappage de lecteurs réseau

### Couche 3 — Réseau et sécurité

- [x] Déploiement d'une VM **pfSense**
- [x] Configuration des interfaces WAN / LAN
- [x] Création de **VLAN** pour les services et la supervision
- [x] Règles de filtrage **pare-feu** inter-VLAN
- [x] Vérification des règles avec **Wireshark**

### Couche 4 — Supervision et analyse

- [x] Déploiement de **Zabbix** (serveur et agents)
- [x] Ajout des hôtes (DC01 et SRV-Ubuntu)
- [x] Configuration d'alertes de base (CPU, RAM, disponibilité)
- [x] Création de **dashboards** personnalisés
- [x] Analyse de trafic avec **Wireshark** et filtres ciblés

> ✅ **Projet terminé en novembre 2026.**

## 🔬 Preuves techniques et analyses réseau

Wireshark est installé **sur le poste d'administration** (PC physique), et non sur les serveurs, afin de limiter les logiciels installés sur les machines. Les captures sont réalisées sur pfSense avec *Packet Capture*, puis analysées sur le poste client.

### Test 1 — Analyse d'un flux HTTP inter-VLAN (autorisé)

- **Objectif :** vérifier la communication applicative entre le VLAN 10 (DC01) et le VLAN 20 (SRV-Ubuntu).
- **Méthode :** capture sur pfSense (interface LAN, filtre `tcp port 80`), puis analyse dans Wireshark.
- **Résultat :** une requête `GET / HTTP/1.1` est émise par `192.168.10.10` et une réponse `HTTP/1.1 200 OK` revient de `192.168.20.10`.
- **Capture :** [wireshark-http.png](captures/wireshark-http.png)

### Test 2 — Blocage inter-VLAN par pfSense

- **Objectif :** vérifier l'isolation réseau appliquée par le pare-feu.
- **Méthode :** règle pfSense bloquant l'`ICMP` de `192.168.10.0/24` vers `192.168.20.0/24`, puis test de `ping` depuis DC01.
- **Résultat :** le ping expire. Wireshark montre les requêtes `Echo (ping) request`, mais **aucune réponse** (`Echo (ping) reply`).
- **Capture :** [wireshark-vlan-block.png](captures/wireshark-vlan-block.png)

### 🛠️ Dépannage rencontré

- **Conflit de routes sur Linux :** SRV-Ubuntu avait deux adresses IP sur la même interface. La table de routage contenait deux routes par défaut, ce qui empêchait les réponses SSH. Le problème a été résolu en modifiant la table de routage (`ip route`).
- **Isolation stricte :** une tentative de `scp` entre le VLAN 20 et l'hyperviseur a renvoyé `No route to host`, confirmant le blocage des flux non autorisés par pfSense.

## 🔧 Détail des composants

### 1. Proxmox VE

- Installation sur machine physique (hôte dédié)
- Accès à l'interface web : `https://192.168.1.100:8006`
- Bridges réseau configurés pour isoler les VLAN
- Snapshots réguliers des VM

### 2. Windows Server — Contrôleur de domaine

- Rôle **AD DS** installé
- Domaine : `lab.local`
- **DNS :** zones directe et inverse configurées
- **DHCP :** plage d'adresses configurée
- **GPO :** stratégies de mot de passe et mappage de lecteurs
- Utilisateurs, groupes et OU créés pour simuler une petite entreprise

### 3. SRV-Ubuntu

- Services installés : **SSH**, **Nginx** (page de test), **Zabbix Server**
- Configuration réseau statique (double IP pour le management et le VLAN)
- Intégration au domaine via Samba / Kerberos

### 4. pfSense

- Interfaces WAN et LAN (VLAN)
- Règles de filtrage strictes entre les VLAN 10 et 20
- NAT configuré pour les tests

### 5. Zabbix

- Serveur Zabbix sur Ubuntu Server
- Agents installés sur Windows Server et Ubuntu
- Supervision des hôtes et remontée des métriques (CPU, RAM, réseau)

## 🧪 Scénarios testés

| Scénario | Résultat |
|---|:---:|
| Connexion d'un utilisateur AD au domaine | ✅ |
| Attribution d'une adresse IP par DHCP | ✅ |
| Accès à un partage selon les droits AD | ✅ |
| Application d'une GPO sur un utilisateur / poste | ✅ |
| Ping entre les VLAN 10 et 20 bloqué par pfSense | ✅ Capture Wireshark |
| Analyse d'un flux HTTP avec Wireshark | ✅ |

## 🚀 Pistes d'évolution

- [ ] Ajouter un second contrôleur de domaine pour la redondance AD
- [ ] Automatiser le déploiement des VM avec **Terraform** / **Ansible**
- [ ] Tester un scénario de **restauration de sauvegarde**
- [ ] Documenter une procédure de **durcissement** (*hardening*) des serveurs

## 📸 Captures d'écran

| Proxmox VE | Active Directory |
|---|---|
| [![Dashboard Proxmox](captures/proxmox-dashboard.png)](captures/proxmox-dashboard.png) | [![Utilisateurs Active Directory](captures/ad-users.png)](captures/ad-users.png) |

| Lecteur réseau mappé | Règles pfSense |
|---|---|
| [![Lecteur réseau mappé par GPO](captures/gpo-lecteur-mappe.png)](captures/gpo-lecteur-mappe.png) | [![Règles pfSense](captures/pfsense-rules.png)](captures/pfsense-rules.png) |

| Dashboard Zabbix | Analyse HTTP |
|---|---|
| [![Dashboard Zabbix](captures/zabbix-dashboard.png)](captures/zabbix-dashboard.png) | [![Capture Wireshark HTTP](captures/wireshark-http.png)](captures/wireshark-http.png) |

| Blocage inter-VLAN |
|---|
| [![Blocage ICMP entre VLAN](captures/wireshark-vlan-block.png)](captures/wireshark-vlan-block.png) |

## 📚 Ce que j'ai appris

- **Proxmox :** création et gestion de VM, bridges réseau
- **Active Directory :** structure d'un domaine, utilisateurs, groupes, OU, GPO et droits sur fichiers
- **DNS / DHCP :** configuration en environnement Windows Server
- **Segmentation réseau :** création de VLAN et isolation via pfSense
- **Supervision :** installation et configuration de Zabbix
- **Wireshark :** capture et analyse de flux HTTP et ICMP, diagnostic de timeouts
- **Dépannage réseau :** résolution de conflits de tables de routage sous Linux

## 🔗 Liens utiles

- [Documentation Proxmox VE](https://pve.proxmox.com/pve-docs/)
- [Microsoft Learn — Active Directory](https://learn.microsoft.com/fr-fr/windows-server/identity/active-directory-domain-services)
- [Documentation pfSense](https://docs.netgate.com/pfsense/en/latest/)
- [Documentation Zabbix](https://www.zabbix.com/documentation/current/en/manual)
- [Guide utilisateur Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/)

## 📬 Contact

- **GitHub :** [github.com/MehdiUI](https://github.com/MehdiUI)
- **LinkedIn :** [linkedin.com/in/mehdi-lemaire](https://www.linkedin.com/in/mehdi-lemaire-14111a231/)
- **Email :** [mehdi.lemaire.pro@gmail.com](mailto:mehdi.lemaire.pro@gmail.com)

---

Projet réalisé dans le cadre de ma recherche d'alternance en Bachelor 3 Cybersécurité, IA & Dév (option Cybersécurité & Cloud Computing) à l'IPSSI — objectif : consolider mes compétences en administration systèmes et réseaux, supervision et sécurité.
