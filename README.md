# Nomade

*[Français plus bas](#nomade-fr)*

Nomade is a free app for Windows and Android that brings your achievements and trophies from Steam, Xbox, PlayStation, GOG and RetroAchievements into one place, and tells you what to finish first.

Everything stays on your device: the library is a local database, and your sign-ins are kept in the Windows Credential Manager (on Android, in the app's private storage).

## What it does

- **One library** for all your accounts, with progress, ranks (S, A, B, C) and overall completion.
- **Sync** manually or automatically, with a notification when new achievements are found. Very large accounts (thousands of games) are handled: unchanged games are skipped.
- **Game page**: achievement list, rarity, missable achievements, notes, tags, description and screenshots.
- **Event box** on a game's page: servers closed or closing (with the date), game removed from sale, achievements that can no longer be unlocked. Unlock everything that is still possible and you get an **essential badge** (Essential Platinum on PlayStation, Essential Mythic on Xbox).
- **Physical version** (Xbox and PlayStation): whether the disc holds the complete game when this is known, a link to DoesItPlay, and a way to ask about a game on Discord.
- **Your year**: a year in review (by month and platform, rarest achievements, finished games, streaks) with an image to save or share.
- **Compare with a friend** (Xbox and PlayStation): games in common, who leads, and achievements side by side. Their profile must be public, and nothing about them is saved.
- **Personal goals**, level and XP, activity over the last weeks.
- **In-game overlay** with a keyboard shortcut (Windows).
- **Backups and restore** of the library, separate profiles, reset without losing your connected accounts.
- **Transfer between PC and phone**, for now with a .zip file.
- **File manager** (Windows): installed games (Steam, GOG, Epic, EA app, Ubisoft Connect, Battle.net, Xbox, Rockstar), disk space used and folder.
- **Light and dark themes**, several colors and a custom color, accessibility (color blindness, text size), controller support.
- **French and English**, picked automatically from the system language.
- **Completion times** (optional) from IGDB, with your own free Twitch key.

## Game data and requests

Server shutdowns, games removed from sale and physical-version details come from the public [nomade-data](https://github.com/mikazouki/nomade-data) repository. The app downloads it at most once a day.

A game is missing or wrong? Send a request on the [Nomade Discord server](https://discord.gg/u95X4QWsCM). Moderators check each request and its sources before anything is added.

## Data and privacy

- The library, notes and preferences stay on your device. Nomade has no server and no accounts of its own.
- Sign-in tokens (Steam, Xbox, PlayStation, GOG, RetroAchievements, IGDB) are kept in the Windows Credential Manager, or in the app's private storage on Android.
- The app only contacts the services it needs: the platforms you connect, the stores for game names and covers, IGDB if you turn it on, Nexus Mods' public game list and the nomade-data list.
- No ads, no analytics, no tracking.

Details: [Privacy policy](https://nomade-bot.nomade-app.workers.dev/privacy) · [Terms of use](https://nomade-bot.nomade-app.workers.dev/terms)

## Status

Personal project, still in development. The Windows app is usable; the Android app is in early testing. There is no public download yet: news is posted on the [Discord server](https://discord.gg/u95X4QWsCM). The source code is not published here for now.

## Credits

Game data comes from Steam, Xbox, PlayStation Network, GOG, RetroAchievements and, for completion times, [IGDB.com](https://www.igdb.com).

Not affiliated with Valve, Microsoft, Sony, GOG, RetroAchievements, Twitch or DoesItPlay. Brand names belong to their owners.

---

<a id="nomade-fr"></a>

# Nomade (français)

Nomade est une application gratuite pour Windows et Android qui réunit tes succès et trophées Steam, Xbox, PlayStation, GOG et RetroAchievements au même endroit, et te dit quoi finir en premier.

Tout reste sur ton appareil : la bibliothèque est une base locale, et tes connexions sont rangées dans le Gestionnaire d'identification de Windows (sur Android, dans le stockage privé de l'appli).

## Ce qu'elle fait

- **Une seule bibliothèque** pour tous tes comptes, avec la progression, les rangs (S, A, B, C) et la complétion globale.
- **Synchronisation** manuelle ou automatique, avec une notification quand de nouveaux succès sont trouvés. Les très gros comptes (des milliers de jeux) sont gérés : les jeux inchangés sont sautés.
- **Page de jeu** : liste des succès, rareté, succès « ratables », notes, étiquettes, description et captures d'écran.
- **Encadré « Événement »** sur la page d'un jeu : serveurs fermés ou bientôt fermés (avec la date), jeu retiré de la vente, succès qu'on ne peut plus obtenir. Débloque tout ce qui reste possible et tu reçois un **badge essentiel** (Platine essentielle sur PlayStation, Mythique essentielle sur Xbox).
- **Version physique** (Xbox et PlayStation) : si le disque contient le jeu complet quand on le sait, un lien vers DoesItPlay, et un moyen de demander pour un jeu sur Discord.
- **Ton année** : un bilan de l'année (par mois et par plateforme, succès les plus rares, jeux terminés, séries) avec une image à enregistrer ou partager.
- **Comparer avec un ami** (Xbox et PlayStation) : jeux en commun, qui mène, et succès côte à côte. Son profil doit être public, et rien sur lui n'est enregistré.
- **Objectifs personnels**, niveau et XP, activité des dernières semaines.
- **Overlay en jeu** avec un raccourci clavier (Windows).
- **Sauvegardes et restauration** de la bibliothèque, profils séparés, remise à zéro sans perdre les comptes connectés.
- **Transfert entre PC et téléphone**, pour l'instant avec un fichier .zip.
- **Gestionnaire de fichiers** (Windows) : jeux installés (Steam, GOG, Epic, EA app, Ubisoft Connect, Battle.net, Xbox, Rockstar), place prise et dossier.
- **Thèmes clair et sombre**, plusieurs couleurs et une couleur personnalisée, accessibilité (daltonisme, taille du texte), manette.
- **Français et anglais**, choisis automatiquement selon la langue du système.
- **Temps de complétion** (facultatif) d'après IGDB, avec ta propre clé Twitch gratuite.

## Données de jeux et demandes

Les fermetures de serveurs, les jeux retirés de la vente et les infos sur les versions physiques viennent du dépôt public [nomade-data](https://github.com/mikazouki/nomade-data). L'appli le télécharge au plus une fois par jour.

Un jeu manque ou une info est fausse ? Fais une demande sur le [serveur Discord de Nomade](https://discord.gg/u95X4QWsCM). La modération vérifie chaque demande et ses sources avant tout ajout.

## Données et vie privée

- La bibliothèque, les notes et les préférences restent sur ton appareil. Nomade n'a ni serveur ni comptes à lui.
- Les jetons de connexion (Steam, Xbox, PlayStation, GOG, RetroAchievements, IGDB) sont rangés dans le Gestionnaire d'identification de Windows, ou dans le stockage privé de l'appli sur Android.
- L'appli ne contacte que les services dont elle a besoin : les plateformes que tu connectes, les magasins pour les noms et les jaquettes des jeux, IGDB si tu l'actives, la liste publique des jeux de Nexus Mods et la liste nomade-data.
- Pas de publicité, pas de statistiques, pas de pistage.

Détails : [Politique de confidentialité](https://nomade-bot.nomade-app.workers.dev/confidentialite) · [Conditions d'utilisation](https://nomade-bot.nomade-app.workers.dev/conditions)

## Statut

Projet personnel en cours de développement. L'appli Windows est utilisable ; l'appli Android est en tout début de test. Il n'y a pas encore de téléchargement public : les nouvelles sont publiées sur le [serveur Discord](https://discord.gg/u95X4QWsCM). Le code source n'est pas publié ici pour le moment.

## Crédits

Les données de jeux viennent de Steam, Xbox, PlayStation Network, GOG, RetroAchievements et, pour les temps de complétion, [IGDB.com](https://www.igdb.com).

Projet non affilié à Valve, Microsoft, Sony, GOG, RetroAchievements, Twitch ou DoesItPlay. Les noms de marques appartiennent à leurs propriétaires.
