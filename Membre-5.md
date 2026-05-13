# Membre 5

## Identité

| Champ | Valeur |
|-------|--------|
| Prénom | *Emilien Henskens* |
| GitHub | *emilien-hsk* |
| Rôle | *Electronique & Dev* |

---

## Rôle et responsabilités

> **Intégration Hardware & Web** — Configuration du Raspberry Pi Pico W, câblage des capteurs/actionneurs, script MicroPython. Implémentation du client MQTT, tests de communication avec le broker, et intégration des flux de données avec l'application web.
---


## Ma partie du projet

### 1. Configuration de l'infrastructure d'accès sans fil (Access Point)
Pour permettre à notre matériel de rejoindre l'infrastructure de l'entreprise, j'ai configuré le routeur Linksys AC1200 afin qu'il agisse comme un simple Point d'Accès (AP). Cela a nécessité :

* **Modification de l'adresse IP d'usine** : Intégration au plan d'adressage du VLAN dédié à l'IoT.
* **Désactivation stricte du serveur DHCP interne** : Prévention de tout conflit avec les serveurs de production gérés par l'équipe système.
* **Configuration du SSID (2.4 GHz)** : Verrouillage sur la seule bande de fréquence compatible avec notre microcontrôleur.

### 2. Câblage Électronique et Logique Métier
J'ai réalisé le montage électronique et programmé les interactions avec les composants physiques pour démontrer les deux flux de données de notre architecture.

### 3. Passage du mode câble USB au mode WiFi MQTT

Dans un premier temps, la communication entre le Pico W et l'application web
passait par un câble USB série via un script `bridge.py` tournant sur le PC.
Pour répondre aux exigences du projet (communication réseau réelle), j'ai
migré vers une architecture WiFi MQTT pure.

---

## Notes et difficultés rencontrées

### Conflit DHCP et perte d'accès au Point d'Accès (Linksys)
> Lors de la configuration du Linksys AC1200 en point d'accès, la modification de son adresse IP pour correspondre au VLAN de l'entreprise entraînait une déconnexion immédiate de l'interface d'administration. De plus, le routeur risquait de créer un conflit avec les serveurs DHCP de notre infrastructure.

### Blocage du développement suite aux instabilités du réseau central
> Pendant la phase de développement, l'infrastructure réseau et les serveurs de l'école n'étaient pas encore totalement opérationnels, nous empêchant de tester la communication MQTT vitale entre l'objet IoT et l'application Web.

### Incompatibilité WPA3 du Pico W

> Lors du passage en mode WiFi, la connexion au hotspot Windows (PC_HSK) et
> au hotspot iPhone échouait systématiquement avec le code d'erreur `-3`
> (mauvais mot de passe) ou restait bloquée à `1` (connexion infinie).
> L'analyse du scan réseau MicroPython a révélé que les deux hotspots
> diffusaient en **WPA3** (security type `5`), protocole non supporté par le
> firmware du Pico W. La solution a été d'activer l'option
> **"Compatibilité maximale"** sur le hotspot iPhone, qui force le WPA2.