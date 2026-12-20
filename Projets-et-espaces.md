*🇬🇧 [[English version|Projects-and-spaces]]*

# Projets et espaces

Un **projet**, c'est un dossier de ton ordinateur dans lequel l'IA travaille. Les projets sont rangés dans des **espaces** (par exemple *Clients*, *Perso*, *Formation*) et peuvent avoir des **sous-projets**.

## Créer un projet

Clique sur **+ Nouveau projet** dans l'accueil (ou sur **+** à côté de *Projets* dans la barre latérale).

![Fenêtre Nouveau projet](images/fr/new-project.png)

- Le **nom du projet**, et si tu veux son **espace** et un **projet parent** (pour en faire un sous-projet).
- **Nouveau dossier** crée le dossier pour toi ; **Dossier existant** relie un dossier que tu as déjà.
- Une **échéance** et une **description** (facultatives).
- Une **couleur et une icône**, reprises partout dans Balise.
- **Créer des notes de projet** : une note Markdown pour l'objectif, les décisions et les prochaines étapes. L'IA la tient à jour.
- **Lancer l'IA tout de suite** : ouvre une session dès que le projet est créé.

## La barre latérale

- Clique sur un projet pour l'ouvrir ; glisse-dépose pour réordonner tes projets ou les changer d'espace.
- L'**étoile** marque un projet épinglé (toujours en premier). Une petite **pastille** à côté d'un projet indique qu'une session IA y est ouverte.
- Clic droit sur un projet pour tout le reste : lancer l'IA, nouvelle tâche, nouveau sous-projet, reprendre la dernière conversation, épingler, déplacer vers un espace, paramètres du projet, ouvrir le dossier, exporter, archiver ou supprimer.
- **Machines** (en bas de la barre latérale) liste cet ordinateur et tes serveurs SSH, avec leur état. Clique sur l'un d'eux pour y ouvrir un terminal.

## La page du projet

![Page d'un projet](images/fr/overview.png)

En haut, l'essentiel du projet :

- **Dossier** : clique pour l'ouvrir dans l'explorateur de fichiers.
- **Git** : la branche en cours et le nombre de modifications. Clique sur *N modifications* pour lister les fichiers modifiés ; clique sur un fichier pour voir ce qui a changé.
- **Machines** : les serveurs liés à ce projet (l'IA sait qu'elle peut les utiliser).
- **Activité** : dernière activité, nombre de conversations, tâches ouvertes.

En dessous :

- **Sous-projets** : une carte par sous-projet, avec son avancement. Clique sur une carte pour l'ouvrir, ou sur **Nouveau sous-projet** pour découper un grand projet en parties.
- **Notes du projet** : la note entière, en grand et lisible. Les liens entre notes (façon Obsidian) deviennent des étiquettes cliquables qui ouvrent la note liée. **Modifier** pour la changer.
- **Conversations récentes** et **Avancement** (nombre de tâches et prochaines tâches).

Les onglets en haut de la page passent de **Vue d'ensemble** à **[[Tâches|Tâches-et-planning]]**, **[[Planning|Tâches-et-planning]]** et **Conversations**.

## Lancer l'IA

Le bouton orange **Lancer l'IA** ouvre une nouvelle session dans la [[vue chat|Vue-chat]]. La flèche à côté permet de choisir une connexion, de lancer un [[agent|Agents-IA]], de reprendre une ancienne conversation, ou d'ouvrir un simple terminal (sur cet ordinateur ou sur une machine).

## Dossiers à trier

Balise repère les dossiers où une IA a déjà travaillé mais qui ne sont pas encore des projets. Ouvre-les depuis la palette de commandes (**Ctrl K › Dossiers à trier**) ou **Réglages › Données** : pour chaque dossier, en faire un projet, le rattacher à un projet existant, ou l'ignorer.

## Tri automatique

Beaucoup de projets en vrac ? **Réglages › Données › Lancer le tri automatique** ouvre une session où l'IA passe en revue tes espaces, projets et notes, te propose un plan, **attend ta validation**, puis l'applique. Elle ne change que l'organisation dans Balise : elle ne déplace ni ne supprime jamais tes fichiers.

## Archiver ou supprimer

**Archiver…** (dans le menu du projet) libère de la place : le projet est compressé en `.zip` dans ton dossier d'archives (**Réglages › Données**), l'archive est vérifiée, puis le dossier et ses conversations partent à la **Corbeille**. Sa fiche de notes et ses aperçus sont conservés, le projet reste dans *Archivés*, et **Restaurer** le fait revenir en un clic.

**Supprimer…** propose trois niveaux :

- **Retirer de Balise** : rien n'est supprimé sur le disque.
- **Supprimer l'historique** : conversations, notes du projet et aperçus. Le dossier du projet est conservé.
- **Tout supprimer** : l'historique et le dossier du projet.

Ce qui est supprimé part toujours à la **Corbeille**, jamais définitivement.

---
← [[Installer Balise|Installer-Balise]] · Suite : [[Vue chat|Vue-chat]] →
