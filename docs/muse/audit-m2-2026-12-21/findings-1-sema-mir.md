# Audit indépendant SPYK M2 — zone 1 : sémantique affine/emprunts, lowering MIR, vérificateur MIR

Snapshot audité : `SPYK-M2-AUDIT-MUSE/repo`, commit `c76b823`
(`fix/m2-independent-audit`). Lecture seule, aucun `cargo` lancé (build en
cours ailleurs) : tous les « obtenu » ci-dessous sont **supposés par lecture
du code**, à confirmer par reproduction. Fichiers lus intégralement :
`crates/spyk-sema/src/check.rs` (2 434 l.), `crates/spyk-mir/src/lower.rs`
(758 l.), `crates/spyk-mir/src/verify.rs` (2 514 l.),
`crates/spyk-mir/src/diagnostic.rs`, tests `t5b_borrows.rs` (sema + CLI),
`t5b_order.rs`, `t5b_verifier.rs`, `t5b_fixpoint.rs`, contexte docs/26,
docs/29, matrice ANO-01…19.

## Verdict

Les correctifs ANO-01…12 de la zone sont **réellement présents dans le code**
(détail en fin de rapport), pas seulement déclarés. Mais la traque de
contournements trouve **4 défauts majeurs nouveaux ou résiduels** : une
évasion de portée I1 dans la sema par auto-affectation (rattrapée par le
vérificateur MIR, pas par la sema), un résidu de la classe ANO-11 (base
d'index non matérialisée, valeur fausse CT=RT), un coût exponentiel de la
graine de boucle sur boucles imbriquées, et une signature MIR forgée
retournant une référence acceptée par le vérificateur. Aucune insécurité
mémoire depuis un programme source n'est démontrée jusqu'au bout du
pipeline ; les autres constats sont des faux rejets et des trous du
vérificateur sur MIR forgée.

Comptage : **0 Critique, 4 Majeur, 6 Moyen, 5 Mineur.**

---

## Majeur

### Z1-00 — Auto-affectation `r = r` efface les origines : échappement I1 accepté par la sema

- **Prouvé par lecture.** Dans `Stmt::Assign` local, `note_reference_store`
  puis `note_move_source` (`check.rs:1318-1319`) ; ce dernier supprime
  `origins[source]` (`:1040-1050`) même quand source = destination, puis
  `moved.remove(&local)` (`:1320`) réactive le local. La référence redevient
  utilisable avec des origines vides, donc l'affectation ultérieure vers une
  portée extérieure ne déclenche plus le contrôle I1 (`:1073-1089`).
  Analogue sema de l'ANO-08 MIR, corrigé côté vérificateur mais pas ici.

```spyk
module m
fn f(b: bool) -> i32:
    var z = 1
    var s = &var z
    if b:
        var y = 2
        var r = &var y
        r = r
        s = r
    return *s
```

- **Attendu** : SEM-035 sur `s = r` (comme sans le `r = r`).
  **Obtenu supposé** : aucun diagnostic sema ; si `b`, `s` désigne `y`, mort
  à la sortie de la branche. Variantes : `&` partagé, corps de `while`,
  `(r)` parenthésé. La fusion d'origines à la jonction ne sauve pas :
  l'échappement a lieu dans la branche.
- **Rattrapage aval** : le vérificateur MIR rejette ce programme par
  lecture — `carried[s] = {prêt de y}`, `EndBorrow` en fin de branche,
  `must` vide à la jonction, donc `Deref s` viole
  `check_reference_alive` (`verify.rs:2071-2091`) : MIR-026. La garantie
  I1 de la sema est néanmoins démentie, et tout consommateur qui fait
  confiance au seul verdict sema/SSE `verified` est exposé.
- Correctif suggéré : auto-affectation = ne pas effacer les origines de la
  destination (même traitement que `verify.rs:1963-1970`), test permanent
  dans `t5b_borrows.rs` (sema).

### Z1-01 — Base d'index agrégat non matérialisée : ordre gauche-à-droite violé (résidu ANO-11/12)

- **Prouvé par lecture.** `lower_value` matérialise une lecture de local nu
  en temporaire au point d'évaluation (`lower.rs:328-341`) et est utilisé
  pour arguments (`:355`), opérandes binaires (`:400-401`), champs
  d'agrégat (`:261`) et indice (`:296`, `:307`). Mais la base d'index passe
  par `lower_expr` (`:295` ProjectRef, `:306` Project), qui rend
  `Operand::Local(id)` tel quel pour un local nu (`:237`) ; l'instruction
  `Project` qui lit réellement la base n'est émise qu'après l'abaissement
  de l'indice (`:306-314`). Côté sema, `check_index` lit la base avant
  l'indice et ne revérifie ensuite que la disponibilité affine
  (`check.rs:1585-1596`) : un indice qui **mute** la base via `&var` ne
  crée aucun conflit (la lecture de base n'est pas un prêt), donc le
  programme est accepté, et le vérificateur MIR ne voit rien (le prêt
  d'appel est terminé avant `Project`).
- Reproduction :

```spyk
module m
fn change(r: &var [i32; 2]) -> i32:
    *r = [9, 8]
    return 0
pub fn main() -> i32:
    var a = [1, 2]
    return a[change(&var a)]
test main:
    () => 1
```

- **Attendu** (docs/01, évaluation gauche-à-droite ; analogue direct de
  `first(x, &var x)` licite, ANO-12) : base `[1, 2]` évaluée d'abord,
  résultat **1**.
- **Obtenu supposé** : `Project` lit `a` après l'appel, `[9, 8][0]` = **9**,
  CT = RT = 9 — invisible au différentiel, exactement la classe ANO-11.
- Portée : base = local nu de type agrégat possédé uniquement. Base
  littérale/appel/déréférencement : temporaire émis avant l'indice,
  correct. Base référence (`ProjectRef`) : pas d'écart observable (move
  rejeté ANO-01, mutation du référent en conflit de prêt).
- Correctif suggéré : `lower_value(base)` dans la branche `Project` (au
  minimum), test permanent dans `t5b_order.rs` (cas ci-dessus + variante
  indice 1, attendu 2 / supposé 8). Aucun cas d'indexation dans les 5 cas
  actuels de `t5b_order.rs`.

### Z1-02 — Graine de boucle exponentielle sur boucles `while` imbriquées

- **Prouvé par lecture** (coût exact à mesurer). `loop_seed`
  (`check.rs:2272-2288`) itère `seed_stmts` jusqu'à stabilité (≤ 1024
  tours) ; `seed_stmts` sur un `While` imbriqué rappelle `loop_seed`
  récursivement à **chaque** tour (`:2348-2354`), sans mémoïsation. Si le
  corps le plus interne déplace un local non-Copy, chaque niveau change au
  premier tour puis se stabilise au second : le coût double par niveau
  d'imbrication, soit ~2^profondeur appels à la graine interne. La
  profondeur d'imbrication licite monte à 128 (parseur).
- Nuance : le cas simple (move seul au fond) est en O(profondeur²), car le
  second tour de chaque niveau reçoit un état déjà déplacé et converge en
  un tour. L'exponentiel exige une **réinitialisation avant la boucle
  interne** à chaque niveau, qui force la graine interne à repartir de
  l'état vide aux deux tours du niveau englobant : récurrence
  T(d) = 2·T(d-1).
- Reproduction : `while false:` imbriqué 30 fois, chaque corps commençant
  par `s = &var x` (affectation = retrait de `s` dans la graine,
  `check.rs:2302-2313`) avant la boucle interne, corps le plus interne
  `let y = take(s)`. Le programme sera rejeté ensuite (SEM-035/032), mais
  la graine tourne **avant** le contrôle du corps (`:1399-1401`) : le coût
  est payé sur une source simplement parseable. Attendu : rejet en
  millisecondes. Obtenu supposé : ~2^30 évaluations de graine, minutes à
  heures de CPU dans `spyk check` — déni de service, classe R-01 mais côté
  sema et bien plus raide.
- Correctif suggéré : calculer le résumé may-moved de chaque bloc une
  seule fois (mémoïsation par bloc, ou une passe ascendante), et borner le
  travail total de graine avec diagnostic explicite plutôt qu'un plafond
  d'itérations par niveau qui ne borne rien en produit.

### Z1-03 — Signature MIR forgée retournant une référence acceptée (MIR-024 incomplet)

- **Prouvé par lecture.** Le vérificateur rejette `function.ret` référence
  (`verify.rs:146-154`) et les locaux `&&T` / agrégat contenant `&`
  (`:122-145`), mais ne contrôle **jamais les types des signatures**
  (`verify.rs:25-44` : densité et doublons seulement). Une signature forgée
  `f() -> &i32` dont le corps est absent du programme, appelée dans une
  fonction présente, passe : `Call` dest `r: &i32` conforme à la signature
  (`:468-482`), `Deref r` typé (`:849-879`), affectation définie (dest
  d'appel), propriété (copie partagée), prêts (`carried` de `r` vide,
  `check_reference_alive` trivialement satisfait, `:2071-2091` ;
  `loan_transfer` ne renseigne pas `carried` pour un dest d'appel,
  `:2220-2231`).
- Scénario MIR : signatures `[f: () -> &i32, main: () -> i32]`, modules ne
  contenant que `main` ; locaux `r: &i32`, `d: i32` ; instructions
  `Call{dest:r, f, []}`, `Deref{dest:d, r}`, `Return d`.
  **Attendu** : MIR-024 (référence échappante / sans `Borrow`).
  **Obtenu supposé** : aucun diagnostic — une référence d'origine inconnue
  atteint le codegen, analogue ANO-05 (constante référence) par la
  signature. Si le corps de `f` est présent, il est rejeté pour son propre
  `ret`, donc le trou exige un callee absent/forgé ; le vérificateur étant
  la porte indépendante avant codegen, il doit rejeter la signature
  elle-même.
- Même famille, prouvée par lecture : le contrôle « une constante n'est
  jamais une référence » (ANO-05) ne couvre que les opérandes
  d'instruction (`verify.rs:390-409`), pas les terminateurs ni les
  contrats, et `function.ret` n'est testé que par `is_reference()`
  superficiel (`:146`), pas `contains_reference`. Donc
  `ret = Tuple([&i32, Bool])` avec terminateur
  `Return Int(0, Tuple([&i32, Bool]))` est accepté : agrégat contenant une
  référence retourné, forgé de toutes pièces ; de même `Branch`/`Return`
  sur `Int(0, Bool)`, `ret = Error`, tuple d'arité 1 en retour.
- Correctif suggéré : dans la boucle des signatures, rejeter tout `ret`
  référence ou contenant une référence, et tout paramètre `&&T` /
  agrégat contenant `&` ; appliquer le contrôle de forme des constantes
  aux terminateurs et aux expressions de contrat ; `contains_reference`
  sur `function.ret`.

---

## Moyen

### Z1-04 — Faux rejet affine : move dans une branche qui retourne

- **Prouvé par lecture.** `check_stmt` If fusionne les états des deux
  branches par union sans tenir compte des branches divergentes
  (`check.rs:1368-1381`) ; idem While, union corps/sortie (`:1408`).

```spyk
module m
fn take(r: &var i32) -> i32:
    return *r
fn f(r: &var i32, c: bool) -> i32:
    if c:
        let y = take(r)
        return y
    return *r
```

- **Attendu** : accepté (le chemin qui déplace `r` retourne).
  **Obtenu supposé** : SEM-039 sur `*r` final, `then_moved` fusionné dans
  l'état de jonction alors qu'aucun chemin ne l'atteint. Pire en boucle :
  `while b: return take(r)` suivi de `return *r` — la graine inclut le
  move suivi du `return` (`seed_stmts` Return, `check.rs:2320-2325`), donc
  le rejet frappe le `take(r)` lui-même dès l'entrée du corps, alors
  qu'aucune seconde itération ne suit le move.
  Le vérificateur MIR, lui, raisonne sur le CFG et accepterait.
- Correctif suggéré : ne fusionner que les branches qui tombent
  (`stmts_always_return` existe déjà, `:708-725`), ou porter un état
  « divergent » dans la fusion.

### Z1-05 — Temporaire nu en court-circuit : sema plus stricte que le lowering (résidu ANO-10)

- **Prouvé par lecture.** Le lowering termine les prêts temporaires de
  chaque opérande `and`/`or` sur son chemin (`lower.rs:438-440`,
  `:471-473`, commentaire explicite). La sema ne crée aucune portée
  temporaire par opérande dans `check_binary` (`check.rs:1940-1955`) : le
  prêt nu de l'opérande gauche reste actif dans la portée temporaire de
  l'instruction entière.

```spyk
module m
fn bump(r: &var i32) -> i32:
    *r = 9
    return 0
fn f() -> i32:
    var x = 1
    if *(&x) > 0 and bump(&var x) > 0:
        return x
    return 0
```

- **Attendu** : accepté (le `&x` est consommé par le `Deref` avant
  l'opérande droit ; le lowering émet déjà l'`EndBorrow` au bon endroit).
  **Obtenu supposé** : SEM-032 (prêt exclusif pendant prêt partagé).
- Même granularité, des deux côtés cette fois : `let y = *(&x) + *(&var x)`
  et `g(*(&x), &var x)` sont rejetés SEM-032 alors que les deux prêts sont
  séquentiels et consommés par déréférencement (à distinguer de
  `g(&x, &var x)`, vrai conflit I2). Si la lecture docs/26 §4 « fin de
  cette expression » vise la sous-expression consommatrice, ce sont des
  faux rejets de la même classe ; le correctif doit alors toucher sema
  **et** lowering. Asymétrie révélatrice : `f(&var x) + *(&x)` passe, le
  prêt d'argument mourant avec l'appel.

### Z1-06 — Paramètre `mutable` falsifié : écriture directe acceptée (résidu ANO-07)

- **Prouvé par lecture.** ANO-07 est corrigé pour `&var param`
  (`verify.rs:832-846`, via l'ensemble des paramètres). Mais
  `verify_writes` saute tout local `mutable` ou `is_temp` (`:1072-1075`)
  sans regarder l'appartenance aux paramètres : un paramètre forgé
  `mutable: true` peut être la destination d'un `Assign` (paramètres
  immuables, docs/01). Même confiance aveugle : `is_temp: true` forgé
  exempte un local immuable de la limite d'écritures ; paramètres dupliqués
  (`params: [p, p]` pour une signature à 2 paramètres) acceptés
  (`:186-207` ne contrôle que les types positionnels).
- Scénario MIR : local 0 `i32, mutable: true, is_param: true`,
  `params: [0]`, signature `[i32] -> i32`, `Assign{0, 1}`, `Return 0`.
  **Attendu** : MIR-010. **Obtenu supposé** : aucun diagnostic.
- Correctif suggéré : dans `verify_writes`, un local présent dans
  `params` a un budget d'écriture de 0 quel que soit `mutable` ; rejeter
  les paramètres dupliqués ; ne pas exempter sur `is_temp` un local non
  temporaire du lowering (ou documenter que le drapeau est de confiance).

### Z1-07 — Constantes entières hors plage acceptées par le vérificateur

- **Prouvé par lecture.** ANO-05 rejette `Operand::Int(_, Ref)` et les
  constantes de type non entier (`verify.rs:393-409`), mais jamais la
  **valeur** : `Operand::Int(1000, u8)`, `Int(-1, u32)`, `Int(2^40, i32)`
  passent le contrôle de type de chaque instruction (la sema, elle,
  rejette les littéraux hors plage, `check.rs:1816-1825`).
- **Attendu** : MIR-004/013. **Obtenu supposé** : accepté, troncature
  silencieuse au codegen/CT selon le backend — divergence potentielle
  CT/RT sur MIR forgée.

### Z1-08 — Égalité de références acceptée par le vérificateur

- **Prouvé par lecture.** `Binary Eq/Ne` n'exige que des opérandes de même
  type et un dest `bool` (`verify.rs:564-598`) ; la sema rejette
  l'égalité de références (« pas d'identité de référence »,
  `check.rs:1996-2002`), le vérificateur non. `Binary{Eq, dest, r, s}`
  avec `r, s: &i32` est accepté et compare des adresses au codegen.
  Même trou dans les contrats ? Non : chaque nœud d'expression de contrat
  de type référence est rejeté (`verify.rs:1342-1349`).
