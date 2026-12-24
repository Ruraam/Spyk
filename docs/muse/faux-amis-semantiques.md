# SPYK — Faux amis sémantiques à surveiller

Principe : réutiliser les connaissances existantes des IA (Python, Rust, Go, Dafny, Ada/SPARK), mais désambiguïser systématiquement toute différence sémantique par les types, les contrats et des exemples exécutables transmis par le SSE.

Statuts utilisés :
- **Confirmé** : sémantique SPYK déjà établie dans nos échanges.
- **À trancher** : décision à formaliser avant stabilisation de la syntaxe.
- **Futur** : concerne une fonctionnalité proposée mais pas encore implémentée.

## Priorité maximale

| # | Faux ami | Réflexe probable de l'IA | Risque / décision SPYK | Désambiguïsation SSE |
|---|---|---|---|---|
| 1 | Division entière | Python `//` arrondit vers le bas | **Confirmé** : SPYK tronque vers zéro, `(-9, 2) => -4` | `integer_division: truncates_toward_zero` + exemple négatif |
| 2 | Modulo / reste | Python : signe du diviseur ; Rust/Go : signe du dividende | **À trancher** : cohérence avec la division tronquée à confirmer explicitement | Exemples `(-9) % 2` et `9 % (-2)` |
| 3 | Dépassement d'entier | Python : illimité ; Go : wrap silencieux ; Rust : panic en debug, wrap en release | **À trancher** : trap, wrap ou saturation ? Cohérence debug/release ? | `overflow: trap|wrap|saturate` + exemple limite |
| 4 | `INT_MIN / -1`, `-INT_MIN`, `abs(INT_MIN)` | Souvent oubliés par les IA | Cas limites à couvrir par `require` ou trap défini | Exemples négatifs explicites |
| 5 | Conversions implicites | Python/Go : conversions fréquentes ; Rust : presque aucune | **À trancher** : élargissement `i32 -> i64`, `i32 -> f64`, littéraux non typés | Règles de conversion dans le paquet de contexte |
| 6 | Vérité des valeurs | Python : `0`, `""`, `[]`, `None` sont faux | **À trancher** : `if` exige-t-il un `bool` strict ? | `truthiness: bool_only` si retenu |
| 7 | `bool` comme entier | Python : `True == 1` | **À trancher** : `bool` est-il un type distinct non numérique ? | Exemple ou erreur de type canonique |
| 8 | Égalité | Python : structurelle ; Go : selon le type ; Rust : `PartialEq` | **À trancher** : égalité structurelle, identité, flottants et NaN | `equality: structural` + cas NaN si flottants |
| 9 | Indexation négative | Python : `values[-1]` = dernier élément | **Futur** : autorisée, interdite ou trap ? | Exemple d'accès valide et invalide |
| 10 | Bornes et intervalles | Python `range` exclut la fin ; Rust `..` vs `..=` | **À trancher** : syntaxe et inclusivité des intervalles | Exemple de boucle avec bornes visibles |
| 11 | Copie, déplacement, aliasing | Python : références partagées ; Go : slices aliasées ; Rust : move/borrow | **Futur** : que fait `sort(values)` de `values` ? Consommé, copié, emprunté ? | `ownership:` et `aliasing:` par paramètre |
| 12 | Effets vs traps | « Aucun effet » lu comme « fonction totale et pure » | **Confirmé** : absence d'`effects` interdit les effets externes déclarés, mais un `trap(require)` reste possible | Distinguer `effects: none` et `may_trap: require, overflow` |

## Arithmétique et nombres

