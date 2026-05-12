# Schémas & Diagrammes

Cette page regroupe l'ensemble des schémas techniques du projet. Chaque section contient un espace réservé pour l'image et un texte explicatif à compléter.

---

## 1. Schéma réseau & Plan d'adressage

### Schéma réseau

<img width="867" height="631" alt="image" src="https://github.com/user-attachments/assets/5a4dba5d-8c6c-420f-84b0-12d0e8cfd701" />

### Description

> **À compléter** — Décrivez ici la topologie réseau du projet : quels équipements sont connectés, comment ils communiquent, et quels protocoles sont utilisés.

### Plan d'adressage

> **À compléter** — Remplissez le tableau ci-dessous avec les adresses IP de chaque composant dans votre environnement de déploiement.

| Équipement | Interface | Adresse IP | Masque | Rôle |
|------------|-----------|-----------|--------|------|
| Raspberry Pi Pico W | WiFi | *(à compléter)* | *(à compléter)* | Client MQTT IoT |
| Serveur (VM / PC) | eth0 | *(à compléter)* | *(à compléter)* | Hôte Docker (Mosquitto, Backend, Frontend) |
| Mosquitto (Docker) | réseau interne | *(à compléter)* | *(à compléter)* | Broker MQTT (port 1883) |
| Backend (Docker) | réseau interne | *(à compléter)* | *(à compléter)* | API REST + WebSocket (port 3000) |
| Frontend / Nginx (Docker) | réseau interne | *(à compléter)* | *(à compléter)* | Reverse proxy + front (port 8080) |

---

## 2. Diagramme des flux applicatifs

### Diagramme

> **À compléter** — Insérez ici le diagramme de flux (séquence, flux de données, etc.).
>
> Exemple : `![Diagramme des flux](images/flux-applicatifs.png)`

*(Diagramme des flux à ajouter)*

### Description

> **À compléter** — Décrivez ici les échanges entre les différentes couches applicatives.

**Flux principaux connus :**

```
[Pico W] --MQTT publish game/button/press--> [Mosquitto]
[Mosquitto] --> [Backend Node.js]
[Backend] --Socket.io emit button_press--> [Frontend React]
[Frontend] --Socket.io emit game_over/game_win/game_reset--> [Backend]
[Backend] --MQTT publish game/led/command (ON/OFF/WIN)--> [Mosquitto]
[Mosquitto] --> [Pico W] --> LED s'allume / clignote

[Frontend] --HTTP POST /api/auth/register ou /login--> [Backend] --> JWT
[Frontend] --HTTP POST /api/game/score (JWT)--> [Backend] --> SQLite
[Frontend] --HTTP GET /api/game/scores--> [Backend] --> SQLite
```

---

## 3. Schéma électronique

### Schéma

> **À compléter** — Insérez ici le schéma de câblage du Raspberry Pi Pico W (export Fritzing, KiCad ou photo annotée).
>
> Exemple : `![Schéma électronique](images/schema-electronique.png)`

*(Schéma électronique à ajouter)*

### Description

> **À compléter** — Décrivez le câblage : broches utilisées, composants (bouton, LED, résistances), et leur rôle dans le circuit.

**Câblage connu :**

| Composant | Broche Pico W | Détail |
|-----------|--------------|--------|
| Bouton poussoir | GP14 | Pull-up interne activé — LOW quand pressé |
| LED onboard | LED (interne) | LED intégrée au Pico W, pilotée par MicroPython |
| Alimentation | VBUS / 3V3 | Alimentation via USB ou batterie |

---

## 4. Schéma de base de données

### Schéma

> **À compléter** — Insérez ici le schéma entité-relation (MCD/MLD) de la base SQLite.
>
> Exemple : `![Schéma BDD](images/schema-bdd.png)`

*(Schéma BDD à ajouter)*

### Description

> **À compléter** — Décrivez le modèle de données : tables, colonnes, clés étrangères et leur rôle métier.

**Modèle actuel (SQLite) :**

```
┌─────────────────────────────┐
│           users             │
├─────────────────────────────┤
│ id          INTEGER PK AI   │
│ username    TEXT UNIQUE NN  │
│ password_hash TEXT NN       │
│ created_at  DATETIME        │
└──────────────┬──────────────┘
               │ 1
               │
               │ N
┌──────────────▼──────────────┐
│           scores            │
├─────────────────────────────┤
│ id          INTEGER PK AI   │
│ user_id     INTEGER FK      │
│ score       INTEGER NN      │
│ survived_lanes INTEGER NN   │
│ created_at  DATETIME        │
└─────────────────────────────┘

┌─────────────────────────────┐
│       button_events         │
├─────────────────────────────┤
│ id          INTEGER PK AI   │
│ event_type  TEXT NN         │
│ created_at  DATETIME        │
└─────────────────────────────┘
```

## 5 . Configurations Router

´´´
Router#sh run
Building configuration...


hostname Router

interface FastEthernet0/0

 ip address 10.100.0.7 255.255.255.0

 ip nat outside

 no ip virtual-reassembly in

 duplex auto

 speed auto

interface FastEthernet0/1

 ip address 10.0.1.254 255.255.255.0

 ip nat inside

 no ip virtual-reassembly in

 duplex auto

 speed auto

router rip

 network 10.0.0.0

ip forward-protocol nd

no ip http server

no ip http secure-server

ip nat inside source list 1 interface FastEthernet0/0 overload

ip route 0.0.0.0 0.0.0.0 10.100.0.254

access-list 1 permit 10.0.1.0 0.0.0.255

access-list 1 permit 10.0.20.0 0.0.0.255


´´´