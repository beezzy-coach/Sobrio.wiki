# 🔌 Sobrio

> Une **supervision énergétique open source** pour les ateliers industriels : Sobrio mesure ce que consomme chaque machine, repère les gaspillages (machines oubliées la nuit, compresseurs qui fuient, veilles interminables) et indique les heures où l'électricité française est la moins carbonée.

**Sobrio est un projet open source** développé ticket après ticket, avec une revue de code systématique.

Le squelette fonctionne déjà de bout en bout (simulateur d'usine → MQTT → ingestion → base → API → interface), avec en option une chaîne industrielle en C/C++ (compteur Modbus → passerelle → MQTT) et un capteur ESP32. Les fonctionnalités manquantes sont marquées dans le code par :

```python
# TODO: À implémenter par le développeur (SOB-0XX)
```

… et chaque `SOB-0XX` correspond à une User Story détaillée dans le [Backlog](Backlog) et à une **issue GitHub** suivie sur le **kanban du projet**.

> 💡 **Pas besoin de matériel.** Un simulateur d'usine publie en continu la puissance de 8 machines (compresseur, four, centres d'usinage, presse…), et le seed injecte 14 jours d'historique **factice**. Les tickets « iot & industrie » et « embarqué » vous apprennent ensuite à brancher de vrais protocoles (Modbus, OPC UA) et un vrai capteur.

---

## 🧱 Stack

| Couche | Techno |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Router |
| Backend | Python 3.12, FastAPI, Pydantic v2 |
| Base de données | PostgreSQL 16 + TimescaleDB (séries temporelles), SQLAlchemy 2, Alembic |
| IoT | MQTT (broker Mosquitto, client paho-mqtt), simulateur d'usine ; OPC UA à venir |
| Passerelle industrielle | C++17, CMake : lecture des compteurs en Modbus TCP, publication MQTT (protocoles codés sans dépendance) ; compteur Modbus simulé |
| Capteur embarqué | C, ESP32 (ESP-IDF 5.1+) avec pince ampèremétrique ; mode simulé sur PC |
| Tests | pytest (+ doctests), TestClient FastAPI |
| Infra locale | Docker Compose |
| Source de données | [éco2mix — RTE](https://odre.opendatasoft.com/explore/dataset/eco2mix-national-tr/) (intensité carbone de l'électricité, open data) |

## 🚀 Démarrage rapide

**Prérequis :** [Docker Desktop](https://www.docker.com/products/docker-desktop/) et Git. C'est tout.

```bash
git clone https://github.com/beezzy-coach/Sobrio.git
cd Sobrio
cp .env.example .env
docker compose up --build
```

Puis ouvrir :

| Service | URL |
|---|---|
| 🖥️ Application | http://localhost:5173 |
| 📘 API — doc interactive (Swagger) | http://localhost:8000/docs |
| 🔌 API — santé | http://localhost:8000/health |
| ⚡ API — bilan du jour | http://localhost:8000/api/energy/summary |
| 📡 Broker MQTT | `localhost:1883`, topic `sobrio/#` (avec [MQTT Explorer](https://mqtt-explorer.com/) par exemple) |
| 🗄️ Adminer (UI SQL) | http://localhost:8080 — système *PostgreSQL*, serveur `db`, utilisateur/mot de passe/base `sobrio` |

Au démarrage, le backend applique les migrations et injecte les **données de démo** : l'atelier fictif de *Nadia*, responsable énergie (`demo@sobrio.dev`), avec 3 ateliers, 8 machines et 14 jours de mesures toutes les 5 minutes. Le simulateur publie ensuite une nouvelle mesure par machine toutes les 5 secondes.

### Sans Docker (optionnel)

```bash
# Terminal 1 — base de données et broker MQTT
docker compose up db mqtt

# Terminal 2 — API
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements-dev.txt
alembic upgrade head && python -m app.seed
uvicorn app.main:app --reload

# Terminaux 3 et 4 — simulateur et ingestion
python -m app.simulator
python -m app.ingest

# Terminal 5 — frontend
cd frontend
npm install
npm run dev
```

> 💡 Si l'API n'est pas joignable, le frontend affiche des **données factices** (avec un bandeau d'avertissement) : vous pouvez travailler sur l'UI seule.

### Commandes utiles

```bash
cd backend && pytest                    # tests (dont les doctests de app/services)
cd backend && ruff check . && mypy app  # lint + typage
cd backend && alembic revision --autogenerate -m "..."   # nouvelle migration
cd frontend && npm run build            # build de production du front
docker compose logs -f simulator ingestor   # voir passer les mesures
docker compose down -v                  # tout arrêter ET effacer la base
```

## ✅ Ce qui est déjà fait / 🚧 ce qui reste à faire

| Fonctionnalité | État |
|---|---|
| Docker Compose (TimescaleDB, Mosquitto, simulateur, ingestion, API, front, Adminer) | ✅ |
| Simulateur d'usine (8 profils de machines) publiant sur MQTT | ✅ |
| Ingestion MQTT → base (une mesure à la fois) | ✅ (à optimiser : SOB-016, SOB-018) |
| Modèles `Workshop`, `Machine`, `Measurement` + migration + seed de 14 jours | ✅ |
| Énergie (kWh) par la méthode des trapèzes, état des machines (arrêt / à vide / production) | ✅ |
| `GET /api/machines`, `GET /api/energy/summary`, `GET /api/carbon/today` (factice) | ✅ |
| Pages Accueil, Tableau de bord, Machines, Électricité bas carbone | ✅ (partielles) |
| Énergie à vide, hors horaires, CO2, coût | 🚧 SOB-006, SOB-012, SOB-021, SOB-041 |
| Vraies données éco2mix et meilleur créneau | 🚧 SOB-020, SOB-022, SOB-023 |
| Alertes de gaspillage, notifications, rapport mensuel | 🚧 SOB-024 à SOB-027 |
| Passerelle C++ (Modbus TCP → MQTT), compteur simulé, capteur ESP32 avec mode simulé | ✅ (à compléter : SOB-056 à SOB-068) |
| Protocoles industriels : Modbus TCP dans le simulateur, OPC UA, tampon hors ligne | 🚧 SOB-015, SOB-035 à SOB-037 |
| TimescaleDB (hypertable, agrégats), data science (anomalies, prévisions) | 🚧 SOB-017, SOB-038, SOB-039 |
| Authentification et rôles | 🚧 SOB-030, SOB-031 |
| CI GitHub Actions, tests de bout en bout | 🚧 SOB-028, SOB-045 |

## 💬 Communication

L'équipe échange dans **[Discussions](https://github.com/beezzy-coach/Sobrio/discussions)** (annonces, questions techniques, entraide, idées, points hebdo, sondages). Commencez par le message de bienvenue épinglé et présentez-vous ! Les règles d'usage sont dans [Contribuer](Contribuer).

## 🤝 Contribuer

Lisez [Contribuer](Contribuer), choisissez un ticket 🟢 dans la colonne **À faire** du kanban et lancez-vous !

## 📄 Licence

MIT.
