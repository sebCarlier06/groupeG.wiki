# Chicken Road IoT — Wiki du Projet

Bienvenue sur le wiki du projet **Chicken Road IoT**, réalisé par un groupe de 10 étudiants.

## Présentation

**Chicken Road IoT** est un jeu web interactif dans lequel un joueur fait traverser une route à une poule en évitant des obstacles. Des composants physiques (bouton, LED) branchés sur un **Raspberry Pi Pico W** interagissent avec le jeu en temps réel via le protocole **MQTT**.

| Couche | Technologie |
|--------|------------|
| Frontend | React + Vite (port 8080 via Nginx) |
| Backend | Node.js / Express, Socket.io, JWT |
| Base de données | SQLite (better-sqlite3) |
| Broker MQTT | Eclipse Mosquitto |
| IoT | Raspberry Pi Pico W — MicroPython |
| Déploiement | Docker Compose |

---

## Navigation

### Suivi du projet
- [Journal du Projet](Journal-du-Projet) — Historique chronologique & rôles de l'équipe

### Schémas techniques
- [Schémas & Diagrammes](Schemas) — Réseau, flux applicatifs, électronique, base de données

### Pages des membres
| # | Membre | Page |
|---|--------|------|
| 1 | Sébastien | [Membre 1 — Sébastien](Membre-1-Sebastien) |
| 2 | Diego Ducamp | [Membre 2 — Diego Ducamp](Membre-2-Diego.Ducamp) |
| 3 | *(à compléter)* | [Membre 3](Membre-3) |
| 4 | *(à compléter)* | [Membre 4](Membre-4) |
| 5 | *(à compléter)* | [Membre 5](Membre-5) |
| 6 | *(à compléter)* | [Membre 6](Membre-6) |
| 7 | *(à compléter)* | [Membre 7](Membre-7) |
| 8 | *(à compléter)* | [Membre 8](Membre-8) |
| 9 | *(à compléter)* | [Membre 9](Membre-9) |
| 10 | *(à compléter)* | [Membre 10](Membre-10) |

---

## Lancement rapide

```bash
git clone https://github.com/sebCarlier06/groupeG.git
cd groupeG/infra
docker compose up --build
```

Application : `http://localhost:8080`  
Swagger API : `http://localhost:8080/api/docs`

<img width="867" height="631" alt="image" src="https://github.com/user-attachments/assets/5a4dba5d-8c6c-420f-84b0-12d0e8cfd701" />
