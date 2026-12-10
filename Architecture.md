# Architecture technique — Sobrio

## 1. Vue d'ensemble

```
┌────────────┐  MQTT   ┌───────────┐  MQTT   ┌───────────┐  SQL  ┌──────────────────┐
│ Simulateur │ ──────▶ │ Mosquitto │ ──────▶ │ Ingestion │ ────▶ │ PostgreSQL +     │
│ (ou vrais  │         │  :1883    │         │ app.ingest│       │ TimescaleDB      │
│ compteurs) │         └───────────┘         └───────────┘       └────────┬─────────┘
└────────────┘                                                            │ SQL
                                        ┌──────────────┐   HTTP/JSON  ┌───┴────────┐
                                        │ React (Vite) │ ◀──────────▶ │  FastAPI   │ ──▶ éco2mix (ODRÉ)
                                        │   :5173      │              │   :8000    │
                                        └──────────────┘              └────────────┘
```

En option (profil `passerelle` du docker compose), la passerelle C++ lit un compteur en Modbus TCP et publie sur le même broker ; un capteur ESP32 peut faire de même. Détails : [Passerelle et capteur (C/C++)](Passerelle-et-capteur).

### Points d'attention

- Le simulateur, l'ingestion et l'API partagent le même code Python (`backend/app`) mais tournent dans des conteneurs séparés.
- La logique de calcul est dans `app/services/` : fonctions pures, testées par doctests, sans base ni FastAPI.

## 2. Modèle de données

| Table | Colonnes principales |
|---|---|
| `users` | id, email, first_name (mot de passe et rôle : SOB-030) |
| `workshops` | id, code, name, opening_hour, closing_hour, works_on_saturday |
| `machines` | id, code (unique, utilisé dans le topic MQTT), name, kind, workshop_id, nominal_kw, idle_kw |
| `measurements` | id, machine_id, ts (UTC), power_kw — index (machine_id, ts) ; hypertable TimescaleDB : SOB-017 |

## 3. Arborescence

```
backend/app/
  core/        config, base de données, utilisateur courant
  routers/     machines, energy, carbon, auth, health
  services/    energy.py (kWh, états, horaires), carbon.py (éco2mix, meilleur créneau)
  simulator.py simulateur d'usine (MQTT)
  ingest.py    ingestion MQTT → base
  seed.py      données de démo
frontend/src/
  pages/       Accueil, Tableau de bord, Machines, Électricité bas carbone
  components/  Header, StatTile, StateBadge, HourlyBars, MockDataNotice
  lib/         http.ts (appels + repli factice), api.ts, mockData.ts
mosquitto/     configuration du broker
gateway/       passerelle Modbus TCP → MQTT et compteur simulé (C++17, CMake)
firmware/      capteur ESP32 (C, ESP-IDF) ; host/ = mode simulé et tests sur PC
```

## 4. API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/health` | État de l'API et de la base |
| GET | `/api/machines` | Machines avec dernière puissance et état |
| GET | `/api/machines/{id}` | Détail (SOB-004) |
| GET | `/api/machines/{id}/power?hours=24` | Courbe de puissance |
| GET | `/api/energy/summary?day=AAAA-MM-JJ` | Bilan d'une journée |
| GET | `/api/carbon/today` | Intensité carbone du jour |
| GET | `/api/carbon/best-window?hours=2` | Meilleur créneau (SOB-022) |
| POST | `/api/auth/login` | Connexion (SOB-030) |

## 5. Configuration

Toutes les variables sont dans `.env.example` : base, JWT, MQTT (`MQTT_HOST`, `MQTT_PORT`, `SIMULATOR_SPEED`), éco2mix (`USE_MOCK_ECO2MIX`).

## 6. Stratégie de tests

- **Doctests** dans `app/services/` : chaque règle métier a ses exemples.
- **Tests d'API** avec le TestClient FastAPI (`backend/tests/`).
- Un test lié à un ticket non fait est marqué `@pytest.mark.skip(reason="SOB-0XX")` : retirez-le en faisant le ticket.

## 7. Évolutions envisagées

Hypertable et agrégats continus (SOB-017), écriture par lots (SOB-018), Modbus TCP et OPC UA (SOB-015, SOB-035), passerelle edge (SOB-037), multi-sites (SOB-042).