- **Attendu** : MIR-004. **Obtenu supposé** : aucun diagnostic.

---

### Z1-08b — Plafond d'itérations des prêts mal dimensionné : MIR licite rejetée MIR-019

- **Prouvé par lecture.** Le plafond de l'analyse de prêts est
  `(blocs·prêts + blocs + 1)·blocs` (`verify.rs:1812-1813`), sans dimension
  `locaux` ; or `carried` peut croître de `locaux × prêts` paires par bloc.
  Les analyses d'affectation définie et de propriété incluent correctement
  `local_count` (`:1397`, `:1629`).
- Scénario : 3 blocs, 1 prêt partagé, chaîne `r0 = r1; …; r19 = r20` dans
  le bloc de boucle (initialisation depuis un paramètre `&i32`,
  `r20 = &x` avant la boucle, `EndBorrow` en sortie) : la propagation
  `carried` avance d'un maillon par tour, le plafond de 21 itérations est
  dépassé pour une chaîne de 20. **Attendu** : accepté. **Obtenu
  supposé** : MIR-019 non-convergence. Faux positif sûr (le diagnostic
  rejette), mais borne incorrecte ; par ailleurs l'état dense
  O(blocs × locaux) / O(blocs × prêts) et le balayage de `may` à chaque
  usage (`check_loan_use`, `:2121-2168`) gardent une signature quadratique
  (mesures docs/29 : n=100→36 ms, n=200→140 ms) — R-01 est corrigé en
  propagation, pas en complexité d'état, et le commentaire « near-linear »
  de `t5b_fixpoint.rs` est inexact.

