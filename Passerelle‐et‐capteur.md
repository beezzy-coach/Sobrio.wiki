# Passerelle et capteur (C/C++)

⚠️ **À lire avant tout ticket « embarqué ».** Ces deux briques remplacent, pour certaines machines, le simulateur Python par une chaîne proche du terrain : un compteur électrique lu en Modbus, ou un capteur posé sur la machine.

## 1. Vue d'ensemble

```
┌─────────────────────┐ Modbus TCP ┌──────────────────┐  MQTT   ┌───────────┐
│ Compteur électrique │ ─────────▶ │ Passerelle (C++) │ ──────▶ │ Mosquitto │ ──▶ ingestion, base, API…
│ (ou compteur-simule)│   :5020    │ gateway/         │         │  :1883    │
└─────────────────────┘            └──────────────────┘         └───────────┘
┌─────────────────────┐   Wi-Fi + MQTT (SOB-063)                      ▲
│ Capteur ESP32 (C)   │ ──────────────────────────────────────────────┘
│ firmware/           │
└─────────────────────┘
```

Les deux publient **exactement** le même format que le simulateur (voir [Simulateur et protocoles](Simulateur-et-protocoles)) : `sobrio/<atelier>/<machine>/power` et `{"ts": "...Z", "power_kw": 12.5}`. L'ingestion ne fait aucune différence.

## 2. La passerelle (`gateway/`, C++17)

| Fichier | Rôle |
|---|---|
| `src/modbus.cpp` | encodage / décodage des trames Modbus TCP (lecture de registres, exceptions) |
| `src/mqtt.cpp` | paquets MQTT 3.1.1 (CONNECT, CONNACK, PUBLISH en QoS 0) |
| `src/tcp.cpp` | sockets POSIX (client et serveur) |
| `src/config.cpp` | variables d'environnement et table des registres |
| `src/payload.cpp` | topic et message JSON au format Sobrio |
| `src/main.cpp` | boucle : lire les registres, publier, attendre |
| `src/meter_sim.cpp` | **compteur simulé** : serveur Modbus TCP à trois voies |
| `tests/tests.cpp` | tests unitaires (sans réseau) |

Aucune bibliothèque externe : les protocoles sont codés à la main, c'est voulu, pour apprendre leur fonctionnement octet par octet. Les fonctions d'encodage ne touchent jamais au réseau, ce qui permet de les tester seules.

**Configuration** (variables d'environnement) : `MODBUS_HOST`, `MODBUS_PORT` (5020), `MODBUS_UNIT_ID` (1), `MQTT_HOST`, `MQTT_PORT` (1883), `MQTT_TOPIC_PREFIX` (sobrio), `POLL_SECONDS` (5), `REGISTERS_FILE` (registres.conf).

**Table des registres** (`gateway/registres.conf`) :

| Adresse | Atelier | Machine | Facteur | Signification |
|---|---|---|---|---|
| 0 | USI | CMP-01 | 0.1 | compresseur, puissance en dixièmes de kW |
| 1 | USI | CTA-01 | 0.1 | centrale de traitement d'air |
| 2 | USI | ECL-01 | 0.1 | éclairage |

Le compteur simulé renvoie une exception Modbus 0x02 (adresse invalide) au-delà de l'adresse 2, comme un vrai compteur.

## 3. Le capteur (`firmware/`, C pour ESP32)

Une pince ampèremétrique (ex. SCT-013, 30 A / 1 V) entoure un fil d'alimentation de la machine ; l'ESP32 échantillonne sa tension avec l'ADC (GPIO34), on calcule le courant efficace puis la puissance **P = U × I × cos φ**.

| Dossier | Rôle |
|---|---|
| `components/sobrio_capteur/` | calculs en C portable (courant efficace, puissance, message) : compilé pour l'ESP32 **et** pour le PC |
| `main/main.c` | programme ESP32 : lecture de l'ADC toutes les 5 s, affichage sur le port série |
| `host/` | **mode simulé** (signal sinusoïdal à la place de la pince) et tests, sur PC |

Constantes (à affiner avec le métier) : tension 230 V, cos φ 0,85, 400 échantillons à 2 kHz (10 périodes du secteur).

## 4. Lancer

```bash
# Tout le projet, avec le compteur simulé et la passerelle à la place du simulateur Python pour 3 machines
SIMULATOR_SKIP=CMP-01,CTA-01,ECL-01 docker compose --profile passerelle up --build

# Sur PC, sans Docker (Linux, macOS, WSL : compilateur C/C++ et CMake)
cmake -S gateway -B gateway/build && cmake --build gateway/build -j && ctest --test-dir gateway/build
cmake -S firmware/host -B firmware/build-host && cmake --build firmware/build-host && ctest --test-dir firmware/build-host
./firmware/build-host/capteur-simule USI TOUR-01 25

# Sur une carte ESP32 (ESP-IDF 5.1 ou plus)
cd firmware && idf.py set-target esp32 && idf.py build flash monitor
```

## 5. Pour aller plus loin

Journal (SOB-056), reconnexion (SOB-057), lecture groupée (SOB-058), valeurs 32 bits (SOB-059), Modbus RTU (SOB-060), Wi-Fi et MQTT sur l'ESP32 (SOB-063), OTA (SOB-065), triphasé (SOB-067), OPC UA dans la passerelle (SOB-036), tampon hors ligne (SOB-037), CI (SOB-068) : voir le [Backlog](Backlog).

## 6. Matériel indicatif (facultatif)

Carte ESP32-DevKitC, pince SCT-013-030, résistances et condensateur pour le point milieu, prise jack 3,5 mm. **Ne jamais ouvrir une armoire électrique sans habilitation** : la pose de la pince se fait par un électricien.
