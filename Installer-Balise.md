*🇬🇧 [[English version|Installation]]*

# Installer Balise

Il faut deux choses : un assistant IA (Claude Code) et Balise lui-même.

## 1. Installer Claude Code (une seule fois)

| Système | Commande |
|---|---|
| Windows (PowerShell) | `irm https://claude.ai/install.ps1 \| iex` |
| macOS / Linux | `curl -fsSL https://claude.ai/install.sh \| bash` |
| Tout système avec Node.js 18+ | `npm install -g @anthropic-ai/claude-code` |

Lance ensuite `claude` une fois dans un terminal et suis les étapes de connexion.

> **Pas de compte Claude ?** Tu peux quand même utiliser Balise avec une API compatible Anthropic (DeepSeek, OpenRouter, Ollama…) ou une autre IA en ligne de commande (Codex, Gemini…). Voir [[Connexions et outils|Connexions-et-outils]].

## 2. Installer Balise

Les installateurs en une ligne sont les plus simples : ils téléchargent la dernière version, l'installent pour ton compte seulement (sans droits administrateur) et évitent les avertissements de sécurité.

| Système | Recommandé |
|---|---|
| **Windows 10/11** | Dans PowerShell : `irm https://raw.githubusercontent.com/marqcom/Balise/main/scripts/install-windows.ps1 \| iex` |
| **macOS 11+** (Intel et Apple Silicon) | Dans le Terminal : `curl -fsSL https://raw.githubusercontent.com/marqcom/Balise/main/scripts/install-macos.sh \| bash` |
| **Linux** (x86_64) | `curl -fsSL https://raw.githubusercontent.com/marqcom/Balise/main/scripts/install-linux.sh \| sh` |

Tu peux aussi télécharger un fichier depuis la **[dernière version](https://github.com/marqcom/Balise/releases/latest)** :

- **Windows** : `Balise_x.y.z_x64-setup.exe`. Balise n'est pas encore signé, donc SmartScreen affiche « Éditeur inconnu » : clique sur **Informations complémentaires › Exécuter quand même**.
- **macOS** : `Balise_x.y.z_universal.dmg`, glisse Balise dans Applications. Au premier lancement, macOS le bloque (l'app n'est pas notariée) : clique sur **Terminé**, puis **Réglages Système › Confidentialité et sécurité › Ouvrir quand même**.
- **Linux** : `.deb` (Ubuntu, Debian, Mint), `.rpm` (Fedora, openSUSE) ou `.AppImage` (toutes les distributions). Seule l'AppImage se met à jour toute seule.

## 3. Premier lancement

Au premier lancement, Balise retrouve les dossiers où tu as déjà utilisé Claude Code et propose de les importer comme projets. Tu peux passer cette étape et ajouter tes projets plus tard.

Ensuite :

1. Crée un projet avec **+ Nouveau projet** (voir [[Projets et espaces|Projets-et-espaces]]).
2. Clique sur **Lancer l'IA** dans la page du projet.
3. Écris ce que tu veux dans le chat et appuie sur **Entrée**.

## Mises à jour

Balise vérifie au démarrage s'il existe une nouvelle version. Tu peux alors l'installer en un clic (le téléchargement est vérifié par une signature) ou plus tard. La version actuelle et le bouton **Vérifier les mises à jour** sont dans **Réglages › À propos**.

## Désinstaller

- **Windows** : Paramètres › Applications › Balise › Désinstaller.
- **macOS** : glisse Balise des Applications vers la Corbeille.
- **Linux** : supprime le paquet (`sudo apt remove balise` / `sudo dnf remove balise`) ou le fichier AppImage.

Tes données (projets, tâches, réglages) restent dans le dossier de données tant que tu ne le supprimes pas : `%APPDATA%\Balise` sur Windows, `~/Library/Application Support/Balise` sur macOS, `~/.local/share/Balise` sur Linux. Tes propres dossiers de projets ne sont jamais touchés.

---
Suite : [[Projets et espaces|Projets-et-espaces]] →
