# TiphysIA — versions publiées

Ce dépôt contient seulement les **fichiers d'installation** de TiphysIA. Ils sont dans l'onglet **Releases**, à droite de cette page. La dernière version est marquée **Latest**.

Pour ouvrir TiphysIA, il te faut une **clé d'accès personnelle** (elle commence par `CERV-`), donnée par l'auteur. Garde-la sous la main.

- [Installer sur Chromebook](#installer-sur-chromebook)
- [Installer sur Windows](#installer-sur-windows)
- [Mettre à jour](#mettre-à-jour)
- [En cas de problème](#en-cas-de-problème)

---

## Installer sur Chromebook

Sur Chromebook, TiphysIA fonctionne dans l'**environnement Linux** intégré à ChromeOS. Ces étapes sont **obligatoires** : ChromeOS ne permet pas d'installer TiphysIA autrement. Il faut compter environ 10 minutes la première fois, surtout pour l'étape 1. Ensuite, TiphysIA se lance en un clic.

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

### Étape 2 — Savoir quel fichier télécharger

Il existe deux fichiers, selon le processeur du Chromebook :

| Le Terminal répond | Fichier à télécharger |
|---|---|
| `amd64` | `TiphysIA_<version>_amd64.deb` (processeur Intel ou AMD) |
| `arm64` | `TiphysIA_<version>_arm64.deb` (processeur MediaTek ou Snapdragon) |

Pour savoir lequel prendre :
1. Ouvre le **Terminal** (lanceur d'applications → dossier **Applications Linux** → **Terminal**).
2. Clique sur **penguin** s'il te le demande.
3. Tape cette commande puis appuie sur **Entrée** :
   ```
   dpkg --print-architecture
   ```
4. Note la réponse : `amd64` ou `arm64`.

### Étape 3 — Télécharger TiphysIA

1. Ouvre l'onglet **[Releases](../../releases/latest)** de ce dépôt (dernière version).
2. Tout en bas, dans **Assets**, clique sur le fichier `.deb` qui correspond à ta réponse de l'étape 2.
3. Le fichier arrive dans **Téléchargements**.

### Étape 4 — Installer le paquet

1. Ouvre l'appli **Fichiers**, puis **Téléchargements**.
2. **Double-clique** sur le fichier `TiphysIA_….deb`.
3. Une fenêtre « Installer l'application avec Linux » s'ouvre : clique sur **Installer**.
4. Attends le message « Installation terminée » (environ une minute), puis clique sur **OK**.

### Étape 5 — Lancer TiphysIA

1. Ouvre le **lanceur d'applications** (le rond en bas à gauche, ou la touche 🔍).
2. Ouvre le dossier **Applications Linux**, puis clique sur **TiphysIA**.
3. Après quelques secondes, TiphysIA s'ouvre dans **Chrome**, à l'adresse `http://localhost:8766/`.
4. Le premier lancement prend un peu plus de temps, car l'application se met en place.

Conseil : ajoute cette page à tes **favoris** Chrome, ou épingle TiphysIA à l'étagère (clic droit sur l'icône → **Épingler**).

### Étape 6 — Première ouverture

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
- **Chromebook** : TiphysIA te prévient qu'une nouvelle version existe. Télécharge le nouveau `.deb` (étapes 3 et 4), puis installe-le par-dessus l'ancien. Tes données sont gardées.

Chaque fichier publié est **signé** (fichier `.sig` à côté). TiphysIA refuse d'installer un fichier modifié.

---

## En cas de problème

- **Chromebook, rien ne s'ouvre après le clic sur TiphysIA** : attends 20 secondes, puis ouvre toi-même Chrome à l'adresse `http://localhost:8766/`.
- **Chromebook, « Installer avec Linux » n'apparaît pas** : Linux n'est pas activé (étape 1), ou tu as pris le mauvais fichier (étape 2).
- **Chromebook, toujours bloqué** : dans le Terminal, tape `tiphysia` puis **Entrée**, et envoie à l'auteur le message qui s'affiche.
- **Clé refusée** : vérifie que tu l'as copiée en entier, tirets compris. Si elle est toujours refusée, demande une nouvelle clé à l'auteur.

Confidentialité : tout reste sur ton ordinateur. Rien n'est envoyé à l'auteur de TiphysIA. Seule l'IA que tu choisis reçoit les messages que tu lui envoies.
