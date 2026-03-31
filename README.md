# 🌬️ AirQuality Pulse

> Application Flutter de cartographie interactive de la qualité de l'air — Mini Projet Cross-Plateforme

---

## 📋 Présentation

**AirQuality Pulse** est une application mobile Flutter qui permet de surveiller en temps réel la qualité de l'air via l'API AQICN (World Air Quality Index), avec une prédiction locale basée sur un modèle TFLite.

---

## 🏗️ Architecture & Structure

```
lib/
├── core/
│   ├── constants/         # Couleurs, strings, endpoints API
│   ├── errors/            # Exceptions + Failures (Either pattern)
│   ├── network/           # Dio client + AuthInterceptor JWT
│   ├── router/            # GoRouter avec guard d'authentification
│   └── theme/             # ThemeData Material 3 (light + dark)
├── features/
│   ├── auth/              # Login, Register, Google SSO
│   │   ├── providers/     # AuthNotifier (Riverpod AsyncNotifier)
│   │   ├── repositories/  # AuthRepository (Dio + JWT)
│   │   ├── screens/       # LoginScreen, RegisterScreen
│   │   └── widgets/       # AuthTextField, GoogleSignInButton
│   ├── map/               # Carte interactive AQI
│   │   ├── providers/     # AqiNotifier, AqiSearchNotifier
│   │   ├── repositories/  # AqiRepository (aqicn.org + Hive cache)
│   │   ├── screens/       # MapScreen (flutter_map + OpenStreetMap)
│   │   └── widgets/       # AqiMarker, AqiBottomSheet, MapSearchBar
│   ├── dashboard/         # Graphiques historiques
│   │   ├── screens/       # DashboardScreen (fl_chart LineChart)
│   │   └── widgets/       # AqiGauge, StatCard
│   ├── prediction/        # IA locale TFLite
│   │   ├── providers/     # PredictionNotifier
│   │   ├── services/      # PredictionService (TFLite + heuristique)
│   │   └── screens/       # PredictionScreen
│   └── settings/          # Thème, langue, notifications
│       ├── providers/     # ThemeModeNotifier, LocaleNotifier
│       └── screens/       # SettingsScreen
├── models/                # AqiData (Hive), UserModel, PredictionResult
├── services/              # StorageService, LocationService, ConnectivityService
├── widgets/               # AqiCard, MainShell, AppSnackbar, LoadingOverlay
└── l10n/                  # i18n: fr, en, ar
```

---

## ✅ Obligations techniques couvertes

| Critère                   | Implémentation                                                                 |
|---------------------------|--------------------------------------------------------------------------------|
| **Riverpod**              | `AsyncNotifierProvider` pour Auth, AQI, Prediction + `StateNotifierProvider` pour Settings |
| **API REST**              | `aqicn.org` (AQI temps réel) + backend propre (auth JWT) via Dio               |
| **Persistance**           | **Hive** (historique AQI offline, 100 entrées max) + **SharedPreferences** (JWT, thème, langue) |
| **Auth**                  | Formulaire email/password + Google SSO + JWT avec refresh automatique          |
| **Gestion d'erreurs**     | Timeout, NetworkException, offline fallback vers cache Hive                    |
| **Offline**               | Bannière offline + affichage données cachées si pas de réseau                  |
| **IA/TFLite** *(bonus)*   | `PredictionService` — modèle local + fallback heuristique                      |
| **Multilingue**           | `flutter_localizations` — Français / English / العربية                         |
| **Dark mode**             | `ThemeData` complet light + dark + `ThemeModeNotifier`                         |
| **Graphiques**            | `fl_chart` — LineChart AQI historique avec gradient + seuils                   |
| **Carte**                 | `flutter_map` + OpenStreetMap (100% gratuit, sans clé API)                     |

---

## 🚀 Installation & Lancement

