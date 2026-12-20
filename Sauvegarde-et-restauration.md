*🇬🇧 [[English version|Backup-and-restore]]*

# Sauvegarde et restauration

Un clic enregistre **tout** dans un seul `.zip`, que tu peux restaurer sur cet ordinateur ou un autre, même sur un autre système (Windows ⇄ macOS ⇄ Linux).

## Tout sauvegarder

**Réglages › Données › Tout sauvegarder** (ou palette de commandes › *Sauvegarder tout*).

![Fenêtre de sauvegarde](images/fr/backup.png)

Choisis ce qui part dans la sauvegarde :

- **Fichiers des projets** : le contenu des dossiers de tes projets.
- **Version allégée** : sans les dossiers lourds que les outils recréent tout seuls (`node_modules`, `.venv`…). Recommandé.
- **Notes Obsidian** : tout ton coffre, si tu en utilises un.
- **Conversations IA** : l'historique des sessions de chaque projet, pour pouvoir les reprendre.

Toujours inclus : espaces, projets, tâches, planning, agents, automatisations et réglages. **Les clés API ne sont jamais exportées** : elles restent dans le coffre sécurisé du système.

Garde le `.zip` sur un disque externe ou un dossier cloud.

## Restaurer

**Réglages › Données › Restaurer** (ou palette de commandes › *Restaurer une sauvegarde complète*), puis choisis le `.zip`.

- **Remettre les projets à leur emplacement d'origine**, quand c'est possible sur cet ordinateur. Un dossier qui existe encore est simplement rattaché, sans y toucher.
- Choisis un **dossier où recréer le reste** (par exemple quand tu changes d'ordinateur).
- **Rien n'est écrasé** : les fichiers et notes déjà présents sont conservés. Les projets déjà présents dans Balise sont ignorés.
- Les automatisations restaurées sont **mises en pause** : réactive-les quand tu es prêt.

Les chemins sont adaptés à la nouvelle machine : une sauvegarde faite sur Windows se restaure sans problème sur un Mac ou sous Linux.

## Exporter ou importer quelques projets

Pour envoyer un ou plusieurs projets à quelqu'un, ou les déplacer seuls : palette de commandes › **Exporter des projets**, ou clic droit sur un projet › **Exporter…**. De l'autre côté : palette de commandes › **Importer une sauvegarde**, puis choisis où les recréer.

---
← [[Réglages]] · Suite : [[Raccourcis clavier|Raccourcis-clavier]] →
