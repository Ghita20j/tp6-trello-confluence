# Advanced Fun App

TP du 15/12/2026 : fonctionnalités avancées sous Flutter (micro, caméra, GPS, Maps, Bluetooth, NFC).

## But

Être capable d'intégrer des fonctionnalités avancées dans une application Flutter.

## Conception

L'écran principal contient :

- un **Drawer** : en-tête de profil, puis Micro, Caméra, GPS, Maps, Bluetooth et NFC ;
- une **BottomNavigationBar** (BNB) à 4 onglets : Accueil, Caméra, Maps, Profil.

| Fonctionnalité | Package | Ce que fait la page |
|---|---|---|
| Micro | `record`, `audioplayers`, `path_provider` | Enregistre un son et le réécoute |
| Caméra | `image_picker` | Prend une photo ou en choisit une dans la galerie |
| GPS | `geolocator` | Affiche latitude, longitude, altitude et précision |
| Maps | `flutter_map`, `latlong2` | Affiche OpenStreetMap et la position (sans clé API) |
| Bluetooth | `flutter_blue_plus` | Liste les appareils BLE à proximité |
| NFC | `nfc_manager` | Lit l'identifiant d'un tag |

## Structure

```
lib/
  main.dart                      point d'entrée
  features.dart                  liste des 6 fonctionnalités
  widgets/app_drawer.dart        Drawer
  services/location_service.dart position et permissions (GPS + Maps)
  pages/
    home_shell.dart              AppBar, Drawer, BNB
    micro_page.dart
    camera_page.dart
    gps_page.dart
    maps_page.dart
    bluetooth_page.dart
    nfc_page.dart
```

## Installation

1. Créer le projet :

```bash
flutter create advanced_fun_app --org com.ghitajourane
cd advanced_fun_app
```

2. Ajouter les packages :

```bash
flutter pub add record audioplayers path_provider image_picker geolocator flutter_map latlong2 flutter_blue_plus nfc_manager
```

3. Copier `lib/`, `test/`, `android/` et `README.md` dans le projet en remplaçant les fichiers existants.

4. Lancer sur un téléphone Android :

```bash
flutter run
```

## Permissions Android

Elles sont déclarées dans `android/app/src/main/AndroidManifest.xml` : `INTERNET`, `RECORD_AUDIO`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT` et `NFC`.

## Test

Le Bluetooth et le NFC demandent un vrai téléphone. Sur Android 11 et moins, la localisation doit être activée pour le scan Bluetooth. L'application est configurée pour Android uniquement.