## Mineur

### Z1-09 — Agrégats forgés hors limites de layout acceptés

- **Prouvé par lecture.** Le vérificateur ne contrôle ni le layout ni la
  taille des types locaux/signatures (la sema borne à 65 536 octets,
  `check.rs:546-571`). Un local `[i32; 18446744073709551615]` avec
  `MakeAggregate{fields: []}` passe même le contrôle d'arité :
  `arity()` rend `None` (dépassement `usize`) et `unwrap_or(0)` le
  transforme en 0 champ attendu (`verify.rs:708-719`). Un paramètre
  `[i32; 1000000]` cohérent entre signature et local passe aussi.
  **Attendu** : rejet structurel. **Obtenu supposé** : accepté jusqu'au
  codegen (slot de pile géant ou échec tardif). Même superficialité :
  `Tuple([Error, Bool])`, `Tuple([Tuple([i32]), Bool])`, paramètre
  `&Error` acceptés (contrôles `Error`/arité sur le type de tête seulement,
  `verify.rs:100-119`) ; profondeur de `Ty` non bornée, récursion de
  `contains_reference`/`is_copy`/`name()` sans plafond — débordement de
  pile dans `verify` sur type imbriqué forgé très profond (mécanisme
  prouvé, seuil à mesurer).

### Z1-10 — Worklist : blocs d'indice ≥ nombre de blocs atteignables jamais traités

