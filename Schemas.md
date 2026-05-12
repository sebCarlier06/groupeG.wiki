# Schémas & Diagrammes

Cette page regroupe l'ensemble des schémas techniques du projet. Chaque section contient un espace réservé pour l'image et un texte explicatif à compléter.

---

## 1. Schéma réseau & Plan d'adressage

### Schéma réseau

<img width="867" height="631" alt="image" src="https://github.com/user-attachments/assets/5a4dba5d-8c6c-420f-84b0-12d0e8cfd701" />

### Description

> Le réseau contient : 1 routeur, 2 switchs layer 2, 1 switch layer 3, 2 serveurs et un access-point. Un des serveur est connecté directement au routeur tandis que l'autre est connecté à l'un des switch layer 2. Et l'access point est connecté directement au routeur et permet de connecter la raspberry au réseau via wi-fi.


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

> 
```mermaid
graph TD
    %% Définition des styles
    classDef hardware fill:#f96,stroke:#333,stroke-width:2px;
    classDef server fill:#69f,stroke:#333,stroke-width:2px;
    classDef network fill:#7c7,stroke:#333,stroke-width:2px;
    classDef user fill:#f9f,stroke:#333,stroke-width:1px;

    subgraph Zone_WiFi [Zone Utilisateur - Réseau 10.0.40.x]
        Pico[Raspberry Pi Pico W]:::hardware
        React[Frontend React / Site Web]:::user
    end

    subgraph Infrastructure [Réseau de Distribution]
        AP[Access Point AP-01]:::network
        CSW[Core Switch CSW-01]:::network
    end

    subgraph Zone_Serveurs [Zone Serveurs - Réseau 10.0.20.x]
        MQTT[Mosquitto Broker]:::server
        Node[Backend Node.js]:::server
        DB[(SQLite Database)]:::server
    end

    %% Flux Interaction Matériel -> Web
    Pico -- "1. MQTT: game/button/press" --> AP
    AP --> CSW
    CSW --> MQTT
    MQTT --> Node
    Node -- "2. Socket.io: button_press" --> React

    %% Flux Interaction Web -> Matériel
    React -- "3. Socket.io: game_win/reset" --> Node
    Node -- "4. MQTT: game/led/command" --> MQTT
    MQTT --> CSW
    CSW --> AP
    AP -- "5. WiFi Signal" --> Pico
    Pico -- "6. Action" --> LED[LEDs s'allument]:::hardware

    %% Flux Données
    React -. "Auth / Scores (JWT)" .-> Node
    Node <--> DB
```
>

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

<img width="771" height="526" alt="schéma électronique projet transversal 2t" src="https://github.com/user-attachments/assets/893871f9-cb37-43eb-b059-695089e1a227" />

### Description

> **À compléter** — Décrivez le modèle de données : tables, colonnes, clés étrangères et leur rôle métier.

La base de données est gérée via SQLite et se compose de trois tables principales. Elle permet d'assurer la persistance des utilisateurs, le suivi de leurs performances et la traçabilité des interactions physiques.

1. Table users (Utilisateurs)
Cette table est le pilier de l'authentification. Elle permet d'identifier les joueurs de manière unique.

Colonnes :

id (INTEGER, PK, AI) : Identifiant unique de l'utilisateur.

username (TEXT, UNIQUE) : Nom d'utilisateur choisi lors de l'inscription (utilisé pour le login et le classement).

password_hash (TEXT) : Empreinte sécurisée du mot de passe (ne jamais stocker en clair).

created_at (DATETIME) : Date de création du compte.

Rôle métier : Elle permet de sécuriser l'accès au site web via le système de login et de lier chaque score à une identité réelle.

2. Table scores (Performances)
Cette table enregistre les résultats des parties de jeu. Elle est directement liée aux utilisateurs.

Colonnes :

id (INTEGER, PK, AI) : Identifiant unique du score.

user_id (INTEGER, FK) : Référence l'identifiant de l'utilisateur dans la table users.

score (INTEGER) : Score total obtenu durant la session.

survived_lanes (INTEGER) : Indicateur de progression (nombre de niveaux ou de lignes franchies).

created_at (DATETIME) : Date et heure auxquelles le score a été soumis.

Clé Étrangère : user_id lie un score à un utilisateur.

Rôle métier : Elle permet de générer le classement et de suivre l'évolution des performances des joueurs.

3. Table button_events (Audit Matériel)
C'est une table de log technique pour le matériel (Raspberry Pi Pico W).

Colonnes :

id (INTEGER, PK, AI) : Identifiant de l'événement.

event_type (TEXT) : Type d'action détectée (ex: "press", "long_press").

created_at (DATETIME) : Horodatage précis de l'action physique.

Rôle métier : Elle sert à la traçabilité et au débogage. Elle permet de vérifier que les messages MQTT envoyés par le bouton sont bien reçus et traités par le backend, indépendamment de la logique de jeu.

Résumé des relations et cardinalités
Relation users - scores : Relation de type 1:N (Un-à-plusieurs).

Un utilisateur peut avoir 0 ou plusieurs scores ( cardinalité 0,N ).

Un score est obligatoirement lié à 1 et 1 seul utilisateur ( cardinalité 1,1 ).

Table button_events : Table indépendante. Dans cette structure, les événements boutons ne sont pas liés à un user_id, ce qui permet d'enregistrer des interactions même si aucun utilisateur n'est connecté au site web au moment de l'appui physique.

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