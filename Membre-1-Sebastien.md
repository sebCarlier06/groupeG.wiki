# Membre 1 — Sébastien

## Identité

| Champ | Valeur |
|-------|--------|
| Prénom | Sébastien |
| GitHub | [@sebCarlier06](https://github.com/sebCarlier06) |
| Rôle | Chef de projet / DevOps |

---

## Rôle et responsabilités

- Architecture générale du projet (structure des dossiers, choix techniques)
- Mise en place de l'environnement Docker Compose (Mosquitto, Backend, Frontend, Nginx)
- Pipeline CI/CD GitHub Actions (tests automatiques Jest + build Docker)
- Intégration des différentes couches (backend, frontend, IoT)
- Gestion du dépôt Git et des branches

---

## Contributions techniques

### Infrastructure (Docker Compose)

Mise en place de la stack complète dans `infra/docker-compose.yml` :
- Service **Mosquitto** (broker MQTT, port 1883)
- Service **Backend** (Node.js, port 3000 interne)
- Service **Frontend** (React buildé)
- Service **Nginx** (reverse proxy, port 8080 externe)
- Volume persistant `backend_data` pour la base SQLite

### CI/CD (GitHub Actions)

> **À compléter** — Décrivez ici le pipeline : étapes, déclencheurs, environnements testés.

### Autres contributions

> **À compléter** — Ajoutez vos contributions supplémentaires ici.

---

## Notes et difficultés rencontrées

> **À compléter** — Décrivez les difficultés techniques rencontrées et comment elles ont été résolues.

*Exemple : conflit de port 8080 avec Apache sur la machine hôte → résolu en modifiant le `.dockerignore` et la configuration Nginx.*

---

## Ressources utiles

> **À compléter** — Liens vers la documentation, tutoriels ou outils utilisés dans votre partie.
