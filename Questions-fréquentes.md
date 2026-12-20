*🇬🇧 [[English version|FAQ]]*

# Questions fréquentes et dépannage

## Installation

**Windows affiche « Windows a protégé votre ordinateur » / Éditeur inconnu.**
Balise n'est pas encore signé. Clique sur **Informations complémentaires › Exécuter quand même**, ou utilise l'installateur en une ligne de la page [[Installer Balise|Installer-Balise]], qui évite cet avertissement.

**macOS indique que Balise « ne peut pas être ouvert ».**
L'app n'est pas encore notariée par Apple. Clique sur **Terminé**, puis **Réglages Système › Confidentialité et sécurité › Ouvrir quand même**. L'installateur en une ligne évite ce blocage.

**Linux : l'AppImage ne se lance pas.**
Les AppImage ont souvent besoin de FUSE 2. L'installateur Linux en une ligne fonctionne sans. Sinon, installe `libfuse2` (Ubuntu/Debian) ou utilise le paquet `.deb` / `.rpm`.

## Sessions

**« Claude Code n'est pas connecté ».**
Clique sur **Ouvrir dans un terminal** dans le message, puis suis les étapes de connexion de Claude Code (ou lance `claude` une fois dans n'importe quel terminal). Ouvre ensuite une nouvelle session.

**L'IA me demande l'autorisation tout le temps.**
Choisis un mode plus permissif avec le bouton sous la zone de saisie (par exemple **Modifications acceptées**), et utilise **Toujours autoriser pour cette session** pour les commandes répétées. Voir [[Vue chat|Vue-chat]].

**Puis-je utiliser Balise sans abonnement Claude ?**
Oui : ajoute un fournisseur compatible Anthropic (DeepSeek, OpenRouter, Ollama…) ou une autre IA en ligne de commande (Codex, Gemini CLI) dans [[Connexions IA|Connexions-et-outils]].

**Je préfère le terminal de Claude Code.**
**Réglages › Terminal et aperçu › Affichage des sessions › Terminal**. Tu peux aussi ouvrir une seule conversation dans un terminal avec le bouton terminal du chat.

**Où sont mes conversations ?**
Claude Code les range dans `~/.claude/projects`. Balise les lit à cet endroit : la page **Conversations** et l'onglet **Conversations** de chaque projet les listent, et tu peux reprendre n'importe laquelle.

## Données et confidentialité

**Balise envoie-t-il mes données quelque part ?**
Non. Aucune télémétrie, aucun compte, aucun serveur intermédiaire. Balise lance seulement l'outil d'IA installé sur ton ordinateur, qui communique avec son fournisseur comme d'habitude. La vérification des mises à jour télécharge les informations de version depuis GitHub.

**Où sont les données de Balise ?**
`%APPDATA%\Balise` sur Windows, `~/Library/Application Support/Balise` sur macOS, `~/.local/share/Balise` sous Linux (**Réglages › Données › Dossier des données**). Les clés API sont dans le coffre sécurisé du système.

**Balise peut-il supprimer mes fichiers ?**
Balise lui-même ne supprime jamais tes fichiers sans te demander, et ce qu'il supprime part à la **Corbeille**. L'IA, en revanche, fait ce que tu l'autorises à faire : garde tes projets sous Git et fais des [[sauvegardes|Sauvegarde-et-restauration]] régulières.

## Aide

- Questions, idées, retours : les [Discussions](https://github.com/marqcom/Balise/discussions) (en français ou en anglais).
- Un bug : ouvre un [ticket](https://github.com/marqcom/Balise/issues/new) avec ton système, la version de Balise (**Réglages › À propos**) et les étapes pour le reproduire.

---
← [[Raccourcis clavier|Raccourcis-clavier]] · [[Accueil du guide|Guide-en-français]]
