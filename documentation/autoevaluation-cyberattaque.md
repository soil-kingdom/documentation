# Autoévaluation — Scénario de Cyberattaque sur Soil Kingdom

## Table des matières

1. [Introduction au contexte](#1-introduction-au-contexte)
2. [Le scénario de cyberattaque](#2-le-scénario-de-cyberattaque)
3. [Impact réglementaire et conséquences pour l'entreprise](#3-impact-réglementaire-et-conséquences-pour-lentreprise)
4. [Analyse post-attaque et plan d'action](#4-analyse-post-attaque-et-plan-daction)

---

## 1. Introduction au contexte

### 1.1 Présentation de l'entreprise fictive

**AgriSense SAS** est une startup française fondée en 2023, spécialisée dans la surveillance agronomique connectée pour les exploitations agricoles professionnelles. La société édite et opère la plateforme **Soil Kingdom**, un système IoT de monitoring du sol en temps réel.

Son modèle commercial repose sur la vente du matériel (Hubs et Nodes) et un abonnement SaaS donnant accès à la plateforme de visualisation et aux recommandations agronomiques. AgriSense compte **120 clients**, principalement des exploitations viticoles, maraîchères et céréalières, répartis sur le territoire français.

La société lève 3 M€ en Série A en début 2026 et prévoit une expansion en Europe du Sud.

### 1.2 Déploiement type : le cas du Domaine Leclerc

Le **Domaine Leclerc**, exploitation viticole de 200 hectares en Bourgogne, déploie Soil Kingdom depuis six mois. Le système surveille en continu les paramètres agronomiques de ses parcelles de Pinot Noir et Chardonnay :

- **8 Hubs** (passerelles WiFi/LoRa) répartis sur l'exploitation
- **64 Nodes** (capteurs sol) mesurant azote, phosphore, potassium, humidité, température et pH
- Données remontées toutes les 8 heures vers la plateforme cloud
- L'application mobile est utilisée par le gérant, l'œnologue et deux techniciens agricoles

Le système joue un rôle **critique** dans les décisions de fertilisation : les recommandations agronomiques générées par la plateforme orientent directement les achats d'engrais et les plans d'épandage, dont le coût annuel dépasse 80 000 €.

### 1.3 Importance de la conformité au Cyber Resilience Act

Le **Cyber Resilience Act (CRA)**, entré en application en 2025, impose aux fabricants et éditeurs de produits numériques connectés des obligations strictes en matière de cybersécurité tout au long du cycle de vie du produit. Soil Kingdom entre dans la catégorie des **produits IoT importants** (Classe I) en raison de son rôle dans des processus de production alimentaire.

Les obligations principales du CRA applicables à AgriSense incluent :

| Obligation CRA | Statut AgriSense |
|---|---|
| Sécurité by design et by default | Partielle |
| Absence de vulnérabilités connues exploitables | ⚠️ Non conforme (voir §2) |
| Authentification sécurisée sur tous les composants | Partielle |
| Chiffrement des communications | ⚠️ Non conforme (LoRa non chiffré) |
| Plan de gestion des vulnérabilités (SBOM, patches) | Absent |
| Notification des incidents dans les 24h à l'ENISA | Absent |
| Documentation technique de sécurité | Partielle |

---

## 2. Le scénario de cyberattaque

### 2.1 Déclencheur

Un concurrent d'AgriSense, souhaitant nuire à la réputation de la startup avant son expansion européenne, mandate un consultant en sécurité offensive. L'objectif : **injecter silencieusement de fausses données agronomiques** dans le système de plusieurs clients stratégiques, provoquant de mauvaises décisions de fertilisation au moment critique des vendanges.

Le point d'entrée identifié : la **communication LoRa entre les Nodes et les Hubs est transmise en clair**, sans authentification de la source ni chiffrement du contenu.

```
Vulnérabilité principale :
Le Node répond à TOUT broadcast PKT_INIT reçu sur le canal LoRa,
sans vérifier l'identité du Hub émetteur.

// node-firmware/src/main.cpp
if (receivedPacket.header.type == PKT_INIT && isBroadcastPacket(receivedPacket)) {
    // Aucune vérification de l'origine du broadcast
    Packet responsePacket = buildResponsePacket(receivedPacket);
    loRaCom->send(responsePacket);  // Répond à n'importe qui
}
```

### 2.2 Mode opératoire

#### Phase 1 — Reconnaissance passive (Semaine 1)

L'attaquant se rend sur les parcelles du Domaine Leclerc, se faisant passer pour un randonneur. Équipé d'un **récepteur SDR (Software Defined Radio)** bon marché (HackRF One, ~300 €) et d'un ordinateur portable, il capte passivement les émissions LoRa sur la bande 868 MHz.

```
Matériel utilisé :
- HackRF One (SDR, 300€)
- Antenne directionnelle Yagi 868 MHz
- Logiciel : GNU Radio + gr-lora décodeur open source
```

En quelques heures d'écoute, l'attaquant reconstitue :
- Le **format exact des paquets** (header Packet + payload JSON)
- Les **UUIDs des 64 Nodes** transmis en clair dans chaque réponse
- Le **cycle de collecte** (toutes les ~8 heures)
- Les **plages de valeurs normales** pour chaque paramètre

**Aucune alarme n'est déclenchée** côté système, la réception radio étant passive et invisible.

#### Phase 2 — Construction du Hub fantôme (Semaine 2)

Avec les informations collectées, l'attaquant construit un **Rogue Hub** : un faux hub LoRa émettant des broadcasts `PKT_INIT` légitimes en apparence.

```
Matériel du Rogue Hub :
- Raspberry Pi 4 (~80€)
- Module LoRa SX1276 compatible 868 MHz (~15€)
- Batterie LiPo 10 000 mAh (autonomie 48h)
- Boîtier étanche IP67 dissimulé dans la végétation
```

Le Rogue Hub est pré-programmé pour :
1. Émettre des `PKT_INIT` broadcast sur le canal LoRa utilisé par la ferme
2. Collecter les `PKT_RESPONSE` des Nodes qui répondent
3. **Renvoyer des `PKT_ACK`** aux Nodes (qui passent en DEEP_SLEEP 1 minute)
4. Modifier les valeurs JSON avant de les stocker localement

La conséquence directe : pendant la fenêtre de collecte du Rogue Hub (qui émet en premier), **les vrais Hubs AgriSense ne reçoivent pas les réponses des Nodes** (ceux-ci sont déjà en DEEP_SLEEP).

#### Phase 3 — Injection de données falsifiées (Semaine 3)

Le Rogue Hub est dissimulé sur le Domaine Leclerc. Pour injecter les données falsifiées dans le backend, l'attaquant a besoin d'un **token JWT Hub valide**.

L'attaquant utilise une deuxième vulnérabilité : le token JWT est stocké **en mémoire RAM** du Hub (variable `_token` dans `BoardConfig`). Il accède physiquement à un Hub installé dans un boîtier cadenassé mais accessible dans les vignes, et connecte une sonde **JTAG/SWD** sur les broches de débogage du microcontrôleur SAMD21.

```
Vulnérabilité secondaire :
Les broches SWD du Arduino MKR WiFi 1010 (SAMD21G18) sont accessibles.
Si le "debug port lock" n'est pas activé dans les fuses,
la mémoire RAM peut être lue à chaud via un débogueur.

Outil utilisé : JLink EDU Mini (~60€) + OpenOCD
Durée de l'opération physique : ~8 minutes
```

Avec le token JWT Hub extrait (valide jusqu'à la prochaine rotation), l'attaquant dispose d'un accès authentifié au backend et peut **poster des données capteurs falsifiées** directement via l'API :

```http
POST /node/{node_uuid}/data
Authorization: Bearer <token_hub_volé>
Content-Type: application/json

{
  "n": 12,
  "p": 8,
  "k": 11,
  "t": 18.5,
  "h": 62.0,
  "ph": 5.2
}
```

Les vraies valeurs étaient : N=50, P=35, K=42, pH=6.8. Les valeurs injectées simulent une **carence sévère en nutriments et une acidité excessive**.

### 2.3 Conséquences immédiates

#### Défaillance du service

- Les **64 Nodes** du Domaine Leclerc cessent de transmettre leurs vraies données au backend AgriSense pendant toute la durée du déploiement du Rogue Hub.
- Les données affichées dans l'application mobile proviennent **exclusivement du Rogue Hub**, sans qu'aucune alerte ne soit générée (les données sont syntaxiquement valides et dans des plages acceptables).

#### Compromission de l'intégrité des données

L'œnologue du Domaine Leclerc, se fiant aux recommandations de la plateforme, déclenche un **plan de fertilisation d'urgence** basé sur les fausses carences détectées :

- Épandage de 12 tonnes d'engrais azoté sur les parcelles → **sur-fertilisation réelle**
- Application d'amendements calcaires pour corriger le faux pH acide → **modification permanente du sol**
- Coût direct : **47 000 €** d'engrais non nécessaires
- Impact sur la récolte : les cépages sur-fertilisés produisent des baies à faible concentration en sucres → **dépréciation qualitative de la vendange 2026**, estimée à 180 000 € de perte de valeur

#### Prise de contrôle partielle à distance

Avec le token Hub volé, l'attaquant dispose d'un accès persistant à l'API backend avec les droits d'un Hub légitime. Il peut :

- **Écraser en continu** les données de 64 capteurs
- **Consulter les données réelles** des autres exploitations AgriSense (si le backend ne cloisonne pas strictement les requêtes Hub par propriétaire — risque non négligeable)
- **Cartographier les parcelles** via les coordonnées GPS des Nodes exposées dans les réponses API

La compromission reste totalement **silencieuse** : aucun log d'anomalie, aucune alerte, aucune notification aux utilisateurs.

---

## 3. Impact réglementaire et conséquences pour l'entreprise

### 3.1 Responsabilité légale — Non-conformités au Cyber Resilience Act

| Article CRA | Exigence | Violation constatée |
|---|---|---|
| Art. 10 §1 | Les produits doivent être livrés sans vulnérabilités connues exploitables | Communication LoRa non chiffrée documentée, absence d'authentification du Hub source |
| Art. 10 §2 | Confidentialité et intégrité des données traitées | Données capteurs transmissibles en clair sur LoRa ; token JWT extractible via JTAG |
| Art. 10 §3 | Protection contre les accès non autorisés | Aucun mécanisme de vérification de l'identité du Hub lors de la collecte LoRa |
| Art. 10 §6 | Surface d'attaque minimisée | Broches de débogage SWD accessibles sur les Hubs déployés en terrain ouvert |
| Art. 11 | Signalement des vulnérabilités activement exploitées sous 24h à l'ENISA | Absence de toute procédure de notification |
| Art. 13 | Documentation technique de sécurité à disposition des autorités | Documentation sécurité incomplète |

**En synthèse**, AgriSense a commercialisé un produit IoT en non-conformité sur au moins **trois exigences essentielles** du CRA, dont une directement exploitée lors de l'attaque.

### 3.2 Non-conformité au RGPD

Les Nodes transmettent des **coordonnées GPS précises** des parcelles. Ces données, combinées à l'identité de l'utilisateur, constituent des données à caractère personnel sur l'activité professionnelle et la localisation des biens de l'exploitant agricole.

La compromission de ces données sans notification des personnes concernées dans les 72 heures constitue une violation de l'**article 33 du RGPD**.

### 3.3 Sanctions potentielles

#### Cyber Resilience Act

| Sanction | Montant maximal |
|---|---|
| Non-conformité aux exigences essentielles (Art. 10) | **15 M€** ou **2,5 % du CA mondial** (le plus élevé des deux) |
| Fausses déclarations de conformité | **5 M€** ou **1 % du CA mondial** |
| Non-coopération avec les autorités de surveillance | **5 M€** ou **1 % du CA mondial** |

Pour AgriSense (CA estimé : 2 M€), la sanction maximale théorique dépasse **le chiffre d'affaires annuel de la société**.

En outre, les autorités nationales de surveillance (en France : l'ANSSI) peuvent ordonner le **retrait du marché** de tous les produits non conformes et l'**interdiction de commercialisation** jusqu'à mise en conformité.

#### RGPD (CNIL)

Amende pouvant atteindre **20 M€** ou **4 % du CA mondial** pour violation des obligations de notification et de sécurité des données personnelles.

#### Responsabilité civile

Le Domaine Leclerc est en droit de poursuivre AgriSense pour les **pertes directes** liées à la mauvaise qualité des données fournies :
- Épandage inutile : 47 000 €
- Dépréciation de la récolte 2026 : 180 000 €
- Préjudice total estimé : **>230 000 €**

Si l'attaque touche d'autres clients, le passif potentiel se multiplie.

### 3.4 Conséquences économiques et réputationnelles

```
IMPACT IMMÉDIAT (0–3 mois)
├── Suspension des ventes pendant l'enquête ANSSI
├── Résiliation de contrats clients (estimée : 30–40%)
├── Coûts de réponse à l'incident (forensic, juridique, communication) : ~150 000 €
└── Recall et mise à jour firmware de tous les appareils déployés : ~80 000 €

IMPACT MOYEN TERME (3–12 mois)
├── Perte de l'investisseur Série A (clause de conformité réglementaire)
├── Couverture médiatique négative (presse agricole, cybersécurité)
├── Chute de confiance des prospects et partenaires distributeurs
└── Surcoût assurance cyber : multiplication par 3–5 de la prime

IMPACT LONG TERME
├── Réputation durablement ternie dans le secteur agritech
├── Avantage concurrentiel offert aux concurrents conformes
└── Risque de fermeture de la société si les amendes sont prononcées
```

---

## 4. Analyse post-attaque et plan d'action

### 4.1 Réponse immédiate (J+0 à J+7)

#### Actions de confinement

| Priorité | Action | Délai |
|---|---|---|
| 🔴 Critique | Révoquer **tous les tokens JWT Hub** actifs en base de données | J+0 |
| 🔴 Critique | Forcer une re-authentification de tous les Hubs (nouveau challenge ECDSA) | J+0 |
| 🔴 Critique | Notifier l'ENISA et l'ANSSI de l'incident actif (obligation CRA Art. 11) | J+0 (< 24h) |
| 🔴 Critique | Notifier les utilisateurs concernés (obligation RGPD Art. 33, < 72h) | J+1 |
| 🟠 Urgent | Identifier les plages temporelles de données corrompues par comparaison avec les capteurs de référence | J+1 à J+3 |
| 🟠 Urgent | Invalider les données corrompues en base et notifier les clients affectés | J+3 |
| 🟡 Important | Déployer une mise à jour firmware désactivant la réponse aux broadcasts non authentifiés | J+7 |

#### Évaluation forensique

- Analyse des logs d'accès API sur la période d'attaque (filtrer les requêtes `POST /node/*/data` par Hub UUID concerné)
- Identifier l'adresse IP source des injections malveillantes
- Comparer les timestamps des données injectées avec les cycles de collecte normaux (anomalies de fréquence)

### 4.2 Corrections techniques prioritaires

#### Correction 1 — Chiffrement des communications LoRa

La correction la plus urgente est l'**authentification et le chiffrement des paquets LoRa** entre Nodes et Hub.

**Solution recommandée :** Ajout d'un HMAC-SHA256 dans le header de chaque paquet, calculé avec une clé partagée provisionnée lors de l'initialisation du Node (stockée dans la puce ECCX08, slot dédié).

```cpp
// Avant (vulnérable)
if (receivedPacket.header.type == PKT_INIT && isBroadcastPacket(receivedPacket)) {
    loRaCom->send(buildResponsePacket(receivedPacket)); // Répond à n'importe qui
}

// Après (corrigé)
if (receivedPacket.header.type == PKT_INIT && isBroadcastPacket(receivedPacket)) {
    if (!verifyPacketHMAC(receivedPacket, sharedKey)) {
        Serial.println("[SECURITY] Unauthenticated PKT_INIT rejected");
        return; // Ignore les broadcasts non signés
    }
    loRaCom->send(buildResponsePacket(receivedPacket));
}
```

#### Correction 2 — Verrouillage du port de débogage SWD

Le débogueur matériel doit être **verrouillé en production** via les fuses du SAMD21 (`BOOTPROT` et `NVM USER ROW`). Cette opération doit être ajoutée au script de provisionnement d'usine (`init.cpp`) :

```cpp
// À ajouter dans init.cpp après provisionnement
// Verrouille l'accès SWD en écriture (irréversible sur le chip)
NVMCTRL->CTRLB.bit.MANW = 1;
// Configurer le Security Bit (SB) dans NVM User Row
// Empêche l'accès en lecture/écriture via DAP/SWD
```

> ⚠️ Cette opération est **irréversible** sur chaque unité. Elle doit être intégrée dans la chaîne de production.

#### Correction 3 — Rotation courte des tokens Hub

La durée de validité du token Hub (actuellement stocké en RAM avec une expiration de 8h) doit être **réduite à 1 heure** et le token ne doit **jamais être persisté en flash**. La re-authentification par challenge ECDSA est rapide (~2 échanges HTTPS) et doit être effectuée à chaque cycle de collecte.

#### Correction 4 — Rate limiting sur l'API backend

Ajouter un middleware de limitation de débit pour prévenir les injections massives de données falsifiées :

```python
# backend/app/main.py
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

# Sur les routes d'ingestion de données :
@router.post("/{node_uuid}/data")
@limiter.limit("60/minute")  # Max 60 insertions/min par IP
async def add_data_route(...):
    ...
```

#### Correction 5 — Validation stricte des données capteurs

La route `POST /node/{uuid}/data` accepte actuellement un `payload: dict` sans contrainte. Elle doit valider les plages de valeurs :

```python
class NodeDataCreateDto(BaseModel):
    n: int = Field(..., ge=0, le=9999, description="Azote mg/kg")
    p: int = Field(..., ge=0, le=9999, description="Phosphore mg/kg")
    k: int = Field(..., ge=0, le=9999, description="Potassium mg/kg")
    t: float = Field(..., ge=-40, le=80, description="Température °C")
    h: float = Field(..., ge=0, le=100, description="Humidité %")
    ph: float = Field(..., ge=0, le=14, description="pH")
```

#### Correction 6 — Détection d'anomalies statistiques

Mettre en place une détection automatique des déviations statistiques :

- Si une mesure dépasse **3 écarts-types** par rapport à la moyenne des 30 dernières mesures du même capteur → alerte automatique à l'utilisateur
- Si un Hub soumet des données pour un Node **sans que ce Hub ait envoyé un broadcast enregistré** → rejet et alerte

### 4.3 Plan de renforcement à long terme

```
COURT TERME (0–3 mois)
├── ✅ Chiffrement HMAC-SHA256 des paquets LoRa (firmware v2.0)
├── ✅ Verrouillage SWD en production
├── ✅ Rotation des tokens Hub à chaque cycle
├── ✅ Rate limiting API
├── ✅ Validation stricte des payloads capteurs
└── ✅ Procédure de notification incidents (ENISA/CNIL)

MOYEN TERME (3–6 mois)
├── Mise en place d'un SBOM (Software Bill of Materials) pour le CRA
├── Audit de sécurité externe (pentest) par un prestataire certifié PASSI
├── Programme de bug bounty (HackerOne ou Intigriti)
├── Chiffrement AES-128 bout en bout des payloads LoRa
├── Détection d'anomalies statistiques sur les données capteurs
└── Mise à jour OTA (Over The Air) sécurisée du firmware Hub/Node

LONG TERME (6–18 mois)
├── Certification du produit selon le schéma EUCC (CRA Classe I)
├── SOC 2 Type II pour le backend cloud
├── Architecture Zero Trust pour les communications IoT
├── Rotation automatique des clés ECDSA par Hub (renouvellement annuel)
└── Journalisation immuable des accès et des modifications de données (audit trail)
```

### 4.4 Formation des employés

L'incident révèle des lacunes dans la **culture sécurité** d'AgriSense. Un plan de formation doit être déployé à tous les niveaux :

| Population | Formation | Fréquence |
|---|---|---|
| **Développeurs** | OWASP Top 10 IoT, secure coding C++/Python, threat modeling | Annuelle + onboarding |
| **Équipe produit** | Principles of Security by Design, CRA requirements, GDPR by design | Semestrielle |
| **Techniciens terrain** | Sécurité physique des équipements, procédures d'installation sécurisée, signalement d'anomalies | Annuelle |
| **Direction** | Gestion de crise cyber, obligations légales CRA/RGPD, communication de crise | Annuelle |
| **Tous** | Phishing, ingénierie sociale, bonnes pratiques mots de passe | Trimestrielle (micro-formations) |

Désigner un **RSSI** (Responsable de la Sécurité des Systèmes d'Information) à temps plein ou faire appel à un vCISO (RSSI externalisé), compte tenu de la taille de la structure.

### 4.5 Synthèse des vulnérabilités et corrections

| # | Vulnérabilité | Criticité | Correction |
|---|---|---|---|
| V1 | Communication LoRa non chiffrée et non authentifiée | 🔴 Critique | HMAC-SHA256 par paquet |
| V2 | Port SWD déverrouillé sur les Hubs déployés | 🔴 Critique | Verrouillage SWD en usine |
| V3 | Token JWT Hub à longue durée de vie (~8h) | 🟠 Élevé | Rotation à chaque cycle (1h) |
| V4 | Absence de rate limiting sur l'API | 🟠 Élevé | Middleware slowapi |
| V5 | Payload capteurs non validé (dict libre) | 🟠 Élevé | Pydantic avec plages métier |
| V6 | Absence de détection d'anomalies de données | 🟡 Moyen | Alertes statistiques automatiques |
| V7 | Absence de procédure de notification d'incident | 🟡 Moyen | Procédure CRA/RGPD formalisée |
| V8 | Pas de mise à jour firmware OTA sécurisée | 🟡 Moyen | OTA avec signature ECDSA |

---

> **Conclusion**
>
> L'attaque GreenPoison met en lumière un paradoxe courant dans les startups IoT : des mécanismes de sécurité sophistiqués ont été mis en place côté backend (ECDSA, rotation de tokens, Argon2) tandis que la **couche de communication radio**, physiquement accessible en terrain ouvert, est restée non protégée. La sécurité d'un système IoT est aussi forte que son **maillon le plus faible**.
>
> Le Cyber Resilience Act impose désormais une approche holistique : chaque composant du système, du firmware embarqué à l'API cloud, doit faire l'objet d'une analyse de risque documentée et d'une correction proactive des vulnérabilités identifiées.