- **Prouvé par lecture.** `Worklist::new` dimensionne `queued` à la
  longueur de l'ordre post-inverse (blocs atteignables) mais `push`
  reçoit des indices de blocs (`verify.rs:2335-2351`) : avec un bloc
  inatteignable, un bloc atteignable d'indice ≥ nombre d'atteignables
  n'est jamais mis en file, et les trois analyses gardent son état initial
  (affectation définie : tout assigné ; prêts : `must` = tous les prêts).
  Le programme est de toute façon rejeté par MIR-027, donc l'impact est
  un masquage de diagnostics secondaires, pas une acceptation. À corriger
  pour que les analyses restent complètes sur MIR invalide :
  dimensionner `queued` au nombre de blocs.

### Z1-11 — Message de diagnostic périmé dans le lowering

- `unsupported_reference` annonce « références : M2, abaissement MIR non
  encore implémenté (lot L3) » (`lower.rs:735-745`), alors que M2 est
  implémenté ; le chemin ne sert plus qu'aux `Ref`/`Deref` en contrat,
  normalement rejetés en sema (SEM-038). Cosmétique, mais trompeur pour
  l'IA qui lit le JSON `--ai`.

---

### Z1-12 — Destination de `Project`/`ProjectRef` non contrôlée si indice tableau constant hors bornes

