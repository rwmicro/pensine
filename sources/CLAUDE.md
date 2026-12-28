---
title: "CLAUDE.md — Conventions du vault Pensine"
domain: "Méta"
subdomain: "Configuration"
tags: [claude, conventions, vault, configuration, audio]
date: "2026-07-31"
---
# CLAUDE.md — Conventions du vault Pensine

Instructions à destination de Claude Code pour tout travail dans ce vault Obsidian.

## Langue

- **Toujours produire le contenu en français** — c'est un vault francophone
- Style soutenu mais accessible, vulgarisation de qualité

## Frontmatter YAML obligatoire

Tout fichier `.md` créé doit commencer par :

```yaml
---
title: "Titre de la note"
domain: "Applied Sciences" | "Social Sciences" | autre
subdomain: "Sous-domaine > Catégorie"
tags: [tag1, tag2, tag3]
date: "YYYY-MM-DD"
---
```

### Frise chronologique du site (`year`, `yearEnd`, `period`)

La page `/frise/` de learn-nebula ne liste que les notes qui déclarent `year`, l'année historique dont parle la note (pas la date d'écriture, qui reste `date`). Une note d'histoire qui porte sur un événement ou une période datable doit donc l'avoir :

```yaml
year: 1789        # nombre, négatif avant J.-C. (year: -753)
yearEnd: 1799     # optionnel, pour une période
period: "Depuis 1948"   # optionnel, libellé affiché à côté des années
```

`period` n'est qu'un libellé : sans `year`, la note n'apparaît pas sur la frise. N'y remets pas les années déjà données par `year`/`yearEnd`, elles s'afficheraient deux fois.

### Photo d'une note de personnage ou de lieu (`image`)

Une note sur une personne ou un lieu peut porter une photo, affichée par learn-nebula en haut de la colonne de droite (à côté du titre sur téléphone) :

```yaml
image: "images/portrait-foucault.jpg"   # chemin relatif à la note
image_legende: "Foucault en 1968"
image_credit: "Diário de Lisboa, domaine public"   # auteur, licence ; sans crédit, rien ne s'affiche
image_source: "https://commons.wikimedia.org/wiki/File:…"
```

- Uniquement une image libre (domaine public, CC BY, CC BY-SA), licence vérifiée sur la page Wikimedia Commons du fichier. Pas d'image libre : pas de photo.
- Portrait recadré en 4:5, visage en haut et centré, 800 px de large au plus ; un lieu en 3:2. Ajouter « recadrée » au crédit d'une image CC BY ou CC BY-SA.
- Garder les couleurs d'origine : le sépia est fait par le site.

## Règles de formatage

- `---` autorisé **uniquement** pour le frontmatter — jamais comme séparateur dans le corps
- Titre `# Titre` (H1) en début de fichier après le frontmatter
- **Pas d'emojis** dans le contenu
- Tables markdown pour les comparaisons
- Blocs de code pour les exemples
- Diagrammes mermaid pour les sujets visuels — voir « Diagrammes et animations » pour le choix du type
- **Pas de section "Voir aussi"** — ces sections ont été supprimées en masse

## Rédaction : expliquer, pas énumérer

Une note est un cours, pas une fiche de révision. Le modèle est `Social Sciences/Arts/Mouvements/Impressionnisme.md`.

