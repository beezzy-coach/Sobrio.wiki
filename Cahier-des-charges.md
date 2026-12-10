# Cahier des charges fonctionnel — Sobrio

## 1. Contexte

L'électricité représente une part croissante des coûts des PME industrielles, et une partie importante est consommée **sans rien produire** : machines laissées sous tension la nuit, compresseurs d'air qui compensent des fuites, fours maintenus en température « au cas où », éclairage oublié. Ces gaspillages sont invisibles tant qu'on ne mesure qu'un compteur général.

Sobrio mesure la consommation **machine par machine**, la rend lisible et propose des actions concrètes. Il croise aussi la consommation avec l'**intensité carbone** de l'électricité française (données éco2mix de RTE) pour décaler les tâches énergivores aux heures les plus propres.

### Objectifs

- Rendre visible la consommation de chaque machine, en temps réel et sur l'historique.
- Chiffrer les gaspillages (kWh, €, kg CO2) et alerter le jour même.
- Aider à planifier les tâches énergivores aux heures bas carbone.
- Rester simple à installer dans une PME, sans dépendre d'un éditeur (open source, protocoles standards).

## 2. Personas

| Persona | Besoin principal |
|---|---|
| **Nadia, responsable énergie / HSE** | Suivre les consommations, chiffrer les gaspillages, piloter un plan d'actions |
| **Karim, technicien de maintenance** | Être alerté d'une dérive (fuite d'air, machine oubliée) et intervenir vite |
| **Sophie, chef d'atelier** | Savoir quand lancer les fours et les charges lourdes |
| **Marc, dirigeant de PME** | Un rapport mensuel simple : coût, CO2, progrès |
| **Léa, intégratrice industrielle** | Brancher de vrais compteurs et automates (Modbus, OPC UA) |

## 3. Périmètre

### Inclus dans le MVP

- Collecte des mesures de puissance par MQTT (simulateur fourni).
- Tableau de bord du jour : énergie totale, profil horaire, détail par machine.
- Liste des machines avec leur état en direct (arrêt / à vide / production).
- Intensité carbone du jour et meilleur créneau pour une tâche de N heures.
- Alertes de gaspillage et acquittement.

### Hors MVP (évolutions)

- Protocoles industriels (Modbus TCP, OPC UA), passerelle edge avec tampon hors ligne.
- Détection d'anomalies et prévision de consommation.
- Multi-sites, rapport mensuel PDF, application mobile technicien.

## 4. Règles métier

| Règle | Description |
|---|---|
| **R-01** | Unités : puissances en **kW**, énergies en **kWh**, dates stockées en **UTC** et affichées en heure de Paris. |
| **R-02** | État d'une machine : **à l'arrêt** sous 5 % de sa puissance nominale ; **à vide** jusqu'à 1,3 × sa puissance à vide ; **en production** au-delà. |
| **R-03** | Hors des horaires d'ouverture de l'atelier (week-ends et jours fériés compris), toute énergie au-dessus du **talon** de l'atelier est comptée comme gaspillage. |
| **R-04** | Énergie = intégrale de la puissance (méthode des trapèzes). Un trou de mesure de plus de 15 minutes n'est pas interpolé (SOB-007). |
| **R-05** | Émissions = énergie de chaque quart d'heure × intensité carbone du même quart d'heure (g CO2/kWh, éco2mix). |
| **R-06** | Une alerte n'est jamais dupliquée : tant qu'elle est ouverte, la même situation prolonge l'alerte existante. |

## 5. Données externes

- **éco2mix (RTE)**, publié en open data sur la plateforme ODRÉ : jeu `eco2mix-national-tr`, champ `taux_co2` (g CO2/kWh) au pas de 15 minutes. Mentionner la source dans l'interface. En développement, une courbe factice est utilisée (`USE_MOCK_ECO2MIX=true`).

## 6. Exigences non fonctionnelles

- Fonctionne entièrement en local avec `docker compose up` ; aucune donnée de production ne quitte l'entreprise.
- Supporte 200 machines à une mesure toutes les 5 s (objectif SOB-018).
- Accessible (RGAA) et utilisable sur tablette en atelier.
- Code et interface en français, noms de variables en anglais.

## 7. Glossaire

| Terme | Définition |
|---|---|
| **kW** | Puissance instantanée (débit d'énergie). |
| **kWh** | Énergie : 1 kW pendant 1 heure. |
| **Puissance nominale** | Puissance d'une machine en pleine production. |
| **Puissance à vide** | Puissance d'une machine allumée qui ne produit rien. |
| **Talon** | Consommation incompressible d'un atelier fermé (sécurité, serveurs, froid). |
| **Intensité carbone** | Émissions de CO2 par kWh produit sur le réseau à un instant donné. |
| **MQTT** | Protocole léger de messagerie « publication / abonnement », très utilisé en IoT. |
| **Modbus / OPC UA** | Protocoles industriels de lecture des compteurs et automates. |
| **IPE** | Indicateur de performance énergétique (ISO 50001), ex. kWh par pièce produite. |
