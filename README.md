# TiphysIA — versions publiées

Ce dépôt contient seulement les **fichiers d'installation** de TiphysIA. Ils sont dans l'onglet **Releases**, à droite de cette page. La dernière version est marquée **Latest**.

Pour ouvrir TiphysIA, il te faut une **clé d'accès personnelle** (elle commence par `CERV-`), donnée par l'auteur. Garde-la sous la main.

- [Installer sur Chromebook](#installer-sur-chromebook)
- [Installer sur Windows](#installer-sur-windows)
- [Mettre à jour](#mettre-à-jour)
- [En cas de problème](#en-cas-de-problème)

---

## Installer sur Chromebook

Sur Chromebook, TiphysIA fonctionne dans l'**environnement Linux** intégré à ChromeOS. Il faut compter environ 10 minutes la première fois, surtout pour l'étape 1. Ensuite, TiphysIA se lance en un clic.

> **Message « Les installations de packages Debian ne sont plus prises en charge » ?** C'est normal : ChromeOS n'installe plus les fichiers `.deb` par double-clic ([annonce de Google](https://developers.google.com/chromeos/app-development/develop/news)). Tu n'as plus aucun fichier à télécharger : la commande de l'étape 2 fait tout.

**Chromebooks compatibles**

- Presque tous les Chromebooks sortis depuis 2019. Pour les plus anciens, regarde la [liste de Google](https://www.chromium.org/chromium-os/chrome-os-systems-supporting-linux/).
- Processeur Intel, AMD, MediaTek ou Snapdragon (64 bits) : la bonne version est choisie toute seule.
- Pas compatible si une école ou une entreprise a bloqué Linux.
- Essayé dans les Linux officiels de ChromeOS (Debian 12 et 13), pas sur tous les modèles.

### Étape 1 — Activer Linux (une seule fois)

1. Ouvre les **Paramètres** du Chromebook (l'heure en bas à droite, puis la roue dentée ⚙️).
2. Dans la barre de recherche des Paramètres, tape **Linux**.
3. Ouvre **Environnement de développement Linux**. Selon la version de ChromeOS, il se trouve dans *À propos de ChromeOS → Développeurs* ou dans *Avancé → Développeurs*.
4. Clique sur **Activer** (ou **Configurer**).
5. Dans la fenêtre qui s'ouvre :
   - clique sur **Suivant** ;
   - garde le nom d'utilisateur proposé ;
   - pour la taille du disque, choisis **au moins 10 Go** si on te le demande ;
   - clique sur **Installer**.
6. Attends la fin du téléchargement (quelques minutes). Une fenêtre noire, le **Terminal**, s'ouvre quand c'est prêt. Tu peux la garder ouverte pour l'étape 2.

> Tu ne trouves pas « Développeurs » ni « Linux » ? Ton Chromebook est sans doute géré par une école ou une entreprise qui a bloqué Linux. Dans ce cas, TiphysIA ne peut pas s'y installer.

### Étape 2 — Installer TiphysIA (une seule commande)

1. Ouvre le **Terminal** (lanceur d'applications → **Terminal** ; clique sur **penguin** s'il te le demande).
2. Copie cette commande (bouton de copie à droite du cadre) :
   ```
   curl -fsSL https://github.com/Bastien1612/cerveau-ia-versions/releases/latest/download/installer_chromebook.sh | bash
   ```
3. Colle-la dans le Terminal (**Ctrl + Maj + V**, ou clic droit), puis appuie sur **Entrée**.
4. Attends deux à trois minutes. TiphysIA s'ouvre tout seul dans **Chrome**, à l'adresse `http://localhost:8766/`.

La commande choisit la version de ton processeur, la télécharge, vérifie qu'elle est intacte, l'installe et l'ouvre.

**Les fois suivantes** : lanceur d'applications → dossier **Applications Linux** → **TiphysIA**. Conseil : épingle-le à l'étagère (clic droit sur l'icône → **Épingler**).

### Étape 3 — Première ouverture

1. Colle ta **clé d'accès** (`CERV-…`) puis valide.
2. Suis l'assistant du premier lancement : choix du dossier de tes projets et des IA à brancher.
3. Pour **Claude**, il faut installer Claude Code dans le Terminal Linux puis te connecter avec ton compte (voir https://claude.com/claude-code). Les autres IA se branchent avec tes propres clés, dans la page **Mes IA**.

**Limites de la version Chromebook (bêta)** : le micro flottant, le guide qui suit l'écran, la capture d'écran et l'installation automatique des IA locales sont propres à Windows. Ces fonctions ne sont pas disponibles ici.

---

## Installer sur Windows

1. Ouvre l'onglet **[Releases](../../releases/latest)**, puis télécharge `Installer_TiphysIA_<version>.exe` dans **Assets**.
2. Double-clique dessus. Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Suis les étapes. TiphysIA s'installe pour toi seul, sans droits administrateur, avec un raccourci **TiphysIA** sur le Bureau.
4. Au premier lancement, colle ta **clé d'accès** (`CERV-…`).

---

## Mettre à jour

- **Windows** : TiphysIA vérifie seul les nouvelles versions. Sinon, utilise le bouton **🔄** en haut à droite. La mise à jour garde tes données.
- **Chromebook** : TiphysIA te prévient qu'une nouvelle version existe. Colle de nouveau la commande de l'étape 2 dans le Terminal, quand aucune IA ne répond. Tes données sont gardées.

Chaque fichier publié est **signé** (fichier `.sig` à côté). TiphysIA refuse d'installer un fichier modifié.

---

## En cas de problème

- **Chromebook, rien ne s'ouvre après le clic sur TiphysIA** : attends 20 secondes, puis ouvre toi-même Chrome à l'adresse `http://localhost:8766/`.
- **Chromebook, « command not found » ou « unknown command »** : la commande a été collée ailleurs que dans le Terminal Linux (**penguin**).
- **Chromebook, toujours bloqué** : dans le Terminal, tape `tiphysia` puis **Entrée**, et envoie à l'auteur le message qui s'affiche.
- **Clé refusée** : vérifie que tu l'as copiée en entier, tirets compris. Si elle est toujours refusée, demande une nouvelle clé à l'auteur.

Confidentialité : tout reste sur ton ordinateur. Rien n'est envoyé à l'auteur de TiphysIA. Seule l'IA que tu choisis reçoit les messages que tu lui envoies.
