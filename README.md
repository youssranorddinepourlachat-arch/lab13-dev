# MapApplication - Suivi de Géolocalisation Temps Réel
analyste : Youssra Norddine

MapApplication est une application Android qui permet de suivre la position d'un appareil en temps réel, d'enregistrer ces données dans une base MySQL via une API PHP, et de visualiser l'historique des déplacements sur une carte interactive OpenStreetMap.

## 🚀 Fonctionnalités

*   **Suivi GPS en temps réel** : collecte automatique de la latitude, longitude, altitude et précision.
*   **Envoi automatique** : transmission des coordonnées à un serveur distant via Volley.
*   **Identification unique** : utilisation de l'identifiant `ANDROID_ID` pour distinguer chaque appareil.
*   **Carte interactive** : affichage des positions enregistrées sur une carte OpenStreetMap via OSMDroid.
*   **Test local sécurisé** : configuration adaptée pour les tests sur serveur local (`10.0.2.2`).

## 🛠️ Technologies utilisées

*   **Android (Java)** : langage principal du projet.
*   **OSMDroid** : solution open-source pour l'affichage cartographique.
*   **Volley** : gestion performante des requêtes HTTP.
*   **PHP (PDO)** : backend API sécurisé pour l'insertion et la lecture des données.
*   **MySQL** : stockage relationnel des positions.

## 📋 Prérequis

1.  **Android Studio** (version Jellyfish ou plus récente recommandée).
2.  **XAMPP** ou **WAMP** pour exécuter le serveur local.
3.  Un **émulateur Android** ou un appareil physique avec le GPS activé.

## ⚙️ Installation

### 1. Configuration du backend (PHP/MySQL)

1.  Lancez **XAMPP** (Apache et MySQL).
2.  Ouvrez **phpMyAdmin** et créez la base de données `map_project`.
3.  Importez `backend/database.sql` pour créer la table `positions`.
4.  Placez les fichiers PHP du dossier `backend/` dans `C:\xampp\htdocs\map_project\`.

### 2. Configuration du projet Android

1.  Ouvrez le projet dans **Android Studio**.
2.  Attendez la synchronisation automatique de Gradle (via `libs.versions.toml`).
3.  **Remarque** : l'application utilise `http://10.0.2.2/`, qui représente le `localhost` de votre machine depuis l'émulateur.

## 📱 Utilisation

1.  Lancez l'application sur l'appareil ou l'émulateur.
2.  **Permissions** : autorisez l'accès à la localisation au premier démarrage.
3.  **Suivi** : l'application envoie la position toutes les minutes si le déplacement excède 150 m.
4.  **Visualisation** : appuyez sur **"Afficher La Map"** pour consulter les marqueurs stockés en base.

## 🏗️ Architecture des fichiers

```text
MapApplication/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/mapapplication/
│   │   │   ├── MainActivity.java      # Logique de suivi et d'envoi
│   │   │   └── GoogleMapActivity.java # Affichage de la carte
│   │   └── res/
│   │       ├── layout/                # Fichiers XML d'interface
│   │       └── drawable/              # Icônes et marqueurs
├── backend/
│   ├── database.sql                   # Schéma MySQL
│   ├── createPosition.php             # API d'insertion
│   └── getPosition.php                # API de récupération
└── gradle.properties                  # Configuration AndroidX/Jetifier
```

## 🔒 Sécurité et optimisation

*   **AndroidX** : compatibilité avec les dernières normes Android.
*   **Jetifier** : activé pour prendre en charge les bibliothèques plus anciennes.
*   **Permissions runtime** : gestion sécurisée du GPS selon Android 6.0+.

## Aperçu

<img width="500" height="926" alt="13" src="https://github.com/user-attachments/assets/69cd1a24-3dc4-4d5e-80e6-783db9153470" />
