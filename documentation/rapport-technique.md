# Rapport Technique — Soil Kingdom

## Table des matières

1. [Architecture logicielle](#1-architecture-logicielle)
   - 1.1 [Vue d'ensemble du système](#11-vue-densemble-du-système)
   - 1.2 [Description des composants](#12-description-des-composants)
   - 1.3 [Interactions entre composants](#13-interactions-entre-composants)
   - 1.4 [Justification des choix technologiques](#14-justification-des-choix-technologiques)
2. [Mécanismes de sécurité](#2-mécanismes-de-sécurité)
   - 2.1 [Chiffrement et transport sécurisé](#21-chiffrement-et-transport-sécurisé)
   - 2.2 [Authentification et autorisations](#22-authentification-et-autorisations)
   - 2.3 [Protection contre les attaques courantes](#23-protection-contre-les-attaques-courantes)
3. [Modélisation du projet](#3-modélisation-du-projet)
   - 3.1 [Diagramme d'architecture réseau](#31-diagramme-darchitecture-réseau)
   - 3.2 [Modèle de données](#32-modèle-de-données)
   - 3.3 [Échanges de données](#33-échanges-de-données)

---

## 1. Architecture logicielle

### 1.1 Vue d'ensemble du système

Soil Kingdom est une plateforme IoT composée de **quatre sous-systèmes** indépendants qui communiquent selon une chaîne de collecte unidirectionnelle :

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SOIL KINGDOM                                 │
│                                                                     │
│  ┌─────────────┐   LoRa    ┌─────────────┐   HTTPS   ┌──────────┐   │
│  │    NODE     │ ────────▶│     HUB     │ ────────▶│ BACKEND  │   │ 
│  │ MKR WAN1310 │           │MKR WiFi1010 │           │ FastAPI  │   │
│  │  (C++ / PIO)│           │  (C++ / PIO)│           │ (Python) │   │
│  └─────────────┘           └─────────────┘           └────┬─────┘   │
│    RS485 Modbus                BLE (appairage)             │ REST   │
│    Sondes sol                  WiFi (données)              ▼        │
│                                                      ┌────────────┐ │
│                                                      │MOBILE APP  │ │
│                                                      │  Expo /    │ │
│                                                      │React Native│ │
│                                                      └────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

---

### 1.2 Description des composants

#### 1.2.1 Backend (FastAPI / Python 3.11)

Le backend est structuré en **architecture en couches stricte** :

```
app/
├── api/               ← Contrôleurs HTTP (orchestration)
│   ├── user_controller.py
│   ├── hub_controller.py
│   ├── node_controller.py
│   └── internal_controller.py
├── services/          ← Logique métier
│   ├── hub/
│   ├── node/
│   ├── user/
│   ├── token/
│   └── repositories/  ← Accès à la base de données
├── entities/          ← Modèles ORM SQLAlchemy
├── dto/               ← Modèles Pydantic (entrées/sorties)
├── db/core.py         ← Moteur async + factory de sessions
└── config.py          ← Variables d'environnement
```

**Règles d'architecture :**
- Les **contrôleurs** n'effectuent aucune logique métier : ils appellent les services, commitent la session et retournent la réponse.
- Les **services** contiennent la logique métier et délèguent les requêtes DB aux repositories.
- Les **repositories** sont les seuls à importer SQLAlchemy directement.
- Le schéma de base de données est auto-créé au démarrage (`Base.metadata.create_all`), sans fichiers de migration.

**Routes exposées :**

| Préfixe | Description | Authentification |
|---|---|---|
| `/user` | Inscription, connexion, refresh, logout | Aucune (public) / JWT User |
| `/hub` | Enrollment, login challenge-response, liste des hubs | JWT User / JWT Hub |
| `/node` | Données capteurs, coordonnées, plantations | JWT User / JWT Hub |
| `/internal` | Provisionnement d'usine (hubs/nodes) | Clé interne statique |

---

#### 1.2.2 Application mobile (React Native / Expo / TypeScript)

L'application utilise **Expo Router** pour un routage basé sur la structure de fichiers :

```
app/
├── (auth)/            ← Écrans non authentifiés
│   ├── welcome.tsx
│   ├── login.tsx
│   ├── signup.tsx
│   └── forgot-password.tsx
└── (tabs)/            ← Écrans principaux (barre de navigation)
    ├── index.tsx      → Dashboard
    ├── carte.tsx      → Carte interactive (Mon Royaume)
    ├── stats.tsx      → Historique / Statistiques
    ├── hubs.tsx       → Gestion des Hubs
    └── profil.tsx     → Profil utilisateur

modules/
├── auth/              ← Contexte d'authentification, store des tokens
├── dashboard/         ← Métriques, conseils agronomiques
├── hubs/              ← Gestion des Hubs et Nodes (BLE, WiFi)
├── kingdom/           ← Carte interactive (OpenStreetMap / Nominatim)
├── history/           ← Graphiques et statistiques
└── profile/           ← Paramètres utilisateur

api/
├── httpClient.ts      ← Client Axios avec intercepteur 401 → refresh auto
└── nodeData.ts        ← Requêtes sur les données capteurs
```

**Gestion des tokens :**  
Le client HTTP (`httpClient.ts`) intercepte automatiquement les réponses `401 Unauthorized`. Si un refresh token est disponible, il tente un renouvellement silencieux du access token via une **singleton promise** (évitant les conditions de course si plusieurs requêtes échouent simultanément). Les tokens sont persistés dans `expo-secure-store` (stockage chiffré natif iOS/Android).

---

#### 1.2.3 Firmware Hub (Arduino MKR WiFi 1010 / C++ / PlatformIO)

Le Hub est la passerelle réseau. Il opère selon une **machine à états** :

```
WAITING_FOR_WIFI
      │ WiFi OK
      ▼
WAITING_FOR_TOKEN
      │ Token JWT obtenu
      ▼
    READY ──────────────────────────────┐
      │                                 │ (après 8h de délai)
      ▼                                 │
  BROADCASTING ─────────────────────────┘
  (collecte LoRa + envoi HTTPS)
```

**Modules internes :**

| Module | Rôle |
|---|---|
| `WiFiHandler` | Connexion au réseau WiFi (SSID/pass stockés en flash) |
| `ApiHttpClient` | Client HTTPS vers le backend (challenge, token, POST données) |
| `LoRaHub` | Émission du broadcast `PKT_INIT` et réception des `PKT_RESPONSE` |
| `NodeCollector` | Agrégation des réponses des Nodes avec gestion de timeout et retries |
| `BoardConfig` | Lecture/écriture de la configuration en mémoire flash |
| `KeyStore` | Accès à la puce ECCX08 (UUID, clé privée) |

---

#### 1.2.4 Firmware Node (Arduino MKR WAN 1310 / C++ / PlatformIO)

Le Node est le dispositif de collecte. Il opère selon une **machine à états** :

```
    SLEEP
      │ PKT_INIT broadcast reçu
      ▼
  (lecture Modbus → construction PKT_RESPONSE → envoi LoRa)
      │
      ▼
  WAITING_ACK
      │ PKT_ACK reçu (dans les 10s)        │ Timeout (10s)
      ▼                                     ▼
  DEEP_SLEEP (1 min)                      SLEEP
      │ Après 1 min
      ▼
    SLEEP
```

**Modules internes :**

| Module | Rôle |
|---|---|
| `ModbusReader` | Lecture des deux sondes RS485 Modbus (adresses 1 et 2) |
| `LoRaCom` | Réception du broadcast et émission de la réponse LoRa |
| `BLEPairing` | Appairage Bluetooth BLE pour la réception de la clé publique serveur |

---

### 1.3 Interactions entre composants

#### Flux de provisionnement (installation initiale)

```
┌──────────┐    x-internal-key      ┌──────────┐
│ Opérateur│──POST /internal/hub──▶│ Backend  │
│ (usine)  │     {public_key}       │          │
└──────────┘                        └──────────┘
                                         │ Stockage clé publique ECCX08
                                         │ Retour UUID
                                    ┌────▼─────┐
                                    │   DB     │
                                    │ hubs     │
                                    │ (PENDING)│
                                    └──────────┘
```

#### Flux d'enrollment Hub (première connexion)

```
Mobile App          Backend                            Hub (ECCX08)
    │                  │                                    │
    │─POST /hub/register {uuid, name}───────────────────────│
    │                  │ Lie hub→user                       │
    │                  │                                    │
    │         Hub démarre, se connecte WiFi                 │
    │                  │◀──POST /hub/enrollment/challenge──│
    │                  │  {hub_uuid}                        │
    │                  │──{challenge_uuid, nonce}─────────▶│
    │                  │                                    │ ECDSA sign(nonce) avec clé privée
    │                  │◀──POST /hub/enrollment/verify─────│
    │                  │  {hub_uuid, challenge_uuid, sig}   │
    │                  │ Vérifie signature SECP256R1        │
    │                  │ Status → ACTIVE                    │
```

#### Flux de collecte des données (cycle normal)

```
Node               Hub                     Backend
  │                 │                         │
  │◀──PKT_INIT─────│ (broadcast LoRa)        │
  │                 │                         │
  │ Lecture Modbus  │                         │
  │──PKT_RESPONSE─▶│ {uuid, sensors: {...}}  │
  │                 │──POST /node/{id}/data─▶│
  │◀──PKT_ACK──────│                         │ Stockage node_data
  │                 │                         │
  │ DEEP_SLEEP 1min │                         │
```

---

### 1.4 Justification des choix technologiques

#### Backend

| Technologie | Choix | Justification |
|---|---|---|
| **Python 3.11** | Langage backend | Ecosystème riche pour l'IoT, la cryptographie et les APIs web |
| **FastAPI** | Framework web | Hautes performances (ASGI), génération automatique OpenAPI/Swagger, validation Pydantic native |
| **SQLAlchemy (async)** | ORM | Support async natif avec `asyncpg`, abstraction du schéma relatif, pas de migrations complexes |
| **PostgreSQL** | Base de données | SGBD relationnel robuste, support des UUID natifs, transactions ACID pour la cohérence des tokens |
| **asyncpg** | Driver DB | Driver PostgreSQL purement asyncio, performances supérieures à psycopg2 en context async |
| **PyJWT** | JWT | Bibliothèque légère et standard pour l'encodage/décodage des tokens |
| **pwdlib (Argon2)** | Hashage mot de passe | Argon2 est l'algorithme recommandé par l'OWASP ; résistant aux attaques GPU/ASIC |
| **cryptography** | Crypto ECDSA | Bibliothèque Python de référence pour les opérations cryptographiques (SECP256R1, SHA256) |
| **Docker** | Déploiement | Isolation, reproductibilité, portabilité entre les environnements |
| **Uvicorn** | Serveur ASGI | Serveur ASGI ultra-rapide basé sur uvloop |

#### Application mobile

| Technologie | Choix | Justification |
|---|---|---|
| **React Native / Expo** | Framework mobile | Code unique iOS + Android, Expo SDK simplifie l'accès aux APIs natives |
| **TypeScript** | Langage | Typage statique, détection d'erreurs à la compilation, meilleure maintenabilité |
| **Expo Router** | Navigation | Routage file-based déclaratif, deep linking natif, navigation par tabs sans configuration |
| **Axios** | HTTP Client | Intercepteurs request/response pour la gestion transparente du refresh token |
| **expo-secure-store** | Stockage tokens | Chiffrement matériel natif (Keychain iOS, Keystore Android), recommandé pour les credentials |

#### Firmware

| Technologie | Choix | Justification |
|---|---|---|
| **Arduino MKR WiFi 1010** | Hardware Hub | WiFi intégré (WiFiNINA), compatible LoRa Shield, puce ECCX08 pour la cryptographie matérielle |
| **Arduino MKR WAN 1310** | Hardware Node | LoRa intégré, puce ECCX08, autonomie optimisée pour les déploiements terrain |
| **PlatformIO** | Build system | Gestion des dépendances, multi-environnements (`main`/`init`), CI/CD-friendly |
| **LoRa (433/915 MHz)** | Communication sans fil | Longue portée (centaines de mètres en extérieur), faible consommation, adapté aux milieux agricoles |
| **RS485 Modbus** | Protocole capteurs | Standard industriel robuste pour la communication avec les sondes de sol |
| **ArduinoECCX08** | Crypto matérielle | Puce ECC sécurisée : la clé privée ne quitte jamais le matériel, résistante à l'extraction physique |
| **ArduinoJson** | Sérialisation | Bibliothèque légère et efficace pour JSON sur microcontrôleurs à ressources limitées |

---

## 2. Mécanismes de sécurité

### 2.1 Chiffrement et transport sécurisé

#### TLS / HTTPS

Toutes les communications entre le Hub et le Backend s'effectuent exclusivement via **HTTPS (TLS 1.2/1.3)**. Le client HTTP embarqué dans le firmware (`ApiHttpClient`) utilise la bibliothèque `ArduinoHttpClient` avec le client WiFi sécurisé de `WiFiNINA`, qui gère nativement les connexions TLS.

```
Hub ──────────── HTTPS (TLS) ──────────── Backend API
     Certificat serveur validé par WiFiNINA
```

Les communications LoRa entre Node et Hub sont des échanges **locaux**, non exposés à Internet. Le Node transmet seulement vers le Hub situé dans la même zone géographique.

#### Chiffrement des mots de passe

Les mots de passe utilisateurs sont hashés avec **Argon2** via la bibliothèque `pwdlib` :

```python
password_hash = PasswordHash.recommended()  # Argon2 par défaut
```

Argon2 est l'algorithme gagnant du *Password Hashing Competition* (2015), recommandé par l'OWASP. Il est résistant aux attaques par force brute GPU/ASIC grâce à sa contrainte mémoire configurable.

#### Chiffrement asymétrique (ECDSA / SECP256R1)

L'authentification des Hubs repose sur la cryptographie asymétrique **ECDSA sur la courbe SECP256R1 (P-256)**. La clé privée est générée et stockée dans la **puce ECCX08** (matériel sécurisé), qui garantit qu'elle ne peut pas être extraite, même physiquement.

```
Courbe : SECP256R1 (P-256, NIST)
Hash   : SHA-256
Format : Clé publique 64 octets raw (coordonnées X||Y), encodée en hex
Signature : ECDSA raw 64 octets → converti DER pour la vérification Python
```

---

### 2.2 Authentification et autorisations

Le système distingue **deux types de principals** avec des flux d'authentification différents :

#### Authentification utilisateur (JWT + Refresh Token avec rotation)

```
┌─────────────────────────────────────────────────────────────────┐
│              FLUX D'AUTHENTIFICATION UTILISATEUR                │
│                                                                 │
│  1. POST /user/login {email, password}                          │
│     → Vérification Argon2 du mot de passe                       │
│     → Création Session + RefreshTokenFamily + RefreshToken      │
│     → Retour : { access_token (15min), refresh_token (30j) }   │
│                                                                 │
│  2. Requête authentifiée                                        │
│     → Header: Authorization: Bearer <access_token>             │
│     → Décodage JWT (HS256) + vérification session active en DB  │
│                                                                 │
│  3. Renouvellement (POST /user/refresh)                         │
│     → Vérification refresh_token                                │
│     → Vérification de la lignée (famille, session, user)        │
│     → Ancien token marqué USED → nouveau token créé             │
│     → Retour : { new_access_token, new_refresh_token }          │
│                                                                 │
│  4. Détection de rejeu                                          │
│     → Si refresh_token.status == USED lors d'une présentation   │
│     → Toute la famille est révoquée (protection contre le vol)  │
└─────────────────────────────────────────────────────────────────┘
```

**Structure du JWT (access token) :**

```json
{
  "sub": "user:<uuid>",
  "user_uuid": "<uuid>",
  "principal_type": "user",
  "principal_uuid": "<uuid>",
  "session_uuid": "<uuid>",
  "exp": 1748700000
}
```

**Algorithme :** `HS256` (HMAC-SHA256) avec `JWT_SECRET_KEY` injectée par variable d'environnement.

**Durées configurables par variables d'environnement :**
- `ACCESS_TOKEN_EXPIRE_MINUTES` (typiquement 15 min)
- `REFRESH_TOKEN_EXPIRE_DAYS` (typiquement 30 jours)

---

#### Authentification Hub (Challenge-Response ECDSA)

Le Hub ne dispose pas d'email/mot de passe. Son authentification repose sur la **preuve de possession de la clé privée** stockée dans le matériel sécurisé ECCX08.

```
┌───────────────────────────────────────────────────────────────────┐
│            FLUX D'AUTHENTIFICATION HUB (Challenge-Response)       │
│                                                                   │
│  Enrollment (première fois)                                       │
│                                                                   │
│  Hub ──POST /hub/enrollment/challenge {hub_uuid}──▶ Backend       │
│       ◀── {challenge_uuid, nonce (Base64URL)}────── Backend       │
│                                                                   │
│  Hub: ECCX08.sign(nonce_bytes) → signature ECDSA/SECP256R1        │
│                                                                   │
│  Hub ──POST /hub/enrollment/verify ──────────────▶ Backend       │
│       {hub_uuid, challenge_uuid, signature (Base64)}             │
│       Backend: vérifie sig avec public_key stockée               │
│       Status Hub → ACTIVE                                        │
│                                                                   │
│  Login (cycles ultérieurs, même flux)                             │
│  POST /hub/login/challenge → POST /hub/login/verify              │
│  → Retour : { access_token (Hub JWT, 1h) }                       │
└───────────────────────────────────────────────────────────────────┘
```

**Structure du JWT Hub :**

```json
{
  "sub": "hub:<hub_uuid>",
  "user_uuid": "<propriétaire_uuid>",
  "principal_type": "hub",
  "principal_uuid": "<hub_uuid>",
  "session_uuid": "<uuid>",
  "exp": 1748703600
}
```

---

#### API interne (provisionnement d'usine)

L'API `/internal` est protégée par une **clé statique** transmise dans le header HTTP :

```
Header: x-internal-key: <INTERNAL_API_KEY>
```

Cette clé est injectée par variable d'environnement et n'est jamais exposée publiquement. Les routes internes sont **exclues du schéma OpenAPI** (`include_in_schema=False`) pour ne pas apparaître dans la documentation automatique.

---

#### Hiérarchie des autorisations

```
Middleware get_current_principal()
    │
    ├─ Décode et valide le JWT
    ├─ Vérifie que la session est ACTIVE en DB (révocation en temps réel)
    ├─ Vérifie la cohérence session ↔ JWT (user_uuid, principal_type, principal_uuid)
    │
    ├─ require_user_principal() → rejette si principal_type != "user"
    └─ require_hub_principal()  → rejette si principal_type != "hub"
```

La vérification en base de données de la session à **chaque requête** permet la révocation immédiate des tokens (logout, compte compromis), contrairement à un JWT « pur » valide jusqu'à expiration.

---

### 2.3 Protection contre les attaques courantes

#### Injection SQL

SQLAlchemy utilise exclusivement des **requêtes paramétrées** (ORM). Aucune concaténation de chaîne dans les requêtes SQL. Les types UUID, Integer et String sont validés par Pydantic avant d'atteindre la couche repository.

#### Validation des données entrantes

Toutes les données reçues par l'API passent par des **modèles Pydantic v2** qui valident les types, les longueurs et les formats. Les erreurs de validation retournent un `422 Unprocessable Entity` sans fuite d'information interne.

#### Rejeu de tokens (Token Replay Attack)

Le système de **rotation de refresh token** avec détection de rejeu protège contre le vol :
- Chaque refresh token n'est utilisable qu'**une seule fois** (marqué `USED` après usage).
- Si un token `USED` est présenté, c'est le signe qu'un attaquant a intercepté l'ancienne réponse → **toute la famille est révoquée** et l'utilisateur est déconnecté.

#### ECDSA Challenge Replay

Les nonces de challenge Hub sont :
- **À usage unique** (`mark_hub_challenge_used` après vérification)
- **Horodatés avec une expiration** (`expires_at`)
- Liés à un `hub_uuid` et un `purpose` spécifique (`enrollment` ou `login`)

#### Brute Force sur les mots de passe

Argon2 introduit un **coût computationnel et mémoire** élevé intentionnel, rendant les attaques par dictionnaire ou force brute prohibitivement coûteuses, même avec du matériel GPU dédié.

#### Séparation des contextes d'authentification

Les tokens utilisateur (`principal_type: "user"`) et Hub (`principal_type: "hub"`) sont distincts et non interchangeables. Un Hub ne peut pas accéder aux routes utilisateur, et vice versa. Cette séparation est validée à chaque requête dans `require_user_principal()` / `require_hub_principal()`.

#### Clé privée matérielle (non extractible)

La puce **ArduinoECCX08** est un élément sécurisé certifié :
- La clé privée ECDSA est générée **dans** le chip et ne le quitte jamais.
- Les opérations de signature s'effectuent **à l'intérieur** du chip.
- Résistante aux attaques par canaux auxiliaires (side-channel) et à l'extraction physique.

#### Déni de service (DoS)

- Les tokens JWT ont une **courte durée de vie** (15 min access, 1h hub) limitant l'impact d'un token compromis.
- Le pool de connexions PostgreSQL est configuré avec `pool_pre_ping` et `pool_recycle` pour éviter les connexions périmées.
- Le client HTTP mobile est configuré avec un **timeout de 20 secondes** sur chaque requête.

---

## 3. Modélisation du projet

### 3.1 Diagramme d'architecture réseau

```
                        INTERNET
                           │
              ┌────────────┴────────────┐
              │                         │
    ┌─────────▼──────────┐   ┌──────────▼──────────┐
    │    MOBILE APP      │   │ HUB (MKR WiFi 1010) │
    │    React Native    │   │  WiFiNINA / HTTPS   │
    └─────────┬──────────┘   └──────────┬──────────┘
              │ HTTPS REST              │ HTTPS REST
              │ Bearer JWT User         │ Bearer JWT Hub
              │                         │
    ┌─────────▼─────────────────────────▼───────────┐
    │              BACKEND API                      │
    │         FastAPI / Python 3.11                 │
    │  ┌──────────────────────────────────────────┐ │
    │  │  /user  │  /hub  │  /node  │  /internal  │ │
    │  └──────────────────────────────────────────┘ │
    │                     │                         │
    │  ┌──────────────────▼────────────────────┐    │
    │  │       PostgreSQL (asyncpg)            │    │
    │  │  users, hubs, nodes, node_data,       │    │
    │  │  sessions, refresh_tokens, ...        │    │
    │  └───────────────────────────────────────┘    │
    └───────────────────────────────────────────────┘

    RÉSEAU LOCAL (LoRa, ~500m portée)

    ┌────────────────────┐            ┌─────────────────────┐
    │ NODE (MKR WAN 1310)│◀──LoRa──▶│  HUB (MKR WiFi 1010)│
    │ RS485 Modbus       │            │  LoRa Shield        │
    └─────────┬──────────┘            └─────────────────────┘
              │ RS485 (9600 baud)
    ┌─────────▼───────────┐
    │  Sondes physiques   │
    │ (N, P, K, T, H, pH) │
    └─────────────────────┘

    APPAIRAGE INITIAL (Bluetooth BLE, ~10m)

    Mobile App ◀──── BLE ────▶ Hub     (config WiFi)
    Mobile App ◀──── BLE ────▶ Node    (clé publique serveur)
```

---

### 3.2 Modèle de données

#### Diagramme Entité-Relation simplifié


![dbdiagram](../img/db-diagram.png "DB Diagram")



---

### 3.3 Échanges de données

#### Format de données Node → Hub (LoRa)

Le Node répond avec un paquet LoRa dont le payload JSON contient :

```json
{
  "uuid": "A1B2C3D4",
  "sensors": {
    "n": 50,
    "p": 15,
    "k": 30,
    "t": 225,
    "h": 452,
    "ph": 71
  }
}
```

> Les valeurs décimales sont transmises comme entiers (×10) pour économiser la bande passante LoRa.

#### Format de données Hub → Backend (HTTPS POST)

Le Hub transmet les données capteurs à l'API :

```http
POST /node/{node_uuid}/data
Authorization: Bearer <hub_jwt>
Content-Type: application/json

{
  "n": 50,
  "p": 15,
  "k": 30,
  "t": 22.5,
  "h": 45.2,
  "ph": 7.1
}
```

Légende des champs :

| Champ | Signification | Unité |
|---|---|---|
| `n` | Azote | mg/kg |
| `p` | Phosphore | mg/kg |
| `k` | Potassium | mg/kg |
| `t` | Température | °C |
| `h` | Humidité | % |
| `ph` | pH | 0–14 |

Les valeurs absentes (capteur non disponible) sont transmises comme `null`.

#### Format de réponse Backend → Mobile App

Exemple de réponse pour les données historiques :

```http
GET /node/data?startDate=1748300000&endDate=1748386400
Authorization: Bearer <user_jwt>

HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "node_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "timestamp": 1748350000,
    "azote": 50,
    "phosphore": 15,
    "potassium": 30,
    "temp": 225,
    "ph": 71,
    "humidity": 452
  },
  ...
]
```

#### Protocole de challenge-response Hub

```http
// Étape 1 : demande de challenge
POST /hub/login/challenge
Content-Type: application/json
{ "hub_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" }

HTTP/1.1 200 OK
{
  "challenge_uuid": "yyyyyyyy-...",
  "nonce": "aGVsbG8gd29ybGQ=",
  "expires_at": "2026-05-26T14:00:00Z"
}

// Étape 2 : vérification de la signature
POST /hub/login/verify
Content-Type: application/json
{
  "hub_uuid": "xxxxxxxx-...",
  "challenge_uuid": "yyyyyyyy-...",
  "signature": "MEYCIQDzX..."
}

HTTP/1.1 200 OK
{ "access_token": "eyJhbGciOiJIUzI1NiJ9..." }
```

