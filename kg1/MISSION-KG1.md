# Mission KG1 : notes pour Claude Code

Ce fichier explique à une prochaine session de Claude Code ce qu'est l'appli Mission KG1, où la trouver, ce qui a été fait et comment.

## Ce que c'est

Une appli web de révision pour un enfant en **KG1** (dernière année de maternelle) dans une école des Émirats. C'est la maman qui fait réviser. Elle est francophone, apprend l'arabe et le lit avec les harakat.

Le principe : une carte à la fois.
- En haut, une grande image pour l'enfant : lettre, emoji, mot, objets à compter ou forme dessinée en SVG.
- En dessous, la question en arabe pour la maman, avec harakat, et sa traduction en français.
- La maman peut **écouter** la question (voix du téléphone), la **dire au micro** pour vérifier sa prononciation, et afficher une **traduction mot à mot**.
- « Voir la réponse » affiche la réponse attendue en arabe et en français. La maman note ensuite « Il a su ! » ou « Pas encore ».

## Où trouver l'appli

- **Dépôt GitHub** : `thelazymums/mission-amman`, branche `main`. Il est **public**, donc on n'y met jamais de données personnelles (nom de l'enfant, école, e-mail).
- **Fichier** : `kg1/index.html`. C'est une seule page HTML autonome : CSS et JS dans le fichier, aucune dépendance. Seule la police Baloo Bhaijaan 2 vient de Google Fonts.
- **En ligne** (GitHub Pages, branche `main`, racine) : https://thelazymums.github.io/mission-amman/kg1/
- C'est une **appli web**, hébergée sur GitHub Pages. On l'ouvre dans Chrome sur un téléphone Android, avec le lien ci-dessus.
- **Même dépôt** :
  - `index.html` est **Mission Amman** (dialogues en arabe jordanien, choix femme / homme).
  - `paris/index.html` est **Mission Paris** (le jeu inverse : du français pour un arabophone, avec traduction mot à mot en arabe).

## Les sources du contenu

Le contenu vient des **plans de la semaine de l'école** (« الخطة الأسبوعية لقسم رياض الأطفال »), semaines 2 à 10 du premier trimestre 2026-2027. La maman les a envoyés en PDF dans la conversation, et ils ne sont **pas** dans le dépôt.

Une partie des leçons n'était qu'en images dans les PDF : religion, sciences, Émirats, vendredis. Ces pages ont été converties en PNG avec `pdftoppm`, puis lues à l'œil.

Pour ajouter une semaine (11, 12…) : demander le nouveau PDF à la maman, le lire de la même façon (texte avec `pdftotext`, images avec `pdftoppm`), puis ajouter les cartes avec le bon numéro de semaine `w`.

Il y a deux unités dans ces semaines : « من أنا » (semaines 2 à 6) et « أنا إماراتي » (semaines 7 à 10).

## Comment le code est organisé (`kg1/index.html`)

Tout est dans un seul `<script>`, découpé en sections commentées :

1. **`/* Le programme complet */`** : les données.
   - `SUB` : les 7 matières (clé, nom, couleur) : `ar` Arabe, `ma` Maths, `sc` Sciences, `em` Émirats, `re` Religion, `en` Anglais, `fe` Vendredis.
   - `add(w, s, v, q, qf, a, af, lang, n)` ajoute une carte au tableau `C`. Les paramètres :
     - `w` : la semaine.
     - `s` : la matière.
     - `v` : l'image (voir plus bas).
     - `q` et `qf` : la question en arabe (ou en anglais), et sa traduction.
     - `a` et `af` : la réponse et sa traduction.
     - `lang` : `"ar"` par défaut, `"en"` pour l'anglais.
     - `n` : une note facultative, affichée en petit.
   - `emo(w, s, [[emoji, q, qf, a, af], …])` est un raccourci pour les cartes avec un emoji.
   - `v.t` donne le type d'image : `big` (grand texte), `emo`, `word`, `count` (n objets), `more` (deux groupes à comparer), `shape` (cercle, triangle, carré ou rectangle en SVG), `line` (ligne verticale ou ronde).
   - L'identifiant d'une carte vaut `w|s|q|a|v.x`. Si on change le texte d'une carte, on perd la progression de cette carte.
   - Des boucles fabriquent les cartes à partir de listes :
     - `LET` : les lettres arabes de chaque semaine et leurs mots. Pour chaque lettre, on obtient son nom, ses 3 sons (fatha, kasra, damma), « dis un mot qui commence par… » et chacun de ses mots.
     - `POS` : où est la lettre dans le mot (début, milieu, fin).
     - `SIGHT` : les mots à lire d'un coup d'œil.
     - `SURA()` : une sourate en entier, plus une carte « complète le verset suivant » par verset. Les sourates sont Al-Ikhlas, Al-Fatiha et An-Nas.
     - `EN` : les lettres anglaises et leurs mots.
