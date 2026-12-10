# Backlog Sobrio

Chaque User Story correspond à une **issue GitHub** suivie sur le kanban du projet. Le niveau est donné par la pastille : 🟢 débutant · 🟡 intermédiaire · 🔴 avancé. Une story qui dépend d'une autre reste dans la colonne **Backlog** du kanban tant que la première n'est pas terminée.

> Ajoutez ici toute nouvelle story (même format), puis créez l'issue correspondante.

## 🟢 Débutant

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| SOB-001 | Créer une page 404 personnalisée | frontend | — |
| SOB-002 | Filtrer les machines par atelier et par état | frontend | — |
| SOB-003 | Choisir le jour affiché sur le tableau de bord | frontend | — |
| SOB-004 | API — Détail d'une machine | backend | — |
| SOB-009 | Rendre l'interface responsive (menu burger, tableaux) | ux/ui, frontend | — |
| SOB-010 | Histogramme : axe des valeurs et infobulles | ux/ui, frontend | — |
| SOB-011 | Rafraîchir le tableau de bord automatiquement | frontend | — |
| SOB-013 | Gérer les jours fériés français | backend | — |
| SOB-019 | Liste des machines en une seule requête SQL | backend, base de données | — |
| SOB-023 | Encart « Meilleur créneau » sur la page carbone | frontend, ux/ui | SOB-022 |
| SOB-029 | Tests de l'API énergie | tests & qualité, backend | — |
| SOB-033 | Gérer le parc de machines | frontend, backend | SOB-004 |
| SOB-040 | Exporter les mesures en CSV | backend, frontend | SOB-005 |
| SOB-043 | Indicateur de performance énergétique (IPE) | data, analyse fonctionnelle | — |
| SOB-046 | Accessibilité : audit RGAA des écrans | ux/ui, tests & qualité | — |
| SOB-047 | Maquettes de l'application technicien | ux/ui, analyse fonctionnelle | — |
| SOB-052 | Guide « Brancher un vrai compteur » | documentation, iot & industrie | — |
| SOB-053 | Glossaire et cahier des charges : relecture | documentation, analyse fonctionnelle | — |
| SOB-055 | Animer le kanban et la définition de « terminé » | gestion de projet | — |
| SOB-056 | Passerelle : journal avec niveaux et horodatage | embarqué, iot & industrie | — |
| SOB-061 | Passerelle : messages d'erreur clairs sur la table des registres | embarqué, tests & qualité | — |
| SOB-062 | Capteur : étalonner la pince ampèremétrique | embarqué, data | — |
| SOB-064 | Capteur simulé : publier sur MQTT | embarqué, iot & industrie | — |

## 🟡 Intermédiaire

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| SOB-005 | Page détail d'une machine avec sa courbe de puissance | frontend, data | SOB-004 |
| SOB-006 | Calculer l'énergie consommée à vide | backend, data | — |
| SOB-007 | Ignorer les trous de mesure dans le calcul d'énergie | backend, data | — |
| SOB-008 | Sous-échantillonner les courbes longues | backend, base de données | — |
| SOB-012 | Chiffrer la consommation hors horaires d'ouverture | backend, data | — |
| SOB-014 | Comparer deux journées | frontend, data | SOB-003 |
| SOB-016 | Valider les messages MQTT reçus | backend, iot & industrie | — |
| SOB-018 | Écrire les mesures par lots | backend, base de données | SOB-016 |
| SOB-020 | Brancher les vraies données éco2mix | api & intégration, backend | — |
| SOB-021 | Calculer les émissions de CO2 de la journée | backend, data | — |
| SOB-022 | Trouver le créneau le moins carboné | backend, data | — |
| SOB-025 | Liste des alertes et acquittement | frontend, backend | SOB-024 |
| SOB-026 | Notifier les alertes par e-mail | backend, api & intégration | SOB-024 |
| SOB-028 | Intégration continue GitHub Actions | devops, tests & qualité | — |
| SOB-030 | API — Connexion et rôles (bcrypt + JWT) | backend, cybersécurité | — |
| SOB-031 | Frontend — Connexion et routes protégées | frontend, cybersécurité | SOB-030 |
| SOB-032 | Paramétrer les horaires et le talon de chaque atelier | frontend, backend | SOB-030 |
| SOB-034 | Sécuriser le broker MQTT | cybersécurité, iot & industrie, devops | — |
| SOB-041 | Calculer le coût en euros (heures pleines / creuses) | backend, data | — |
| SOB-044 | Types TypeScript générés depuis l'OpenAPI | frontend, devops | SOB-028 |
| SOB-045 | Tests de bout en bout Playwright | tests & qualité, frontend | SOB-028 |
| SOB-049 | Score de sobriété par atelier | data, frontend | SOB-024 |
| SOB-050 | Images Docker de production | devops, cloud | SOB-028 |
| SOB-051 | Durcir la sécurité de l'API | cybersécurité, backend | SOB-030 |
| SOB-054 | Mesurer et suivre la puissance appelée maximale | backend, data | — |
| SOB-057 | Passerelle : reconnexion automatique Modbus et MQTT | embarqué, iot & industrie | SOB-056 |
| SOB-058 | Passerelle : lire les registres contigus en une seule requête | embarqué, iot & industrie | — |
| SOB-063 | Capteur : Wi-Fi, heure et publication MQTT sur l'ESP32 | embarqué, iot & industrie | — |
| SOB-066 | Capteur : lissage et envoi seulement en cas de changement | embarqué, data | — |
| SOB-068 | Intégration continue de la passerelle et du capteur | devops, embarqué, tests & qualité | — |

## 🔴 Avancé

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| SOB-015 | Exposer les machines simulées en Modbus TCP | iot & industrie, backend | — |
| SOB-017 | Passer les mesures en hypertable TimescaleDB | base de données, architecture | — |
| SOB-024 | Détecter automatiquement les gaspillages | backend, data | SOB-012 |
| SOB-027 | Rapport mensuel PDF | backend, data, ux/ui | SOB-041 |
| SOB-035 | Serveur OPC UA simulé | iot & industrie, backend | SOB-015 |
| SOB-036 | Connecteur OPC UA vers MQTT | iot & industrie, embarqué, architecture | SOB-035 |
| SOB-037 | Passerelle edge Raspberry Pi avec tampon hors ligne | iot & industrie, embarqué, devops | SOB-036 |
| SOB-038 | Détection d'anomalies sur les compresseurs | data, ia | SOB-024 |
| SOB-039 | Prévoir la consommation du lendemain | data, ia | SOB-017 |
| SOB-042 | Gérer plusieurs sites | backend, base de données, architecture | SOB-030 |
| SOB-048 | Application mobile technicien (PWA) | mobile, frontend | SOB-047 |
| SOB-059 | Passerelle : valeurs 32 bits et flottants IEEE 754 | embarqué, iot & industrie | SOB-058 |
| SOB-060 | Passerelle : compteurs en Modbus RTU (liaison série RS-485) | embarqué, iot & industrie | SOB-058 |
| SOB-065 | Capteur : mise à jour du firmware à distance (OTA) | embarqué, cybersécurité | SOB-063 |
| SOB-067 | Capteur : machines triphasées et cos φ mesuré | embarqué, data | SOB-066 |