### Prérequis
- Flutter SDK `>=3.3.0`
- Dart `>=3.3.0`
- Android Studio / VS Code
- Token API gratuit : [aqicn.org/data-platform/token](https://aqicn.org/data-platform/token)

### Étapes

```bash
# 1. Cloner le projet
git clone https://github.com/votre-repo/airquality_pulse.git
cd airquality_pulse

# 2. Configurer les clés API
# Modifier lib/core/constants/api_constants.dart :
#   static const String aqiToken = 'VOTRE_TOKEN_AQICN';
#   static const String backendBaseUrl = 'https://votre-backend.com/api/v1';

# 3. Installer les dépendances
flutter pub get

# 4. Générer les fichiers Hive + JSON serialization
dart run build_runner build --delete-conflicting-outputs

# 5. Lancer l'application
flutter run
```

### Variables d'environnement à configurer

```dart
// lib/core/constants/api_constants.dart
static const String aqiToken = 'TOKEN_AQICN';       // Obligatoire
static const String backendBaseUrl = 'URL_BACKEND';  // Obligatoire
static const String weatherApiKey = 'OWM_KEY';       // Optionnel (TFLite)
```

---

## 📦 Packages principaux

| Package                 | Usage                              |
|-------------------------|------------------------------------|
| `flutter_riverpod`      | State management                   |
| `go_router`             | Navigation déclarative             |
| `dio`                   | HTTP client + intercepteurs        |
| `flutter_map`           | Carte OpenStreetMap                |
| `fl_chart`              | Graphiques AQI                     |
| `hive_flutter`          | Persistance locale offline         |
| `shared_preferences`    | JWT, thème, langue                 |
| `geolocator`            | GPS localisation                   |
| `google_sign_in`        | Auth Google SSO                    |
| `tflite_flutter`        | Prédiction IA locale               |
| `connectivity_plus`     | Détection réseau                   |
| `percent_indicator`     | Gauge AQI circulaire               |

---

## 🤖 Modèle IA TFLite (Bonus)

Le modèle est entraînable avec scikit-learn à partir de données AQI historiques :

```python
# scripts/train_model.py
import numpy as np
from sklearn.ensemble import RandomForestClassifier
import tensorflow as tf

# Features: [température, humidité, vent, aqi_j-1, aqi_j-2, aqi_j-3]
# Label: 1 si AQI demain > 100 (pollué), 0 sinon

model = RandomForestClassifier(n_estimators=50, max_depth=5)
model.fit(X_train, y_train)

# Export vers TFLite
converter = tf.lite.TFLiteConverter.from_keras_model(keras_model)
tflite_model = converter.convert()

with open('assets/models/aqi_predictor.tflite', 'wb') as f:
    f.write(tflite_model)
```

Sans modèle `.tflite` dans les assets, le service utilise automatiquement une **heuristique** basée sur la moyenne des 3 dernières mesures AQI.

---

## 🧪 Tests

```bash
# Lancer tous les tests
flutter test

# Tests unitaires uniquement
flutter test test/aqi_data_test.dart
flutter test test/prediction_service_test.dart

# Tests widgets
flutter test test/login_screen_test.dart
```

---

## 📱 Fonctionnalités

### Carte AQI
- 🗺️ Carte OpenStreetMap interactive (flutter_map)
- 📍 Marqueurs colorés selon l'indice AQI (vert → rouge → violet)
- 🔍 Recherche de stations par ville (avec debounce 500ms)
- 📄 Bottom sheet détaillé par station (PM2.5, PM10, O₃, NO₂, SO₂, CO)
- 📡 Bannière offline si pas de réseau

### Dashboard
- 🎯 Gauge circulaire AQI animée
- 📊 Graphique historique 7 jours (LineChart fl_chart)
- 🌡️ Données météo (température, humidité, vent)
- 🔄 Pull-to-refresh

### Prédiction IA
- 🧠 Inférence locale TFLite (sans coût API)
- 📈 Probabilité de pollution pour J+1
- 💡 Recommandations personnalisées
- ⚙️ Fallback heuristique si modèle absent

### Authentification
- 📧 Email/Mot de passe avec validation complète
- 🔐 Google SSO
- 🔑 JWT avec refresh automatique
- 💾 Session persistante via SharedPreferences

### Paramètres
- 🌙 Thème Clair / Sombre / Système
- 🌍 Multilingue : Français, English, العربية
- 🔔 Alertes AQI avec seuil configurable
- 👤 Profil utilisateur

---

## 📐 Grille de notation

| Critère            | Points | Éléments couverts                                           |
|--------------------|--------|-------------------------------------------------------------|
| Architecture       | /4     | Riverpod AsyncNotifier, structure features/core, clean code |
| UI / UX            | /4     | Material 3, responsive, loading states, dark mode, snackbars|
| Data & API         | /6     | aqicn.org, JWT, Hive offline, fl_chart, TFLite, i18n        |
| Démo & maîtrise    | /6     | README, tests unitaires, code documenté                     |

---

## 👨‍💻 Auteur

Projet réalisé dans le cadre du module **Développement Mobile Cross-Plateforme (Flutter)**.

---

*Données AQI fournies par [aqicn.org](https://aqicn.org) — World Air Quality Index Project*
#   a i r q u a l i t y  
 