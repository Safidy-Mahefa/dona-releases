<div align="center">

<img src="assets/logo.png" alt="Logo de DONA" width="120">

# DONA

**Un lecteur de musique avec un visualiseur intégré.**

[![Dernière version](https://img.shields.io/github/v/release/Safidy-Mahefa/dona-releases?label=version&color=2f7d6d)](https://github.com/Safidy-Mahefa/dona-releases/releases/latest)
![Windows 64 bits](https://img.shields.io/badge/Windows-64%20bits-0078D6)
![Fait à Madagascar](https://shields.io)
?logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA5MDAgNjAwIj48cGF0aCBmaWxsPSIjMDA3ZTNhIiBkPSJNMCAwaDkwMHY2MDBIMHoiLz48cGF0aCBmaWxsPSIjZmMzZDMyIiBkPSJNMCAwaDkwMHYzMDBIMHoiLz48cGF0aCBmaWxsPSIjZmZmIiBkPSJNMCAwaDMwMHY2MDBIMHoiLz48L3N2Zz4%3D


**Français** · [English](README.en.md)

[**Télécharger la dernière version**](https://github.com/Safidy-Mahefa/dona-releases/releases/latest)

</div>

> **À propos de ce dépôt.** Il publie les installateurs officiels et les notes de version de DONA. Le code source est privé.

<!-- Capture principale-->
<p align="center"><img src="assets/capture-principale.png" alt="DONA en lecture avec un visuel" width="860"></p>

## Présentation

DONA lit la musique et la met en images. Pendant qu'un morceau joue, des visuels réagissent au son : au rythme, aux basses, aux aigus.

C'est d'abord un lecteur de musique : on importe ses fichiers, on organise des playlists, on écoute. Le visualiseur est intégré. Chaque visuel est un preset, qu'on peut choisir, modifier, partager, puis exporter en vidéo.

DONA fonctionne entièrement sur l'ordinateur : aucun compte, aucune publicité, aucune donnée envoyée.

## Fonctionnalités

- **Lecteur et playlists.** Lecture des fichiers MP3, WAV, FLAC et OGG, avec playlists, égaliseur, réglage de la vitesse et marque-pages.
- **Visuels par calques et presets.** Une galerie de presets prêts à l'emploi. Chaque preset superpose des calques (fond, particules, spectre…) qui se règlent un par un.
- **Création de presets.** Modifier un preset, y ajouter une image ou une vidéo de fond, régler chaque paramètre. Les presets intégrés sont protégés : toute modification est enregistrée dans une copie, dans « Mes presets ».
- **Import et export de presets `.dona`.** Un fichier `.dona` contient un preset et ses médias. Il suffit de l'envoyer pour partager un visuel.
- **Export vidéo.** Rendu en MP4 jusqu'en 4K, avec des formats prêts pour YouTube, TikTok, Reels, Shorts, Instagram et X, en 24, 30 ou 60 images par seconde.
- **Interface en français et en anglais**, qui suit la langue de Windows, avec un thème clair ou sombre selon le réglage du système.

<!-- Captures : assets/capture-presets.png, assets/capture-edition.png, assets/capture-export.png -->
<p align="center">
  <img src="assets/capture-presets.png" alt="Galerie de presets" width="280">
  <img src="assets/capture-edition.png" alt="Édition d'un preset" width="280">
  <img src="assets/capture-export.png" alt="Export vidéo" width="280">
</p>

## Téléchargement

1. Ouvrir la [page des versions](https://github.com/Safidy-Mahefa/dona-releases/releases/latest).
2. Dans la section **Assets**, télécharger `DONA-amd64-installer.exe`.

**Vérifier le fichier (facultatif).** Les notes de chaque version indiquent l'empreinte SHA-256 de l'installateur. Pour la calculer, ouvrir PowerShell dans le dossier du téléchargement :

```powershell
Get-FileHash .\DONA-amd64-installer.exe -Algorithm SHA256
```

Les deux valeurs doivent être identiques.

## Prérequis

- Windows 10 ou Windows 11, **64 bits**
- Une carte graphique compatible WebGL 2, ce qui couvre la quasi-totalité des PC récents.
- **Microsoft Edge WebView2.** Il est déjà présent sur la plupart des PC. S'il manque, Windows ou l'installateur propose de le télécharger : accepter, et prévoir une connexion internet pour cette étape.

## Installation et mise à jour

**Installer**

1. Lancer `DONA-amd64-installer.exe`.
2. Si Windows affiche « Windows a protégé votre ordinateur », cliquer sur **Informations complémentaires**, puis sur **Exécuter quand même**. Cet écran apparaît parce que l'installateur n'est pas encore signé numériquement.
3. Lire et accepter le contrat de licence (CLUF) pour continuer.
4. Choisir le dossier d'installation, puis terminer. Un raccourci est créé sur le Bureau et dans le menu Démarrer.

L'installateur s'affiche en français ou en anglais selon la langue de Windows.

**Mettre à jour.** Télécharger la nouvelle version et lancer son installateur : il s'installe par-dessus la précédente. Les presets, les médias et les réglages sont conservés.

**Désinstaller.** Paramètres Windows, puis Applications, puis DONA.

## Utilisation rapide

1. **Importer de la musique.** Ajouter des fichiers (MP3, WAV, FLAC, OGG) à la playlist. La lecture démarre avec le preset par défaut.
2. **Pas de fichier musical ?** Activer le mode **loopback** (le son de l'ordinateur) ou le mode **micro** dans les Réglages. Un seul mode à la fois, et les deux se désactivent dès qu'on lit ou importe un fichier.
3. **Changer de preset** dans la section Presets.
4. **Modifier le preset** : régler les calques, ajouter une image ou une vidéo de fond. Les modifications d'un preset intégré sont enregistrées dans « Mes presets ».
5. **Exporter en vidéo.** Choisir le format, la résolution et la cadence, puis lancer l'export. L'export fonctionne avec un fichier musical, pas en mode loopback ni micro.

## Journal des versions

L'historique complet est dans [Releases](https://github.com/Safidy-Mahefa/dona-releases/releases).

**1.0.0 - première version publique.** Lecteur de musique avec playlists, galerie de presets, édition par calques avec images et vidéos de fond, import et export de presets `.dona`, modes loopback et micro, export vidéo MP4 jusqu'en 4K.

## Support

Pour signaler un bug ou proposer une idée, [ouvrir une Issue](https://github.com/Safidy-Mahefa/dona-releases/issues/new/choose) sur ce dépôt, ou écrire à [safidymahefa03@gmail.com](mailto:safidymahefa03@gmail.com).

Pour un bug, joindre si possible :

- la version de DONA;
- la version de Windows ;
- les étapes pour reproduire le problème ;
- ce qui était attendu et ce qui s'est passé ;
- le fichier `dona.log` du dossier `%AppData%\DONA\logs`, et `crash.log` si l'application s'est fermée toute seule.

Ce dépôt ne contient pas le code de DONA : les pull requests n'y sont pas acceptées.

## Sécurité

Pour signaler une faille de sécurité, ne pas ouvrir d'Issue publique. Écrire à [safidymahefa03@gmail.com](mailto:safidymahefa03@gmail.com) avec « Sécurité » dans l'objet, en indiquant la version de DONA et les étapes pour reproduire le problème.

## Licence et crédits

© 2026 Safidy Mahefa. Tous droits réservés.

DONA est un logiciel **gratuit et propriétaire**, pour un usage personnel et non commercial. Le partage de l'installateur officiel, non modifié et gratuit, est autorisé. La modification et la rétro-ingénierie du logiciel sont interdites. Les conditions complètes sont dans le contrat de licence (CLUF) : [français](EULA.fr.txt) · [English](EULA.en.txt).

**Composants tiers.** DONA utilise notamment ces bibliothèques, chacune soumise à sa propre licence :
[Wails](https://github.com/wailsapp/wails) · [malgo / miniaudio](https://github.com/gen2brain/malgo) · [go-mp3](https://github.com/hajimehoshi/go-mp3) · [flac](https://github.com/mewkiz/flac) · [oggvorbis](https://github.com/jfreymuth/oggvorbis) · [tag](https://github.com/dhowden/tag) · [gorilla/websocket](https://github.com/gorilla/websocket) · [Gonum](https://github.com/gonum/gonum) · [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) · [Zod](https://github.com/colinhacks/zod)
