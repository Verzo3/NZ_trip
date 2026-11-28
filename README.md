# Road trip Nouvelle-Zélande – application téléphone (PWA)

Carte interactive + planning, installable sur téléphone et utilisable **hors ligne**.

## Mettre en ligne (GitHub Pages)
1. Dans le dépôt `Verzo3/NZ_trip` : *Add file → Upload files*, glisser **tout le contenu** de ce dossier
   (`index.html`, `manifest.webmanifest`, `sw.js`, dossier `icons/`) à la racine, puis *Commit changes*.
2. *Settings → Pages* : Source = « Deploy from a branch », branche `main`, dossier `/ (root)`, *Save*.
3. Après ~1 minute : `https://verzo3.github.io/NZ_trip/`

## Installer sur le téléphone
- iPhone (Safari) : Partager → « Sur l'écran d'accueil ».
- Android (Chrome) : menu ⋮ → « Installer l'application ».
Ouvre-la une fois avec du réseau : elle fonctionne ensuite sans connexion (important en Nouvelle-Zélande dans les zones sans réseau).

## Tes modifications
Elles sont enregistrées **sur l'appareil** (stockage du navigateur), pas partagées entre téléphones.
Menu **Sauvegarde** : exporter / importer un fichier .json (pour transférer entre appareils ou sauvegarder), ou revenir au planning d'origine.

## Notes
- Un dépôt public rend l'itinéraire public. Pour le garder privé : dépôt privé + Pages (selon ton offre GitHub) ou simple hébergement du dossier ailleurs.
- Pour publier une mise à jour : remplacer les fichiers et changer `VERSION` dans `sw.js`.