- **Ouvrir sur l'enjeu** : deux ou trois phrases qui disent pourquoi le sujet compte, ou la question à laquelle la note répond. Jamais un `###` ou une liste juste sous le titre.
- **Progresser** : contexte, idée, exemple, conséquence. Chaque section s'appuie sur la précédente, et les paragraphes sont reliés par des transitions.
- **Expliquer chaque notion à sa première apparition**, avec un exemple concret (une œuvre à écouter, un mot à découper, un cas chiffré). Un terme technique seul dans une puce (« chromatisme accru ») n'apprend rien.
- **Phrases complètes**, avec verbes et articles. Pas de style télégraphique.
- **Puces seulement pour des éléments vraiment parallèles** (une liste d'œuvres, des étapes, des ressources), tableaux pour les comparaisons. Une suite de penseurs ou de notions qui se répondent s'écrit en prose, en les faisant dialoguer.
- **Encadrés avec parcimonie** : un `[!warning] Piège` ou `[!important] Idée clé` doit apporter ce que le texte ne dit pas déjà, jamais le répéter.
- Index, listes de ressources, aide-mémoire d'examen et tableaux de vocabulaire restent des listes : on vient y chercher une information, pas apprendre.

## Structure du vault

```
pensine/
├── Applied Sciences/   # Sciences appliquées (Bio, Chem, CS, Math, Physics, Sport, Echecs...)
├── Social Sciences/    # Sciences sociales (Anthropo, Arts, Histoire, Langues, Philo...)
└── sources/            # Templates, conventions et images
```

## Dossier `Languages - Dialects/`

Les langues suivent une structure standard 01-06 :
- `01-Phonologie/` — alphabet, prononciation, tons
- `02-Communication/` — Phrases-Essentielles, Salutations, Registres, Situations
- `03-Grammaire/`
- `04-Vocabulaire/`
- `05-Culture/`
- `06-Ressources/` — Anki, apps, livres, films

Nommage des dossiers : **français** (Espagnol, Mandarin, Azerbaïdjanais, Turc, Roumain...).

## Prononciation audio (feature du site learn-nebula)

Les notes de langues peuvent embarquer des clips de prononciation, rendus en lecteurs audio sur le site learn-nebula.

### Ajouter un audio

Surligne le terme à prononcer avec la syntaxe :

```
==terme::code==            ex. ==Hola::es==   ==keefak::ar-lb==   ==你好::zh==
==terme::code:female==     pour la voix féminine (male par défaut)
```

Puis lance le script de génération (ci-dessous). Le surlignage devient une image markdown audio :

```
![terme](audio/xxx.mp3)
```

Sur learn-nebula, `rehypeVaultAssets` (lib/markdown.ts) transforme toute image markdown à extension audio en lecteur audio « .pron », avec le `alt` comme label. Ne pas utiliser l'embed Obsidian `![[...]]` : le site ne le convertit pas en lecteur.

### Où vivent les clips

- Un sous-dossier `audio/` à côté de chaque note (chemin note-relative).
- Stockés en git normal (**pas** en git-lfs : budget LFS épuisé en sept. 2026) — à committer (le site clone ce repo dans `content/posts/`). Seuls les `.apkg` restent en LFS.
- `.tts_audio_cache/` est le cache maître local, gitignoré (ne pas committer).

### Codes de langue

| Code | Langue | | Code | Langue |
|------|--------|-|------|--------|
| `fr` | Français | | `ms` | Malais (+ Sambas via `::ms`) |
| `es` | Espagnol | | `zh` | Mandarin |
| `en` | Anglais | | `ar` | Arabe standard (+ Darija via `::ar`) |
| `de` | Allemand | | `ar-lb` | Arabe libanais |
| `tr` | Turc | | `hi` | Hindi |
| `az` | Azéri | | `ta` | Tamoul |
| `ro` | Roumain | | `id` | Indonésien |

Non gérées par ElevenLabs, aucun audio possible : ouïghour, kabyle, hakka, tok pisin.

### Générer

Le tooling est dans **`sources/tts/`** : `highlighter.py` (surligne les tableaux) puis `script_TTS_langues.py` (génère l'audio, ElevenLabs, modèle `eleven_v3`). Détails : `sources/tts/README.md`.

```
cd sources/tts
python highlighter.py "../../Social Sciences/Languages - Dialects" --apply   # surligne
python script_TTS_langues.py "../../Social Sciences/Languages - Dialects/<Langue>"  # génère
```

- Ajouter une langue = une ligne dans le `CONFIG` de `highlighter.py` et le `LANGUAGES` du script.
- Clé API : variable `ELEVENLABS_API_KEY`, ou fichier `sources/tts/.env` (gitignoré).
- Idempotent : une fois converti en `![...](audio/…)`, un terme n'est pas regénéré.
- Attention : le `cache_key` n'inclut pas le voice_id. Si tu changes une voix, purge le `.tts_audio_cache/` et les dossiers `audio/` de la langue avant de relancer, sinon les anciens clips (mauvaise voix) sont réutilisés.

### Mise en ligne

Le build learn-nebula clone ce repo (les mp3 arrivent avec le clone, sans LFS). La feature audio est sur learn-nebula `main` (depuis la PR #26), donc pousser pensine publie directement les audios.

## Diagrammes et animations

### Choisir le type de diagramme

Un `flowchart` est le réflexe par défaut, et c'est un défaut : sur les 399 diagrammes du vault, 285 en sont encore. Un flux ne convient qu'à ce qui *s'enchaîne*. Le reste a son type.

| Contenu | Type |
|---|---|
| Étapes, causalité, hiérarchie | `flowchart` |
| Échange entre deux parties, protocole | `sequenceDiagram` |
| Automate, cycle de vie, transitions | `stateDiagram-v2` |
| Format binaire, en-tête de protocole | `packet-beta` |
| Couches, plan mémoire, blocs alignés | `block-beta` |
| Chronologie datée | `timeline` |
| Carte d'un sujet, arborescence libre | `mindmap` |
| Proportions d'un tout | `pie` |
| Positionnement sur deux axes | `quadrantChart` |

`graph` est l'ancien nom de `flowchart` — les deux coexistent dans le vault, `flowchart` pour les nouveaux.

Un schéma fait à la main en caractères semi-graphiques est presque toujours un de ces types qui s'ignore.

### Pièges de syntaxe

Quatre causes ont cassé 14 diagrammes, qui s'affichaient en boîte d'erreur :

- **Libellés non quotés.** Parenthèses, apostrophes et crochets cassent le parseur. Règle simple : tout libellé qui n'est pas purement lettres, chiffres et espaces se met entre guillemets — `A["Cache L1 (32 Ko)"]`.
- **Saut de ligne.** `\n` dans un libellé quoté, pas `<br>`.
- **Mots réservés en identifiant de nœud.** Un nœud nommé `graph` suffit à tout faire échouer. Préfixer en cas de doute.
- **Arêtes.** `-.->|label|` prend sa barre fermante, et on ne mélange pas deux syntaxes d'arête (`--` avec `-.->`) sur la même ligne.

Le pré-rendu mermaid de learn-nebula est un gate de build : un diagramme qui ne parse pas fait échouer la CI du site. Une coquille ne passe donc pas inaperçue, mais elle bloque la mise en ligne.

### Animations manim

Un bloc ` ```manim ` porte une scène **manimgl** (`from manimlib import *`), précédée en commentaire de la commande qui la rend.

````
```manim
# Rendu : manimgl charge_rc.py ChargeDechargeRC
from manimlib import *


class ChargeDechargeRC(Scene):
    def construct(self):
        ...
```
````

**Le rendu est retrouvé par empreinte du code.** `rehypeManim` calcule le SHA-256 de la source détourée, garde les 16 premiers caractères hexadécimaux et cherche `_manim/<empreinte>.mp4` (aussi `.gif`, `.png`, `.webm`). Sans fichier correspondant, le bloc retombe en source repliée « (no cached render) ».

Conséquence à garder en tête : **modifier un seul caractère de la scène change l'empreinte**. L'ancienne vidéo devient orpheline et la note perd sa figure en silence. Toute retouche impose donc de regénérer, puis de supprimer le `.mp4` devenu orphelin.

État actuel : 39 animations, 39 rendus, 21 Mo, aucun orphelin.

#### Regénérer

```
xvfb-run -a manimgl scene.py NomDeLaScene -w --video_dir <dossier>
```

`xvfb-run` n'est pas optionnel : manimgl ouvre un contexte OpenGL à l'import et échoue sans serveur X, même en écriture de fichier.

Quatre préalables, à refaire sur toute machine neuve :

- en-têtes de développement **pango** et **cairo**, sans quoi `manimpango` ne se construit pas ;
- collections TeX Live `dsfont`, `tipa`, `calligra`, `wasysym`, `pifont`, `ctex` ;
- `mktexlsr` après toute installation TeX — un paquet présent sur le disque reste invisible à `kpsewhich` tant que l'index kpathsea n'est pas régénéré ;
- **`\usepackage[safe]{tipa}`** dans `manimlib/tex_templates.yml` (les deux occurrences). Sans l'option `safe`, tipa détourne `\|`, `\;` et `\!`, ce qui fait échouer toute scène qui s'en sert — six d'un coup ici.

## Widgets interactifs (feature du site learn-nebula)

Certaines notes embarquent des widgets manipulables, rendus sur learn-nebula et laissés en bloc de code lisible dans Obsidian.

### Syntaxe

Un bloc de code dont le langage est `widget:<nom>`, avec un corps en `clé: valeur` :

````
```widget:ieee754
value: 0.1
bits: 32
```
````

### Widgets disponibles

| Nom | Paramètres | Ce qu'il montre |
|---|---|---|
| `ieee754` | `value`, `bits` (32 ou 64) | Décomposition signe/exposant/mantisse, valeur exacte stockée. Bits cliquables |
| `complement2` | `value`, `bits` (4 à 32) | Même motif lu comme signé et non signé, recette « inverser puis +1 » |
| `cache-locality` | `size`, `line`, `capacity` | Parcours en lignes ou en colonnes, défauts de cache avec éviction LRU |
| `subnet` | `value`, `prefix` | Frontière réseau/hôte sur les 32 bits, masque, diffusion, plage utilisable |
| `hash-avalanche` | `value`, `algo` | Effet d'avalanche : un caractère change, la moitié des bits de l'empreinte bascule |
| `encodage` | `value` | Un texte en UTF-8, hexadécimal, base64, URL, double URL et entités HTML |
| `boutisme` | `value`, `bits` (16, 32, 64) | Disposition des octets en petit et grand boutiste, avec les décalages |
| `regex` | `pattern`, `flags`, `text` | Correspondances surlignées et groupes capturés. `\n` dans `text` = saut de ligne |
| `seuil` | `threshold` | Seuil de décision, matrice de confusion, précision, rappel, F1 |
| `complexite` | `exp` (n = 2^exp) | Opérations et temps par classe de complexité, effet des constantes |
| `table-verite` | `expr`, `compare` | Table de vérité et test d'équivalence. Opérateurs `! & | ^` et parenthèses |
| `cadre-pile` | — | Cadre de pile pas à pas au fil d'un appel, `rsp` et `rbp` suivis |
| `pipeline` | `forwarding` | Pipeline à 5 étages, aléa charge-utilisation, effet du renvoi de résultat |
| `intervalle` | `interval`, `base` | Gamme juste contre tempérament égal, **à l'écoute** : battements, cents |
| `echiquier` | `fen`, `moves` | Position d'échecs, coups en notation de cases (e2e4), avance pas à pas |
| `trapeze-vocalique` | `vowels` (`sym:antériorité,aperture,arrondie`) | Espace vocalique continu et traits articulatoires |
| `punnett` | `parent1`, `parent2`, `dominant` | Croisement mendélien ou lié à l'X, proportions génotypiques |
| `matrice-2d` | `a`, `b`, `c`, `d` | Matrice 2×2 comme transformation du plan : déterminant, directions propres |
| `logistique` | `r` | Suite logistique, orbite et diagramme de bifurcation |
| `theorie-jeux` | `payoffs` (`3,3 \| 0,5 \| 5,0 \| 1,1`), `r1`, `r2`, `c1`, `c2` | Matrice de gains, équilibres de Nash, optimalité de Pareto |
| `harmonie-vocalique` | `stem` | Harmonie vocalique turque : un suffixe prend sa voyelle du radical |
| `ton` | `syllables` (`ni3 hao3`) | Contours de hauteur et sandhi tonal du mandarin |
| `racine-arabe` | `root`, `translit` | Famille de mots dérivés d'une racine trilitère par les schèmes |
| `abugida` | — | Composition devanagari : consonne + signe vocalique → syllabe |
| `ordre-des-mots` | — | Ordre des constituants SVO / SOV / VSO selon la langue |
| `depistage` | `prevalence`, `sensibilite`, `specificite` | Valeur prédictive d'un test : pourquoi un bon test dépiste mal une maladie rare |
| `pharmacocinetique` | `dose`, `intervalle`, `demiVie` | Concentration plasmatique, accumulation, délai jusqu'au plateau |
| `cadrage` | — | Fait subir l'effet de cadrage au lecteur avant de le nommer |
| `tcl` | `loi`, `n` | Théorème central limite : distribution des moyennes, erreur-type en 1/√n |
| `descente-gradient` | `taux`, `w`, `b` (départ) | Descente de gradient sur une droite : la droite qui s'ajuste et le trajet sur les courbes de niveau de la perte, divergence au-delà du taux critique |
| `frontiere` | `modele` (`perceptron` ou `logistique`), `jeu` (`separables`, `melange`, `xor`, `vide`), `produit` (`oui`), `seuil` | Frontière de décision apprise sur des points qu'on pose : perceptron, régression logistique, XOR et variable x₁·x₂ |
| `tri` | `algo` (`bulles`, `insertion`, `selection`, `fusion`, `rapide`), `n` (taille), `ordre` (`aleatoire`, `trie`, `inverse`) | Un tableau trié pas à pas : barres comparées et écrites, compteurs de comparaisons et d'écritures |
| `graphe-parcours` | `algo` (`largeur`, `profondeur`, `dijkstra`), `depart`, `cible` (A à H) | BFS, DFS et Dijkstra sur un même graphe pondéré : file, pile ou priorités, arbre de parcours, plus court chemin |
| `jointures-sql` | `type` (`inner`, `left`, `right`, `full`) | Deux petites tables, la requête et son résultat, lignes gardées et colonnes à NULL |
| `cercle-trigo` | `angle` (degrés) | Point déplaçable sur le cercle unité : cos, sin, tangente, courbes et valeurs exactes des angles remarquables |
| `ordonner` | `elements` (`texte = détail \| …`, dans le bon ordre), `consigne`, `haut`, `bas` | Liste mélangée à remettre en ordre (dates, périodes, étapes) ; le détail apparaît une fois l'élément bien placé |
| `associer` | `paires` (`A = B \| C = D`), `consigne` | Associer chaque élément de gauche à un élément de droite mélangé (dieu grec ↔ romain, concept ↔ auteur) |
| `echange` | `acteurs` (`A \| B \| C`), `m1`, `m2`… (`A -> B : libellé \| explication`) | Un protocole message par message, en diagramme de séquence : `-->` pour une réponse (pointillés), `!` en tête pour un message d'attaquant (rouge) |
| `pare-feu` | `politique`, `chaine`, `r1`, `r2`… (règles iptables), `paquet` (`tcp 10.8.0.6 22 NEW`), `x1`, `x2`… (`libellé = paquet`) | Un paquet descend la chaîne : chaque règle dit pourquoi elle le laisse passer, la première qui correspond décide ; règles désactivables |
| `cors` | `origine`, `methode`, `corps` (`json`), `credentials`, `allow-origin` (`none`, `star`, `list`, `reflect`, `null`), `allow-credentials`, `allow-methods` | En-têtes échangés (preflight compris) et ce que le navigateur laisse lire ; signale la configuration qui ouvre une faille |
| `nat` | `lan` (adresses séparées par des virgules), `wan`, `serveur` | Table PAT d'un routeur : connexions sortantes, réponses retrouvées, connexion entrante jetée |
| `tunnel-ssh` | `mode` (`L`, `R`, `D`), `toi`, `pivot`, `pivot-nom`, `pivot-interne`, `destination`, `destination-nom`, `port` | Qui tape la commande, qui ouvre la session SSH, où le port écoute, quel tronçon passe en clair |
| `jwt` | `payload` (JSON), `secret`, `none-accepte`, `liste` (mots séparés par des virgules) | Vrai jeton HS256 signé dans la page : charge utile modifiable, `alg: none`, recherche du secret dans une liste |
| `chemin-ad` | `depart`, `arrivee`, `noeuds` (`nom=U\|G\|C\|D`, facultatif), `e1`, `e2`… (`A -Relation-> B \| ce que l'attaquant en tire`) | Graphe à la BloodHound, plus court chemin en rouge ; décocher une relation fait basculer sur le chemin suivant |
| `kill-chain` | `e1`… (`J0 \| étape \| détail`), `d1`… (`défense \| bloque 1` ou `détecte 2, 5` ou `soc` ou `sauvegarde`, `\| actif` pour la cocher) | Une attaque jour par jour : défenses qui bloquent, qui voient, et alertes traitées ou non |
| `cassage` | `longueur`, `jeux` (`minuscules, majuscules, chiffres, symboles`), `dictionnaire` | Temps pour tout essayer face à NTLM, MD5, SHA-256 et bcrypt (ordres de grandeur, un GPU) |
| `puissances-mod` | `n` (3 à 41), `g`, `cherche` | Puissances de g modulo n sur une horloge : ordre, générateur, logarithme discret d'une valeur cherchée |
| `rsa` | `p`, `q`, `e`, `m` | RSA pas à pas sur de petits premiers : n, φ(n), d par Euclide étendu, exponentiation rapide, déchiffrement, factorisation par Ève |
| `courbe-elliptique` | `mode` (`reels` ou `fini`), `a`, `b`, `p` (premier ≤ 97), `k` | Addition de points : sécante et tangente sur les réels ; nuage de points sur F_p, P + Q en touchant un point, multiples kP |
| `anniversaire` | `k` (personnes) ou `bits` (empreinte), `exposant` | Paradoxe des anniversaires et collisions de hachage en 2^(n/2), avec tirages au hasard |
| `moe-routeur` | `phrase`, `experts`, `k`, `partages`, `equilibrage` (`oui`) | Routage top-k d'un mélange d'experts token par token, charge par expert, équilibrage par biais (DeepSeek-V3) |
| `memoire-llm` | `modele` (`Llama 2 7B`, `Llama 3.1 8B`, `Llama 3.1 70B`, `DeepSeek-V3`), `methode` (`inference`, `full`, `lora`, `qlora`), `bits`, `contexte`, `gpu` (8, 24, 32, 80, 640) | Mémoire GPU : poids, cache KV (MHA, GQA, MLA), fine-tuning complet, LoRA, QLoRA, face à la carte choisie |

### Objectifs à atteindre

Un widget peut porter des objectifs, à la Brilliant : une consigne, l'état qui la résout, un indice et des messages pour les erreurs courantes. Le site affiche la consigne au-dessus du widget, un bouton « Vérifier » dessous, et un retour vert (juste) ou ambre (erreur), jamais rouge. Rien n'est verrouillé : on peut passer un objectif, et le widget reste libre. Un objectif atteint compte comme une révision dans le calendrier du lecteur.

Les clés restent des lignes `clé: valeur` ; le 2ᵉ, 3ᵉ… objectif prennent un suffixe `-2`, `-3`. Une clé répétée écrase la précédente : les listes s'écrivent avec des clés numérotées (`m1`, `m2`… pour `echange`), et aucun paramètre de widget ne s'appelle `cible`, réservé aux objectifs (d'où `destination` et `arrivee`) :

````
```widget:subnet
value: 192.168.10.5
prefix: 24
objectif: Le service compta a 50 postes. Trouvez le préfixe le plus long qui leur laisse assez d'adresses.
cible: prefix=26
indice: Il faut au moins 6 bits d'hôte.
erreur: prefix=27 → /27 ne laisse que 30 adresses. ;; prefix<26 → On peut serrer davantage.
bravo: /26 laisse 62 adresses.
objectif-2: …
cible-2: …
```
````

- `cible` : une ou plusieurs conditions `clé op valeur` séparées par des virgules, avec `=`, `!=`, `<`, `<=`, `>`, `>=`. Les nombres se comparent comme des nombres, le texte à l'identique (majuscules comprises).
- `erreur` : des paires `conditions → message`, séparées par `;;`. Le premier message dont les conditions sont vraies s'affiche.
- `indice`, `bravo` : facultatifs.

Seuls certains widgets exposent leur état, sous ces clés :

| Widget | Clés |
|---|---|
| `subnet` | `value` (adresse), `prefix`, `hosts`, `mask`, `network`, `broadcast` |
| `ieee754` | `value`, `sign` (0/1), `exponent` (non biaisé), `bits`, `ecart` (valeur stockée − saisie, en absolu) |
| `complement2` | `signed`, `unsigned`, `bits` |
| `seuil` | `seuil`, `precision`, `rappel`, `f1`, `vp`, `fp`, `fn`, `vn` |
| `punnett` | `parent1`, `parent2`, `dominant`, `genotypes` (nombre), `dominants` (part des enfants qui portent l'allèle dominant, 0 à 1) |
| `matrice-2d` | `a`, `b`, `c`, `d`, `det`, `trace` |
| `logistique` | `r`, `periode` (0 = chaos) |
| `descente-gradient` | `pas`, `perte`, `ecart` (perte − minimum), `taux`, `atteint` (0/1), `diverge` (0/1) |
| `frontiere` | `modele`, `jeu`, `produit` (0/1), `points`, `erreurs`, `fn` (orange classés bleu), `fp`, `precision` (%), `corrections`, `pas`, `converge` (0/1), `abandon` (0/1), `seuil` |
| `tri` | `comparaisons`, `ecritures`, `trie` (0/1), `n`, `algo` |
| `graphe-parcours` | `visites`, `fini` (0/1), `distance` (jusqu'à la cible, −1 si inconnue), `algo`, `depart` |
| `jointures-sql` | `lignes`, `type` |
| `cercle-trigo` | `angle`, `cos`, `sin` |
| `ordonner` | `bien` (éléments bien placés), `total`, `juste` (0/1, après Vérifier), `essais` |
| `associer` | `bien`, `total`, `juste` (0/1, après Vérifier), `essais` |
| `echange` | `etape`, `total`, `fini` (0/1 : dernier message atteint) |
| `pare-feu` | `accepte` (0/1), `regle` (numéro de la règle qui décide, 0 = politique), `desactivees` |
| `cors` | `lisible` (0/1), `faille` (0/1), `preflight` (0/1), `envoyee` (0/1) |
| `nat` | `lignes`, `reponses`, `jetes` |
| `tunnel-ssh` | `mode` (`L`, `R`, `D`), `vus` (modes affichés) |
| `jwt` | `admin` (0/1), `accepte` (0/1), `none` (0/1) |
| `chemin-ad` | `sauts`, `chemin` (0/1), `coupees` (relations décochées) |
| `kill-chain` | `arretee` (0/1, avant la dernière étape), `etape`, `alertes`, `defenses` (cochées) |
| `cassage` | `longueur`, `jeux`, `dictionnaire` (0/1), `ntlm_s`, `bcrypt_s` (secondes) |
| `puissances-mod` | `n`, `g`, `ordre` (0 si g non inversible), `phi`, `generateur` (0/1), `cherche`, `log` (−1 si introuvable) |
| `rsa` | `n`, `phi`, `d`, `c`, `e`, `valide` (0/1), `retrouve` (0/1) |
| `courbe-elliptique` | `mode` ; sur les réels `double` (0/1), `infini` (0/1) ; sur F_p `p`, `a`, `b`, `points` (O compris), `ordre` (de P), `k`, `x`, `y` (de kP, −1 pour O), `somme` (0/1) |
| `anniversaire` | `mode` (`jours` ou `bits`), `k`, `bits`, `exposant`, `proba` (0 à 1) |
| `moe-routeur` | `experts`, `k`, `partages`, `actifs_pct`, `desequilibre` (charge max / idéale), `equilibrage` (0/1) |
| `memoire-llm` | `params` (milliards), `methode`, `total_go`, `gpu`, `tient` (0/1), `kv_kio` (cache par token), `bits`, `contexte` |

Sur un autre widget, les objectifs sont ignorés et le widget s'affiche comme d'habitude.

### Fonctionnement

`rehypeWidgets` (learn-nebula, `lib/markdown.ts`) transforme le bloc en point de montage, que `public/js/widgets.js` hydrate. Un nom inconnu reste affiché comme un bloc de code — une coquille est donc visible, jamais silencieuse. Sans JavaScript, une ligne de repli remplace le widget.

Ajouter un widget = une entrée dans `WIDGETS` et `WIDGET_FALLBACK` (`lib/markdown.ts`), un constructeur dans `BUILDERS` (`public/js/widgets.js`), et les styles `.w-*` dans `assets/css/main.css`.

Les widgets récents vivent dans des packs chargés seulement quand la page en a besoin (`lib/widgets-extra.ts` : `data`, `sci`, `lang`, `cyber`, `calcul`). Les neuf widgets de sécurité (`echange` à `cassage`) forment le pack `cyber` : un module par widget dans `public/js/cyber/`, leurs règles testées dans `lib/cyber.ts`. Les six widgets de calcul (`puissances-mod` à `memoire-llm`, mathématiques de la cryptographie et LLM) forment le pack `calcul` : `public/js/calcul/`, modèles testés dans `lib/calcul.ts`.

### Figures de données

Courbes Our World in Data, pyramides, récits, fiches pays et langue, convertisseur franc-euro, prix d'époque en ligne (`` `prix: 300 francs 1950` ``), encadré `[!chiffres]`, en-têtes `pays:`, `wikidata:` et `format: graphique` : syntaxe et règles de style dans **`sources/FIGURES.md`**. Ces données sont lues à la construction du site ; un titre chiffré se vérifie dans la figure avant d'être écrit.

### Figures isométriques

Une figure « machine » interactive (une voûte et son arc-boutant, une machine à vapeur, une nappe captive) s'insère avec un bloc vide dont le langage est `iso:<nom>` :

````
```iso:voute-gothique
```
````

Les figures ne s'écrivent pas dans la note : chacune est un petit programme dans le dépôt learn-nebula, `figures/<nom>/` (contrat et vérifications dans `figures/README.md`). Le site met le dessin dans la page à la construction et l'anime ensuite ; un nom inconnu affiche « Figure interactive indisponible ». Dans Obsidian, le bloc reste un bloc vide.

| Nom | Note | Ce qu'elle montre |
|---|---|---|
| `voute-gothique` | Architecture Gothique | Retirer l'arc-boutant : la résultante sort du mur, qui bascule |
| `nappe-artesienne` | Hydrogéologie | Niveau de recharge d'une nappe captive : le forage jaillit ou non, débit |
| `machine-watt` | La Révolution Industrielle | Machine rotative de Watt : la charge change, le régulateur à boules referme la vanne |
| `moteur-piston` | Thermodynamique | Moteur à quatre temps en coupe, rapport volumétrique, rendement d'Otto et de Carnot |
| `alternateur` | Induction Électromagnétique | Aimant tournant entre deux bobines : fréquence et tension crête selon la vitesse |
| `disque-dur` | Mémoire et Stockage | Disque dur et SSD côte à côte : recherche, rotation, lecture aléatoire ou séquentielle |
| `netfilter` | Iptable | Les chaînes Netfilter en centre de tri postal : nat, routage, filter, DROP |

Le texte autour de la figure dit quoi faire (survol, touche) et ce qu'on doit voir changer ; les chiffres cités dans la note sont ceux que la figure affiche.

## Apprentissage actif (features du site learn-nebula)

### Questions de révision
```markdown
> [!quiz] Qu'est-ce qu'une base d'un espace vectoriel ?
> Une famille à la fois libre et génératrice.
```
Le titre est la question, le corps la réponse (masquée sur le site, avec « Afficher la réponse », auto-évaluation et ajout aux révisions espacées de `/cartes/revision/`). `[!quiz]-` et `[!quiz]+` sont acceptés. Une question = un fait vérifié (cf. règle d'exactitude).

### QCM
Une question dont le corps commence par une liste de cases à cocher devient un QCM : `- [x]` marque la bonne réponse, et la ligne en retrait sous chaque choix explique pourquoi il est juste ou faux. Deux QCM ou plus dans une note activent le duel à deux.
```markdown
> [!quiz] Comment dit-on « il n'y a pas de chien » en teochew ?
> - [x] *Bo kau.*
>   *Bo* nie l'existence ou la possession.
> - [ ] *Bue kau.*
>   *Bue* veut dire « pas encore ».
```

### Exercices (traduire, associer, ordre)
Pour les notes de langues surtout, trois exercices à manipuler, à côté des `[!quiz]` :
```markdown
> [!traduire] Où veux-tu aller ?
> Le ai khe tiko?
> piège: lai, mekkai
> vers: teochew
>
> Explication affichée une fois la réponse donnée.

> [!associer] Relie l'indonésien au sambas.
> | Indonésien | Sambas |
> |---|---|
> | tidak | daan |
> | besok | isok |

> [!ordre] Les jours, du lundi au dimanche
> 1. pai it
> 2. pai ji
```
- `[!traduire]` : le titre est la phrase à traduire, la ligne suivante la réponse ; le lecteur la reconstruit avec des étiquettes de mots, comme sur Duolingo. `aussi:` ajoute une autre réponse acceptée, `piège:` des intrus dans la banque de mots, `vers:` la langue visée (« Traduis en teochew »). Les deux sens marchent : vers la langue apprise, ou vers le français (`vers: français`). `mots:` donne la glose mot à mot montrée sous la correction (`mots: wa = je, em = ne… pas, cai = savoir`).
- `[!associer]` : un tableau à deux colonnes (8 paires au plus), ou une liste `- gauche :: droite`.
- `[!ordre]` : une liste dans le bon ordre, `piège:` pour des éléments qui n'en font pas partie.
- Les pièges doivent être de vraies confusions (une autre négation, le mot familier au lieu du poli), et la réponse une phrase déjà donnée et traduite dans la note.

### Prérequis et parcours
```yaml
prerequis: ["[[Limites et Continuité]]", "[[Dérivation]]"]
parcours: "Analyse au lycée"   # uniquement sur la note racine du parcours
```
- `prerequis` : prérequis **directs** seulement (pas les transitifs). Chemin vault sans `.md` si le nom de fichier est ambigu : `"[[Social Sciences/Languages - Dialects/Indonésien/02-Communication/Registres]]"`.
- Le site en tire « À lire avant », « Pour aller plus loin » et les arbres de `/parcours/` (composantes de 3 notes ou plus). Pas de cycle : le rapport de santé de l'admin les signale.
- Niveaux nommés : `niveau: "Joueur de club"` (et `cible: "Elo 1200"`, ce que le niveau vise) sur la première note d'un niveau. Dès qu'une note du parcours en porte un, le parcours est découpé à la main : une note sans `niveau` rejoint le niveau le plus haut de ses prérequis, et les niveaux suivent l'ordre où leur nom apparaît. Sans `niveau`, le site découpe les longs parcours par taille.

### Glossaire
Une définition devient une entrée de glossaire (survol des termes dans les autres notes de la même discipline) si son callout a un titre explicite : `> [!abstract] Définition — Terme` (ou `> [!definition] Terme`). Un titre nu « Définition » n'est pas repris.

## Fichiers à ne jamais supprimer

- `Social Sciences/Languages - Dialects/Indonésien/.claude/` — configuration Claude
- `Social Sciences/Languages - Dialects/Kabyle/tmp.md` — fichier de travail

## Workflow git

Format des commits suivant l'historique : `save: DD/MM/YYYY — description (N fichiers)`.

Exemples récents :
- `save: 28/04/2026 — ajout langue Mandarin (11 fichiers)`
- `save: 23/04/2026 — ajout langue Spanish (9 fichiers)`