## Détail des stories

### 🟢 SOB-001 — Créer une page 404 personnalisée

**Niveau :** 🟢 débutant

**User Story**
> En tant que **visiteur**, je veux voir une page claire quand je me trompe d'URL, afin de retrouver mon chemin.

**Critères d'acceptation**
- [ ] Étant donné une URL inexistante (ex. `/abc`), quand je l'ouvre, alors une page « Court-circuit ! ⚡ » s'affiche.
- [ ] La page propose un bouton vers `/tableau-de-bord` et un lien vers l'accueil.
- [ ] Le Header et le pied de page restent visibles ; la page est lisible à 360 px.

**Fichiers concernés :** `frontend/src/pages/NotFoundPage.tsx` (à créer), `frontend/src/App.tsx`
**💡 Indices :** route `path="*"` de React Router.


### 🟢 SOB-002 — Filtrer les machines par atelier et par état

**Niveau :** 🟢 débutant

**User Story**
> En tant que **responsable énergie**, je veux filtrer la liste des machines, afin de repérer vite celles qui tournent à vide.

**Critères d'acceptation**
- [ ] Deux listes déroulantes « Atelier » et « État » au-dessus du tableau.
- [ ] Le filtre s'applique sans recharger la page et se combine (atelier ET état).
- [ ] Un message « Aucune machine » s'affiche si le filtre ne renvoie rien.

**Fichiers concernés :** `frontend/src/pages/MachinesPage.tsx`
**💡 Indices :** filtrage côté front sur les données déjà chargées.


### 🟢 SOB-003 — Choisir le jour affiché sur le tableau de bord

**Niveau :** 🟢 débutant

**User Story**
> En tant que **responsable énergie**, je veux consulter le bilan d'un jour passé, afin de comparer avec aujourd'hui.

**Critères d'acceptation**
- [ ] Un champ date et deux boutons « ◀ jour précédent / jour suivant ▶ » au-dessus des tuiles.
- [ ] L'appel devient `GET /api/energy/summary?day=AAAA-MM-JJ`.
- [ ] Impossible de choisir une date future.

**Fichiers concernés :** `frontend/src/pages/DashboardPage.tsx`, `frontend/src/lib/api.ts`
**💡 Indices :** l'API accepte déjà le paramètre `day`.


### 🟢 SOB-004 — API — Détail d'une machine

**Niveau :** 🟢 débutant

**User Story**
> En tant que **développeur du front**, je veux obtenir une machine par son identifiant, afin d'afficher sa fiche.

**Critères d'acceptation**
- [ ] `GET /api/machines/{id}` renvoie la machine (schéma `MachineOut`).
- [ ] Identifiant inconnu → `404` avec un message en français.
- [ ] Un test API couvre les deux cas.

**Fichiers concernés :** `backend/app/routers/machines.py`, `backend/tests/`
**💡 Indices :** `db.get(Machine, machine_id)` ; inspirez-vous de `tests/test_health.py`.


### 🟡 SOB-005 — Page détail d'une machine avec sa courbe de puissance

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-004

**User Story**
> En tant que **technicien de maintenance**, je veux voir la courbe de puissance d'une machine sur 24 h ou 7 jours, afin de comprendre son fonctionnement.

**Critères d'acceptation**
- [ ] Route `/machines/:id`, accessible en cliquant sur une ligne du tableau des machines.
- [ ] Courbe SVG de `GET /api/machines/{id}/power?hours=24` ; bascule 24 h / 7 jours.
- [ ] Lignes horizontales pointillées pour la puissance nominale et la puissance à vide.
- [ ] Données factices si l'API ne répond pas, comme les autres pages.

**Fichiers concernés :** `frontend/src/pages/MachinePage.tsx` (à créer), `frontend/src/App.tsx`
**💡 Indices :** pas de bibliothèque de graphiques : un `<svg>` avec une `<polyline>` suffit.


### 🟡 SOB-006 — Calculer l'énergie consommée à vide

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable énergie**, je veux savoir combien de kWh chaque machine consomme sans produire, afin de chiffrer ce gaspillage.

**Critères d'acceptation**
- [ ] `services.energy.idle_energy_kwh` implémentée selon la règle R-02, avec doctests.
- [ ] Le test `test_idle_energy_only_counts_idle_intervals` n'est plus ignoré et passe.
- [ ] `/api/energy/summary` renvoie `idle_kwh` pour chaque machine ; la colonne « Dont à vide » s'affiche.

**Fichiers concernés :** `backend/app/services/energy.py`, `backend/app/routers/energy.py`, `backend/tests/test_energy.py`
**💡 Indices :** un intervalle [a, b] est « à vide » si l'état de `a` est `idle`.


### 🟡 SOB-007 — Ignorer les trous de mesure dans le calcul d'énergie

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable énergie**, je veux que les coupures de capteur ne faussent pas les bilans, afin de faire confiance aux chiffres.

**Critères d'acceptation**
- [ ] Constante `MAX_GAP = timedelta(minutes=15)` : un intervalle plus long n'est pas compté.
- [ ] Les trous sont comptés et renvoyés dans le bilan (`missing_minutes` par machine).
- [ ] Doctest avec un trou d'une heure.

**Fichiers concernés :** `backend/app/services/energy.py`, `backend/app/schemas.py`, `backend/app/routers/energy.py`
**💡 Indices :** documentez la règle dans le wiki (Cahier des charges).


### 🟡 SOB-008 — Sous-échantillonner les courbes longues

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **développeur du front**, je veux recevoir au plus 500 points quelle que soit la période, afin que les graphiques restent fluides.

**Critères d'acceptation**
- [ ] Au-delà de 24 h, l'API renvoie des moyennes par tranche (`date_bin` ou `time_bucket`).
- [ ] Chaque point contient aussi `max_kw` pour ne pas masquer les pics.
- [ ] Test sur 7 jours : 500 points maximum.

**Fichiers concernés :** `backend/app/routers/machines.py`
**💡 Indices :** `date_bin` existe dans PostgreSQL 14+ ; `time_bucket` est l'équivalent TimescaleDB.


### 🟢 SOB-009 — Rendre l'interface responsive (menu burger, tableaux)

**Niveau :** 🟢 débutant

**User Story**
> En tant que **technicien sur tablette**, je veux utiliser Sobrio sur une tablette ou un téléphone, afin de consulter l'atelier depuis le terrain.

