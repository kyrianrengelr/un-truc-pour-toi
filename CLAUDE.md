# Site surprise pour Nina

Petit site mobile offert par Kyrian à sa copine Nina pour lui annoncer un voyage à **Rome** (11 au 15 février). Elle connaît les dates, pas la destination, et elle est persuadée que c'est Barcelone. Elle l'ouvre sur son téléphone avec une puce NFC.

## Technique
- Un seul fichier : `index.html` (HTML, CSS et JS). Pas de framework, pas de build, aucune ressource externe (polices dans `fonts/`).
- Hébergement : GitHub Pages, branche `main`, dossier racine. Pas de domaine personnalisé.
- Textes personnalisables : objet `CONFIG` en haut du fichier. Questions : tableau `QUIZ`.
- Tester une étape : `?etape=matcha`, `quiz`, `vol`, `labyrinthe` ou `final`.
- La progression est gardée dans `localStorage` (clé `etape`), puis effacée après la révélation.
- Garder tous les chemins relatifs : le site est servi dans un sous-dossier `/nom-du-repo/`.

## Déroulé validé
1. **Matcha** : fouetter en cercles au doigt. Trop lent = grumeaux, trop vite = ça déborde. Donne l'indice 1.
2. **Quiz de couple** : 5 questions, le bouton « Moi » s'enfuit. Donne l'indice 2.
3. **Vol pour Barcelone** : 10 tapas à attraper, fausse arrivée, puis « Mauvais avion ».
4. **Labyrinthe** : trois sorties, toutes mènent au même endroit.
5. **Final** : faux chargement, carte à gratter « AMOR », puis les lettres s'inversent en « ROMA ».

## Règles
- Ne jamais écrire « Rome » dans le nom du repo, l'URL, le `<title>` ou un écran avant le final.
- Les indices sont vrais pour Rome mais compatibles avec Barcelone.
- On ne peut jamais perdre pour de bon.
- Ton taquin, en français, tutoiement. Le copain s'appelle Kyrian.
- Tout est pensé pour le doigt, à partir de 375 px de large.

## Design : bureau rétro Y2K girly
- Fausses fenêtres `.win` avec barre de titre, contour 2 px et ombre dure. Barre des tâches en bas : un cœur par épreuve réussie.
- Couleurs : rose `#ff9bd2`, rose vif `#f0439f`, lilas `#cdb5f7`, beurre `#fff0a3`, vert matcha `#c4e58a`, texte prune `#43173a`. **Pas de bleu.**
- Polices : Bagel Fat One (titres), DM Mono (texte).
- Autocollants SVG originaux (`<defs>`). Pas de personnages ni de logos de marques.