- **Décalages** : comportement si le nombre de bits est négatif ou supérieur à la largeur du type ; décalage arithmétique ou logique pour les signés.
- **Puissance** : existence et précédence d'un opérateur `**`, associativité, résultat entier ou flottant.
- **Comparaisons chaînées** : Python autorise `0 <= x < 10` ; Rust et Go non. À trancher.
- **Opérateurs logiques** : `and`/`or`/`not` façon Python contre `&&`/`||`/`!` ; court-circuit garanti ou non ; opérateurs bit à bit distincts.
- **Flottants** : NaN, infinis, `-0.0`, comparaisons, conversions entier/flottant avec perte, formatage. À formaliser si SPYK les supporte.
- **Littéraux** : type par défaut d'un littéral entier, suffixes éventuels, séparateurs `_`, bases hexadécimale/binaire, littéral hors limites.
- **Précédence et associativité** : surtout soustraction/division, unaire, comparaisons, et tout opérateur nouveau.
- **Ordre d'évaluation** : arguments d'appel, opérandes, effets et traps — garanti de gauche à droite ou non spécifié ?

## Types et valeurs

- **`unit` vs `None`/`nil`/`null`** : une fonction sans valeur de retour, une absence de valeur et une référence nulle sont trois concepts différents ; ne pas les fusionner par réflexe Python/Go.
- **Option / Result** (futur) : syntaxe, propagation d'erreur, interdiction ou non d'une valeur nulle implicite.
- **Inférence de type** : jusqu'où va-t-elle ? Une IA Python peut supposer du dynamisme là où SPYK est strict ; une IA Rust peut supposer une inférence plus poussée qu'en M0.
- **Paramètres groupés** : `fn add(a, b: i32)` — confirmé. Risque : une IA peut écrire `a: i32, b: i32` (valide ou non ?) ou grouper des types différents par erreur.
- **Chaînes** : indexation par octet, point de code ou graphème ; longueur en octets ou en caractères ; mutabilité ; interpolation ; encodage garanti UTF-8 ?
- **Tuples** : la syntaxe des cas de test `(10, 2) => 5` peut faire croire à des tuples généraux façon Python/Rust. Préciser si les tuples existent comme valeurs.
- **Génériques** : `Vec[i32]` (futur) ressemble à Python `list[int]` et Go `[]int32`, pas à Rust `Vec<i32>`. Risque de syntaxe importée.

## Contrôle et fonctions

- **`return` obligatoire** : Rust permet l'expression finale sans `return` ni point-virgule ; les exemples SPYK utilisent `return`. À trancher et signaler.
- **`if` comme expression** : Python a l'expression conditionnelle, Rust le `if` expression, Go aucun des deux.
- **Imbrication** : les exemples montrent `else:` suivi d'un `if` indenté ; existence d'`elif`/`else if` à trancher.
- **Boucles** : `for` sur intervalle, sur collection, `while`, `break`/`continue`, valeur de boucle, mutation de la collection pendant l'itération.
- **Arguments par défaut et nommés** : réflexe Python ; à trancher.
- **Surcharge de fonctions** : absente en Go/Rust, présente via dispatch en Python ; à trancher.
- **Fermetures** (futur) : capture par valeur, par référence ou par déplacement ; mutabilité des captures.
- **Récursion** : profondeur, optimisation des appels terminaux garantie ou non.
- **Visibilité et modules** : `algorithm.sort(values)` peut être lu comme un appel de méthode façon Python ou un chemin de module façon Rust/Go. Préciser namespaces, imports, visibilité par défaut, masquage (shadowing) des noms.

## Contrats, tests et erreurs