**Critères d'acceptation**
- [ ] Sous 640 px, le menu devient un bouton burger accessible au clavier.
- [ ] Les tableaux passent en cartes empilées sous 640 px.
- [ ] Aucun défilement horizontal à 360 px.

**Fichiers concernés :** `frontend/src/components/Header.tsx`, `frontend/src/styles.css`
**💡 Indices :** `aria-expanded` sur le bouton burger.


### 🟢 SOB-010 — Histogramme : axe des valeurs et infobulles

**Niveau :** 🟢 débutant

**User Story**
> En tant que **responsable énergie**, je veux lire la valeur exacte d'une heure en survolant sa barre, afin d'analyser le profil de la journée.

**Critères d'acceptation**
- [ ] Axe vertical avec 3 graduations et l'unité.
- [ ] Infobulle au survol et au focus clavier : « 14 h : 132 kWh ».
- [ ] La barre de l'heure en cours est mise en évidence.

**Fichiers concernés :** `frontend/src/components/HourlyBars.tsx`, `frontend/src/styles.css`
**💡 Indices :** chaque barre peut devenir un `<button>` pour le focus clavier.


### 🟢 SOB-011 — Rafraîchir le tableau de bord automatiquement

**Niveau :** 🟢 débutant

**User Story**
> En tant que **chef d'atelier**, je veux laisser le tableau de bord ouvert sur un écran de l'atelier, afin de suivre l'activité en direct.

**Critères d'acceptation**
- [ ] Rechargement des données toutes les 30 s, sans clignotement.
- [ ] Mention « Mis à jour à HH:MM:SS ».
- [ ] Le rafraîchissement s'arrête quand l'onglet est masqué (`visibilitychange`).

**Fichiers concernés :** `frontend/src/pages/DashboardPage.tsx`
**💡 Indices :** nettoyez l'intervalle dans le `return` du `useEffect`.


### 🟡 SOB-012 — Chiffrer la consommation hors horaires d'ouverture

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable énergie**, je veux connaître l'énergie consommée la nuit et le week-end, afin de traquer les machines oubliées.

**Critères d'acceptation**
- [ ] `off_hours_kwh` calculé selon la règle R-03 (horaires de chaque atelier, fuseau Europe/Paris).
- [ ] Le talon incompressible par atelier (paramètre `base_load_kw`) n'est pas compté comme gaspillage.
- [ ] Tuile « Hors horaires d'ouverture » remplie ; tests unitaires sur un lundi et un dimanche.

**Fichiers concernés :** `backend/app/services/energy.py`, `backend/app/routers/energy.py`, `backend/app/models.py` + migration
**💡 Indices :** la fonction `is_open` existe déjà.


### 🟢 SOB-013 — Gérer les jours fériés français

**Niveau :** 🟢 débutant

**User Story**
> En tant que **responsable énergie**, je veux que les jours fériés soient traités comme des jours fermés, afin de ne pas fausser les alertes.

**Critères d'acceptation**
- [ ] Fonction `french_holidays(year)` sans dépendance externe (dont lundi de Pâques et Ascension).
- [ ] `is_open` renvoie False un jour férié.
- [ ] Doctests pour 2026 et 2027.

**Fichiers concernés :** `backend/app/services/energy.py`
**💡 Indices :** algorithme de calcul de la date de Pâques (méthode de Meeus).


### 🟡 SOB-014 — Comparer deux journées

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-003

**User Story**
> En tant que **responsable énergie**, je veux superposer le profil horaire de deux jours, afin de mesurer l'effet d'une action d'économie.

**Critères d'acceptation**
- [ ] Choix d'un jour de référence ; les deux histogrammes sont superposés (couleurs distinctes, légende).
- [ ] Écart total affiché en kWh et en %.

**Fichiers concernés :** `frontend/src/pages/ComparePage.tsx` (à créer)
**💡 Indices :** réutilisez `HourlyBars` en l'étendant à deux séries.


### 🔴 SOB-015 — Exposer les machines simulées en Modbus TCP

**Niveau :** 🔴 avancé

**User Story**
> En tant que **intégrateur industriel**, je veux lire les puissances par Modbus TCP comme sur un vrai compteur, afin de tester Sobrio avec des outils du terrain.

**Critères d'acceptation**
- [ ] Le simulateur démarre un serveur Modbus TCP (port 5020) : un registre holding par machine (puissance × 10).
- [ ] Table de correspondance registre ↔ machine documentée dans le wiki (Simulateur et protocoles).
- [ ] Un client de test (`python -m app.tools.modbus_read`) lit les registres.

**Fichiers concernés :** `backend/app/simulator.py`, `backend/app/tools/` (à créer)
**💡 Indices :** bibliothèque `pymodbus` ; port > 1024 pour éviter les droits root.


### 🟡 SOB-016 — Valider les messages MQTT reçus

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable énergie**, je veux que des messages erronés ne polluent pas les mesures, afin de garder des bilans justes.

**Critères d'acceptation**
- [ ] Message validé par un modèle Pydantic : puissance ≥ 0, date pas plus de 5 min dans le futur, JSON valide.
- [ ] Un message invalide est journalisé (niveau WARNING) puis ignoré, sans arrêter l'ingestion.
- [ ] Tests unitaires pour chaque cas d'erreur.

**Fichiers concernés :** `backend/app/ingest.py`, `backend/tests/`
**💡 Indices :** séparez bien la validation (testable) de la boucle MQTT.


### 🔴 SOB-017 — Passer les mesures en hypertable TimescaleDB

**Niveau :** 🔴 avancé

**User Story**
> En tant que **administrateur**, je veux que la base tienne des années de mesures, afin de garder un historique sans ralentir l'application.

**Critères d'acceptation**
- [ ] Migration Alembic : `create_hypertable('measurements', 'ts')` (clé primaire adaptée).
- [ ] Agrégat continu `measurements_hourly` (moyenne, max, énergie) rafraîchi automatiquement.
- [ ] Politique de compression au-delà de 30 jours ; mesure avant/après documentée dans le wiki.

**Fichiers concernés :** `backend/alembic/versions/`, `backend/app/models.py`
**💡 Indices :** la clé primaire d'une hypertable doit inclure la colonne de temps.


### 🟡 SOB-018 — Écrire les mesures par lots

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-016

**User Story**
> En tant que **administrateur**, je veux que l'ingestion supporte des centaines de capteurs, afin de passer à l'échelle d'une usine.

**Critères d'acceptation**
- [ ] Les mesures sont mises en tampon et écrites toutes les 100 mesures ou toutes les 5 s.
- [ ] Arrêt propre (Ctrl+C) : le tampon est vidé avant de quitter.
- [ ] Temps d'insertion mesuré et noté dans la PR.

**Fichiers concernés :** `backend/app/ingest.py`
**💡 Indices :** `session.execute(Measurement.__table__.insert(), rows)`.


