# Manuel Utilisateur — Soil Kingdom

## Table des matières

1. [Présentation générale](#1-présentation-générale)
2. [Matériel requis](#2-matériel-requis)
3. [Installation et configuration](#3-installation-et-configuration)
   - 3.1 [Création d'un compte](#31-création-dun-compte)
   - 3.2 [Connexion à l'application](#32-connexion-à-lapplication)
   - 3.3 [Ajout d'un Hub](#33-ajout-dun-hub)
   - 3.4 [Ajout d'un capteur (Node)](#34-ajout-dun-capteur-node)
   - 3.5 [Configuration d'un capteur](#35-configuration-dun-capteur)
4. [Utilisation de l'application](#4-utilisation-de-lapplication)
   - 4.1 [Tableau de bord](#41-tableau-de-bord)
   - 4.2 [Mon Royaume (carte interactive)](#42-mon-royaume-carte-interactive)
   - 4.3 [Historique et statistiques](#43-historique-et-statistiques)
   - 4.4 [Gestion des Hubs](#44-gestion-des-hubs)
   - 4.5 [Profil et paramètres](#45-profil-et-paramètres)
5. [Dépannage](#5-dépannage)
6. [Glossaire](#6-glossaire)

---

## 1. Présentation générale

**Soil Kingdom** est une plateforme IoT dédiée à la surveillance agronomique du sol. Elle vous permet de monitorer en temps réel la composition et l'état de votre sol depuis une application mobile, grâce à un réseau de capteurs connectés.

### Fonctionnalités principales

| Fonctionnalité | Description |
|---|---|
| **Tableau de bord** | Vue synthétique des indicateurs clés de votre jardin |
| **Carte interactive** | Localisation géographique de tous vos capteurs |
| **Historique** | Graphiques d'évolution des mesures dans le temps |
| **Gestion des Hubs** | Ajout et configuration de vos passerelles WiFi/LoRa |
| **Conseils agronomiques** | Recommandations personnalisées basées sur vos données |

### Indicateurs mesurés

Les capteurs Soil Kingdom mesurent six paramètres agronomiques :

| Indicateur | Unité | Description |
|---|---|---|
| **N** – Azote | mg/kg | Nutriment essentiel à la croissance des feuilles |
| **P** – Phosphore | mg/kg | Favorise le développement racinaire et la floraison |
| **K** – Potassium | mg/kg | Renforce la résistance des plantes |
| **Humidité** | % | Taux d'humidité du sol |
| **Température** | °C | Température du sol |
| **pH** | 0–14 | Acidité ou basicité du sol |

### Architecture du système

```
Capteurs RS485 Modbus
    → Node (Arduino MKR WAN 1310) — émission LoRa
        → Hub (Arduino MKR WiFi 1010) — réception LoRa → envoi HTTPS
            → Backend API
                → Application mobile
```

---

## 2. Matériel requis

Avant de commencer, assurez-vous de disposer des éléments suivants :

- **1 Hub Soil Kingdom** (passerelle WiFi/LoRa — Arduino MKR WiFi 1010)
- **1 ou plusieurs Nodes Soil Kingdom** (capteurs sol LoRa — Arduino MKR WAN 1310)
- **Un smartphone** iOS ou Android avec l'application Soil Kingdom installée
- **Un réseau WiFi** avec accès à Internet (2,4 GHz recommandé)
- **La permission Bluetooth** activée sur votre smartphone (pour l'appairage des Hubs et Nodes)

---

## 3. Installation et configuration

### 3.1 Création d'un compte

<img src="../img/captures/ecran-accueil.jpg" alt="Écran d'accueil" width="300"/>

1. Ouvrez l'application Soil Kingdom.
2. Sur l'écran d'accueil, appuyez sur **Créer un compte**.
3. Renseignez les champs suivants :
   - **Prénom**
   - **Nom**
   - **Adresse e-mail**
   - **Mot de passe** *(8 caractères minimum, avec au moins une majuscule, une minuscule et un chiffre)*
4. Appuyez sur **S'inscrire** pour valider.

<img src="../img/captures/signup.jpg" alt="Écran d'inscription" width="300"/>

> 💡 Conservez vos identifiants en lieu sûr. Ils vous serviront pour vous reconnecter sur un nouveau téléphone.

---

### 3.2 Connexion à l'application

<img src="../img/captures/login.jpg" alt="Écran de connexion" width="300"/>

1. Ouvrez l'application.
2. Entrez votre **adresse e-mail** et votre **mot de passe**.
3. Appuyez sur **Se connecter**.

**Mot de passe oublié ?**

1. Sur l'écran de connexion, appuyez sur **Mot de passe oublié**.
2. Entrez votre adresse e-mail.
3. Suivez les instructions reçues par e-mail pour réinitialiser votre mot de passe.

<img src="../img/captures/forgot-password.jpg" alt="Mot de passe oublié" width="300"/>

---

### 3.3 Ajout d'un Hub

Le **Hub** est la passerelle qui reçoit les données de vos capteurs LoRa et les transmet au serveur via WiFi.

<img src="../img/captures/hubs_screen.jpg" alt="Liste des Hubs" width="300"/>

1. Depuis l'onglet **Hubs** de la barre de navigation, appuyez sur l'icône **+** en haut à droite.
2. L'application lance un scan Bluetooth. **Assurez-vous que le Hub est allumé et que le Bluetooth est activé sur votre téléphone.**
3. Votre Hub apparaît dans la liste. Appuyez dessus pour lancer l'appairage.
4. Une fois connecté, la boîte de dialogue de **configuration WiFi** s'affiche. Saisissez :
   - **Nom du réseau WiFi** (SSID)
   - **Mot de passe WiFi**

5. Appuyez sur **Confirmer**. Le Hub se connecte au réseau WiFi.
6. Votre Hub apparaît maintenant dans la liste avec le statut **En ligne**.

> ⚠️ Si le Hub ne s'affiche pas, assurez-vous qu'il est correctement alimenté et que vous êtes à moins de 5 mètres de lui lors de l'appairage Bluetooth.

---

### 3.4 Ajout d'un capteur (Node)

Un **Node** est le dispositif qui prélève les mesures du sol et les envoie au Hub via LoRa.

1. Dans l'onglet **Hubs**, appuyez sur le Hub auquel vous souhaitez associer le capteur.

<img src="../img/captures/hub_info.jpg" alt="Détail d'un Hub" width="300"/>

2. Appuyez sur **Ajouter un capteur**.
3. L'application lance un scan Bluetooth. **Assurez-vous que le Node est allumé et positionné à proximité.**
4. Sélectionnez votre Node dans la liste. L'appairage s'effectue automatiquement.
5. Le capteur apparaît maintenant dans la liste du Hub.

---

### 3.5 Configuration d'un capteur

Après avoir ajouté un capteur, vous pouvez le personnaliser :

1. Dans le détail d'un Hub, appuyez sur l'icône **Modifier** à côté du capteur.

<img src="../img/captures/update_node.jpg" alt="Édition d'un capteur" width="300"/>

2. Renseignez les informations suivantes :
   - **Nom du capteur** *(ex. : "Zone potager Nord")*
   - **Type de plantation** *(ex. : Tomates, Carottes…)*
   - **Position GPS** *(latitude / longitude, pour l'affichage sur la carte)*
3. Appuyez sur **Enregistrer** pour valider.

---

## 4. Utilisation de l'application

L'application est organisée en **5 onglets** accessibles depuis la barre de navigation en bas de l'écran.

### 4.1 Tableau de bord

<img src="../img/captures/dashboard.jpg" alt="Tableau de bord" width="300"/>

L'onglet **Accueil** est votre vue principale. Il affiche :

- **Le nom de votre jardin** et le nombre de capteurs actifs
- **3 tuiles de métriques** clés (humidité, pH, température…)
- **Un conseil agronomique** personnalisé basé sur les dernières mesures
- **La liste des capteurs actifs** avec leur statut
- **Deux boutons d'accès rapide** :
  - **Voir mon royaume** → accède à la carte interactive
  - **Historique** → accède aux graphiques d'évolution

> 💡 Les tuiles de métriques affichent les dernières valeurs reçues. Si un capteur est hors ligne, la valeur peut ne pas être à jour.

---

### 4.2 Mon Royaume (carte interactive)

<img src="../img/captures/map.jpg" alt="Carte interactive" width="300"/>

L'onglet **Carte** affiche une carte interactive avec la position de tous vos capteurs.

#### Rechercher une adresse

1. Saisissez une adresse dans la barre de recherche.
2. Appuyez sur **OK** ou sur la touche Entrée du clavier.
3. La carte se recentre sur l'adresse trouvée.

#### Me localiser

Appuyez sur l'icône **Localisation** (à droite de la barre de recherche) pour centrer la carte sur votre position GPS actuelle.

> L'application vous demandera la permission d'accéder à votre localisation si ce n'est pas déjà autorisé.

#### Interagir avec un capteur

1. Appuyez sur un marqueur de capteur sur la carte pour le sélectionner.
2. La liste des capteurs en bas de l'écran met en surbrillance le capteur sélectionné.

---

### 4.3 Historique et statistiques

<img src="../img/captures/history.jpg" alt="Historique" width="300"/>

L'onglet **Historique** vous permet de consulter l'évolution des mesures dans le temps.

#### Filtres disponibles

| Filtre | Options |
|---|---|
| **Capteur** | Sélectionner un capteur spécifique |
| **Période** | 7 jours, 14 jours, 30 jours, personnalisée |
| **Métrique** | Humidité, pH, NPK (Azote/Phosphore/Potassium) |

#### Utiliser les filtres

1. En haut de l'écran, sélectionnez le **capteur** à analyser.
2. Choisissez la **période** souhaitée. Pour une plage personnalisée, sélectionnez **Personnalisée** et renseignez les dates de début et de fin.
3. Choisissez la **métrique** à afficher sur le graphique.

#### Lire le graphique

- L'**axe horizontal** représente le temps.
- L'**axe vertical** représente la valeur de la métrique sélectionnée.
- Les **cartes de statistiques** en bas du graphique affichent les valeurs min, max et moyenne.

> 💡 Tirez vers le bas sur l'écran pour rafraîchir les données.

---

### 4.4 Gestion des Hubs

<img src="../img/captures/hub_info.jpg" alt="Gestion des Hubs" width="300"/>

L'onglet **Hubs** liste toutes vos passerelles et les capteurs qui leur sont associés.

#### Actions disponibles sur un Hub

| Action | Comment y accéder |
|---|---|
| Voir les capteurs associés | Appuyer sur la tuile du Hub |
| Configurer le WiFi | Menu contextuel → *Configurer WiFi* |
| Reconfigurer le Hub | Menu WiFi → *Reconfigurer* |
| Supprimer le Hub | Menu contextuel → *Supprimer* |

#### Détail d'un Hub

En appuyant sur un Hub, vous accédez à sa page de détail qui affiche :

- Le **statut de connexion** WiFi et LoRa
- La liste des **capteurs associés** avec leurs dernières mesures (humidité, température, pH, NPK)
- La **position GPS** de chaque capteur
- Les boutons pour **ajouter**, **modifier** ou **supprimer** un capteur

#### Modifier la configuration WiFi

1. Sur la tuile du Hub, appuyez sur le menu **···** (ou sur l'icône WiFi).
2. Sélectionnez **Configurer WiFi**.
3. Modifiez le SSID et/ou le mot de passe.
4. Appuyez sur **Confirmer**.

---

### 4.5 Profil et paramètres

<img src="../img/captures/profile-page.jpg" alt="Profil" width="300"/>

L'onglet **Profil** vous permet de gérer votre compte et les préférences de l'application.

#### Modifier vos informations personnelles

1. Appuyez sur la section **Informations personnelles**.
2. Modifiez votre **prénom**, **nom** ou **adresse e-mail**.
3. Confirmez en appuyant sur **Enregistrer**.

#### Changer votre mot de passe

1. Appuyez sur **Changer le mot de passe**.
2. Saisissez votre **nouveau mot de passe** *(8 caractères minimum, majuscule, minuscule, chiffre)*.
3. Confirmez en appuyant sur **Enregistrer**.

#### Paramètres de l'application

| Paramètre | Description |
|---|---|
| **Thème** | Basculer entre le mode clair ☀️ et le mode sombre 🌙 |
| **Notifications** | Activer ou désactiver les alertes push |
| **Langue** | Français / English |

#### Consulter les CGU

Appuyez sur **Conditions Générales d'Utilisation** pour lire les conditions d'utilisation de Soil Kingdom.

#### Se déconnecter

Appuyez sur **Se déconnecter** en bas de l'écran de profil pour mettre fin à votre session.

---

## 5. Dépannage

### Le Hub ne s'affiche pas lors du scan Bluetooth

- Vérifiez que le Hub est **allumé** et **alimenté**.
- Assurez-vous d'être à **moins de 5 mètres** du Hub.
- Vérifiez que le **Bluetooth est activé** sur votre smartphone.
- Redémarrez le Hub en le débranchant puis en le rebranchant.

### Le Hub est hors ligne

- Vérifiez que le réseau WiFi configuré est **disponible et fonctionnel**.
- Contrôlez que le **mot de passe WiFi** saisi lors de la configuration est correct. Si ce n'est pas le cas, reconfigurez le Hub (voir [4.4 — Modifier la configuration WiFi](#44-gestion-des-hubs)).
- Vérifiez que le Hub est dans la **plage de couverture WiFi**.

### Un capteur n'envoie plus de données

- Vérifiez que le Node est **allumé** et à **portée LoRa du Hub** (jusqu'à plusieurs centaines de mètres en extérieur).
- Vérifiez que le Hub est **en ligne** (voir point précédent).
- Contrôlez que les **sondes RS485** du Node sont correctement enfoncées dans le sol.

### Les données affichées semblent incorrectes

- Le Node envoie des mesures toutes les **10 secondes**. Si les valeurs sont anciennes, attendez quelques instants et rafraîchissez l'écran.
- Vérifiez que les sondes sont enfoncées dans la **zone de mesure souhaitée** et non dans un sol atypique (gravier, plastique…).
- Si une valeur est affichée comme `null`, le capteur associé à ce paramètre est peut-être absent ou défectueux.

### Impossible de se connecter à l'application

- Vérifiez votre **connexion Internet**.
- Vérifiez que l'**adresse e-mail et le mot de passe** sont corrects.
- Si vous avez oublié votre mot de passe, utilisez la fonctionnalité **Mot de passe oublié** (voir [3.2](#32-connexion-à-lapplication)).

---

## 6. Glossaire

| Terme | Définition |
|---|---|
| **Hub** | Passerelle WiFi/LoRa. Reçoit les données des Nodes via LoRa et les envoie au serveur via WiFi. |
| **Node** | Capteur de sol LoRa. Lit les sondes RS485 Modbus et transmet les mesures au Hub. |
| **LoRa / LoRaWAN** | Protocole radio longue portée et faible consommation utilisé pour la communication entre Nodes et Hub. |
| **RS485 Modbus** | Protocole de communication filaire utilisé entre le Node et les sondes physiques. |
| **NPK** | Azote (N), Phosphore (P), Potassium (K) — les trois macronutriments essentiels du sol. |
| **pH** | Mesure de l'acidité du sol (0 = très acide, 7 = neutre, 14 = très basique). Valeur idéale pour la plupart des cultures : 6,0–7,0. |
| **IoT** | Internet des Objets (*Internet of Things*) — réseau d'objets physiques connectés. |
| **Bluetooth BLE** | Technologie Bluetooth basse consommation utilisée pour l'appairage initial des Hubs et Nodes. |
