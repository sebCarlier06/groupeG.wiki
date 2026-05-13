# Journal du Projet

## Rôles de l'équipe

> Chaque membre doit compléter son rôle et ses responsabilités dans le tableau ci-dessous.

| # | Prénom / Pseudo | Rôle principal | Responsabilités |
|---|----------------|---------------|-----------------|
| 1 | Sébastien | Chef de projet / DevOps | Architecture Docker, dev |
| 2 | *(à compléter)* | *(à compléter)* | *(à compléter)* |
| 3 | *(à compléter)* | *(à compléter)* | *(à compléter)* |
| 4 | Baptiste Grolaux | Reseaux/Admin | Reseaux  |
| 5 | Sabaceag Denis | Reseaux/Admin | Reseaux /Avancement global |
| 6 | *(à compléter)* | *(à compléter)* | *(à compléter)* |
| 7 | *(à compléter)* | *(à compléter)* | *(à compléter)* |
| 8 | *(à compléter)* | *(à compléter)* | *(à compléter)* |
| 9 | *(à compléter)* | *(à compléter)* | *(à compléter)* |
| 10 | *(à compléter)* | *(à compléter)* | *(à compléter)* |

---

## Résumé du projet

**Chicken Road IoT** est un projet mêlant développement web full-stack et objets connectés. L'objectif est de créer un jeu de type Frogger/Crossy Road où un Raspberry Pi Pico W fait office de manette physique : le joueur appuie sur un bouton branché au Pico pour avancer dans le jeu, et une LED s'allume ou clignote selon l'issue de la partie (victoire / game over).

**Stack technique :**
- Frontend React servi par Nginx
- API REST + WebSocket (Socket.io) côté backend Node.js
- Broker MQTT Mosquitto pour la communication IoT
- Base de données SQLite pour les scores et les événements bouton
- Pipeline CI/CD GitHub Actions pour les tests automatiques

---

## Journal chronologique

### 11/05/2026
- Mise en place de la structure initiale du dépôt (dossiers `backend`, `frontend`, `infra`, `pico`)
- Développement complet du jeu Chicken Road IoT (backend, frontend, script Pico W)
- Ajout du pipeline CI/CD GitHub Actions (tests Jest + build Docker)
- Correction du `dockerignore` et du port Nginx (8080) pour éviter un conflit avec Apache

---

> **Comment compléter ce journal ?**
> Ajoutez une entrée pour chaque séance ou jalon important en respectant le format :
>
> ```
> ### JJ/MM/AAAA
> - Ce qui a été fait
> - Décisions prises
> - Difficultés rencontrées
> ```
