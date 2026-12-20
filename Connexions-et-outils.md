*🇬🇧 [[English version|Connections-and-tools]]*

# Connexions et outils

## Connexions IA

![Connexions IA](images/fr/connections.png)

La page **Connexions IA** (palette de commandes › *Connexions IA*, ou **Réglages › Terminal et aperçu › Connexion IA**) choisit quelle IA pilote tes sessions.

- L'**abonnement Claude** (Pro, Max, Team ou Enterprise) est la connexion par défaut : **Se connecter** avec ton compte Claude, **Tester** vérifie vraiment la connexion.
- **+ Ajouter une connexion** :
  - **Fournisseurs compatibles Anthropic** (DeepSeek, OpenRouter, Kimi, GLM, Ollama…) : les sessions lancent toujours Claude Code, seul le modèle derrière change. Choisis le fournisseur et colle ta **clé API** (un lien t'aide à en obtenir une).
  - **Un autre outil en ligne de commande** pour OpenAI, Google ou Mistral (Codex, Gemini CLI, Vibe) : il s'ouvre dans l'onglet à la place de Claude Code (dans un terminal).
- La connexion **par défaut** sert aux nouvelles sessions ; tu peux en choisir une autre pour une seule session (flèche à côté de **Lancer l'IA**), par [[agent|Agents-IA]] ou par [[automatisation|Automatisations]].

Les clés API sont rangées dans le coffre sécurisé du système (Gestionnaire d'identification Windows, Trousseau macOS, Secret Service sous Linux), jamais en clair.

Le bouton **Utilisation**, en haut de la fenêtre, montre où tu en es de ton forfait IA.

## Outils

![Page Outils](images/fr/tools.png)

La page **Outils** (palette de commandes › *Outils*) rassemble ce que l'IA peut utiliser sur cet ordinateur :

- **Machines (SSH)** : les hôtes de ton `~/.ssh/config`, avec un vrai test de connexion (adresse, port, serveur SSH, et si tu veux ta clé), et tes clés SSH (en générer une, ouvrir le dossier). Les machines liées apparaissent dans la barre latérale et sur les pages des projets : clique sur l'une d'elles pour y ouvrir un terminal.
- **Git et GitHub** : ton identité Git (nom et e-mail des commits) et ton compte GitHub, connecté via GitHub CLI (`gh`), pour que l'IA puisse créer des dépôts et des pull requests. Balise propose d'installer GitHub CLI s'il manque.
- **Serveurs MCP** : les outils supplémentaires branchés sur Claude Code, avec un test de bon fonctionnement ; **Ajouter un serveur MCP** pour en brancher un nouveau.
- **Skills** : désactiver un skill (l'IA ne le voit plus, rien n'est supprimé) ou le supprimer (il part à la Corbeille).
- **Plugins** : activer, désactiver ou désinstaller les plugins. Les changements s'appliquent aux nouvelles sessions.

Pour autoriser une clé sur un serveur, ajoute sa clé publique dans le fichier `~/.ssh/authorized_keys` du serveur.

---
← [[Agents IA|Agents-IA]] · Suite : [[Réglages]] →
