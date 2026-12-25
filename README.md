# Histoires pour les Hobbits : version web (iPhone, iPad, Android, ordinateur)

**Version 2.7** (le numéro s'affiche en bas de la liste des albums)

## Historique des versions

- **2.7** : minuteur d'arrêt sur l'écran de lecture. Un appui : arrêt dans 15 min ; deux : 30 min ; trois : 1 h ; quatre : annulé. Le temps restant s'affiche sur le bouton, et le son baisse doucement avant l'arrêt.
- **2.6.1** : correctif de mise à jour sur smartphone (le style pouvait rester ancien après une mise à jour). L'application recharge maintenant toujours ses fichiers à jour.
- **2.6** : la signature « Par Tonton Pascal » s'affiche sous le logo sur l'écran de chargement.
- **2.5** : reprise de lecture par morceau (chaque morceau garde sa position) avec, sur chaque morceau commencé, une barre de progression et le temps écouté, le temps restant et le pourcentage. Les anciennes positions sont reprises automatiquement.
- **2.4** : nouveau tri « Année de création » (ordre chronologique d'après l'année inscrite dans les mp3 ; les albums sans année viennent à la fin).
- **2.3.1** : nouvelle icône d'écran d'accueil (médaillon aux glands) et favicon.
- **2.3** : en mosaïque, les couvertures restent alignées sur une même ligne même quand un titre passe sur deux lignes.
- **2.2.2** : relais plus économe (au plus 2 appels à Google par vérification, quel que soit le nombre d'albums) ; en cas d'échec de lecture, le message indique la réponse du relais.
- **2.2.1** : le relais ne dépend plus du champ « parents » de Google (corrige l'erreur « dossier introuvable » en mode relais) ; le message d'erreur donne plus de détails.
- **2.2** : relais Cloudflare (la clé Google n'est plus dans le dépôt public), numéro de version affiché.
- **2.1** : mini-lecteur en bas de la bibliothèque (précédent, −15 s, lecture/pause, +15 s, suivant).
- **2.0** : design « livre de contes », logo, écran de chargement à lumière vacillante, nom d'écran d'accueil.
- **1.0** : première version : albums, recherche, tri, liste/mosaïque, reprise de lecture, lecture en arrière-plan.


Même application que sur Android, mais installable depuis le navigateur, sans App Store :
albums et pochettes, affichage liste/mosaïque, recherche, tri (alphabétique, artistes, date d'ajout),
lecture avec ±15 s, morceau précédent/suivant, reprise là où vous vous êtes arrêté,
lecture écran verrouillé avec commandes sur l'écran de verrouillage.

Elle lit le même dossier Drive partagé par lien (`1D9IVjeXlD95Vb4XQD2RQEefL_M5BFtOx`).

## Mise en ligne (une seule fois, gratuit)

### 1. Créer une 2ᵉ clé API pour le site
Gardez votre clé Android telle quelle : elle ne doit pas être modifiée.
1. https://console.cloud.google.com ▸ votre projet ▸ **API et services ▸ Identifiants ▸ Créer des identifiants ▸ Clé API**.
2. Ouvrez la nouvelle clé :
   - **Restrictions relatives aux applications** ▸ « Sites Web » ▸ ajoutez
     `https://VOTRE-PSEUDO-GITHUB.github.io/*`
   - **Restrictions relatives aux API** ▸ « Restreindre la clé » ▸ cochez **Google Drive API**.
3. Enregistrez et copiez la clé.

Cette clé sera visible dans le code du site, c'est normal : grâce à la restriction, elle ne fonctionne
que depuis votre adresse `github.io`.

### 2. Créer le dépôt GitHub du site
GitHub Pages gratuit exige un dépôt **public** : créez donc un **nouveau dépôt** dédié à la version web
(gardez le dépôt Android privé). Nom suggéré : `histoires-hobbits`.

1. **Add file ▸ Upload files**, puis glissez-déposez **le contenu** de ce dossier (pas le zip) :
   `index.html`, `app.js`, `style.css`, `config.js`, `sw.js`, `manifest.webmanifest`, le dossier `icons`, etc.
2. **Commit changes**.

### 3. Mettre votre clé dans `config.js`
Dans le dépôt, ouvrez `config.js` ▸ icône crayon ▸ collez la clé entre les guillemets de `API_KEY: ""` ▸ **Commit changes**.

### 4. Activer GitHub Pages
**Settings ▸ Pages ▸ Build and deployment ▸ Source : Deploy from a branch ▸ Branch : `main` / `(root)` ▸ Save.**
Au bout d'une minute, l'adresse du site s'affiche : `https://VOTRE-PSEUDO.github.io/histoires-hobbits/`.
(Elle doit correspondre à celle autorisée dans la clé, à l'étape 1.)

### 5. Installer sur l'iPhone / l'iPad
1. Ouvrez l'adresse **dans Safari**.
2. Bouton **Partager** ▸ **Sur l'écran d'accueil** ▸ Ajouter.
3. Lancez l'application depuis l'icône (elle s'ouvre en plein écran, comme une appli).

Sur Android ou ordinateur : menu du navigateur ▸ « Installer l'application ».

## Mises à jour
- Les nouvelles histoires ajoutées dans le Drive apparaissent à l'ouverture de l'appli et avec le bouton ⟳.
- Pour modifier le site lui-même, modifiez les fichiers dans le dépôt : l'appli se met à jour à la prochaine ouverture avec internet.

## À savoir
- La progression de lecture est enregistrée **sur chaque appareil** (pas partagée entre appareils).
  Si vous supprimez l'icône de l'écran d'accueil, ou effacez les données du site dans Safari, elle est perdue.
- Il faut internet pour écouter. La liste déjà chargée reste visible hors connexion.
- Si une histoire ne démarre pas, l'appli essaie automatiquement une 2ᵉ adresse de téléchargement avant d'afficher une erreur.
- Sur l'écran de verrouillage de l'iPhone, iOS choisit lui-même d'afficher soit les boutons « morceau précédent/suivant »,
  soit les boutons ±15 s ; dans l'application, tous les boutons sont toujours présents.

## Nouveautés de cette version (design « livre de contes »)

- Nouveau logo (le livre de contes) : icône de l'application et écran de chargement.
- Interface aux couleurs de la couverture : cuir brun, laiton doré, parchemin ; mode sombre « bibliothèque la nuit ».
- Écran de chargement : le livre au centre, éclairé par une lumière vacillante, au lancement et avec le bouton ⟳.
  Les actualisations automatiques (retour dans l'appli) restent silencieuses pour ne pas masquer la lecture.
- La position de lecture est enregistrée toutes les 2 secondes (au lieu de 5).
- **Mini-lecteur** : dès qu'une histoire est lancée, un bandeau apparaît en bas de la bibliothèque avec
  précédent, −15 s, lecture/pause, +15 s et suivant. Toucher le titre rouvre l'écran de lecture.

### Mettre à jour une installation existante
1. Dans le dépôt GitHub du site : **Add file ▸ Upload files**, puis glissez-déposez le contenu de ce dossier
   (y compris le dossier `icons`). Les fichiers existants sont remplacés.
2. **Ne remplacez pas `config.js`** (il contient votre clé et l'identifiant du dossier) : il n'est pas dans cette mise à jour.
3. **Commit changes**, attendez une à deux minutes, puis fermez complètement l'appli et rouvrez-la.
   La progression de lecture déjà enregistrée est conservée.
4. Sur l'écran d'accueil de l'iPhone, l'icône peut garder l'ancienne image : supprimez-la puis ajoutez-la à nouveau
   (Safari ▸ Partager ▸ Sur l'écran d'accueil). La progression est alors à rejouer depuis le bandeau « Reprendre »,
   mais elle est conservée tant que les données du site Safari ne sont pas effacées.

## Mise à jour : clé Google hors du dépôt (relais Cloudflare, recommandé)

Cette version sait lire le dossier Drive à travers un petit relais Cloudflare qui garde la clé Google secrète
(elle n'est plus visible dans le dépôt public). Suivez `cloudflare/GUIDE-CLOUDFLARE.md`. Votre `config.js` n'est pas
dans le zip : une fois le relais créé, ajoutez-y la ligne `WORKER_URL: "https://hobbits.VOTRE-COMPTE.workers.dev",`
et videz `API_KEY: ""`. Sans `WORKER_URL`, l'appli continue de fonctionner comme avant, avec la clé.
