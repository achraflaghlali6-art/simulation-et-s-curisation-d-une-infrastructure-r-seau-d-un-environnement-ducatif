# 🏫 Réseau Éducatif — Collège (Cisco Packet Tracer)

![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer%208.2.2-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![VLANs](https://img.shields.io/badge/VLANs-4%20segments-brightgreen?style=for-the-badge)
![Statut](https://img.shields.io/badge/Statut-Fonctionnel-success?style=for-the-badge)

> Simulation complète d'une infrastructure réseau pour un collège, réalisée avec **Cisco Packet Tracer 8.2.2**.  
> Le projet implémente une segmentation réseau par **4 VLANs**, un routage inter-VLAN via **Router-on-a-Stick**, un serveur web avec panneau d'administration, et des **ACLs de sécurité**.

---

## 🗺️ Architecture réseau

```
                         [Server5]
                        192.168.4.100
                             |
                        [Router0]         ← Cisco 2911 (Router-on-a-Stick)
                       /         \
                  [Switch0]      (trunk)
                 /    |    \
           Switch1  Switch2  Switch3    Switch5
           (VLAN10)(VLAN20) (VLAN30)  (VLAN50)
```

### Équipements

| Équipement  | Modèle              | Rôle                         |
|-------------|---------------------|------------------------------|
| Router0     | Cisco 2911          | Routeur central (inter-VLAN) |
| Switch0     | Cisco 2960-24TT     | Switch cœur (trunk)          |
| Switch1     | Cisco 2960-24TT     | Switch VLAN 10 Admin         |
| Switch2     | Cisco 2960-24TT     | Switch VLAN 20 Profs         |
| Switch3     | Cisco 2960-24TT     | Switch VLAN 30 Labo          |
| Switch5     | Cisco 2960-24TT     | Switch VLAN 50 WiFi          |
| Server5     | Server-PT           | Serveur Web / Admin          |
| AP x4       | AccessPoint-PT      | Points d'accès WiFi          |

---

## 📋 Plan d'adressage IP

### VLANs et sous-réseaux

| VLAN ID | Nom                | Réseau           | Gateway      |
|---------|--------------------|------------------|--------------|
| **10**  | ADMINISTRATION     | 192.168.1.0/24   | 192.168.1.1  |
| **20**  | PROFESSEURS        | 192.168.2.0/24   | 192.168.2.1  |
| **30**  | LABORATOIRE        | 192.168.3.0/24   | 192.168.3.1  |
| **50**  | ELEVES WIFI-PUBLIC | 192.168.5.0/24   | 192.168.5.1  |

### Routeur0 — Sous-interfaces (Router-on-a-Stick)

| Sous-interface        | VLAN | Adresse IP          | Encapsulation |
|-----------------------|------|---------------------|---------------|
| GigabitEthernet0/0.10 |  10  | **192.168.1.1**/24  | dot1Q 10      |
| GigabitEthernet0/0.20 |  20  | **192.168.2.1**/24  | dot1Q 20      |
| GigabitEthernet0/0.30 |  30  | **192.168.3.1**/24  | dot1Q 30      |
| GigabitEthernet0/1    |  —   | Vers Server5        | —             |

### Serveur

| Équipement | Adresse IP          | Service                      |
|------------|---------------------|------------------------------|
| Server5    | **192.168.4.100**   | Serveur Web — Panneau Admin  |

### Postes utilisateurs

| Zone            | Équipements                                     | VLAN |
|-----------------|-------------------------------------------------|------|
| Administration  | PC0, PC1, PC2, Laptop0, Laptop1, Printer0       |  10  |
| Professeurs     | PC4, PC5, PC6, PC7, Laptop2, Laptop3            |  20  |
| Laboratoire     | PC8, PC9, PC10, PC11, Laptop4, Laptop5          |  30  |
| Élèves WiFi     | Smartphone0–5 (via AccessPoint0/1/2/3)          |  50  |

---

## ⚙️ Configuration du routeur (Router0)

```cisco
! Router-on-a-Stick — sous-interfaces par VLAN
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.3.1 255.255.255.0
```

---

## 🔒 Sécurité — ACL 100

Seul le VLAN Administration (192.168.1.0/24) peut accéder au serveur web en HTTP (port 80).

```cisco
access-list 100 permit tcp 192.168.1.0 0.0.0.255 host 192.168.4.100 eq 80
access-list 100 deny   tcp any host 192.168.4.100 eq 80
access-list 100 permit ip any any
```

### Résultats de la politique de sécurité

| Source                        | Destination       | HTTP | Résultat        |
|-------------------------------|-------------------|------|-----------------|
| PC1 — VLAN 10 (Admin)        | 192.168.4.100     | 80   | ✅ **Autorisé** |
| PC5 — VLAN 20 (Profs)        | 192.168.4.100     | 80   | ❌ **Bloqué**   |
| Smartphone — VLAN 50 (Élèves)| 192.168.4.100     | 80   | ❌ **Bloqué**   |

---

## ✅ Tests de connectivité (résultats réels)

### Depuis PC1 — VLAN Administration (192.168.1.x)

```
C:\>ping 192.168.2.10
Reply from 192.168.2.10: bytes=32 time=11ms TTL=127  ✅ Inter-VLAN OK

C:\>ping 192.168.1.12
Reply from 192.168.1.12: bytes=32 time=5ms TTL=128   ✅ Intra-VLAN OK
```

### Accès Web au panneau d'administration

| Machine        | URL                      | Résultat                        |
|----------------|--------------------------|---------------------------------|
| PC1 (Admin)    | http://192.168.4.100     | ✅ Panneau Admin affiché        |
| PC5 (Profs)    | http://192.168.4.100     | ❌ Request Timeout (ACL bloque) |

---

## 🖥️ Panneau Admin (Server5)

Le serveur web héberge un tableau de bord accessible uniquement depuis le VLAN Administration :

- **Gestion des VLANs** : Opérationnel  
- **Serveur IoT** : Connecté  
- **Base de données élèves** : Sécurisée  

---

## 📁 Structure du dépôt

```
COLLEGE-Network/
├── COLLEGE.pkt                    # Simulation Packet Tracer
├── README.md
├── topologie/
│   └── topologie.png
├── configs/
│   ├── routeurs/
│   │   └── Router0.txt
│   ├── switches/
│   │   ├── Switch0-core.txt
│   │   ├── Switch1-admin.txt
│   │   ├── Switch2-profs.txt
│   │   ├── Switch3-labo.txt
│   │   └── Switch5-wifi.txt
│   └── serveurs/
│       └── Server5.md
└── docs/
    ├── plan-adressage.md
    └── tests-connectivite.md
```

---

## 🛠️ Prérequis

- [Cisco Packet Tracer](https://www.netacad.com/resources/lab-downloads) **version 8.2+**
- Compte NetAcad (inscription gratuite)

## 📖 Lancer le projet

```bash
git clone https://github.com/TON_USERNAME/COLLEGE-Network.git
cd COLLEGE-Network
# Ouvrir COLLEGE.pkt avec Cisco Packet Tracer
```

---

## 👤 Auteur

**Achraf Laghlali** — Étudiant en ingénierie des systems d'information et de communication  
Simulation réalisée dans le cadre d'un TP — Cisco Packet Tracer 8.2.2

---

## 📄 Licence

Projet éducatif — libre d'utilisation pour l'apprentissage.
