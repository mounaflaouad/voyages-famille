# CLAUDE.md — Nos voyages en famille

Site familial privé de voyages, publié sur GitHub Pages :
https://mounaflaouad.github.io/voyages-famille/

## À savoir avant tout

- **Ce dépôt ne contient que le site compilé et chiffré.** Chaque `*.html` est
  une page `lock.html` qui embarque la vraie page chiffrée (AES-GCM, clé dérivée
  du mot de passe par PBKDF2-SHA256, 600 000 itérations). N'éditez jamais ces
  fichiers à la main : ils sont régénérés à chaque publication.
- **Les sources sont dans le dossier partagé du projet**, pas ici :
  `/mnt/project-files/travel/public-site/source/` (scripts de build dans
  `source/build/`).
- **Le mot de passe n'est stocké nulle part.** Demandez-le à l'utilisateur au
  moment de publier, passez-le seulement via la variable `VF_PW`, et ne
  l'écrivez jamais dans un fichier, un commit ou la mémoire du projet.
- Le dépôt est **public** : rien de personnel ni de secret en clair ici
  (seuls ce fichier, `sw.js`, le manifeste et les icônes ne sont pas chiffrés).
- Branche `main` : le site publié. Branche `donnees` : données partagées de la
  famille (rêves, checklist), chiffrées avec la même clé (`partage.enc`,
  `cle.enc`). Ne pas y toucher depuis le build.

## Structure des sources

- `index.html` : accueil (carte du monde, frise, compte à rebours + météo,
  « Il y a un an », Nos rêves, playlists, panneau « Partage en famille »).
  Son en-tête (header + nav) sert de modèle aux pages générées.
- Données partagées, inlinées dans les pages au chiffrement :
  `data.js` (voyages, `NEXT[key].budget`), `galeries.js` (photos),
  `albums.js`, `livre.js` (`LIVRE`, ≤ 60 photos par album), `musique.js`
  (`PLAYLISTS` Spotify), `reves.js`, `partage.js`, `carnet.js`, `enfants.js`,
  `globe-lib.js` (d3-geo + topojson), `monde.js` (world-atlas 110m).
- Une page par voyage : `ete2017.html`, `paris2023.html`, `croisiere.html`,
  `dubai.html`, etc.
- Pages générées par `build/pages.py` (ne pas les éditer directement) :
  `enfants.html`, `carnet.html`, `passeport.html`, `retro2026.html`,
  `livre.html`, `film.html`, `recit.html`. Leur JS vient de `build/*.js`
  (`enf.js`, `car.js`, `pass.js`, `scratch.js`, `retro.js`, `livrepage.js`,
  `film.js`, `recit.js`).
- PWA : `sw.js`, `manifest.webmanifest`, `icon-*.png`.

## Rebuild et publication

```bash
SRC=/mnt/project-files/travel/public-site/source
# 1. pages.py lit ses JS dans /home/user/gen2/ (chemin codé en dur)
mkdir -p /home/user/gen2 && cp $SRC/build/*.js /home/user/gen2/
# 2. Régénérer les pages dérivées (à lancer depuis le dossier source)
cd $SRC && python3 build/pages.py
# 3. Chiffrer vers le clone du dépôt (vide d'abord le dossier de sortie)
pip install cryptography  # si besoin
VF_PW='<demander à l’utilisateur>' python3 $SRC/build/encrypt.py $SRC /home/user/voyages-famille
# 4. Publier : commit sur main et push (historique écrasé, force-push sur main uniquement)
```

`encrypt.py` inline chaque `<script src="x.js">`, chiffre chaque page, recopie
en clair `sw.js`, le manifeste, les icônes, `CLAUDE.md`, puis écrit
`.nojekyll` et `README.md`.

## Mise à jour automatique des voyages passés

Rien à publier quand un voyage se termine : tout se calcule dans le navigateur à
partir de `end` (`TRIPS`, `data.js`). Le lendemain, `isPast()` fait passer le
billet dans « Nos souvenirs », `visitedCities()` ajoute les villes du voyage à
la carte et aux chiffres, `lightCountries()` colorie ses pays. Une page restée
ouverte se recharge d'elle-même au retour.

Pour un nouveau voyage, remplir `TRIPS`, `ROUTES`, `NEXT` et `PLACES`. Le pays
(`c`) doit être écrit exactement comme le `data-c` de la carte d'`index.html`
(noms français, ex. « Émirats arabes unis »). `CITY_ALIAS` évite les doublons
quand une étape figure déjà dans `CITIES` sous un autre nom.

## Pièges connus

- **Garder `build/salt.bin`.** Changer le sel ou le mot de passe déconnecte
  les appareils qui ont mémorisé la clé et rend illisibles `partage.enc` /
  `cle.enc` (il faudrait les rechiffrer).
- **Nouvelle page** : l'ajouter à la liste `PRE` de `sw.js` et incrémenter la
  version du cache (`vf-vN`), sinon elle ne sera pas disponible hors ligne.
- **Nav** : elle vit dans `header.top` d'`index.html` ; `pages.py` ne doit pas
  en ajouter une deuxième. L'en-tête est une carte arrondie en haut de page,
  de la même largeur que les sections (la barre latérale a été refusée).
- Valise et Budget sont masqués par CSS
  (`#valise,#budget{display:none!important}`) : le code est conservé exprès.
- Les rêves ajoutés depuis le site restent sur l'appareil (localStorage) sauf
  synchro ; pour un rêve permanent pour tous, l'ajouter dans `reves.js`.
- Photos : URL lh3 avec suffixe `-rw` (webp) et `srcset`.
- Le jeton GitHub de la synchro est saisi par l'utilisateur dans le site et
  stocké chiffré (`cle.enc`) : Claude ne le manipule jamais.

## Vérifier

Après publication, ouvrir le site, déverrouiller avec le mot de passe, et
parcourir l'accueil plus une page générée (ex. `film.html?v=<clé>`) pour
vérifier qu'aucun script ne manque.