### 🟢 SOB-019 — Liste des machines en une seule requête SQL

**Niveau :** 🟢 débutant

**User Story**
> En tant que **administrateur**, je veux que la liste des machines reste rapide, afin d'afficher l'atelier sans attendre.

**Critères d'acceptation**
- [ ] Une seule requête (`DISTINCT ON (machine_id)` ou jointure latérale) au lieu d'une par machine.
- [ ] Même réponse qu'avant (test de non-régression).

**Fichiers concernés :** `backend/app/routers/machines.py`
**💡 Indices :** `select(...).distinct(Measurement.machine_id)` avec SQLAlchemy.


### 🟡 SOB-020 — Brancher les vraies données éco2mix

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable énergie**, je veux voir l'intensité carbone réelle de l'électricité française, afin de décider sur des données fiables.

**Critères d'acceptation**
- [ ] Avec `USE_MOCK_ECO2MIX=false`, `/api/carbon/today` interroge l'API open data ODRÉ (jeu `eco2mix-national-tr`).
- [ ] Mise en cache 15 minutes ; en cas d'erreur, repli sur la dernière valeur connue.
- [ ] Source et licence affichées dans le pied de page ; test avec une réponse enregistrée (pas d'appel réseau en test).

**Fichiers concernés :** `backend/app/routers/carbon.py`, `backend/app/services/carbon.py`
**💡 Indices :** `parse_eco2mix` existe déjà ; lisez les conditions de réutilisation du jeu de données.


### 🟡 SOB-021 — Calculer les émissions de CO2 de la journée

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable RSE**, je veux connaître les kg de CO2 liés à l'électricité consommée, afin de suivre l'empreinte de l'atelier.

**Critères d'acceptation**
- [ ] Pour chaque quart d'heure : énergie × intensité carbone du même quart d'heure.
- [ ] `co2_kg` renseigné dans le bilan ; tuile « CO2 émis » remplie.
- [ ] Tests avec une intensité constante.

**Fichiers concernés :** `backend/app/routers/energy.py`, `backend/app/services/carbon.py`


### 🟡 SOB-022 — Trouver le créneau le moins carboné

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **chef d'atelier**, je veux connaître le meilleur créneau de N heures pour lancer un four, afin de réduire les émissions sans effort.

**Critères d'acceptation**
- [ ] `best_window` implémentée (fenêtre glissante) avec doctests.
- [ ] `GET /api/carbon/best-window?hours=2` renvoie `{ start, end, avg_g_co2_per_kwh }`.
- [ ] `hours` hors de [0,25 ; 12] → `422`.

**Fichiers concernés :** `backend/app/services/carbon.py`, `backend/app/routers/carbon.py`


### 🟢 SOB-023 — Encart « Meilleur créneau » sur la page carbone

**Niveau :** 🟢 débutant · **Dépend de :** SOB-022

**User Story**
> En tant que **chef d'atelier**, je veux voir d'un coup d'œil quand lancer mes tâches énergivores, afin de planifier ma journée.

**Critères d'acceptation**
- [ ] Encart avec un choix de durée (1, 2, 4 h) et le créneau proposé en heure locale.
- [ ] Les barres du créneau sont surlignées dans l'histogramme.

**Fichiers concernés :** `frontend/src/pages/CarbonPage.tsx`


### 🔴 SOB-024 — Détecter automatiquement les gaspillages

**Niveau :** 🔴 avancé · **Dépend de :** SOB-012

**User Story**
> En tant que **responsable énergie**, je veux recevoir des alertes quand une machine consomme anormalement, afin d'agir le jour même.

**Critères d'acceptation**
- [ ] Table `alerts` (machine, type, début, fin, kWh perdus, statut) + migration.
- [ ] Trois règles : machine à vide plus de 30 min ; consommation hors horaires ; compresseur la nuit au-delà de 15 % du nominal.
- [ ] Tâche planifiée toutes les 15 min (APScheduler ou boucle dédiée), sans doublon d'alerte.
- [ ] Tests unitaires de chaque règle sur des séries construites à la main.

**Fichiers concernés :** `backend/app/services/alerts.py` (à créer), `backend/app/models.py`
**💡 Indices :** documentez chaque règle et son seuil dans le Cahier des charges.


### 🟡 SOB-025 — Liste des alertes et acquittement

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-024

**User Story**
> En tant que **technicien de maintenance**, je veux voir les alertes en cours et les acquitter, afin de garder une trace des actions menées.

**Critères d'acceptation**
- [ ] Page `/alertes` : alertes ouvertes en premier, avec machine, durée et kWh perdus.
- [ ] Bouton « Acquitter » avec un commentaire obligatoire (`PATCH /api/alerts/{id}`).
- [ ] Pastille du nombre d'alertes ouvertes dans le Header.

**Fichiers concernés :** `frontend/src/pages/AlertsPage.tsx` (à créer), `backend/app/routers/alerts.py` (à créer)


### 🟡 SOB-026 — Notifier les alertes par e-mail

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-024

**User Story**
> En tant que **responsable énergie**, je veux recevoir un e-mail récapitulatif des alertes, afin de ne rien manquer sans ouvrir l'application.

**Critères d'acceptation**
- [ ] Service SMTP de développement dans docker-compose (MailHog ou Mailpit).
- [ ] Un e-mail par alerte critique, et un récapitulatif quotidien à 7 h.
- [ ] Gabarit HTML sobre, lisible sur mobile.

**Fichiers concernés :** `backend/app/services/notifications.py` (à créer), `docker-compose.yml`


### 🔴 SOB-027 — Rapport mensuel PDF

**Niveau :** 🔴 avancé · **Dépend de :** SOB-041

**User Story**
> En tant que **dirigeant de PME**, je veux recevoir un rapport mensuel de deux pages, afin de suivre les progrès sans entrer dans le détail.

**Critères d'acceptation**
- [ ] `GET /api/reports/monthly?month=2026-12` renvoie un PDF.
- [ ] Contenu : consommation, coût, CO2, top 5 des gaspillages, évolution par rapport au mois précédent.
- [ ] Maquette validée en Discussions avant développement.

**Fichiers concernés :** `backend/app/services/reports.py` (à créer)
**💡 Indices :** WeasyPrint (HTML → PDF) évite de dessiner le PDF à la main.


### 🟡 SOB-028 — Intégration continue GitHub Actions

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **équipe**, je veux que chaque PR soit vérifiée automatiquement, afin de ne jamais casser `main`.

**Critères d'acceptation**
- [ ] Workflow sur chaque PR : `ruff`, `mypy`, `pytest` (backend) et `npm run build` (frontend).
- [ ] Base TimescaleDB en service de job pour les tests qui en ont besoin.
- [ ] Badge de statut dans le README.

**Fichiers concernés :** `.github/workflows/ci.yml` (à créer)
**💡 Indices :** le workflow `pages.yml` existant est un bon point de départ.


### 🟢 SOB-029 — Tests de l'API énergie

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux que le bilan énergétique soit couvert par des tests, afin de modifier les calculs sans crainte.

**Critères d'acceptation**
- [ ] Tests de `/api/energy/summary` avec une base de test et des mesures construites à la main.
- [ ] Cas couverts : journée vide, une machine, plusieurs machines, paramètre `day` invalide.

**Fichiers concernés :** `backend/tests/test_energy_api.py` (à créer)


### 🟡 SOB-030 — API — Connexion et rôles (bcrypt + JWT)

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable énergie**, je veux que seules les personnes de l'entreprise accèdent aux données, afin de protéger les informations de production.

**Critères d'acceptation**
- [ ] `POST /api/auth/login` et `GET /api/auth/me` ; mot de passe haché (bcrypt).
- [ ] Rôles « responsable » et « technicien » ; dépendance `require_role`.
- [ ] Toutes les routes `/api/*` (sauf login) exigent un jeton valide ; tests 401 et 403.

**Fichiers concernés :** `backend/app/routers/auth.py`, `backend/app/core/auth.py`, `backend/app/models.py` + migration


### 🟡 SOB-031 — Frontend — Connexion et routes protégées

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-030

**User Story**
> En tant que **utilisateur**, je veux me connecter et rester connecté, afin d'utiliser l'application au quotidien.

**Critères d'acceptation**
- [ ] Page `/connexion` ; jeton conservé en mémoire + `sessionStorage`.
- [ ] Header `Authorization` ajouté dans `lib/http.ts` ; redirection vers `/connexion` sur 401.
- [ ] Bouton « Se déconnecter ».

**Fichiers concernés :** `frontend/src/pages/LoginPage.tsx` (à créer), `frontend/src/lib/http.ts`


### 🟡 SOB-032 — Paramétrer les horaires et le talon de chaque atelier

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-030

**User Story**
> En tant que **responsable énergie**, je veux régler les horaires d'ouverture et le talon de consommation, afin que les alertes collent à mon usine.

**Critères d'acceptation**
- [ ] Page `/reglages` (rôle responsable) : horaires, samedi travaillé, talon en kW, par atelier.
- [ ] `PUT /api/workshops/{id}` avec validation (ouverture < fermeture).

**Fichiers concernés :** `frontend/src/pages/SettingsPage.tsx` (à créer), `backend/app/routers/workshops.py` (à créer)


### 🟢 SOB-033 — Gérer le parc de machines

**Niveau :** 🟢 débutant · **Dépend de :** SOB-004

**User Story**
> En tant que **responsable énergie**, je veux ajouter, modifier ou retirer une machine, afin que Sobrio suive l'évolution de l'atelier.

**Critères d'acceptation**
- [ ] CRUD `/api/machines` (création, modification, archivage plutôt que suppression).
- [ ] Formulaire avec validation : code unique, puissance à vide < puissance nominale.

**Fichiers concernés :** `backend/app/routers/machines.py`, `frontend/src/pages/MachinesPage.tsx`


### 🟡 SOB-034 — Sécuriser le broker MQTT

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **administrateur**, je veux que seuls les équipements autorisés publient des mesures, afin d'éviter des données falsifiées.

**Critères d'acceptation**
- [ ] Mosquitto avec utilisateurs/mots de passe (fichier généré au démarrage) et ACL par topic.
- [ ] Simulateur, ingestion et passerelle C++ lisent leurs identifiants dans `.env` (pour la passerelle : drapeaux nom d'utilisateur et mot de passe du paquet CONNECT).
- [ ] Procédure documentée dans le wiki.

**Fichiers concernés :** `mosquitto/`, `docker-compose.yml`, `.env.example`, `gateway/src/mqtt.cpp`


### 🔴 SOB-035 — Serveur OPC UA simulé

**Niveau :** 🔴 avancé · **Dépend de :** SOB-015

**User Story**
> En tant que **intégrateur industriel**, je veux parcourir les machines dans un client OPC UA, afin de valider Sobrio avec les standards de l'industrie 4.0.

**Critères d'acceptation**
- [ ] Serveur OPC UA (asyncua) : un nœud par machine avec `Power`, `State`, `NominalPower`.
- [ ] Connexion possible depuis UaExpert ; captures dans le wiki.

**Fichiers concernés :** `backend/app/opcua_server.py` (à créer), `docker-compose.yml`
**💡 Indices :** bibliothèque `asyncua`.


### 🔴 SOB-036 — Connecteur OPC UA vers MQTT

**Niveau :** 🔴 avancé · **Dépend de :** SOB-035

**User Story**
> En tant que **intégrateur industriel**, je veux remonter dans Sobrio les mesures d'un automate OPC UA, afin de brancher une vraie machine.

**Critères d'acceptation**
- [ ] Lecture OPC UA ajoutée à la passerelle C++ : point de terminaison, nœuds à lire et période configurables.
- [ ] Publie dans le même format MQTT que le simulateur ; reconnexion automatique.

**Fichiers concernés :** `gateway/` (nouveau fichier `opcua.cpp`), `gateway/CMakeLists.txt`
**💡 Indices :** bibliothèque C `open62541`, intégrée avec `FetchContent` de CMake.


### 🔴 SOB-037 — Passerelle edge Raspberry Pi avec tampon hors ligne

**Niveau :** 🔴 avancé · **Dépend de :** SOB-036

**User Story**
> En tant que **intégrateur industriel**, je veux que les mesures ne soient pas perdues quand le réseau de l'usine coupe, afin d'avoir des bilans complets.

**Critères d'acceptation**
- [ ] Image Docker arm64 de la passerelle C++ ; stockage local sur disque quand le broker est injoignable.
- [ ] Renvoi des mesures en attente à la reconnexion, dans l'ordre.
- [ ] Guide d'installation pas à pas dans le wiki.

**Fichiers concernés :** `gateway/src/main.cpp`, `gateway/Dockerfile`, `.github/workflows/`
**💡 Indices :** `docker buildx` pour construire l'image arm64.


### 🔴 SOB-038 — Détection d'anomalies sur les compresseurs

**Niveau :** 🔴 avancé · **Dépend de :** SOB-024

**User Story**
> En tant que **technicien de maintenance**, je veux être prévenu d'une dérive de consommation d'un compresseur, afin de chercher une fuite d'air avant qu'elle coûte cher.

**Critères d'acceptation**
- [ ] Modèle de référence par machine (consommation attendue selon l'heure et le jour), entraîné sur 14 jours.
- [ ] Alerte quand l'écart dépasse 3 écarts-types pendant 1 h ; faux positifs mesurés sur les données de démo.
- [ ] Notebook d'exploration dans `notebooks/` et explication de la méthode dans le wiki.

**Fichiers concernés :** `backend/app/services/anomalies.py` (à créer), `notebooks/`
**💡 Indices :** commencez simple : moyenne et écart-type par créneau horaire.


### 🔴 SOB-039 — Prévoir la consommation du lendemain

**Niveau :** 🔴 avancé · **Dépend de :** SOB-017

**User Story**
> En tant que **dirigeant de PME**, je veux connaître la consommation prévue demain, afin d'anticiper le coût et la puissance souscrite.

**Critères d'acceptation**
- [ ] Prévision horaire J+1 par atelier, avec intervalle de confiance.
- [ ] Erreur moyenne (MAPE) calculée sur les 7 derniers jours et affichée.
- [ ] Comparaison de deux méthodes documentée.

**Fichiers concernés :** `backend/app/services/forecast.py` (à créer)


### 🟢 SOB-040 — Exporter les mesures en CSV

**Niveau :** 🟢 débutant · **Dépend de :** SOB-005

**User Story**
> En tant que **responsable énergie**, je veux télécharger les mesures d'une période, afin de les analyser dans un tableur.

**Critères d'acceptation**
- [ ] `GET /api/machines/{id}/power.csv?from=&to=` (séparateur `;`, décimales à la française).
- [ ] Bouton « Exporter » sur la fiche machine.

**Fichiers concernés :** `backend/app/routers/machines.py`
**💡 Indices :** `StreamingResponse` pour les gros volumes.


### 🟡 SOB-041 — Calculer le coût en euros (heures pleines / creuses)

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **dirigeant de PME**, je veux voir le coût de l'énergie par machine, afin de prioriser les actions qui rapportent le plus.

**Critères d'acceptation**
- [ ] Grille tarifaire paramétrable (prix HP/HC, plages horaires).
- [ ] Coût du jour et par machine dans le bilan ; tuile « Coût du jour ».

**Fichiers concernés :** `backend/app/services/tariffs.py` (à créer), `backend/app/routers/energy.py`


### 🔴 SOB-042 — Gérer plusieurs sites

**Niveau :** 🔴 avancé · **Dépend de :** SOB-030

**User Story**
> En tant que **groupe industriel**, je veux suivre plusieurs usines dans la même instance, afin de comparer les sites.

**Critères d'acceptation**
- [ ] Entité `Site` au-dessus des ateliers ; migration des données existantes.
- [ ] Un utilisateur n'accède qu'aux sites qui lui sont attribués (tests d'accès).
- [ ] Sélecteur de site dans le Header.

**Fichiers concernés :** `backend/app/models.py`, migrations, `frontend/`


### 🟢 SOB-043 — Indicateur de performance énergétique (IPE)

**Niveau :** 🟢 débutant

**User Story**
> En tant que **responsable énergie**, je veux suivre les kWh par pièce produite, afin de mesurer l'efficacité indépendamment du volume de production.

**Critères d'acceptation**
- [ ] Saisie de la production journalière par atelier (nombre de pièces).
- [ ] IPE = kWh / pièce, affiché par jour et sur 30 jours.
- [ ] Définition et limites de l'indicateur dans le wiki (ISO 50001).

**Fichiers concernés :** `backend/`, `frontend/`


### 🟡 SOB-044 — Types TypeScript générés depuis l'OpenAPI

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-028

**User Story**
> En tant que **développeur**, je veux que les types du front suivent automatiquement l'API, afin d'éviter les décalages.

**Critères d'acceptation**
- [ ] Script `npm run gen:api` (openapi-typescript) depuis `http://localhost:8000/openapi.json`.
- [ ] `src/types/api.ts` remplacé par le fichier généré ; la CI vérifie qu'il est à jour.

**Fichiers concernés :** `frontend/package.json`, `frontend/src/types/`


### 🟡 SOB-045 — Tests de bout en bout Playwright

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-028

**User Story**
> En tant que **équipe**, je veux que les parcours principaux soient testés dans un vrai navigateur, afin de détecter les régressions visibles.

**Critères d'acceptation**
- [ ] Trois scénarios : tableau de bord, liste des machines filtrée, page carbone.
- [ ] Exécution en mode démo (sans API) dans la CI.

**Fichiers concernés :** `frontend/e2e/` (à créer)


### 🟢 SOB-046 — Accessibilité : audit RGAA des écrans

**Niveau :** 🟢 débutant

**User Story**
> En tant que **personne malvoyante**, je veux naviguer dans Sobrio au clavier et au lecteur d'écran, afin d'utiliser l'outil comme tout le monde.

**Critères d'acceptation**
- [ ] Audit des 4 écrans (contrastes, titres, libellés, focus), résultats dans le wiki.
- [ ] Corrections des non-conformités bloquantes ; badges d'état lisibles sans la couleur.

**Fichiers concernés :** `frontend/src/`
**💡 Indices :** extensions axe DevTools ou WAVE.


### 🟢 SOB-047 — Maquettes de l'application technicien

**Niveau :** 🟢 débutant

**User Story**
> En tant que **technicien de maintenance**, je veux disposer d'écrans pensés pour le terrain, afin de traiter les alertes depuis l'atelier.

**Critères d'acceptation**
- [ ] Trois entretiens ou personas documentés dans le wiki.
- [ ] Maquettes (Figma ou Penpot) : alertes, fiche machine, acquittement.
- [ ] Maquettes présentées en Discussions pour retours.

**Fichiers concernés :** wiki, page Maquettes


### 🔴 SOB-048 — Application mobile technicien (PWA)

**Niveau :** 🔴 avancé · **Dépend de :** SOB-047

**User Story**
> En tant que **technicien de maintenance**, je veux installer Sobrio sur mon téléphone et recevoir les alertes, afin de réagir sans être devant un PC.

**Critères d'acceptation**
- [ ] Manifeste et service worker : installation sur l'écran d'accueil, mode hors ligne des dernières données.
- [ ] Notifications push des alertes critiques (Web Push).

**Fichiers concernés :** `frontend/`


### 🟡 SOB-049 — Score de sobriété par atelier

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-024

**User Story**
> En tant que **dirigeant de PME**, je veux un score simple par atelier, afin d'animer une démarche d'économie d'énergie avec les équipes.

**Critères d'acceptation**
- [ ] Score sur 100 : part d'énergie utile, gaspillage hors horaires, alertes ouvertes (pondérations documentées).
- [ ] Classement des ateliers et évolution sur 4 semaines.

**Fichiers concernés :** `backend/app/services/score.py` (à créer), `frontend/`


### 🟡 SOB-050 — Images Docker de production

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-028

**User Story**
> En tant que **administrateur**, je veux déployer Sobrio sur un serveur, afin de l'utiliser en conditions réelles.

**Critères d'acceptation**
- [ ] Dockerfiles multi-étapes (front servi par nginx, API sans outils de dev).
- [ ] `docker-compose.prod.yml` et publication des images sur GitHub Container Registry à chaque tag.

**Fichiers concernés :** `backend/Dockerfile`, `frontend/Dockerfile`, `.github/workflows/`


### 🟡 SOB-051 — Durcir la sécurité de l'API

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-030

**User Story**
> En tant que **administrateur**, je veux que l'API résiste aux attaques courantes, afin de pouvoir l'exposer sur internet.

**Critères d'acceptation**
- [ ] Limitation de débit sur `/api/auth/login`, en-têtes de sécurité, CORS strict.
- [ ] Analyse des dépendances (Dependabot ou `pip-audit`) dans la CI.
- [ ] Checklist OWASP API Top 10 dans le wiki.

**Fichiers concernés :** `backend/app/main.py`, `.github/`


### 🟢 SOB-052 — Guide « Brancher un vrai compteur »

**Niveau :** 🟢 débutant

**User Story**
> En tant que **intégrateur industriel**, je veux un guide pas à pas pour raccorder un compteur électrique, afin de passer de la démo à l'usine.

**Critères d'acceptation**
- [ ] Page wiki : choix du compteur (Modbus RTU/TCP), câblage, configuration de la passerelle C++ (`registres.conf`) et du topic MQTT ; alternative avec le capteur ESP32 à pince.
- [ ] Schéma d'architecture et liste de matériel indicative.

**Fichiers concernés :** wiki


### 🟢 SOB-053 — Glossaire et cahier des charges : relecture

**Niveau :** 🟢 débutant

**User Story**
> En tant que **nouvel arrivant**, je veux comprendre le vocabulaire de l'énergie (kW, kWh, talon, puissance souscrite), afin de prendre des tickets métier.

**Critères d'acceptation**
- [ ] Glossaire complété dans le Cahier des charges (au moins 20 termes).
- [ ] Chaque règle R-0x a un exemple chiffré.

**Fichiers concernés :** wiki, page Cahier des charges


### 🟡 SOB-054 — Mesurer et suivre la puissance appelée maximale

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **dirigeant de PME**, je veux connaître le pic de puissance du site, afin d'ajuster la puissance souscrite et éviter les dépassements.

**Critères d'acceptation**
- [ ] Pic sur 10 minutes glissantes par jour et par mois.
- [ ] Alerte quand le pic approche 90 % de la puissance souscrite (paramètre).

**Fichiers concernés :** `backend/app/services/energy.py`, `backend/app/routers/energy.py`


### 🟢 SOB-055 — Animer le kanban et la définition de « terminé »

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux des règles de fonctionnement claires, afin de travailler ensemble sans friction.

**Critères d'acceptation**
- [ ] Définition de « prêt » et de « terminé » rédigées dans le wiki.
- [ ] Revue du backlog : priorités, dépendances et colonne Backlog à jour.
- [ ] Premier point hebdo publié dans Discussions.

**Fichiers concernés :** wiki, kanban

### 🟢 SOB-056 — Passerelle : journal avec niveaux et horodatage

**Niveau :** 🟢 débutant

**User Story**
> En tant que **intégrateur industriel**, je veux lire un journal clair de la passerelle, afin de diagnostiquer une panne sur site.

**Critères d'acceptation**
- [ ] Petit module de journalisation : niveaux INFO, WARN, ERROR, horodatage ISO 8601, nom du composant.
- [ ] Niveau minimal réglable par la variable `LOG_LEVEL`.
- [ ] Tous les `std::cout` / `std::cerr` de `main.cpp` passent par ce module.

**Fichiers concernés :** `gateway/src/main.cpp`, `gateway/include/sobrio/log.hpp` (à créer)
**💡 Indices :** pas de bibliothèque : une fonction `log(Level, const std::string&)` suffit.

### 🟡 SOB-057 — Passerelle : reconnexion automatique Modbus et MQTT

**Niveau :** 🟡 intermédiaire · **Dépend de :** SOB-056

**User Story**
> En tant que **responsable énergie**, je veux que la passerelle reparte seule après une coupure du réseau ou du compteur, afin de ne pas perdre des heures de mesures.

**Critères d'acceptation**
- [ ] Une coupure Modbus ou MQTT n'arrête plus le programme : il se reconnecte avec une attente croissante (1 s, 2 s, 4 s… plafonnée à 60 s).
- [ ] Chaque tentative est journalisée ; un compteur de reconnexions est affiché.
- [ ] Test : arrêter puis relancer `compteur-simule` pendant que la passerelle tourne.

**Fichiers concernés :** `gateway/src/main.cpp`
**💡 Indices :** séparez la boucle de lecture de la gestion des connexions (une petite classe par connexion).

### 🟡 SOB-058 — Passerelle : lire les registres contigus en une seule requête

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **intégrateur industriel**, je veux que la passerelle interroge le compteur le moins souvent possible, afin de ne pas saturer une liaison lente.

**Critères d'acceptation**
- [ ] Les adresses contiguës de `registres.conf` sont regroupées en une requête (125 registres au plus).
- [ ] Test unitaire de la fonction de regroupement (adresses 0, 1, 2, 10 → deux requêtes).
- [ ] Le comportement publié sur MQTT ne change pas.

**Fichiers concernés :** `gateway/src/main.cpp`, `gateway/tests/tests.cpp`
**💡 Indices :** écrivez d'abord la fonction pure de regroupement, puis branchez-la.

### 🔴 SOB-059 — Passerelle : valeurs 32 bits et flottants IEEE 754

**Niveau :** 🔴 avancé · **Dépend de :** SOB-058

**User Story**
> En tant que **intégrateur industriel**, je veux lire les compteurs du commerce qui stockent la puissance en flottant sur deux registres, afin de brancher un vrai compteur.

**Critères d'acceptation**
- [ ] Nouvelle colonne `type` dans `registres.conf` : `u16` (par défaut), `u32`, `float32`.
- [ ] Ordre des mots configurable (`ABCD` ou `CDAB`), car il varie selon les fabricants.
- [ ] Le compteur simulé expose aussi ses puissances en `float32` à partir de l'adresse 100.
- [ ] Tests unitaires de conversion (valeurs connues, ordre des mots).

**Fichiers concernés :** `gateway/src/config.cpp`, `gateway/src/main.cpp`, `gateway/src/meter_sim.cpp`, `gateway/tests/tests.cpp`
**💡 Indices :** `std::memcpy` d'un `uint32_t` vers un `float` (pas de `reinterpret_cast`).

### 🔴 SOB-060 — Passerelle : compteurs en Modbus RTU (liaison série RS-485)

**Niveau :** 🔴 avancé · **Dépend de :** SOB-058

**User Story**
> En tant que **intégrateur industriel**, je veux lire les compteurs raccordés en RS-485, afin d'équiper les ateliers dont les compteurs n'ont pas de port Ethernet.

**Critères d'acceptation**
- [ ] Transport série (termios) : vitesse, parité et bits de stop configurables.
- [ ] Trames RTU avec CRC-16 Modbus ; tests unitaires du CRC sur des exemples de la spécification.
- [ ] Test de bout en bout avec deux ports série virtuels (`socat`) documenté dans le wiki.

**Fichiers concernés :** `gateway/src/` (nouveaux fichiers `serial.cpp`, `modbus_rtu.cpp`)
**💡 Indices :** la partie PDU (code fonction, adresse, nombre) est la même qu'en TCP : réutilisez-la.

### 🟢 SOB-061 — Passerelle : messages d'erreur clairs sur la table des registres

**Niveau :** 🟢 débutant

**User Story**
> En tant que **intégrateur industriel**, je veux comprendre immédiatement une erreur dans `registres.conf`, afin de configurer la passerelle sans lire le code.

**Critères d'acceptation**
- [ ] Le message indique la ligne, la colonne fautive et un exemple de ligne correcte.
- [ ] Adresse en double ou facteur négatif refusés.
- [ ] Tests unitaires pour chaque cas.

**Fichiers concernés :** `gateway/src/config.cpp`, `gateway/tests/tests.cpp`

### 🟢 SOB-062 — Capteur : étalonner la pince ampèremétrique

**Niveau :** 🟢 débutant

**User Story**
> En tant que **technicien de maintenance**, je veux étalonner un capteur avec une mesure de référence, afin d'obtenir des puissances justes.

**Critères d'acceptation**
- [ ] Fonction de calcul du coefficient ampères par pas d'ADC à partir d'un courant de référence mesuré à la pince multimètre.
- [ ] Coefficient enregistré dans la mémoire non volatile (NVS) sur l'ESP32 ; valeur par défaut sinon.
- [ ] Tests sur PC de la fonction de calcul.

**Fichiers concernés :** `firmware/components/sobrio_capteur/`, `firmware/main/main.c`
**💡 Indices :** composant `nvs_flash` d'ESP-IDF.

### 🟡 SOB-063 — Capteur : Wi-Fi, heure et publication MQTT sur l'ESP32

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable énergie**, je veux que le capteur envoie ses mesures directement à Sobrio, afin de suivre une machine sans câblage supplémentaire.

**Critères d'acceptation**
- [ ] Connexion Wi-Fi (identifiants dans `menuconfig`, jamais dans le code) et reconnexion automatique.
- [ ] Heure réelle par SNTP avant le premier envoi.
- [ ] Publication MQTT (composant `esp-mqtt`) au format Sobrio, sur `sobrio/<atelier>/<machine>/power`.
- [ ] Atelier et machine configurables dans `menuconfig`.

**Fichiers concernés :** `firmware/main/main.c`, `firmware/main/Kconfig.projbuild` (à créer)
**💡 Indices :** exemples `wifi/getting_started/station` et `protocols/mqtt/tcp` d'ESP-IDF.

### 🟢 SOB-064 — Capteur simulé : publier sur MQTT

**Niveau :** 🟢 débutant

**User Story**
> En tant que **développeur**, je veux que le capteur simulé alimente Sobrio comme un vrai capteur, afin de tester toute la chaîne sans carte.

**Critères d'acceptation**
- [ ] Option `--mqtt hôte:port` : le message est publié au lieu d'être seulement affiché.
- [ ] Service `capteur` ajouté au profil `passerelle` du docker compose, pour la machine TOUR-01.

**Fichiers concernés :** `firmware/host/simulation.c`, `docker-compose.yml`
**💡 Indices :** le format des paquets CONNECT et PUBLISH est déjà codé (en C++) dans `gateway/src/mqtt.cpp`.

### 🔴 SOB-065 — Capteur : mise à jour du firmware à distance (OTA)

**Niveau :** 🔴 avancé · **Dépend de :** SOB-063

**User Story**
> En tant que **technicien de maintenance**, je veux mettre à jour les capteurs sans aller les débrancher, afin de maintenir un parc de capteurs à moindre coût.

**Critères d'acceptation**
- [ ] Table de partitions avec deux emplacements OTA ; téléchargement HTTPS d'une nouvelle image.
- [ ] Image signée ; retour automatique à l'ancienne version si la nouvelle ne démarre pas.
- [ ] Procédure documentée dans le wiki.

**Fichiers concernés :** `firmware/main/`, `firmware/partitions.csv` (à créer)
**💡 Indices :** composant `esp_https_ota` et « Secure Boot » d'ESP-IDF.

### 🟡 SOB-066 — Capteur : lissage et envoi seulement en cas de changement

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **responsable énergie**, je veux des mesures stables et pas de messages inutiles, afin d'alléger le réseau et la base.

**Critères d'acceptation**
- [ ] Moyenne glissante sur plusieurs fenêtres de mesure (taille paramétrable).
- [ ] Envoi seulement si la puissance change de plus d'une « bande morte » (ex. 2 %) ou toutes les 60 s au moins.
- [ ] Tests sur PC avec des séries de valeurs construites.

**Fichiers concernés :** `firmware/components/sobrio_capteur/`

### 🔴 SOB-067 — Capteur : machines triphasées et cos φ mesuré

**Niveau :** 🔴 avancé · **Dépend de :** SOB-066

**User Story**
> En tant que **responsable énergie**, je veux mesurer correctement les grosses machines alimentées en triphasé, afin d'avoir des bilans justes pour les fours et compresseurs.

**Critères d'acceptation**
- [ ] Trois pinces (une par phase), puissance totale = somme des trois.
- [ ] Mesure de la tension (transformateur) et calcul de la puissance active réelle à partir des échantillons, au lieu d'un cos φ supposé.
- [ ] Tests sur PC avec des signaux déphasés générés.

**Fichiers concernés :** `firmware/components/sobrio_capteur/`, `firmware/main/main.c`
**💡 Indices :** puissance active = moyenne de u(t) × i(t) sur un nombre entier de périodes.

### 🟡 SOB-068 — Intégration continue de la passerelle et du capteur

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **équipe**, je veux que le code C/C++ soit compilé et testé à chaque Pull Request, afin de ne jamais casser la passerelle ou le firmware.

**Critères d'acceptation**
- [ ] Workflow GitHub Actions : CMake + `ctest` pour `gateway/` et `firmware/host/`, avec `-Werror`.
- [ ] Compilation du firmware ESP32 dans l'image Docker officielle `espressif/idf`.
- [ ] Exécution des tests sous AddressSanitizer et UndefinedBehaviorSanitizer.

**Fichiers concernés :** `.github/workflows/` (à créer)
**💡 Indices :** l'action `espressif/esp-idf-ci-action` compile un projet ESP-IDF.
