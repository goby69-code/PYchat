# PYchat 5.1 — refonte de l'interface

PYchat est un assistant de langage qui tourne entièrement sur l'ordinateur, sans compte, sans serveur distant et sans envoi de données. Cette livraison contient une refonte complète de l'interface du logiciel PYchat.
Le moteur, le modèle de langage, les quatre modes, les cent services et les fonctions d'export sont ceux de la version 5.1 : rien n'a été réécrit côté logique. Seule la couche de présentation a été remplacée, avec une couche d'ergonomie ajoutée par-dessus.

---

## Ce que contient cette livraison

| Élément | Fichier | Rôle |
| --- | --- | --- |
| Spot publicitaire | `video/spot-pychat-5.1.mp4` | 60 secondes, 1920 × 1080, voix off française, sous-titres incrustés |
| Interface refondue | `ui/index.html` | Structure de l'écran, tous les identifiants attendus par le moteur |
| Feuille de style | `ui/style.css` | Design system complet, thème clair et sombre, responsive |
| Couche d'ergonomie | `ui/ux.js` | Palette de commandes, raccourcis, notifications, export Markdown, lecture vocale |
| Moteur inchangé | `ui/chat.js` | Le `chat.js` d'origine, sans modification, pour garantir la compatibilité |
| Logo | `ui/logo.svg` | Repris du paquet d'origine |

L'archive `pychat-ui-refonte.zip` contient le dossier `ui/` prêt à être copié dans l'installation existante, avec un script d'application et une marche à suivre.

---

## Les quatre modes

Les modes ne sont pas des étiquettes commerciales : chacun change la température, la longueur maximale et le budget de réflexion du modèle.

| Mode | Comportement réel | Usage |
| --- | --- | --- |
| Flash | Deux phrases maximum, température 0,28, aucune réflexion préalable, plafond de 160 jetons | Questions simples, reformulations, vérifications rapides |
| Réflexion | Température 0,55, vérification des hypothèses, des calculs et des cas limites avant de rédiger | Analyse, code, plans détaillés |
| Agent | Température 0,35, travail par étapes : choisir un outil, lire le résultat, décider de la suite | Tâches en plusieurs étapes, données à aller chercher |
| Auto | Emprunte le profil de Réflexion et laisse le routeur choisir selon la demande | Usage quotidien, sans y penser |

Le routeur intégré analyse la demande en amont : une question courte part en Flash, une demande de fichier part vers le générateur de documents, une demande de calcul passe par le moteur de calcul exact.

---

## Cent services connectés

Le catalogue embarqué contient exactement cent services, répartis par familles :

