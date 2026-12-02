<img src="images/logo-gamefarm.png" alt="Logo GameFarm" width="72">

# GameFarm

[![Version stable](https://img.shields.io/github/v/release/Yhugzee/GameFarm-releases?label=version%20stable)](https://github.com/Yhugzee/GameFarm-releases/releases/latest)
![Windows x64](https://img.shields.io/badge/Windows-x64-2675ba)
[![Téléchargements des fichiers de release](https://img.shields.io/github/downloads/Yhugzee/GameFarm-releases/total?label=t%C3%A9l%C3%A9chargements)](https://github.com/Yhugzee/GameFarm-releases/releases)

GameFarm est un compagnon Windows indépendant pour les versions Steam de Bongo Cat et de Tap Tap Loot.

**[Télécharger GameFarm pour Windows x64](https://github.com/Yhugzee/GameFarm-releases/releases/latest)**

- **[Bongo Cat](https://store.steampowered.com/app/3419430/Bongo_Cat/)** — Clics automatiques et ouverture automatique des coffres avec le plugin GameFarm, au prix normal du jeu.
- **[Tap Tap Loot](https://store.steampowered.com/app/3959890/Tap_Tap_Loot/)** — Clics automatiques, réglage de la vitesse du jeu et fonctionnalités avancées avec le plugin GameFarm. Certains effets peuvent rester dans la sauvegarde du jeu.

![Tap Tap Loot dans GameFarm avec les réglages de cadence et de vitesse](images/gamefarm-tap-tap-loot.png)

## Installation et mise à jour

1. Sur **Windows 10 ou 11 x64**, téléchargez `GameFarm-<version>-setup.exe` depuis la dernière release stable et lancez-le.
2. Ouvrez GameFarm et sélectionnez votre jeu. Si la fonction choisie nécessite un plugin, fermez le jeu et cliquez sur **Installer** dans son onglet. GameFarm ajoute le plugin et, si nécessaire, son chargeur au dossier du jeu. Relancez ensuite le jeu via Steam.

GameFarm vérifie les mises à jour au démarrage et depuis **Options → Vérifier les mises à jour**. Vous choisissez quand télécharger et installer une nouvelle version. Vos préférences sont conservées.

## Désinstallation

Pour retirer un plugin, fermez le jeu et choisissez **Désinstaller…** dans son onglet. GameFarm conserve les composants partagés avec d’autres mods et vous en informe.

Pour retirer GameFarm, utilisez **Paramètres Windows → Applications**. Retirez d’abord les plugins depuis GameFarm si vous souhaitez aussi les désinstaller. Les préférences sont conservées.

## Questions fréquentes

- **Jeu introuvable ?** Vérifiez son installation dans Steam, puis utilisez **Choisir un dossier** si nécessaire. Une mise à jour du jeu peut nécessiter une mise à jour du plugin.
- **Vous utilisiez l’ancien portable ?** Quittez-le et lancez le setup avec le même compte Windows pour conserver vos réglages. Si vous aviez activé le démarrage automatique, désactivez-le dans l’ancien exécutable avant de le remplacer.
- **Avertissement Windows ?** Le setup est non signé. Téléchargez-le depuis la release officielle, vérifiez son empreinte dans [SHA256SUMS.txt](https://github.com/Yhugzee/GameFarm-releases/releases/latest/download/SHA256SUMS.txt) et gardez les protections Windows actives.

## Assistance et conditions d’utilisation

Signalez un problème dans les [Issues GitHub](https://github.com/Yhugzee/GameFarm-releases/issues), avec la version de GameFarm, le jeu et les étapes pour le reproduire.

Utilisez ces fonctions uniquement lorsque les règles du jeu, de la session et de Steam l’autorisent. Les conditions de Steam interdisent notamment d’automatiser la progression ou les récompenses sans intervention réelle du joueur. GameFarm est indépendant de Steam, des studios des jeux et de Wand. [Accord de souscription Steam](https://store.steampowered.com/subscriber_agreement/?l=french)

## Crédits et licences

**Développé par Yhugzee**

© 2026 YHGZ — Tous droits réservés pour les composants originaux de GameFarm.

Les licences d’Electron et de Chromium sont fournies avec GameFarm. BepInEx, HarmonyX, MonoMod et Mono.Cecil sont sous licence MIT, UnityDoorstop sous LGPL 2.1. Les notices et sources de UnityDoorstop figurent dans les dossiers `legal` des plugins, avec les licences et notices Mono. Les composants tiers gardent leurs propres licences et les marques restent la propriété de leurs titulaires.
