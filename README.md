# Cap Brevet

Application web éducative, pensée pour mobile et tablette, qui propose des mini-leçons et des exercices de CP à la 3e. Les réponses et l’état des fiches se sauvegardent dans le navigateur.

Le parcours propose des fiches filtrables par classe et matière, notamment en lecture, grammaire, orthographe, conjugaison, vocabulaire, rédaction, calcul, nombres, fractions, proportionnalité, géométrie, mesures, statistiques, histoire, géographie, EMC, langues et sciences. Chaque fiche thématique présente cinq exercices avec leurs corrigés, dont des séries adaptées à chaque classe et un bouton de lecture à voix haute par synthèse vocale du navigateur. Les attendus évoluent par niveau ; pour compléter le travail, l’application renvoie vers les programmes officiels et ressources pédagogiques.

## Ouvrir le site

Le site est servi par GitHub Pages à partir de `index.html`.

## Suivre à plusieurs

1. Ouvrir le site sur l’appareil qui crée la session, puis choisir **Synchroniser** et **Créer un groupe**.
2. Partager l’identifiant affiché uniquement avec les personnes invitées.
3. Sur les autres appareils, ouvrir **Synchroniser**, entrer l’identifiant et choisir **Rejoindre**.
4. Les fiches validées, réponses et notes se synchronisent tant que les appareils restent connectés. L’état reste également sauvegardé localement.

La synchronisation utilise PeerJS/WebRTC. Le service PeerJS Cloud sert à établir la connexion ; une fois connectés, les navigateurs échangent directement les données. Toute personne qui obtient l’identifiant du groupe peut rejoindre la session : ne le publiez pas. En cas d’échec réseau, utilisez **Exporter le suivi** puis **Importer le suivi**.

## Vie privée

Le dépôt contient le code générique de l’application, aucun bulletin ni nom d’élève. Les données de progression ne sont pas envoyées au dépôt ou stockées par GitHub Pages ; elles restent dans le navigateur et ne sont partagées qu’entre les appareils connectés au même groupe. Évitez les informations personnelles dans les notes et réponses.

## Ressources

L’application inclut des liens vers Éduscol, Sésamath, Lumni et un dictionnaire en ligne, ainsi que des résumés de lectures conseillées.