- Pour un indice constant positif hors bornes, `component(value)` rend
  `None` et le repli « élément du tableau » ne s'applique que si l'indice
  n'est pas constant (`verify.rs:778-797`, `:932-953`) : le type de
  destination n'est jamais comparé. `Project{dest: bool, agg: [i32; 2],
  index: Int(5, usize)}` accepté. Le trap de bornes runtime masque
  l'impact, le contrôle de type est incomplet (l'indice négatif, lui, est
  contrôlé : asymétrie révélatrice).

### Z1-13 — Fuites d'état sema sur chemins déjà rejetés (diagnostics en cascade)

- Appel inconnu/indirect : arguments vérifiés sans portée d'appel
  (`check.rs:2081-2098`, portée poussée seulement en `:2131`) →
  `inconnu(&var x)` laisse le prêt actif jusqu'à fin de bloc, SEM-033
  parasite ensuite. Même fuite : store via `&` partagé/non-référence
  (`:1275`, `:1284`), affectation vers local inconnu (`:1294-1302`), RHS
  vérifiés sans temporaire. Cible de prêt invalide (`&f(r)`, `&*r`,
  `&a[i]`) : expression cible non vérifiée du tout (`:1685-1691`), moves
  internes invisibles. Aucun impact sûreté (programme déjà rejeté), bruit
  pour le consommateur IA des diagnostics.

## Vérification des correctifs ANO de la zone (dans le code, pas seulement docs/29)

- **ANO-01** : cible de `Store` revérifiée après le RHS
  (`check.rs:1241-1251`), base d'`Index` revérifiée après l'indice
  (`:1590-1596`) ; vérificateur : lectures de place (`Deref`/`Store`/
  `ProjectRef`, cible de `Borrow`) contrôlées contre l'état déplacé
  (`verify.rs:1685-1710`, `reading_operands` `:2453-2466`). Complet pour
  les moves ; résidu mutation = Z1-01.
- **ANO-09** : `seed_place` distingue place et valeur — déréférence et
  base d'index ne déplacent pas, seuls indice et arguments de calls
  déplacent (`check.rs:2377-2434`). L'idiome lecture-modification en
  boucle est accepté. Résidu coût = Z1-02.
- **ANO-10** : portées temporaires par expression en sema (binding,
  assign, retour, store, conditions `if`/`while` : `check.rs:1103-1127`
  et sites d'appel) et en lowering (`lower.rs:587-600`, `EndBorrow` avant
  le consommateur) ; prêt stocké dans un local promu à la portée lexicale
  des deux côtés. Résidu court-circuit = Z1-05.
- **ANO-02** : voir ANO-01 côté vérificateur ; opérandes déplaçants
  énumérés exhaustivement (`moving_operands`, `verify.rs:2385-2405`).
- **ANO-03** : `check_reference_alive` sur **tous** les opérandes de
  chaque instruction (`verify.rs:1916-1918`, `instruction_operands`
  `:2428-2449`) : copie, argument, valeur de store, champs d'agrégat,
  indice. Retour/branche : couverts indirectement (retour de référence
  rejeté, condition booléenne).
- **ANO-04** : le bloc d'entrée est refusionné avec ses prédécesseurs dans
  les trois analyses (affectation définie `verify.rs:1415-1421`,
  propriété `:1640-1642`, prêts `:1824-1850`).
- **ANO-05** : constante de type référence rejetée sur tout opérande
  d'instruction (`verify.rs:393-400`) ; terminateurs et contrats couverts
  par les contrôles de type/échappement. Résidu valeur = Z1-07.
- **ANO-06** : `contains_reference` appliqué à toute cible de référence et
  tout agrégat local (`verify.rs:122-145`). Résidu signature = Z1-03.
- **ANO-07** : `&var` sur paramètre refusé via l'ensemble des paramètres,
  indépendamment du drapeau `mutable` (`verify.rs:832-846`). Résidu
  écriture directe = Z1-06.
- **ANO-08** : bloc inatteignable rejeté MIR-027 (`verify.rs:220-234`),
  le lowering n'en produit pas pour une source licite (jonction créée
  seulement si les deux branches tombent, `lower.rs:641-653`) ;
  auto-affectation `r = r` conserve le prêt porté côté vérificateur
  (`verify.rs:1963-1970`, `loan_transfer` `:2196-2219`) — mais pas les
  origines côté sema (Z1-00).
- **ANO-11/12** : matérialisation systématique hors base d'index (Z1-01) ;
  positions à opérande unique sûres car l'instruction consommatrice suit
  immédiatement (unaire, cast, déréférence, valeurs de let/assign/retour/
  store, conditions, opérandes de court-circuit).
- **R-01** : worklist déterministe en ordre post-inverse, bloc mis en file
  au plus une fois, successeurs réveillés seulement sur changement
  d'état, plafonds d'itérations explicites avec MIR-019
  (`verify.rs:2327-2358` et les trois analyses). Réserve Z1-10 ; les
  états restent denses en O(blocs × locaux) en mémoire, acceptable à
  l'échelle mesurée (n=200).

## Ce qui est solidement correct dans la zone

- **Discipline des prêts sema** : conflits partagé/exclusif, lecture/
  écriture/move pendant prêt (I4), échappement I1 par profondeur de bloc
  (hors auto-affectation, Z1-00)
  avec fusion may des origines aux jonctions, move sans libération du
  prêt (I3), temporaires d'appel actifs pendant les arguments suivants et
  l'exécution du callee (I2), prêts de branche/boucle libérés lexicalement
  des deux côtés (sema et `EndBorrow`).
- **État affine** : move marqué aux seules positions qui consomment
  réellement une valeur non-Copy (le seul type non-Copy est `&var`, et
  toute autre position le rejette par type) ; union may aux jonctions et
  graine de boucle conservative (jamais de move manqué, faux positifs
  possibles documentés dans le code) ; condition de boucle revérifiée
  contre l'état de fin de corps.
- **Lowering** : chaque `LoanId` créé une fois, dans exactement une portée,
  terminé exactement une fois sur chaque chemin qui tombe ; `EndBorrow`
  du court-circuit émis sur le chemin qui a créé le prêt (analyse must
  satisfaite) ; aucun bloc mort ; échec d'abaissement toujours signalé et
  fonction abandonnée ; déterminisme des identifiants et des diagnostics.
- **Vérificateur** : contrôles structurels et de types instruction par
  instruction sans trou d'opérande identifié hors Z1-03/06/07/08/09 ;
  affectation définie, propriété affine et prêts en analyses avant sur le
  CFG (may pour les conflits, must pour `EndBorrow`, prêts portés contre
  l'usage après fin de prêt), entrée refusionnée, blocs inatteignables
  rejetés plutôt qu'ignorés ; aucun `unwrap`/`expect`/indexation non
  gardée atteignable depuis une MIR forgée dans les trois fichiers
  (indices de blocs/locaux filtrés ou via `BTreeMap`), récursion de contrat
  bornée à 512, profondeur d'expression sema bornée à 320.
- **Limitations documentées non comptées comme défauts** : portée
  lexicale sans NLL, pas de reborrow ni de two-phase borrow, granularité
  variable entière, pas de référence en agrégat/retour/contrat, propriété
  affine complète renvoyée à M3.
