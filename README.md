# GameFarm

Compagnon Windows pour **Bongo Cat** et **Tap Tap Loot** : un gros bouton par jeu, trois vitesses et des mascottes animées. GameFarm communique localement avec les jeux, sans simuler de clavier ou de souris.

Ce dépôt contient uniquement la documentation et les téléchargements. Le code source reste privé et propriétaire.

## Télécharger

**Windows 10/11 x64.** Les versions publiées sont disponibles dans [Releases](https://github.com/Yhugzee/GameFarm-releases/releases).

- **`GameFarm-<version>-setup.exe`** : installation avec assistant en français, choix du dossier, raccourcis et mises à jour intégrées.
- **`GameFarm-<version>-portable.exe`** : utilisation sans installation, mises à jour manuelles. Les réglages sont conservés dans le profil Windows, comme pour l'édition installée.

Les exécutables sont actuellement non signés. Les fichiers `latest.yml` et `.blockmap` servent aux mises à jour ; `SHA256SUMS.txt` permet de vérifier les fichiers téléchargés.

### Nouveautés préparées pour la version 0.1.1

- Installation guidée du plugin coffres Bongo Cat directement depuis GameFarm.
- Contrôle **Temps du jeu** en **x1**, **x2** ou **x3** pour Tap Tap Loot, avec installation guidée de son plugin.

**Ces nouveautés ne sont pas incluses dans la v0.1.0 actuellement publiée.** Elles seront disponibles après publication d'une release compatible. Les instructions correspondantes ci-dessous nécessitent la v0.1.1 ou une version ultérieure.

## Utilisation

1. Fermer les autres outils d'automatisation qui occupent les mêmes connexions.
2. Lancer GameFarm, puis le jeu. Activer les intégrations du jeu si nécessaire ; si la connexion reste en attente, relancer le jeu après GameFarm.
3. Sélectionner le jeu dans GameFarm, attendre **Connecté**, choisir une vitesse et cliquer sur **Démarrer l’auto clic**.

| Vitesse | Cadence configurée |
| --- | --- |
| Tranquille | 5 taps/s |
| Normal | 50 taps/s |
| Rapide | 500 taps/s |

Chaque jeu dispose de son propre contrôle. La vitesse peut changer pendant une session. Les taps fonctionnent en continu, sans quota local, mais restent arrêtés au lancement et après une déconnexion : leur démarrage est manuel.

**Masquer** ou Réduire conserve GameFarm actif dans la zone de notification, sans bouton dans la barre des tâches. Double-cliquer sur son icône restaure la fenêtre. **La croix quitte l'application.**

### Démarrage et préférences

Dans **Options de l’application** :

- **Lancer avec Windows** ouvre GameFarm à la connexion Windows.
- **Démarrer dans la zone de notification** permet un lancement masqué.
- Pour le portable, conserver l'exécutable au même emplacement après activation du démarrage Windows.

Les deux options sont désactivées par défaut. Les réglages sont enregistrés dans `%APPDATA%\GameFarm\preferences.json` et conservés à la désinstallation. Le lancement avec Windows ne démarre pas les taps automatiquement.

## Coffres Bongo Cat

L'ouverture automatique nécessite le plugin **GameFarm Chests**, installé dans le jeu. L'auto clic fonctionne indépendamment de ce plugin.

### Installation guidée — à partir de la v0.1.1

1. Fermer Bongo Cat.
2. Dans son onglet GameFarm, choisir **Installer le plugin coffres**.
3. Sélectionner le dossier contenant `BongoCat.exe`. Pour le retrouver : Steam → Propriétés du jeu → Fichiers installés → Parcourir.
4. Relancer le jeu via Steam, puis cocher **Items** et/ou **Émojis**.

L'installeur vérifie la compatibilité du jeu et refuse d'écraser un loader ou des mods existants. Il ne met pas à jour une installation de plugin déjà présente. La v0.1.0 ne contient pas le paquet du plugin ni ce bouton d'installation.

### Ouverture et mémorisation

Les cases **Items** et **Émojis** sont indépendantes. Les choix sont mémorisés même si le jeu est fermé, puis réappliqués à la réouverture de GameFarm ou à la reconnexion du plugin. Un coffre déjà disponible peut donc être ouvert dès la connexion.

Les coffres sont ouverts lorsqu'ils sont disponibles et achetables, **au prix normal en points du jeu**. GameFarm doit rester lancé : le masquer laisse les ouvertures actives ; le quitter les coupe sans effacer les choix. Décocher une case ne désinstalle pas le plugin.

## Temps du jeu Tap Tap Loot — à partir de la v0.1.1

Le contrôle **Temps du jeu** propose **x1**, **x2** et **x3**, indépendamment de la cadence des taps.

1. Fermer Tap Tap Loot.
2. Dans son onglet GameFarm, choisir **Installer le plugin temps** et sélectionner le dossier contenant `TapTapLoot.exe` depuis les fichiers installés dans Steam.
3. Relancer le jeu via Steam, attendre la connexion du plugin et choisir le multiplicateur.

L'installation refuse les loaders ou mods existants et les fichiers de jeu incompatibles. Elle ne met pas à jour un plugin déjà installé.

L'accélération agit sur le temps Unity, notamment les animations et les séquences utilisant ce temps. **Les délais en temps réel et les délais serveur restent inchangés ; les récompenses et drops Steam ne sont pas garantis ni multipliés par ce réglage.** Les pauses du jeu restent prioritaires.

Chaque session commence à x1. **Tout arrêter**, la veille et la préparation d'une mise à jour demandent le retour au temps normal. Quitter GameFarm ou perdre la connexion rend aussi la main au jeu au prochain frame Unity ; une absence de signal de GameFarm pendant cinq secondes désactive l'accélération. Un jeu gelé applique ce retour lorsqu'il reprend ses frames. Arrêter seulement l'auto clic conserve le multiplicateur choisi.

## Buffs Tap Tap Loot

Déplier **Buffs de progression**, choisir **Activer le canal**, sélectionner les bonus et cliquer sur **Envoyer la sélection**.

**Fermer Bongo Cat avant d'activer ce canal**, puis choisir **Libérer le canal** avant de relancer Bongo Cat : ils peuvent utiliser la même connexion. Les taps de Tap Tap Loot fonctionnent indépendamment.

Une valeur **1** signifie **+100 %** ; **0** rétablit la valeur de base. Décocher un bonus n'annule pas une valeur déjà envoyée. **Tout remettre à zéro** envoie les dix valeurs à zéro : vérifier leur effet dans le jeu, car la réception n'est pas confirmée.

## Tout arrêter

Le bouton **Tout arrêter**, également accessible depuis le menu de la zone de notification :

- arrête les taps des deux jeux ;
- désactive les ouvertures de coffres et mémorise les deux cases décochées ;
- demande le retour du temps de Tap Tap Loot à x1 dans les versions disposant de ce contrôle.

**Les buffs déjà reçus ne sont pas annulés**, y compris en quittant GameFarm. Utiliser **Tout remettre à zéro** dans les buffs pour envoyer leur remise à zéro. Le bouton **Arrêter l’auto clic** de chaque jeu arrête uniquement ses taps.

## Mises à jour

L'édition installée via le setup vérifie les nouvelles versions au lancement puis toutes les six heures. Une vérification manuelle est disponible dans **Options de l’application**.

Une nouvelle version stable affiche une notification Windows et une bannière dans GameFarm. Si les notifications sont bloquées, la bannière reste disponible.

1. Choisir **Télécharger la mise à jour**.
2. Attendre la fin du téléchargement et de ses vérifications.
3. Choisir **Installer et redémarrer**.

Le téléchargement et l'installation nécessitent votre action. Quitter GameFarm ne lance pas une installation en attente. L'installation arrête les automatismes, conserve les choix de coffres et sauvegarde les réglages.

Installer une première fois le setup compatible est nécessaire pour recevoir les versions suivantes. Le portable reste en téléchargement manuel. Les mises à jour de GameFarm **ne mettent pas à jour les plugins déjà installés dans les jeux**, ni les jeux eux-mêmes.

## Assistance et limites

Signaler les problèmes dans les [Issues](https://github.com/Yhugzee/GameFarm-releases/issues), en précisant la version de GameFarm, l'édition utilisée (setup ou portable), le jeu et les étapes pour reproduire le problème. Ne pas joindre de données personnelles ni de sauvegardes.

Les cadences indiquées sont celles configurées par GameFarm : les connexions ne confirment pas les points réellement crédités par le jeu ou Steam. GameFarm ne contourne pas les limites internes des jeux. Une ouverture de coffre déjà demandée ne peut pas être annulée. La compatibilité des plugins peut nécessiter une adaptation après une mise à jour du jeu.

Les marques des jeux appartiennent à leurs titulaires. Aucune affiliation n'est revendiquée. Les composants tiers conservent leurs licences et notices.
