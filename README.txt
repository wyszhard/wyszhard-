HERO SYSTEM — Wyszhard
======================

Ce dossier contient une première version installable (PWA) de ton application.

IMPORTANT : pour l'ajouter proprement à l'écran d'accueil Android comme une application,
il faut publier ces fichiers sur un hébergement HTTPS. Ouvrir index.html directement
depuis le téléphone permet de tester l'interface, mais ne suffit pas pour installer la PWA.

Installation après publication :
1. Ouvre l'adresse HTTPS du site dans Google Chrome sur Android.
2. Ouvre le menu ⋮ de Chrome.
3. Choisis « Installer l'application » ou « Ajouter à l'écran d'accueil ».
4. Confirme.

Fichiers :
- index.html : application et logique
- manifest.webmanifest : identité et affichage installable
- sw.js : cache hors connexion
- icon-192.png / icon-512.png : icônes

Données :
- Les données sont stockées localement dans le navigateur.
- Utilise Historique > Exporter ma sauvegarde pour en conserver une copie.
- Une désinstallation ou un effacement des données du navigateur peut supprimer la sauvegarde locale.

Prototype :
- EXP et niveaux distincts des rangs.
- Promotions après un nombre important de missions validées.
- Passage de classe via épreuve dédiée.
- Choix héros/démon en conservant EXP et niveau.
- Progression démon sans plafond.
- Historique et import/export.
- Les classements adverses et les pénalités de rang sont à compléter dans une prochaine version.