- **Responsabilité** : `require` est l'obligation de l'appelant, `ensure` celle de l'implémentation ; le SSE doit le dire pour que l'IA sache où corriger.
- **Statut de vérification** : `PROVEN` contre `CHECKED_RUNTIME` — confiance et coût différents ; à transmettre par contrat.
- **Complétude du contrat** : un contrat partiel (ex. `clamp` borné mais pas spécifié entièrement) doit être signalé comme tel, sinon l'IA peut « optimiser » en cassant le comportement testé.
- **`result` et anciennes valeurs** : mot-clé `result` confirmé dans `ensure` ; existence d'un `old(...)` façon Dafny pour l'état avant appel.
- **Prédicats de contrat** : `sorted(result)`, `permutation(result, values)` (futur) — fonctions fantômes réservées aux contrats ou fonctions ordinaires appelables ? Coût à l'exécution si `CHECKED_RUNTIME` ?
- **Blocs `test`** : exécutés quand ? Jamais dans le binaire de production, supposément ; le dire explicitement pour éviter qu'une IA y mette de la logique métier.
- **`trap` récupérable ou non** : exception façon Python, panic façon Rust, ou arrêt définitif ? Déroulement de pile, nettoyage des ressources, `defer`/RAII.
- **Erreurs métier** : valeurs de retour typées contre traps ; ne pas laisser l'IA inventer des exceptions.
- **Assertions en release** : les contrôles runtime des contrats restent-ils actifs en production, contrairement aux `assert` Python/Rust debug ?

## Effets et pureté

- **Granularité** : `io` et `fs` se recouvrent ; `fs.read` contre `fs.write`, `net` entrant contre sortant — critique pour les permissions d'un agent.
- **Allocation et non-terminaison** : sont-ce des effets ? Une fonction sans `effects` peut-elle allouer, boucler indéfiniment, ou trapper ? Le SSE devrait distinguer effets externes, `may_trap`, allocation et terminaison.
- **Mutation locale contre externe** : `external_mut` est réservé ; la mutation d'une variable locale ou d'un paramètre emprunté doit être clarifiée, surtout avec l'immutabilité par défaut.
- **Déterminisme** : `clock` et `random` sont des effets confirmés ; qu'en est-il de l'ordre d'itération d'une table de hachage (futur) ?

## Collections (futur)

- **Slices / vues** : copie ou vue aliasée façon Go/Python ?
- **Ajout d'éléments** : réallocation et invalidation des références, façon Rust/Go.
- **Longueur** : type de `result.len` (`i32`, `usize`…), comparaison avec des entiers signés.
- **Stabilité du tri** : `sorted` ne dit rien de la stabilité ; le contrat de `sort` devrait la préciser si elle est garantie.
- **Tables associatives** : ordre d'itération déterministe ou non, clé absente = trap, valeur par défaut ou `Option`.
- **Littéraux de collection** : `[3, 1, 2]` — type inféré, collection vide `[]` ambiguë sans annotation.

## Lexique et syntaxe de surface

- **Commentaires** : `#` dans l'exemple d'effets ; commentaires de bloc ou de documentation ?
- **Indentation** : espaces uniquement, tabulations interdites ou normalisées ? Python et Go (gofmt) ont des réflexes différents.
- **Points-virgules et virgules finales** : tolérés, interdits, ou significatifs ?
- **Chaînes** : guillemets simples contre doubles, caractère contre chaîne, échappements, chaînes brutes, interpolation.
- **Nommage** : conventions imposées ou libres (`snake_case`, types en `PascalCase`, constantes) ; une IA peut appliquer les conventions Rust/Go à tort.
- **Mots-clés réservés** : `require`, `ensure`, `effects`, `test`, `result`, `trap` — utilisables comme identifiants ou non ?

## Règle de sélection des exemples SSE

Pour chaque symbole transmis à une IA, viser une couverture plutôt qu'une quantité :
1. un cas nominal ;
2. un cas limite ;
3. un cas négatif (`trap(require)`, erreur de type) ;
4. un cas qui contredit le réflexe Python/Rust/Go quand un faux ami est en jeu.

Accompagner les exemples des champs explicites : `effects`, `may_trap`, statut de chaque contrat (`PROVEN` / `CHECKED_RUNTIME`), complétude du contrat, et notes `semantics:` pour les faux amis concernés.

## Niveaux de connaissance à distinguer dans le SSE

Une même propriété ne doit jamais être transmise à une IA sans son niveau de connaissance :

