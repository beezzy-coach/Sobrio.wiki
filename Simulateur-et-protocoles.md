# Simulateur et protocoles industriels

⚠️ **À lire avant tout ticket « iot & industrie ».**

## 1. Le simulateur d'usine

`python -m app.simulator` (lancé par Docker Compose) publie toutes les 5 secondes la puissance de chaque machine :

- **Topic** : `sobrio/<code atelier>/<code machine>/power` — ex. `sobrio/USI/CMP-01/power`
- **Message** : `{"ts": "2026-12-10T08:00:00Z", "power_kw": 27.4}`
- **QoS** : 0 (une mesure perdue n'est pas grave, la suivante arrive 5 s après)

Les profils (`simulated_power` dans `backend/app/simulator.py`) imitent des comportements réels, gaspillages compris :

| Type | Comportement simulé | Gaspillage à détecter |
|---|---|---|
| Compresseur | 75 % en journée, **22 % la nuit** | Fuites d'air (SOB-012, SOB-038) |
| Four | Préchauffe à 4 h ; **oublié allumé un soir sur trois** | Machine oubliée (SOB-024) |
| Centre d'usinage | Cycles de 10 min, veille entre deux | Veilles longues (SOB-006) |
| Presse | Pics à 95 % | Puissance maximale (SOB-054) |
| CTA / éclairage | Selon les horaires, talon la nuit | Hors horaires (SOB-012) |

`SIMULATOR_SPEED=60` accélère le temps simulé (une minute par seconde) pour tester les alertes.

## 2. Observer les messages

Installez [MQTT Explorer](https://mqtt-explorer.com/), connectez-vous à `localhost:1883` et abonnez-vous à `sobrio/#`. Ou en ligne de commande :

```bash
docker compose exec mqtt mosquitto_sub -t 'sobrio/#' -v
```

## 3. Modbus TCP (SOB-015)

Modbus est le protocole le plus répandu sur les compteurs électriques. Le simulateur exposera un registre *holding* par machine (puissance × 10, entier 16 bits). La table de correspondance registre ↔ machine sera ajoutée ici.

Un **compteur Modbus simulé en C++** existe déjà (`gateway/`, port 5020, trois voies), avec la passerelle qui le lit et publie sur MQTT : voir [Passerelle et capteur (C/C++)](Passerelle-et-capteur). Pour lui laisser des machines, le simulateur Python accepte `SIMULATOR_SKIP=CMP-01,CTA-01,ECL-01`.

## 4. OPC UA (SOB-035, SOB-036)

OPC UA est le standard de l'industrie 4.0 pour les automates. Un serveur simulé exposera un nœud par machine ; la passerelle C++ lira ces nœuds (SOB-036) et publiera sur MQTT dans le même format que le simulateur.

## 5. Règles

- Ne jamais publier de vraies données d'une entreprise dans le dépôt ou dans les tickets.
- Tout nouveau topic ou format de message est documenté sur cette page **avant** d'être codé.