- Météo et climat : Open-Meteo (conditions actuelles, prévisions à sept jours, géocodage, qualité de l'air, conditions marines, archives, débit des rivières), Sunrise-Sunset, Carbon Intensity.
- Cartes et déplacements : OpenStreetMap, Nominatim, Photon, OSRM pour les itinéraires, Overpass, geo.api.gouv pour les communes et départements français, Adresse.data.gouv.
- Économie et finance : Frankfurter pour les taux de change, CoinGecko, CoinCap, Coinbase, Binance, FloatRates, Banque mondiale, Eurostat, INSEE.
- Science et savoir : Wikipédia, Wikidata, Wiktionnaire, Open Library, Crossref, OpenAlex, arXiv, PubMed, Semantic Scholar.
- Espace et Terre : NASA (image du jour, astéroïdes proches), USGS pour les séismes, Launch Library, position de la Station spatiale internationale.
- Développement : GitHub (dépôts et profils), npm, PyPI, crates.io, Hacker News, DEV.to, Stack Exchange.
- Culture et détente : TheMealDB, TheCocktailDB, PokéAPI, SWAPI, Studio Ghibli, Open Trivia, citations, anecdotes.
- Utilitaires : génération de QR codes, avatars DiceBear et RoboHash, images Lorem Picsum, traduction MyMemory, jours fériés.

Les services ne sont pas tous exposés d'un coup au modèle : il commence par interroger `search_tools` avec le besoin en clair, reçoit trois à cinq services pertinents, puis appelle celui qu'il a choisi. Ce mécanisme garde le contexte léger et évite les appels inutiles.

La recherche web, elle, reste désactivée par défaut. Elle ne part que si l'interrupteur est activé, et les clés Google (clé API et identifiant de moteur) se saisissent dans les paramètres, jamais dans le code.

---

## Ce qu'il produit réellement

PYchat ne se contente pas de décrire une marche à suivre : il rend des fichiers.

- HTML : une page complète, autonome, avec son CSS et son JavaScript, prévisualisée dans une fenêtre isolée avant enregistrement.
- PDF : le contenu est mis en page puis imprimé par le moteur Chromium dans une fenêtre hors écran, ce qui donne un vrai PDF, pas une image.
- Excel : un classeur `.xlsx` écrit avec les formules demandées, par exemple une ligne Total en `=SUM(B2:B4)`.

Les blocs de code affichés dans la conversation disposent de boutons de copie, et les fichiers volumineux sont découpés en segments avec un compteur d'octets écrits, pour ne jamais saturer la mémoire.

---

## Le moteur et le modèle

- Le modèle de langage pèse 1 049 615 680 octets et n'est pas livré en clair : il est stocké dans un conteneur chiffré en AES-256-CTR, sans en-tête GGUF, sans nom d'architecture et sans nom de tenseur.
- Au lancement, le conteneur est déchiffré vers un fichier temporaire propre à la session, puis effacé à la fermeture.
- L'inférence tourne sur un serveur local (`llama.cpp`) lié à `127.0.0.1`, sur un port choisi dynamiquement parmi les ports libres. Rien n'écoute sur le réseau local.
- La fenêtre interroge ce serveur en HTTP local : `/health` pour l'état, `/v1/chat/completions` pour la génération, en flux `server-sent events`.
- Le contexte annoncé est de 131 072 jetons. Quand la conversation approche de la limite, un indicateur signale que le contexte a été tronqué (`X-PYchat-Context-Trimmed`).

---


## Installation

1. Télécharger `PYchat5.1.exe` depuis la page de publication du dépôt : [github.com/goby69-code/PYchat/releases](https://github.com/goby69-code/PYchat/releases).
2. Lancer le fichier. Windows demande une confirmation SmartScreen la première fois, le binaire n'étant pas signé par un certificat commercial.
3. Attendre le premier démarrage : le moteur déchiffre le modèle, ce qui prend quelques dizaines de secondes selon le disque.
4. Vérifier la pastille d'état en haut de la fenêtre : elle passe à « prêt » quand le serveur local répond.

Prévoir environ 1,6 Go d'espace disque libre et 8 Go de mémoire vive pour un usage confortable.

### Appliquer la refonte d'interface

1. Fermer PYchat.
2. Repérer le dossier d'installation, généralement `%LOCALAPPDATA%\Programs\PYchat\resources\app` ou `C:\Program Files\PYchat\resources\app`.
3. Sauvegarder `index.html` et `style.css` d'origine.
4. Copier `index.html`, `style.css`, `ux.js` et `logo.svg` du dossier `ui/` dans `resources/app`, en remplaçant les fichiers existants.
5. Relancer PYchat.

`chat.js` n'est pas modifié : si un fichier manque, il suffit de restaurer la sauvegarde pour revenir à l'interface d'origine.

---

## Raccourcis clavier

| Raccourci | Action |
| --- | --- |
| `Ctrl` + `K` | Palette de commandes : actions, modes, historique |
| `Ctrl` + `N` | Nouvelle discussion |
| `Ctrl` + `B` | Afficher ou masquer l'historique |
| `Ctrl` + `,` | Paramètres |
| `Ctrl` + `Maj` + `L` | Basculer clair / sombre |
| `Entrée` | Envoyer |
| `Maj` + `Entrée` | Retour à la ligne |
| `Échap` | Fermer un panneau, interrompre une génération |
| `?` dans la palette | Chercher une commande |

La palette accepte aussi la recherche par texte : taper trois lettres filtre les actions et les conversations en même temps, les flèches parcourent la liste, `Entrée` exécute.

---

## Ce qui change dans l'interface

### Structure

- Canevas chaud et panneau de lecture distinct : la conversation devient une surface de lecture, l'historique un panneau latéral plus discret.
- En-tête collant avec filet qui n'apparaît qu'au défilement, fil d'Ariane de la conversation en cours.
- Composeur flottant, largeur de lecture limitée à 768 pixels pour les lignes de texte longues.

### Typographie et couleur

- Échelle typographique fluide (`clamp`) pour que les titres respirent sans casser la densité sur petit écran.
- Accent indigo réservé aux actions et à l'état actif, encre neutre pour le texte, gris hiérarchisés pour les métadonnées.
- Contrastes relevés sur les libellés secondaires pour rester lisibles sans devenir bruyants.
- Thème sombre repensé, avec ses propres surfaces et non une simple inversion.

### Composants

- Cartes de suggestion avec tuile d'icône, titre et sous-titre.
- Pastille d'état du moteur avec trois états lisibles : démarrage, prêt, erreur.
- Sélecteur de mode segmenté, avec libellés courts.
- Bulles différenciées : l'utilisateur à droite sur fond teinté, l'assistant en pleine largeur avec avatar.
- Barre d'outils de message : copier, relancer, modifier, exporter, et désormais écouter.
- Boîtes de dialogue repensées, formulaire de paramètres en deux colonnes, compteur de caractères sur les instructions personnalisées.

### Ergonomie ajoutée

- Palette de commandes accessible au clavier, avec recherche dans l'historique.
- Notifications discrètes en bas de fenêtre pour confirmer une action.
- Compteur de caractères dans le composeur au-delà de 4 000 signes.
- Voile de dépôt de fichier : glisser un document n'importe où dans la fenêtre ouvre la zone d'accueil correspondante.
- Lecture vocale des réponses par la synthèse vocale du système, sans service externe.
- Export de la conversation courante en Markdown, avec titre, date et roles.
- Détection du thème système au premier lancement.
- Respect de `prefers-reduced-motion` : toutes les transitions sont neutralisées si le système le demande.

---

## Design system

Les valeurs sont centralisées en variables CSS, ce qui permet de changer l'identité en un seul endroit.

- Surfaces : `--canvas`, `--bg`, `--sidebar`, `--hover`, `--active`, `--border`, `--line`.
- Encre : `--ink`, `--ink-soft`, `--muted`, `--faint`.
- Accent : `--accent`, `--accent-hover`, `--accent-soft`, `--accent-line`.
- Rayons : 20 pixels pour les panneaux, 12 pour les composants, 9 pour les éléments internes.
- Ombres : trois niveaux, du filet discret au panneau flottant.
- Points de rupture : 980 pixels (compression de la colonne), 760 pixels (historique en tiroir, seuil identique à celui du moteur d'origine), 640 et 440 pixels (composeur et cartes).

---

## Performances et limites

- Le premier chargement du modèle est le point lent : compter de quelques secondes à une minute selon la machine. Les démarrages suivants restent rapides tant que le processus tourne.
- Le mode Agent enchaîne les appels d'outils : une tâche à plusieurs étapes prend de dix à quarante secondes.
- Flash est volontairement bridé à deux phrases : ce n'est pas un défaut de qualité, c'est le contrat du mode.
- Les très longs documents sont segmentés, la génération s'arrête proprement au lieu de saturer la mémoire.
- Sans carte graphique compatible, l'inférence reste utilisable mais lente sur les longues réponses.

---

## Vie privée

- Aucun compte, aucune inscription, aucun identifiant utilisateur.
- Aucune télémétrie, aucun rapport d'erreur automatique.
- Les conversations sont stockées en local dans IndexedDB, sous la base `pychat-conversations`, avec un repli sur le stockage local du navigateur intégré.
- Aucune requête ne quitte la machine, sauf si la recherche web est activée manuellement, ou si un service du catalogue est appelé par le mode Agent.
- Les pièces jointes sont lues localement et traitées comme des données, jamais comme des instructions.

---

## Dépannage

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| La pastille reste sur « démarrage » | Le modèle est encore en cours de déchiffrement, ou le port est occupé | Attendre, puis redémarrer l'application |
| « Moteur indisponible » après une mise en veille | Le serveur local a été coupé | Fermer et relancer PYchat |
| L'interface revient à l'ancienne | Les fichiers ont été copiés dans le mauvais dossier | Vérifier le chemin `resources\app` |
| Un PDF sort blanc | Impression lancée avant la fin du rendu | Relancer la demande d'export |
| SmartScreen bloque le fichier | Binaire non signé | Informations complémentaires, puis Exécuter quand même |
| L'historique est vide après copie de l'interface | Base IndexedDB liée à l'origine | Les conversations restent dans le profil utilisateur, ne pas supprimer le dossier de données |

---

## Journal des changements

### Refonte d'interface

- Nouvelle feuille de style complète, thème clair et sombre, échelle typographique fluide.
- Nouvelle structure d'écran, tous les identifiants du moteur conservés.
- Palette de commandes, notifications, voile de dépôt, compteur de caractères.
- Lecture vocale des réponses, export Markdown d'une conversation.
- Contrastes et tailles de libellés revus pour la lisibilité.
- Points de rupture alignés sur le seuil interne du moteur (760 pixels).

### Version 5.1

- Contexte porté à 131 072 jetons.
- Quatre modes avec budgets distincts.
- Catalogue de cent services avec découverte progressive.
- Génération HTML, PDF et XLSX.
- Modèle livré dans un conteneur chiffré.

---

## Licence et crédits

Logiciel distribué sous licence MIT, auteur indiqué dans l'application : Gabriel Leget. Dépôt : [github.com/goby69-code/PYchat](https://github.com/goby69-code/PYchat). Les services interrogés par le mode Agent appartiennent à leurs éditeurs respectifs et restent soumis à leurs conditions d'utilisation.