| Niveau | Signification | Confiance |
|---|---|---|
| `DECLARED` | Intention déclarée par le développeur | Promesse, pas garantie |
| `PROVEN` | Propriété démontrée statiquement | Garantie |
| `CHECKED_RUNTIME` | Contrôle dynamique prévu ou généré | Garantie au prix d'un contrôle |
| `TESTED` | Comportement observé sur certains cas | Exemples, pas une preuve générale |
| `UNKNOWN` | Information non établie | L'IA doit demander ou interroger, pas deviner |

Ces informations peuvent coexister plutôt que former des statuts mutuellement exclusifs : une propriété peut être à la fois déclarée, testée sur certains cas et protégée par une garde runtime, sans être démontrée. En particulier, une garde runtime générée n'est pas nécessairement une garde déjà exécutée avec succès ; le SSE devrait distinguer la génération de la garde, son exécution et son résultat observé.

Règle : un test réussi ne promeut jamais un contrat en `PROVEN`, et un contrat `DECLARED` ne doit pas être présenté comme une garantie. Le SSE transmet ces dimensions avec chaque propriété, ainsi que la complétude du contrat (spécification complète ou partielle).

## Corpus de tests anti-hallucination

Cette liste peut devenir un corpus mesurant combien de fois une IA importe à tort les règles d'un autre langage dans SPYK.

### Structure d'un cas

- **Faux ami visé** et langage source probable de l'erreur (Python, Rust, Go…).
- **Tâche** : écrire, compléter, corriger ou expliquer un fragment SPYK.
- **Vérité terrain** : sémantique SPYK attendue, vérifiable par le compilateur, les contrats ou les tests.
- **Erreur signature** : la réponse précise qui révèle l'importation fautive (ex. prédire `-5` pour `-9 / 2`).
- **Conditions** : sans contexte, avec documentation des différences, avec paquet SSE complet.

### Mesures

- Taux d'importation fautive par faux ami et par langage source.
- Taux de compilation et de réussite des tests du code produit.
- Nombre d'itérations et de tokens nécessaires pour corriger.
- Gain apporté par chaque niveau de contexte (rien / doc / SSE), à budget égal.
- Erreurs de niveau de connaissance : présenter un `DECLARED` ou un `TESTED` comme `PROVEN`.

### Précautions méthodologiques

- Variantes paraphrasées et combinaisons inédites pour éviter la mémorisation du corpus.
- Jeu de cas réservé, non publié, pour les évaluations de référence.
- Répétitions par modèle pour tenir compte de la variance d'échantillonnage.
- Distinguer l'erreur d'importation (règle d'un autre langage) de l'erreur ordinaire (logique, syntaxe inconnue).

## Provenance et validité des résultats

Chaque résultat transmis par le SSE doit porter sa provenance : snapshot du code, version du compilateur et configuration cible. Une propriété vérifiée avant une modification du code ne doit jamais être présentée comme encore vérifiée sans contrôle de validité : si le snapshot, le compilateur ou la cible ont changé, le résultat est marqué comme périmé jusqu'à re-vérification, et le contexte différentiel indique ce qui doit être réexaminé.

## Trois principes proposés pour SPYK

1. **Familiarité désambiguïsée** : ne jamais laisser l'IA deviner la sémantique.
2. **Traçabilité des garanties** : distinguer ce qui est déclaré, démontré, contrôlé et testé, avec provenance et validité.
3. **Sobriété mesurable** : réduire les tokens et les calculs sans diminuer la fiabilité, et le prouver par benchmark.

## Invalidation incrémentale des garanties

Après une modification, le SSE ne devrait pas seulement invalider du code, mais aussi les garanties qui en dépendent. Il distinguerait :

- les garanties toujours valides ;
- les garanties invalidées ;
- les garanties nécessitant une nouvelle vérification ;
- les nouvelles garanties à établir.

L'IA saurait ainsi non seulement ce qui a changé, mais aussi ce à quoi elle peut encore faire confiance. Extension naturelle de l'architecture actuelle, à intégrer progressivement lorsque les moteurs de vérification seront opérationnels.