2. **`/* Traduction mot à mot */`** : l'objet `GL`, qui donne le français de chaque mot arabe qui apparaît dans une **question** (exactement comme il est écrit, avec ses harakat). **Quand on ajoute une question, il faut ajouter ses nouveaux mots dans `GL`**. Sinon, la puce de traduction reste vide.
3. **`/* État */`** : la progression est enregistrée dans `localStorage`, sous la clé `"kg1"`. On y trouve le mode, la semaine, la matière, `kid[id]` (1 = su, 0 = pas encore), les points de la maman, les étoiles de l'enfant, les temps du chrono et `tr` (traduction allumée ou non). La progression est propre à chaque navigateur et à chaque appareil.
4. **`makeDeck()`** prépare la série de cartes.
   - Mode « Révision du jour » : 10 cartes, en commençant par les cartes ratées, puis les nouvelles, puis celles déjà sues.
   - Mode « Par semaine » : on filtre par semaine et par matière.
5. **`grade()`** compare ce que la maman a dit à la question. Il normalise le texte (enlève les harakat, unifie alif, ta marbuta et ya), puis calcule la distance de Levenshtein mot par mot. Un mot est vert à partir de 0,75 et orange à partir de 0,5. La maman gagne +10 points si le score atteint 80 %, +5 s'il atteint 50 %.
6. **`cardView()`, `endView()`, `chronoView()`** dessinent les écrans. Sur chaque carte, on trouve :
   - les flèches ⇤ ← → ;
   - les boutons 🔊 Écouter, 🎤 Je la dis et 🇫🇷 Traduction ;
   - le bouton « Voir la réponse ».
7. **`speak()` et `mic()`** : `speechSynthesis` pour la voix (arabe `ar-AE`, anglais `en-US`) et `webkitSpeechRecognition` pour le micro (`ar-AE` ou `en-US`).

Les trois modes de la page :
- **Révision du jour**.
- **Par semaine**.
- **Lecture chrono** : l'enfant lit les mots à lire d'un coup d'œil (en arabe ou en anglais) en étant chronométré, comme l'école le demande, et la page garde l'historique de ses temps.

## Comment vérifier une modification

Il n'y a pas de tests automatiques. On vérifie avec Playwright, dans une fenêtre de téléphone de 390 × 844 :
- Simuler le micro en remplaçant **à la fois** `window.SpeechRecognition` et `window.webkitSpeechRecognition` par une petite classe qui renvoie un texte choisi d'avance.
- Parcourir les cartes, cliquer sur tous les filtres de semaine et de matière, et vérifier qu'il n'y a aucune erreur de page (`pageerror`).
- Vérifier avec un petit script Node qu'aucun identifiant de carte n'est en double, et que tous les mots des questions ont une traduction dans `GL`.

## Préférences de la maman (à respecter)

- On lui répond **en français**, avec des messages courts. Pas de pavés de texte : du court et de l'interactif.
- **Pas de transcription phonétique** pour elle : elle lit l'arabe avec les harakat.
- **Pas de contenu avec de la musique.**
- **Ne jamais retirer une fonction sans lui demander d'abord.**
- On lui parle avec « tu ».

## Publier une modification

- Faire un commit sur `main` et le pousser. GitHub Pages met la page à jour en une minute environ. La maman doit ensuite recharger la page dans Chrome (⋮ puis ↻).
- Messages de commit en français, du type « Mission KG1 : … ».
