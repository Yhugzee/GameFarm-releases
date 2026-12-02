<img src="images/logo-gamefarm.png" alt="Logo GameFarm" width="72">

# GameFarm

[![Version stable](https://img.shields.io/github/v/release/Yhugzee/GameFarm-releases?label=version%20stable)](https://github.com/Yhugzee/GameFarm-releases/releases/latest)
![Windows x64](https://img.shields.io/badge/Windows-x64-2675ba)
[![Téléchargements des fichiers de release](https://img.shields.io/github/downloads/Yhugzee/GameFarm-releases/total?label=t%C3%A9l%C3%A9chargements)](https://github.com/Yhugzee/GameFarm-releases/releases)

GameFarm est un compagnon Windows indépendant pour **Bongo Cat** et **Tap Tap Loot**. Réglez vos clics automatiques, gérez les plugins de chaque jeu et retrouvez vos réglages au prochain lancement.

**[Télécharger GameFarm pour Windows x64](https://github.com/Yhugzee/GameFarm-releases/releases/latest)**

Dans **Assets**, choisissez le fichier `GameFarm-<version>-setup.exe`.

## Jeux et fonctionnalités

| Jeu sur Steam | Ce que vous pouvez faire avec GameFarm |
| --- | --- |
| [Bongo Cat](https://store.steampowered.com/app/3419430/Bongo_Cat/) | Régler la cadence des clics. Avec le plugin GameFarm Chests, ouvrir automatiquement les coffres d’objets et d’émojis au prix normal en points du jeu. |
| [Tap Tap Loot](https://store.steampowered.com/app/3959890/Tap_Tap_Loot/) | Choisir un intervalle de clic ou le mode Turbo. Avec le plugin GameFarm Loot Time et une version compatible du jeu, régler séparément la vitesse du jeu et accéder au mode avancé. |

GameFarm communique localement avec les jeux. Il dispose d’un bouton **Tout arrêter** et peut rester actif dans la zone de notification.

## Installation

GameFarm 0.1.10 est distribué sous la forme d’un installateur pour **Windows 10 et 11 x64**. Installez le jeu souhaité avec Steam avant d’utiliser GameFarm.

1. Téléchargez le setup depuis la dernière version stable et exécutez-le.
2. Ouvrez GameFarm et sélectionnez **Bongo Cat** ou **Tap Tap Loot**.
3. Si la fonction choisie nécessite un plugin, fermez le jeu et cliquez sur **Installer** dans son onglet. Relancez ensuite le jeu via Steam.
4. Attendez la connexion, choisissez vos réglages, puis cliquez sur **Démarrer les clics**. Pour les coffres de Bongo Cat, cochez les catégories souhaitées.

## Utilisation

![Tap Tap Loot dans GameFarm avec les réglages de cadence et de vitesse](images/gamefarm-tap-tap-loot.png)

- **Clics automatiques** — Les clics démarrent sur demande. Ils s’arrêtent à la déconnexion. Le jeu peut encore traiter les derniers clics reçus.
- **Vitesse du jeu** — Dans Tap Tap Loot, choisissez de **x1** à **x10** selon les réglages disponibles. Les délais réels et les délais imposés par les serveurs restent les mêmes.
- **Mode avancé** — Cliquez sept fois sur le numéro de version pour afficher **Combat**, **Progression** et **Clics et ressources**. Sept nouveaux clics arrêtent les effets temporaires de ce panneau et le masquent. Le jeu peut conserver les gains qu’il a déjà sauvegardés.
- **Plugins** — GameFarm ajoute au dossier du jeu son plugin et les composants de chargement dont il a besoin. L’opération se fait sur demande, jeu fermé. Si des fichiers manquent dans une installation GameFarm reconnue, le bouton **Réparer** les restaure.

## Mises à jour

GameFarm vérifie les nouvelles versions au démarrage. Vous pouvez aussi lancer **Vérifier les mises à jour** depuis **Options**. Pour une nouvelle version, choisissez **Mettre à jour**, puis confirmez **Installer et redémarrer** une fois le téléchargement terminé. Vos réglages sont conservés.

Les mises à jour des plugins se gèrent depuis l’onglet du jeu, après sa fermeture.

## Désinstallation

**Plugins.** Fermez le jeu, ouvrez son onglet et choisissez **Désinstaller…**, puis confirmez. GameFarm retire les fichiers du plugin qu’il identifie. Si BepInEx était déjà présent ou sert à d’autres mods, GameFarm vous prévient avant de conserver le chargeur et les fichiers partagés. Le résultat indique les fichiers GameFarm qui n’ont pas pu être retirés.

**Application.** Si vous souhaitez aussi retirer les plugins, commencez par les désinstaller dans GameFarm. Quittez ensuite l’application et désinstallez GameFarm depuis **Paramètres Windows → Applications → Applications installées**. Les préférences du profil Windows restent disponibles pour une prochaine installation.

## Questions fréquentes

**Quels jeux sont compatibles ?** Les versions Steam de Bongo Cat et de Tap Tap Loot. Une mise à jour du jeu peut nécessiter une mise à jour du plugin.

**Pourquoi mon jeu n’est-il pas détecté ?** Vérifiez son installation dans Steam. Si besoin, cliquez sur **Choisir un dossier** et indiquez le dossier ouvert par **Steam → Propriétés du jeu → Fichiers installés → Parcourir**.

**Comment mettre GameFarm à jour ?** Ouvrez **Options** et cliquez sur **Vérifier les mises à jour**. La vérification se fait aussi automatiquement au lancement.

**Comment désinstaller un plugin ?** Fermez le jeu et choisissez **Désinstaller…** dans son onglet. Lisez le bilan après confirmation.

**La version portable existe-t-elle encore ?** Les nouvelles versions sont distribuées avec un installateur Windows x64. Si vous utilisiez l’ancien exécutable autonome, désactivez son démarrage avec Windows et quittez-le avant de lancer le setup. Utilisez le même compte Windows pour retrouver vos réglages.

**Pourquoi Windows peut-il afficher un avertissement ?** L’installateur actuel ne possède pas de signature numérique. Téléchargez-le depuis la release officielle et vérifiez son empreinte dans [SHA256SUMS.txt](https://github.com/Yhugzee/GameFarm-releases/releases/latest/download/SHA256SUMS.txt). Gardez les protections Windows actives. [À propos de Microsoft Defender SmartScreen](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation)

## Assistance et utilisation responsable

Signalez les problèmes dans les [Issues GitHub](https://github.com/Yhugzee/GameFarm-releases/issues). Indiquez la version de GameFarm, le jeu, le résultat attendu et les étapes pour reproduire le problème. Retirez les données personnelles des captures et des journaux avant de les joindre.

Utilisez GameFarm uniquement dans un contexte où ces fonctions sont autorisées. Les conditions de Steam interdisent notamment l’automatisation destinée à obtenir des récompenses ou à progresser sans intervention réelle du joueur. Vérifiez aussi les règles du jeu et de la session. [Accord de souscription Steam](https://store.steampowered.com/subscriber_agreement/?l=french)

Les réglages de cadence et de vitesse ne garantissent ni la progression, ni les points, ni les récompenses Steam. GameFarm est un projet indépendant, sans affiliation avec Steam, les studios des jeux ou Wand.

## Crédits et licences

**Développé par Yhugzee**

© 2026 YHGZ — Tous droits réservés pour les composants originaux de GameFarm.

- Les licences d’Electron et de Chromium sont fournies avec GameFarm. Les dépendances JavaScript gardent leurs propres licences.
- Les plugins distribuent BepInEx, HarmonyX, MonoMod et Mono.Cecil sous licence MIT, ainsi que UnityDoorstop sous LGPL 2.1. Les bibliothèques Mono conservent leurs notices et licences respectives.
- Les licences, notices et sources de UnityDoorstop sont incluses dans les dossiers `legal` des plugins. Les marques citées appartiennent à leurs titulaires.
