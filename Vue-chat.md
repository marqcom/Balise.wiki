*🇬🇧 [[English version|Chat-view]]*

# Vue chat

Quand tu cliques sur **Lancer l'IA**, la session s'ouvre sous forme de conversation. Derrière, c'est le vrai Claude Code qui tourne, avec ton compte et tes réglages ; Balise le rend simplement plus lisible et plus facile à piloter.

![Vue chat : l'IA modifie un fichier et dessine un schéma](images/fr/chat-top.png)

## Parler à l'IA

- Écris ta demande et appuie sur **Entrée**. **Maj+Entrée** passe à la ligne.
- Tape **/** pour voir les commandes de Claude Code (par exemple `/compact`, ou tes propres skills), avec complétion automatique.
- **Images** : colle-en une (**Ctrl/⌘+V**) ou dépose-la sur la conversation (jusqu'à 5 images de 8 Mo). Les fichiers déposés qui ne sont pas des images insèrent leur chemin.
- Pendant que l'IA travaille, **Échap** (ou le bouton d'arrêt) l'interrompt.
- Dans une nouvelle session, des suggestions t'aident à démarrer : expliquer le projet, trouver les bugs, ajouter une fonctionnalité, rédiger un README.

## Les modes de travail

Le bouton sous la zone de saisie règle la liberté laissée à l'IA :

| Mode | Ce que fait l'IA |
|---|---|
| **Demande avant d'agir** | Te demande ton accord avant de modifier un fichier ou de lancer une commande. |
| **Modifications acceptées** | Modifie les fichiers sans demander, mais demande toujours avant chaque commande (installer, lancer, supprimer…). |
| **Planifier d'abord** | Étudie le projet et te propose un plan ; rien ne change tant que tu ne l'as pas approuvé. |

## Autoriser ou refuser une action

Quand l'IA a besoin de ton accord, Balise affiche ce qu'elle veut faire, avec la commande ou le fichier exact. Tu peux :

- **Autoriser** une fois ;
- **Toujours autoriser pour cette session** : le même type d'action ne sera plus demandé jusqu'à la fin de la session ;
- **Refuser**, en disant éventuellement à l'IA quoi faire à la place.

Quand l'IA **te pose une question**, clique sur une option (ou écris une autre réponse) puis **Répondre**. Quand elle **propose un plan**, lis-le, puis **Approuver le plan** ou **Continuer à planifier** avec tes remarques.

Si tu es dans un autre onglet ou une autre application, Balise te prévient que l'IA attend ta réponse.

## Voir ce qui a changé, et l'annuler

![Fichiers modifiés et annulation](images/fr/chat-bottom.png)

Après chaque réponse qui a modifié des fichiers, un récapitulatif les liste. Clique sur un fichier pour l'ouvrir, ou sur **Annuler ces changements** pour remettre les fichiers exactement comme avant cette réponse. L'IA en est informée, pour ne pas s'appuyer sur des fichiers qui n'existent plus.

> L'annulation concerne les fichiers que l'IA a modifiés avec ses outils d'édition. Les changements faits par des commandes qu'elle a lancées (par exemple `npm install`) ne s'annulent pas ainsi : utilise Git pour ça.

## Schémas, code et images

- Le code s'affiche **coloré**, avec un bouton pour le copier.
- Les **schémas Mermaid** sont dessinés directement dans la conversation. **Ouvrir dans l'aperçu** les affiche en grand dans le [[panneau d'aperçu|Aperçu-et-fichiers]].
- Quand l'IA cite une image de ton projet, elle s'affiche dans la conversation.

## La mémoire de la conversation

La petite jauge à côté du mode indique le remplissage de la mémoire de l'IA (le contexte). À partir de 60 %, un bouton **Résumer** apparaît : il condense la conversation pour libérer de la place sans perdre le fil. Claude Code le fait aussi tout seul si besoin.

## Rechercher, reprendre, terminal

![Page Conversations](images/fr/conversations.png)

- **Ctrl/⌘+F** cherche dans la conversation.
- **Reprendre** (en haut à droite) rouvre une ancienne conversation ; toutes les conversations sont aussi listées dans l'onglet **Conversations** du projet et dans la page **Conversations**.
- Le bouton **terminal** ouvre la même conversation dans un vrai terminal, si tu as besoin de l'interface plein écran de Claude Code.
- Tu préfères le terminal pour toutes les sessions ? **Réglages › Terminal et aperçu › Affichage des sessions**.

## Conseils

- Sois précis : *« Ajoute en haut de index.html un bandeau "Livraison offerte dès 30 €" »* marche mieux que *« améliore la page d'accueil »*.
- Pour les gros changements, demande d'abord un plan (mode **Planifier d'abord**).
- Passe en **Modifications acceptées** quand tu as confiance dans la direction, et vérifie le récapitulatif des fichiers modifiés à la fin.

---
← [[Projets et espaces|Projets-et-espaces]] · Suite : [[Tâches et planning|Tâches-et-planning]] →
