*🇬🇧 [[English version|Agents]]*

# Agents IA

Un agent est un **profil d'IA prêt à l'emploi** : un rôle, des instructions, une connexion, un modèle, des autorisations et une consigne de départ. Un clic le lance dans un projet, déjà briefé.

![Page Agents](images/fr/agents.png)

## Utiliser un agent

- Dans la page **Agents**, clique sur **Lancer** sur la carte d'un agent : il démarre dans le projet en cours.
- Ou depuis un projet : la flèche à côté de **Lancer l'IA** liste tes agents.
- Chaque carte montre sa connexion, ses autorisations, les projets où il est disponible, et combien de fois il a servi.

## Partir d'un modèle

Modèles prêts à l'emploi : **Relecteur de code**, **Débogueur**, **Rédacteur de documentation**, **Architecte**, **Testeur**. Clique sur **+** sur un modèle pour l'ajouter, puis adapte-le à tes besoins.

## Créer ou modifier un agent

![Éditeur d'agent](images/fr/agent-editor.png)

- **Nom**, **description courte** et **apparence** (icône et couleur).
- **Rôle et instructions** : qui est l'agent et comment il travaille (*« Tu es un relecteur de code exigeant et bienveillant… »*).
- **Consigne de départ** (facultative) : le premier message envoyé au démarrage (*« Relis les changements en cours. »*).
- **Connexion** et **modèle** (facultatif) : par exemple un modèle plus rapide pour les tâches simples.
- **Autorisations** :
  - **Demander** : demande avant chaque action sensible ;
  - **Modifs auto** : modifie les fichiers sans demander ;
  - **Lecture seule** : mode plan, il analyse et propose sans rien changer ;
  - **Tout autoriser** : aucune confirmation. Seulement pour les agents en qui tu as toute confiance.
- **Outils autorisés sans confirmation** : une liste comme `Read, Grep, Bash(npm test:*)` pour le laisser lancer des commandes sans risque sans demander.
- **Projet** : tous les projets, ou un seul.

## Les sous-agents de Claude Code

Claude Code a aussi des *sous-agents*, définis dans `~/.claude/agents/` : Claude peut les appeler lui-même pendant une session. Le bas de la page Agents les liste. Tu peux **exporter** un agent Balise vers ce format, ou **importer** un sous-agent comme agent Balise.

---
← [[Automatisations]] · Suite : [[Connexions et outils|Connexions-et-outils]] →
