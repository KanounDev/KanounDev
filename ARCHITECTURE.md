# Architecture de « Recharger la Norvège »

Ce document explique le dépôt [amirabbes/recharger-norvege](https://github.com/amirabbes/recharger-norvege), sans supposer de connaissances techniques préalables.

## 1. Vue d'ensemble

**Recharger la Norvège** est un projet d'analyse spatiale sur les véhicules électriques en Norvège. Il a deux volets :

- choisir où installer de nouvelles bornes grâce à une carte ArcGIS Online ;
- aider un conducteur à trouver une borne disponible maintenant grâce à une application web.

Ce dépôt concerne surtout le deuxième volet : l'application conducteur. Les données et les analyses préparées dans le dépôt servent aussi aux collectivités et aux opérateurs.

```text
Utilisateur
    │
    ▼
Interface React ou HTML/JavaScript
    │ appels HTTP /api/...
    ▼
API FastAPI — backend/app.py
    ├── chargement des bornes — backend/stations.py
    ├── statut temps réel NOBIL — backend/realtime.py
    ├── règle du moteur de recommandation — backend/recommender.py
    ├── attente Erlang C — backend/queueing.py
    └── assistant en français — backend/assistant.py
                         │
                         ├── données locales — data/stations_nobil.csv
                         └── données routières — OSRM / OpenStreetMap
```

## 2. Stack technique

- **Python 3.11** : backend, préparation des données, simulations et analyses.
- **FastAPI** : création des routes HTTP de l'API.
- **Pydantic** : validation des paramètres reçus par l'API.
- **Uvicorn** : lancement du serveur Python.
- **WebSockets** : réception du statut NOBIL en temps réel.
- **React 19 + Vite** : interface principale développée dans `frontend-react/`.
- **Leaflet** : carte interactive OpenStreetMap.
- **OSRM** : calcul des temps et distances routiers.
- **pytest** : tests automatisés.
- **Playwright** : captures d'écran automatiques.
- **CSV / pandas** : échanges de données simples entre les scripts.

## 3. Organisation du dépôt

```text
recharger-norvege/
├── backend/             API FastAPI et logique métier
├── frontend-react/      interface principale React/Vite
├── frontend/            ancienne interface HTML/JavaScript
├── data/                bornes, grille ArcGIS et résultats produits
├── scripts/             préparation des données, temps réel et simulations
├── analysis/            analyses reproductibles, actuellement Erlang C
├── tests/               tests de l'API, du moteur et des données
├── docs/                captures utilisées dans le README et les présentations
├── README.md            présentation principale et commandes
├── req.md               contexte détaillé du projet et scénario de démonstration
├── ROADMAP.md           état d'avancement, priorités et travaux futurs
├── requirements.txt     dépendances nécessaires à l'application
└── requirements-dev.txt dépendances supplémentaires pour le développement
```

## 4. Racine du dépôt

### `.env.example`

Modèle des variables d'environnement. Il indique notamment où renseigner `NOBIL_API_KEY`. Le vrai fichier `.env` est ignoré par Git et ne doit jamais contenir dans le dépôt.

### `.gitignore`

Liste les fichiers que Git ne doit pas suivre, notamment les clés locales, les environnements Python et certaines données brutes ArcGIS.

### `README.md`

Point d'entrée documentaire du projet. Il explique les deux volets du projet, décrit les onglets de l'application, détaille le calcul de recommandation, fournit les commandes et présente l'API.

### `req.md`

Brief technique du projet, écrit pour accompagner son développement. Il donne le contexte, les règles imposées par l'encadrant, l'objectif conducteur et le scénario de démonstration.

### `ROADMAP.md`

Feuille de route complète du projet. Elle distingue les priorités P0 à P3 : démonstration, méthodes d'analyse spatiale, optimisation, robustesse technique et perspectives.

### `requirements.txt`

Dépendances de l'application : FastAPI, Uvicorn, Pydantic, requests, websockets, pandas, pytest et httpx.

### `requirements-dev.txt`

Étend `requirements.txt` avec Playwright, utilisé par les scripts de capture d'écran.

## 5. `backend/` : logique serveur

Ce dossier contient l'API, les données sur les bornes, le flux temps réel et les règles de recommandation.

### `backend/__init__.py`

Fichier presque vide qui indique à Python que `backend` est un paquet. Cela permet les imports comme `from .recommender import ...`.

### `backend/app.py`

Point d'entrée du serveur FastAPI. Ses responsabilités sont :

- charger les bornes depuis `data/stations_nobil.csv` ;
- démarrer le listener NOBIL au démarrage de l'application ;
- créer les modèles Pydantic des paramètres reçus ;
- exposer les routes `/api/status`, `/api/stations`, `/api/candidates`, `/api/recommend`, `/api/assistant`, `/api/simulate` et les routes de démonstration ;
- servir l'interface React depuis `frontend-react/dist/` ;
- servir l'ancienne interface depuis `/classic`.

La route `/api/candidates` réalise la première étape : elle renvoie les bornes compatibles dans une zone. `/api/recommend` réalise le classement final. `/api/simulate` compare la répartition des conducteurs avec ou sans seuil.

**Connexion avec les autres modules :**

- utilise `stations.py` pour charger les bornes et lire leur disponibilité ;
- utilise `realtime.py` pour actualiser les statuts en direct ;
- utilise `recommender.py` pour calculer la zone, le score et les réservations ;
- utilise `queueing.py` indirectement via `recommender.py` ;
- utilise `assistant.py` pour transformer une phrase en paramètres ;
- sert les interfaces présentes dans `frontend-react/` et `frontend/`.

### `backend/stations.py`

Charge les bornes depuis `data/stations_nobil.csv` et leur donne une structure Python appelée `Station`. Chaque station contient son identifiant NOBIL, son nom, sa commune, ses coordonnées, sa puissance maximale, ses types de prise et son nombre de points de charge.

Il contient aussi `StatusStore`, qui fusionne trois sources de disponibilité :

1. le statut imposé manuellement pour une démonstration ;
2. le dernier flux temps réel reçu ;
3. l'instantané contenu dans le CSV.

La fonction `haversine_km()` calcule une distance approximative à vol d'oiseau entre deux coordonnées.

**Connexion :** `realtime.py` écrit dans `StatusStore`; `recommender.py` lit ce statut pour calculer la disponibilité effective.

### `backend/realtime.py`

Contient `NobilListener`, le client WebSocket de NOBIL/Enova. Il lit `NOBIL_API_KEY`, obtient l'adresse du flux WebSocket, se connecte, lit les nouveaux statuts, puis met à jour `StatusStore`.

Il retranscrit les statuts Enova en catégories internes : libre, occupée, hors service ou inconnue. En cas de coupure, il essaie de se reconnecter toutes les 15 secondes.

Sans clé API, l'application reste utilisable grâce aux statuts enregistrés dans le CSV.

### `backend/recommender.py`

Cœur métier de l'application. Il applique les trois étapes décrites dans le README :

1. **zone de service** : rayon initial de 10 km, borné par l'autonomie restante et élargi en zone peu équipée ;
2. **temps de trajet** : temps OSRM transmis par le frontend, ou estimation à la vitesse moyenne sans OSRM ;
3. **score et seuil** : temps, disponibilité, puissance, attente, réservations virtuelles.

La formule principale est :

```text
score = poids_temps × score_temps
      + poids_disponibilité × disponibilité_effective
      + poids_puissance × puissance_normalisée
      − pénalité_erlang_si_necessaire
```

`Reservations` garde pendant 15 minutes les conducteurs déjà orientés vers une borne. Cette réservation virtuelle réduit temporairement le nombre de places disponibles vues par les prochaines recherches.

`explain()` transforme le résultat technique en une phrase compréhensible en français.

**Connexion :** il utilise `stations.py` pour les données géographiques et les statuts, `queueing.py` pour l'attente, et les classes `Request` et `Reservations` sont appelées par `app.py`.

### `backend/queueing.py`

Implémente le modèle de file d'attente **M/M/c** avec **Erlang C**. Une borne avec `c` points de charge est comparée à un système ayant `c` serveurs.

- `c` : nombre de points de charge ;
- `λ` : taux approximatif d'arrivées de véhicules ;
- `μ` : rythme moyen auquel une charge se termine ;
- `a` : charge du système, estimée à partir des points occupés ;
- P(attente) : probabilité qu'un conducteur doive attendre ;
- Wq : durée moyenne estimée dans la file.

Une charge rapide dure 30 minutes par défaut ; une charge lente, 120 minutes. Si P(attente) dépasse 50 %, la borne perd 10 points sur son score.

**Connexion :** appelé par `recommender.py`, puis les résultats sont affichés dans les cartes React.

### `backend/assistant.py`

Assistant basé sur des règles, pas sur un grand modèle d'intelligence artificielle. Il utilise des expressions régulières pour reconnaître :

- une autonomie exprimée en pourcentage ou en kilomètres ;
- CCS, CHAdeMO, Tesla ou Type 2 ;
- une puissance minimale en kW ;
- les mots « pressé », « urgent », « vite », « pas pressé ».

Une batterie de 15 % est transformée en environ 60 km, car l'autonomie complète par défaut est estimée à 400 km.

**Connexion :** `app.py` utilise `parse()` puis appelle le même moteur `recommend()` que l'interface conducteur.

## 6. `frontend-react/` : interface principale

Ce dossier contient l'application React compilée dans `dist/`. FastAPI sert cette interface sur `/`.

### `frontend-react/package.json`

Déclare les scripts Vite et les dépendances React, React DOM, Leaflet et le plugin React pour Vite.

### `frontend-react/vite.config.js`

Configure Vite. Pendant le développement, les appels commençant par `/api` sont redirigés vers le backend sur le port 8000. Pendant la compilation, les fichiers sont écrits dans `dist/`.

### `frontend-react/index.html`

Page HTML minimale contenant la div `root` dans laquelle React affiche l'application.

### `frontend-react/dist/`

Version compilée de React. Elle est versionnée afin que FastAPI puisse lancer l'application sans exiger Node.js sur l'ordinateur de l'utilisateur.

### `frontend-react/src/main.jsx`

Point d'entrée JavaScript. Il importe les styles Leaflet et CSS, puis monte `App.jsx` dans la page HTML.

### `frontend-react/src/App.jsx`

Composant principal qui contrôle l'état global : onglet actif, position, autonomie, prise, seuil, poids du score, résultat, statut temps réel et simulation.

Son déroulement pour « Trouver » est :

1. appeler `/api/candidates` ;
2. demander à OSRM les temps routiers ;
3. appeler `/api/recommend` ;
4. afficher le classement, la zone et l'itinéraire.

Il relie aussi les trois onglets : l'assistant peut ouvrir ses paramètres dans « Trouver », et « Trouver » peut déclencher une simulation.

### `frontend-react/src/api.js`

Centralise les appels réseau :

- `api()` appelle une route FastAPI ;
- `travelTimes()` appelle l'API de table OSRM afin d'obtenir les temps et distances vers plusieurs bornes en une seule requête ;
- `COLORS` et `LABELS` définissent les couleurs et textes des statuts ;
- `navUrl()` construit un lien Google Maps ;
- `waitText()` transforme l'attente Erlang en texte court.

### `frontend-react/src/mapController.js`

Encapsule Leaflet dans une seule instance de carte. Il gère les bornes, le cercle de service, l'utilisateur, l'itinéraire, les numéros de classement et les conducteurs de la simulation.

Il appelle directement OSRM pour tracer un itinéraire détaillé. En cas d'échec, il affiche une ligne directe en pointillés.

### `frontend-react/src/styles.css`

Styles de toute l'interface : panneau, onglets, thèmes jour/nuit, carte, boutons, cartes de recommandations et adaptation mobile.

### `frontend-react/src/components/`

Composants React secondaires :

- `panels.jsx` : panneaux des onglets Trouver, Assistant et Simulation ;
- `cards.jsx` : cartes de recommandations, explications et résultats ;
- `ui.jsx` : éléments d'interface réutilisables, notamment les notifications.

## 7. `frontend/` : interface historique

Cette interface HTML/CSS/JavaScript est conservée comme secours sur `/classic`.

- `index.html` : structure de la page alternative.
- `app.js` : appels à l'API, carte Leaflet, calcul des vues et interactions.
- `style.css` : mise en forme de l'ancien écran.
- `vendor/` : ressources JavaScript locales ou bibliothèques tierces embarquées.

Elle n'est plus l'interface principale : `backend/app.py` sert la compilation React sur `/` et `frontend/index.html` sur `/classic`.

## 8. `data/` : données

### `data/README.md`

Documente le fichier des bornes, ses colonnes, ses sources et ses licences.

### `data/stations_nobil.csv`

Données locales d'environ 5 433 bornes norvégiennes produites à partir de l'export NOBIL/Opencom. Elle contient les coordonnées, communes, opérateurs, nombres de points, puissance et types de prise.

Elle peut aussi contenir un instantané des statuts relevé le 20 novembre 2026. Le backend utilise cet instantané si aucun flux temps réel n'est disponible.

### `data/grid_features.csv`

Grille ArcGIS de 55 321 cellules d'environ 1 km. Chaque ligne représente une cellule avec sa population, son trafic, ses bornes, sa puissance, ses places libres et ses informations géographiques. Elle provient de `data/raw/` grâce à `scripts/prepare_grid.py`.

### `data/out/`

Résultats CSV générés ou destinés à être générés par les scripts d'analyse, par exemple les simulations Erlang C.

### `data/raw/`

Export brut ArcGIS prévu mais non versionné dans Git. Il peut contenir des fichiers GeoJSON volumineux issus de `EQ2_grid_features_v1`.

## 9. `scripts/` : opérations automatisées

### `scripts/merge_nobil.py`

Fusionne un export NOBIL avec un fichier de statuts. Il extrait les puissances et types de prise, ajoute les identifiants `NOR_...`, filtre les doublons et les coordonnées hors Norvège, puis écrit un CSV pour l'application ou ArcGIS.

### `scripts/nobil_realtime_listener.py`

Programme autonome qui écoute le flux NOBIL et produit périodiquement un CSV toutes les 60 secondes. Il peut aussi proposer une mise à jour vers ArcGIS lorsqu'elle est configurée.

### `scripts/prepare_grid.py`

Lit l'export GeoJSON ArcGIS, calcule le centroïde de chaque polygone, renomme les champs techniques et écrit `data/grid_features.csv`.

### `scripts/simulation_instantane.py`

Reproduit la simulation clé avec l'instantané NOBIL sans attendre de WebSocket. Il calcule les conducteurs placés devant une borne pleine à Oslo, Bergen et Trondheim, puis écrit `data/out/simulation_instantane.csv`.

### `scripts/captures.py`

Utilise Playwright pour ouvrir l'application dans Chrome ou Edge et refaire automatiquement les captures dans `docs/img/`.

## 10. `analysis/` : études reproductibles

### `analysis/attente_erlang.py`

Produit un tableau des temps d'attente estimés selon le nombre de points de charge et le taux d'occupation. Ce tableau justifie pourquoi une borne très occupée devient pénalisée dans la recommandation.

Il écrit son résultat dans `data/out/attente_erlang.csv`.

## 11. `tests/` : contrôle automatisé

- `test_api.py` vérifie que l'assistant utilise les mêmes étapes que l'onglet conducteur et qu'il prend les temps OSRM en compte.
- `test_prepare_grid.py` vérifie la préparation de la grille ArcGIS.
- `test_queueing.py` vérifie les fonctions Erlang C et les temps d'attente.
- `test_recommender.py` vérifie les rayons, zones rurales, zones blanches, seuils, réservations et traitement de l'assistant.
- `test_simulation_instantane.py` vérifie que le script de simulation produit les valeurs attendues.

## 12. `docs/` : documentation visuelle

`docs/img/` contient les captures utilisées dans le README et les présentations : carte de recommandation, assistant, simulation et résultats.

## 13. Flux complet de l'application

### Chargement initial

1. `uvicorn` charge `backend.app:app`.
2. `app.py` charge les bornes avec `stations.load_stations()`.
3. `StatusStore` reçoit les statuts disponibles dans le CSV.
4. `NobilListener` tente de démarrer le flux temps réel.
5. FastAPI sert React depuis `frontend-react/dist/`.

### Recherche d'une borne

1. `App.jsx` enregistre la position choisie ou détectée.
2. Le frontend appelle `/api/candidates` dans `app.py`.
3. `recommender.candidates_in_radius()` calcule le rayon et filtre les bornes compatibles.
4. `api.js` envoie les candidats à OSRM pour obtenir les temps routiers.
5. `app.py` appelle `/api/recommend` avec ces temps.
6. `recommender.recommend()` calcule la disponibilité, l'attente, les réservations et le score.
7. `explain()` produit l'explication présentée à l'utilisateur.
8. `mapController.js` affiche le classement, la zone, les bornes et l'itinéraire.

### Utilisation de l'assistant

1. `App.jsx` envoie la phrase à `/api/assistant/candidates`.
2. `assistant.parse()` extrait autonomie, prise, urgence et puissance.
3. Le backend calcule les candidats puis demande les temps OSRM à travers le frontend.
4. `/api/assistant` rappelle le moteur de recommandation avec les paramètres compris.
5. Le résultat est affiché avec une explication expliquant pourquoi la borne est choisie.

### Simulation

1. L'utilisateur demande une simulation depuis l'onglet Simulation.
2. `/api/simulate` crée des conducteurs virtuels autour d'une position.
3. Chaque conducteur reçoit une recommandation avec réservation virtuelle.
4. Le backend compte les conducteurs orientés vers chaque borne et compare ce résultat avec l'affectation sans réservation.
5. `mapController.drawSim()` affiche les conducteurs et leurs affectations sur la carte.

## 14. Glossaire des termes techniques

### NOBIL

Base norvégienne de bornes de recharge administrée dans l'écosystème Enova. Elle fournit les stations, les prises, les puissances et parfois le statut en direct des points de charge.

### Enova

Organisme norvégien public lié à l'énergie qui fournit notamment les données temps réel NOBIL.

### Point de charge

Un emplacement physique où un véhicule peut se brancher. Une station peut avoir plusieurs points de charge. `n_points` représente ce nombre.

### kW

Kilowatt : unité de puissance de recharge. Plus elle est élevée, plus la recharge peut être rapide. Dans le projet, une borne rapide est généralement définie comme ayant au moins 50 kW.

### CCS / CHAdeMO / Type 2 / Tesla

Types de prises utilisés par les véhicules :

- **CCS** : standard courant pour les véhicules rapides en Europe ;
- **CHAdeMO** : standard surtout utilisé par certains véhicules japonais ;
- **Type 2** : prise commune en Europe, souvent pour la recharge lente ou semi-rapide ;
- **Tesla** : prise ou protocole associé aux véhicules Tesla, pouvant être adapté selon le pays.

### Haversine

Formule utilisée pour estimer la distance entre deux points sur une sphère. Elle produit une distance à vol d'oiseau, différente d'une distance routière.

### OSRM

Open Source Routing Machine : service qui calcule les itinéraires sur le réseau OpenStreetMap. Ici, il donne les temps et distances réels par la route.

### OSRM table

Une requête OSRM qui calcule en une fois les distances ou durées entre une position de départ et plusieurs destinations.

### Rayon de service

Distance maximum autour d'un utilisateur dans laquelle l'application cherche des bornes.

### Zone blanche

Situation où aucune borne compatible n'est atteignable avec l'autonomie restante. Dans l'application, cela peut résulter d'une trop faible autonomie ou de détours routiers importants.

### Autonomie restante

Distance estimée que le véhicule peut encore parcourir avec la charge actuelle de sa batterie.

### Facteur routier

Dans le projet, une distance à vol d'oiseau est multipliée par 1,3 pour estimer les détours. Si une route réelle est disponible, sa distance OSRM remplace cette estimation.

### Poids temps / Poids disponibilité / Poids puissance

Paramètres qui contrôlent l'importance de chaque critère dans le score :

- **Poids temps** : privilégier une borne proche ;
- **Poids disponibilité** : privilégier une borne ayant beaucoup de places libres ;
- **Poids puissance** : privilégier une borne rapide.

Les poids par défaut sont 50 %, 35 % et 15 %.

### Disponibilité effective

Nombre de places libres moins les conducteurs déjà orientés vers la borne par les réservations virtuelles.

### Seuil

Nombre minimum de places libres effectives nécessaire pour proposer une borne. Dans la configuration par défaut, une borne ayant moins d'une place effective est exclue.

### Réservation virtuelle

Compteur temporaire en mémoire indiquant qu'un conducteur a reçu une borne comme recommandation. Il expire après 15 minutes.

### Erlang C

Formule de théorie des files d'attente qui estime la probabilité qu'un nouvel utilisateur doive attendre lorsque tous les points de charge sont occupés.

### M/M/c

Modèle mathématique :

- les arrivées suivent un processus aléatoire simple ;
- les durées de charge suivent une durée aléatoire simple ;
- `c` représente le nombre de points de charge disponibles.

### P(attente)

Probabilité qu'une nouvelle voiture doive attendre avant d'obtenir un point de charge.

### Charge du système `a`

Nombre moyen de points occupés utilisé par le modèle Erlang C.

### Saturée

État dans lequel tous les points de charge sont occupés ou hors d'usage. Le modèle estime alors une attente infinie tant que rien ne se libère.

### Statut temps réel

État actuel reçu par WebSocket NOBIL : disponible, en charge, bloqué, hors service ou inconnu.

### Instantané NOBIL

Copie du dernier relevé enregistré dans `stations_nobil.csv`. Elle sert de secours quand aucune clé API ou aucune connexion temps réel n'est disponible.

### WGS84

Système de coordonnées dans lequel les latitude et longitude sont exprimées. Leaflet et OSRM utilisent ces coordonnées.

### Centroïde

Point situé au centre d'une forme géographique. Dans `prepare_grid.py`, il représente approximativement le centre d'une cellule de grille de 1 km.

### SSB

Statistics Norway, organisme statistique norvégien. Dans ce projet, il fournit notamment la population sur une grille de 1 km.

### ÅDT

Årsdøgntrafikk : trafic routier moyen quotidien annuel, utilisé dans les analyses ArcGIS du projet.

### ArcGIS Online

Plateforme SIG utilisée pour la carte des zones de desserte, de la grille de priorité et des caractéristiques territoriales. Elle répond surtout au volet « où construire ».

### SIG

Système d'information géographique : ensemble d'outils permettant d'analyser des données liées à des positions géographiques.

### GeoJSON

Format de fichier JSON utilisé pour représenter des formes géographiques comme des points, lignes ou polygones.

### E2SFCA

Enhanced Two-Step Floating Catchment Area : méthode d'accessibilité spatiale qui compare l'offre de service à la population desservie à différentes distances.

### MCLP

Maximal Covering Location Problem : problème d'optimisation visant à placer un nombre limité de bornes afin de couvrir le plus possible de population ou de demande.

### P-médiane

Autre problème d'optimisation visant à minimiser la distance totale ou moyenne entre les points de demande et les services.

### AHP

Analytic Hierarchy Process : méthode de pondération par comparaisons par paires utilisée pour rendre les poids d'un score explicites.

### Backtest

Validation consistant à utiliser des données anciennes pour vérifier si une méthode aurait réussi à anticiper des installations futures.

### Machine Learning

Apprentissage automatique : modèles entraînés à partir de données passées pour prédire un résultat. Le projet utilise surtout des méthodes explicites ; le ML est présenté comme une amélioration future.

### WebSocket

Connexion réseau durable permettant au serveur NOBIL d'envoyer des mises à jour au backend sans ouvrir une nouvelle requête HTTP à chaque changement.

### API REST

Interface permettant au frontend d'appeler des fonctions backend à travers des URLs HTTP et des méthodes comme GET ou POST.

### Pydantic

Bibliothèque Python qui vérifie les données reçues par FastAPI et transforme les champs en types Python définis.

### FastAPI

Cadre Python permettant de créer rapidement une API HTTP avec validation automatique et documentation Swagger.

### Swagger

Interface automatique de documentation des routes FastAPI, disponible à `/docs`.

### React

Bibliothèque JavaScript permettant de construire une interface composée de composants et mettant à jour l'affichage lorsque l'état change.

### Vite

Outil de développement et de compilation pour le frontend React.

### Leaflet

Bibliothèque JavaScript qui affiche une carte interactive, ses marqueurs, cercles, lignes et couches.

### JSX

Syntaxe combinant JavaScript et éléments visuels proche du HTML, utilisée dans les fichiers React `.jsx`.

### Playwright

Outil qui pilote automatiquement un navigateur pour tester l'interface ou produire les captures du projet.

### pytest

Framework Python exécutant les tests automatisés du dépôt.

### TestClient

Utilitaire permettant à pytest d'envoyer des requêtes HTTP à l'application FastAPI sans serveur externe.

## 15. Dépendances essentielles entre fichiers

```text
.env
 └── backend/realtime.py

data/stations_nobil.csv
 └── backend/stations.py
      ├── backend/recommender.py
      │    └── backend/queueing.py
      └── backend/app.py
           ├── backend/assistant.py
           ├── frontend-react/src/App.jsx
           ├── frontend-react/src/api.js
           └── frontend-react/src/mapController.js

frontend-react/src/main.jsx
 └── App.jsx
      ├── api.js → FastAPI
      ├── mapController.js → Leaflet + OSRM
      └── components/* → affichage

scripts/merge_nobil.py
 └── data/stations_nobil.csv
      └── backend/stations.py

scripts/prepare_grid.py
 └── data/raw/*.geojson
      └── data/grid_features.csv

ROADMAP.md / README.md / req.md
 └── décrivent les choix implémentés dans backend/ et frontend-react/
```

## 16. Comment lancer le projet

Depuis la racine du dépôt, sous Windows :

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn backend.app:app --host 127.0.0.1 --port 8000
```

Puis ouvrir `http://127.0.0.1:8000`. La documentation interactive se trouve à `http://127.0.0.1:8000/docs`.

Pour modifier l'interface React :

```powershell
cd frontend-react
npm install
npm run dev
npm run build
```

Après avoir modifié le backend, lancer :

```powershell
pytest -q
```

## 17. Limites actuelles

- les réservations sont conservées en mémoire et disparaissent au redémarrage ;
- seul une partie des bornes transmet son statut en direct ;
- l'OSRM public est utilisé pour la démonstration ;
- un serveur OSRM dédié ou un routage ArcGIS serait préférable en production ;
- les données de population restent principalement résidentielles ;
- l'assistant est explicable mais limité à quelques critères détectés par règles ;
- les prochaines étapes, décrites dans `ROADMAP.md`, concernent notamment E2SFCA, MCLP, les points chauds, l'affectation optimale et le backtest.
