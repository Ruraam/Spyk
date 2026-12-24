# Audit SPYK M2 — zone 3 : CLI, évaluation CT, codegen natif, runtime, syntaxe

Snapshot audité : `c76b82315ca8dc66f6d209f0d092f6067021703a`, branche `fix/m2-independent-audit`.
Méthode : lecture statique uniquement, repo non modifié, **aucun `cargo` lancé** (build en cours ailleurs). « Prouvé par lecture » signifie que le mécanisme est établi dans le code ; les scénarios restent à exécuter par le parent pour confirmation dynamique. Les limitations documentées (références M2 restreintes, pas de littéral `unit` en attente de test, `verified` ≠ preuve, QEMU ≠ matériel, cache SSE cohérent forgé accepté selon docs/29 §4) ne sont pas comptées comme défauts.

**Comptage : 0 critique, 3 majeurs, 6 moyens, 7 mineurs** (16 constats ; les hypothèses non démontrées sont listées séparément et non comptées).

## Correctifs touchant la zone, vérifiés présents par lecture

- **Verdict `spyk test --ai` mensonger : corrigé.** `CtRun::state` (`crates/spyk-eval/src/harness.rs:57-75`) fait gagner les diagnostics, et `Skipped`/`Unknown` ne donnent jamais `Complete` ; la CLI mappe `Complete/Failed/Incomplete|Empty` sur exit `0/1/4` (`crates/spyk-cli/src/main.rs:771-822`). `check` ne sort en 0 que sans diagnostic (`main.rs:201-245`).
- **`build --verify` ne publie pas sur échec/incomplet : présent.** Publication seulement si CT complet + RT complet + différentiel sans désaccord ni inconclusif + au moins un cas (`main.rs:553-623`) ; exit `0/1/4` cohérent (`main.rs:701-705`). Aucun cas déclaré ⇒ `incomplete`, pas de publication.
- **Publication par candidat + verrou + `rename` : présente** dans le répertoire de destination, build simple comme vérifié (`main.rs:312-336`, `439-482`, `608-623`), avec `sync` du candidat avant publication (`main.rs:1190-1201`). Un échec de lien/vérification ne tronque pas l'ancien artefact **dans le cas nominal** ; les constats Z3-03 et Z3-11 bornent cette garantie (symlink pré-posé, durabilité, permissions).
- **Chemin absolu local dans le JSON : corrigé dans son principe** par `protocol_path` (`main.rs:2412-2425`) ; un chemin relatif en `../..` fourni par l'appelant est réémis tel quel.
- **Casts larges hors plage (u64/usize → i32 etc.) : corrigés côté RT** par comparaisons non signées (`crates/spyk-codegen/src/codegen.rs:1831-1947`), en accord avec le contrôle CT en `i128` (`crates/spyk-eval/src/interp.rs:1097-1113`).
- **Boucles CT sans consommation de pas : corrigé**, chaque visite de bloc consomme un pas (`interp.rs:545-565`).
- **ANO-11/ANO-12 (ordre gauche-à-droite, `first(x, &var x)`) : correctif hors zone** (matérialisation dans `spyk-mir/src/lower.rs`). Les moteurs CT/RT exécutent fidèlement la séquence MIR reçue : opérandes sans effet propre, appels dans l'ordre émis, court-circuit de contrat des deux côtés (`interp.rs:832-861`, `codegen.rs:1597-1634`). Aucune régression d'ordre nouvelle trouvée dans cette zone ; le risque résiduel est dans l'abaissement (zone 1).
- **Limites syntaxe déterministes présentes** : `MAX_NESTING=128`, `MAX_CHAIN=2048`, `MAX_FORMAT_DEPTH=4096` (`crates/spyk-syntax/src/limits.rs:6-13`), budget partagé expressions/unaire/types/blocs, récupération bornée. Ce qui manque est la borne globale d'entrée (Z3-04).

## Constats majeurs

### Z3-01 — Majeur, prouvé par lecture : indexation de contrat sur un champ `unit` charge un octet étranger en RT, divergence CT/RT et lecture hors objet

- `crates/spyk-codegen/src/codegen.rs:1483-1491` : le chemin contrat `MirExprKind::Index` fait `load(cl_type(ty))` sans garde `unit`, et `cl_type(Unit) = I8` (`codegen.rs:629-631`). Or `unit` a une taille 0 : dans `(unit, i32)` son offset est 0, confondu avec l'octet de poids faible du `i32` ; dans `(i32, unit)` son offset est 4, soit **un octet après la fin du slot** (taille 4) — lecture adjacente hors objet.
- CT retourne `CtValue::Unit` (`interp.rs:868-871`, `project` `interp.rs:1117-1129`).
- Le `Project` de corps a la garde explicite « never load a byte that belongs to another field » (`codegen.rs:1300-1303`) ; seul le chemin contrat l'a oubliée. Cohérent avec docs/25 §1.2 : le différentiel sur champ `unit` était déclaré impossible faute de littéral de test, mais un wrapper `main` l'expose.

Reproduction :

```spyk
module m
fn nothing() -> unit:
    return
fn f(p: (unit, i32), u: unit) -> i32:
    require p[0] == u
    return p[1]
pub fn main() -> i32:
    return f((nothing(), 1), nothing())
test main:
    () => 1
```

Attendu par lecture : CT = `1` ; RT charge l'octet `1`, le compare à l'opérande `unit` matérialisé en `0`, trap `require` indu — donc `build --verify` doit rapporter un désaccord, et le binaire publié par un build simple trappe là où CT réussit. Variante `(i32, unit)` avec `require p[1] == u` : lecture hors slot, résultat indéterminé. Même mécanisme pour `require a[0] == u` avec `a: [unit; 2]` et `ensure result[0] == u`. Correction attendue : après le contrôle de bornes de `contract_element_addr` (qui doit continuer à trapper `bounds`), retourner `iconst 0` si `ty == Unit`, comme `Project`.

### Z3-02 — Majeur (repo non fiable), prouvé par lecture : `lookup`/`impact`/`context`, commandes de lecture, écrivent à travers un symlink de cache et écrasent un fichier arbitraire

- Cache par défaut `.spyk/cache` relatif au cwd (`main.rs:1203-1207`) ; `load_index` sauvegarde le cache à chaque miss (`main.rs:1236-1278`), y compris avant résolution du symbole ; `save_query_cache` écrit `query.facts` puis `index.facts` via `write_atomic` (`main.rs:1220-1232`).
- `write_atomic` **canonicalise la cible** (`main.rs:2444-2470`) : si `.spyk/cache/query.facts` est un symlink vers `../../important.txt`, la cible devient `important.txt`, le temporaire est créé dans son répertoire et `rename` écrase `important.txt` avec les faits binaires du cache. Idem `index.facts`.
- Le modèle docs/29 §4 (« qui écrit le cache peut modifier les sources ») ne couvre pas ce cas : l'auteur du repo n'est pas l'utilisateur local, et un agent IA lance précisément `lookup`/`context` sur du code non fiable. docs/09 exigeait canonicalisation + confinement symlink : la canonicalisation est là, le confinement non.

Reproduction : repo cloné contenant `main.spyk` valide, `important.txt` existant à la racine du repo parent, `.spyk/cache/query.facts -> ../../important.txt`, pas d'`index.facts` valide (miss garanti) ; depuis le repo, `spyk lookup main.main main.spyk` → exit 0, `important.txt` remplacé par les faits du cache. Variantes même racine : `.spyk` ou `.spyk/cache` symlink vers un répertoire tiers (écriture des deux fichiers fixes dedans) ; permissions du cache jamais restreintes (aucun `0o600`/`0o700` dans la zone), faits sources lisibles par les autres comptes locaux selon umask ; `SPYK_CACHE_DIR=""` (`main.rs:1204-1206`) écrit `query.facts`/`index.facts` directement dans le cwd.

### Z3-03 — Majeur (répertoire de sortie partagé), prouvé par lecture : candidat/harnais à nom prévisible par PID, écriture à travers un symlink pré-posé, suppression d'un fichier tiers

- Candidat `.{nom}.candidate-{pid}` (`main.rs:1098-1104`), harnais `.{nom}.harness-{pid}` (`main.rs:708-714`), verrou `.{nom}.lock` (`main.rs:1106-1112`). Aucun contrôle d'existence/`O_EXCL`/symlink avant de passer le candidat en `-o` à `cc`/`ld.lld` (`main.rs:319-332`, `444-471` ; `crates/spyk-codegen/src/link.rs:477-484`, `416-424`).
- `TempArtifacts` supprime le chemin candidat/harnais à tout retour d'erreur (`main.rs:1177-1186`), y compris quand SPYK ne l'a jamais créé : cible cross non supportée rejetée après enregistrement du candidat (`main.rs:317-331`), échec de link. Un fichier tiers au nom prévisible est donc supprimé sans qu'aucun lien ait été tenté.

Reproduction : dans un répertoire partagé (même sticky), pré-poser `.out.candidate-<pid> -> ~/victime` pour une plage de PID (ou après avoir vu le PID pendant la phase CT/compile de `--verify`, le candidat n'étant créé qu'après) ; `spyk build main.spyk -o out` → `cc` suit le symlink et tronque `~/victime` en ELF, puis `rename` (`main.rs:334-335`) publie **le symlink** comme `out`, exit 0 `passed`, `binary_bytes` = taille de la victime (`link.rs:494-496` suit le symlink). En `--verify`, le harnais pré-posé écrase sa cible puis est **exécuté** via ce chemin (`main.rs:536-538`), verdict `complete` possible. Sous-produit sans symlink : tout fichier préexistant au nom candidat est écrasé par le linker ou supprimé par le garde temporaire.

Hypothèse associée (moyen, non comptée séparément) : aucun re-hachage du candidat entre fingerprint (`main.rs:486-497`), boucle RT (`main.rs:512-550`) et `rename` (`main.rs:613-615`) ; un tiers pouvant écrire le répertoire (non-sticky) peut substituer le candidat pendant le RT et faire publier un binaire non testé avec `state:"complete"` et un fingerprint qui ne décrit plus le fichier publié. Le verrou (`main.rs:376-379`) ne lie que les processus SPYK coopératifs, contrairement au commentaire qui promet un fingerprint décrivant la destination à l'émission (`main.rs:1114-1119`).

## Constats moyens

### Z3-04 — Moyen, prouvé par lecture : lectures non bornées avant toute limite, amplification mémoire des diagnostics (DoS local / source hostile)

- `read_source` = `fs::read_to_string` sans plafond (`main.rs:2317-2319`) ; `lex()`/`parse()`/`format_source()` acceptent un `&str` arbitrairement grand, `limits.rs` ne borne que profondeur/chaîne/format. Le contrôle « limites source » de docs/09 n'est implémenté ni en syntaxe ni en CLI.
- Amplification par octet hostile : `(` produit 1 token + 1 span dans `open_delims` (`crates/spyk-syntax/src/lexer.rs:289`) + 1 diagnostic `LEX-006` par délimiteur non fermé à EOF (`lexer.rs:410-416`), soit de l'ordre de 88 octets de structures par octet de source avant l'AST ; `\t` ou caractère inattendu : 1 diagnostic par octet (`lexer.rs:406-408`) ; source valide avec beaucoup de lignes vides : `format.rs:153-161` alloue `line_starts` à 8 octets par ligne pour 1 octet de source.
- Cache : `load_persisted_index`/`load_query_facts` font `fs::read` intégral **avant** le décodage borné à 256 Mio (`main.rs:1209-1218`) ; un repo avec `.spyk/cache/index.facts -> /dev/zero` (ou fichier sparse de 10 Gio, ou FIFO) fait OOM/bloquer un simple `lookup`.
- `run_build_verify` relit candidat et harnais entiers en mémoire pour les fingerprints (`main.rs:487-504`) au lieu d'un hachage en flux ; `context_snapshot` clone toutes les sources (`main.rs:833-841`) ; contexte/delta matérialisent tous les items JSON+humain avant sélection par budget puis re-rendent intégralement à chaque retrait (`main.rs:1740-1899`, `2061-2106`, `2161-2174`, `2277-2290`) : mémoire non bornée par `--budget`, temps quadratique en nombre de symboles/changements. `impact`/`lookup` n'ont aucun budget de sortie.

Reproductions : `spyk check /dev/zero` (allocation jusqu'à OOM) ; `python3 -c "import sys; sys.stdout.write('('*20000000)" > hostile.spyk && spyk check hostile.spyk` (mesurer RSS) ; variantes `'\t'*N` et source valide `module m\n` + `'\n'*N` + fonction pour `spyk fmt`. Impact : disponibilité seulement, pas de sûreté mémoire.

### Z3-05 — Moyen, prouvé par lecture : delta SSE `--since` consommable une seule fois, base détruite par toute requête, localisation des symboles supprimés fausse

- `load_index` écrase le cache avec le snapshot courant (`main.rs:1262-1268`) **avant** le rendu du delta (`main.rs:2243-2250`). Après une édition : premier `spyk context --since <base> --budget 4000 --ai main.spyk` → delta ; **le même appel répété** → `previous` = snapshot courant, préfixe de l'ancienne base non reconnu → `reset_required`, exit 0 (`main.rs:2251-2258`). Même destruction si un simple `lookup`/`impact` intervient entre l'édition et le `--since`, ou si le rendu échoue (budget) après sauvegarde. Requête non idempotente, retry IA impossible.
- `delta_removed_item` résout `entry.location.file` (index dans la liste de fichiers de l'**ancien** snapshot) dans `files` **courant** (`main.rs:2039-2059`, en particulier `2051` et `2056`). Reproduction : base avec `a.spyk` (fn `old`, fichier 0) + `b.spyk` ; supprimer `a.spyk` ; `spyk context --since <base> --budget 4000 b.spyk` → `removed old` localisé dans `b.spyk`. Provenance fausse, classe ANO-16 résiduelle côté delta.
- `snapshot_matches` accepte un préfixe d'**un caractère** hexadécimal (`main.rs:2196-2199`) : `--since a` matche toute base commençant par `a` et produit un delta « complete » contre une base possiblement non voulue, sans rejet d'ambiguïté.

### Z3-06 — Moyen, prouvé par lecture : aucune garde sortie = source (ou tout fichier sensible)

`run_build` ne compare jamais `output` aux entrées (`main.rs:247-356`) ; `rename` candidat → sortie écrase la cible quelle qu'elle soit. Reproduction : `spyk build main.spyk -o main.spyk` → exit 0 `passed`, source remplacée par l'ELF ; idem `-o autre.spyk` du projet, `-o .spyk/cache/index.facts`, `-o <binaire spyk>`, et défaut `a.out` si la source s'appelle `a.out`. Le `-o` explicite atténue, mais pour un outil piloté par agent c'est exactement l'accident à bloquer (canonicalisation des deux côtés, comme `reject_duplicate_sources` sait déjà le faire, `main.rs:96-111`). En revanche, sortie symlink : le `rename` remplace le lien, pas la cible — point solide ; hardlink : le lien source survit.

### Z3-07 — Moyen, mécanisme prouvé par lecture, magnitude à mesurer : les projections CT clonent l'agrégat entier, la limite de pas ne borne pas le travail

- CT : `Project` évalue l'agrégat par `eval_operand`, qui clone (`interp.rs:741-750`, `893-908`) ; `ProjectRef` clone via `read_local` (`interp.rs:788-800`, `470-477`) ; idem indexation de contrat (`interp.rs:868-871`), `Assign`/`Call`/Eq sur agrégats (`interp.rs:658-675`, `700-724`).
- RT : `Project`/`ProjectRef` chargent l'élément seul (`codegen.rs:1188-1237`, `1259-1312`), Eq est un `memcmp` (`codegen.rs:1080-1123`).

Un pas CT peut donc coûter O(n) clones de `CtValue` là où RT lit un octet. Reproduction (littéral généré : 8 192 zéros) :

```spyk
module m
fn f(a: [u8; 8192]) -> i32:
    var i = 0
    var s = 0
    while i < 50000:
        s = s + cast[i32](a[0])
        i = i + 1
    return s
test f:
    ([0u8, 0u8, … ×8192]) => 0
```

Le verdict final n'est pas mensonger (même valeur ou `Exhausted`), mais `max_steps` (`interp.rs:157-166`) ne borne pas le travail réel, contrairement à l'intention « deterministic resource limits ». Pistes : projeter/comparer par référence dans l'interpréteur, ou facturer les pas à l'arité de l'agrégat.

### Z3-08 — Moyen, prouvé par lecture : formatter non idempotent, commentaire en ligne propre dans des parenthèses

`comment_levels`/`level_for` calcule le niveau du commentaire d'après sa colonne d'origine (`crates/spyk-syntax/src/format.rs:95-132`), puis `emit_comment` ajoute un niveau si `paren_depth > 0` (`format.rs:334-335`). Au reformatage, la colonne imprimée est plus grande et `level_for` la relit comme un niveau de bloc supplémentaire : le commentaire « descend » d'un niveau à chaque passe jusqu'à stabilisation. Viole l'idempotence revendiquée (`format.rs:3-5`, docs/01).

```spyk
module m
fn f() -> i32:
    return (
#c
            1
        )
```

`spyk fmt` donne `    #c` (4 espaces), `spyk fmt` sur cette sortie donne `        #c` (8 espaces), puis stable. Sémantique préservée, mais `fmt --check` sur une sortie de `fmt` échoue. Non couvert par les tests formatter (commentaires testés en fin de ligne ou hors parenthèses). Variante même famille, portée plus étroite : commentaire terminé par `\r\r` — `emit_comment` ne retire qu'un seul `\r` final (`format.rs:320`), donc `#c\r\r\nmodule m…` → fmt1 `#c\r\n…` → fmt2 `#c\n…`.

### Z3-09 — Moyen, prouvé par lecture, MIR forgée uniquement : appel en contrat avec argument agrégat ou `unit` accepté par le vérificateur, non compilable / ABI incohérente côté codegen

La source rejette les appels en contrat (SEM-028), mais le vérificateur MIR les accepte dès que les types concordent (`crates/spyk-mir/src/verify.rs:1306-1335`, hors zone, cité pour l'interface). CT les exécute normalement (`interp.rs:873-889`). RT : `lower_contract_expr` `Call` passe tous les arguments tels quels (`codegen.rs:1493-1511`), sans les règles d'ABI interne appliquées partout ailleurs (`mir_signature` `codegen.rs:600-627` : `unit` sans slot, agrégat par pointeur, retour agrégat en `sret` ; `Instruction::Call` `codegen.rs:1028-1079` les applique). Argument agrégat → erreur propre `UnsupportedInstruction` via `codegen.rs:1425-1431` ; argument `unit` → un `I8` surnuméraire face à une signature sans paramètre (canal exact de l'erreur Cranelift à `define_function` = hypothèse, le mismatch est prouvé). Une MIR que le vérificateur déclare valide n'est donc pas compilable, alors que `compile_program` se documente « Compile a verified MIR program » (`codegen.rs:98`). Pas d'insécurité mémoire démontrée ; incohérence vérificateur→codegen, classe ANO-06/07. Reproduction : MIR forgée `require g(a)` avec `g([i32; 2]) -> bool`, ou `require g(u)` avec `g(unit) -> bool` — pas de programme `.spyk` source, SEM-028 le rejette. À trancher des deux côtés : rejeter au vérificateur ou supporter l'ABI complète en contrat.

## Constats mineurs

### Z3-10 — Mineur, prouvé par lecture : panics CLI, argv non-UTF8 et pipe fermé

- `main.rs:40` : `env::args()` panique (exit 101, aucune enveloppe JSON même avec `--ai`) sur tout argument non-UTF8 (nom de fichier source/sortie en Latin-1, etc.). Aucun chemin non-UTF8 n'est utilisable. Reproduction : invoquer `spyk` via `os.execv` en bytes avec un nom contenant `\xe9`.
- `println!`/`eprintln!` partout (ex. `main.rs:338-354`, `658-673`) paniquent sur EPIPE : `spyk lookup --ai … | head -c 10` sur grosse sortie → panic 101 ; pire, `build` publie l'artefact **puis** panique à l'impression (artefact présent, verdict perdu, exit 101) et `fmt` écrit le fichier puis panique (`main.rs:1075-1085`).

### Z3-11 — Mineur, prouvé par lecture : publication, durabilité et permissions non garanties

- `sync_candidate` synchronise candidat et répertoire **avant** le `rename` (`main.rs:1190-1201`) ; aucun `sync` du répertoire **après** `rename` dans `build` (`main.rs:334-335`, `613-615`) → après crash/perte d'alimentation, l'entrée de répertoire peut revenir à l'ancien artefact malgré exit 0/`complete`. Atomicité de visibilité oui, durabilité non. `write_atomic` synchronise après (`main.rs:2478-2480`) mais ignore l'erreur.
- Permissions de l'ancien artefact non préservées : candidat créé par `cc` en `0755 & ~umask`, aucun `chmod` dans la zone. `chmod 700 out && spyk build main.spyk -o out` → binaire typiquement `755`, élargissement silencieux. Idem perte xattrs/ACL/ownership à chaque publication et chaque `fmt` (rename) ; `fmt` casse les hardlinks (l'autre nom garde l'ancien contenu) et son temporaire est créé aux permissions par défaut puis chmodé après écriture (`main.rs:2462-2469`) : fenêtre de lecture d'une source `0600` sous nom prévisible `.spyk-tmp-{pid}-{nanos}`. Le temporaire de `write_atomic` suit aussi un symlink pré-posé (`File::create`, `main.rs:2463`), exploitabilité moindre que Z3-03 vu le timestamp nanoseconde.

### Z3-12 — Mineur, prouvé par lecture : verdicts et parsing, exit 0 qui ne dit pas tout, options silencieuses

Payloads honnêtes (l'état est dans le JSON), mais un consommateur au seul code de sortie est trompé :

- `context --since` inconnu → `state:"reset_required"`, exit **0** (`main.rs:2258`) ; contexte `partial` (items omis) → exit 0 (`main.rs:2314`) ; `lookup`/`context` d'un symbole `status:"invalid"` avec diagnostics → exit 0 (`main.rs:1599`, `2314`), l'état `complete` du contexte ne mesurant que le budget. `lookup_json` omet même entièrement les codes de diagnostic de l'entrée (`main.rs:1475-1493`).
- `--help` court-circuite la validation d'options invalides dans la plupart des commandes (`main.rs:249-252` build, `204-207` check) : `spyk build --help --depth 3` exit 0, alors que `spyk check --help --verify` exit 2 — incohérent ; `spyk check --ai --help` imprime l'usage humain sur stdout, exit 0, pas de JSON.
- Options répétées : dernier gagne en silence (`main.rs:148-191`) — `-o a -o b`, `--budget 10 --budget 100000` sans avertissement. Valeur d'option commençant par `-` consommée comme valeur : `-o --verify` publie un fichier nommé `--verify` en build simple `passed` au lieu du mode verify. Pas de séparateur `--` : source `-x.spyk` impossible (rejetée comme option inconnue, pas d'injection).
- Enveloppe d'erreur `--ai` déclenchée par **tout** argument égal à `--ai`, même consommé comme valeur (`main.rs:48-50`) : `spyk build -o --ai absent.spyk` émet une enveloppe JSON alors que le mode AI n'était pas demandé.
- Humain `--verify` : affiche `candidate <chemin>` (`main.rs:675-679`) alors que le candidat a été renommé (succès) ou supprimé (échec/incomplet) — chemin pendant ; en JSON non publié, `artifact.binary/bytes/fingerprint` décrivent le candidat supprimé (`published:false` atténue). `harness_fingerprint` devient silencieusement `null` si la relecture du harnais échoue (`main.rs:498-504`) tout en gardant `complete`/exit 0, asymétrique avec l'erreur dure sur le candidat (`main.rs:487-496`).
- Budget contexte : le `\n` final de `println!` n'est pas compté (`main.rs:2279` compare `json.len() <= budget`) → sortie réelle = budget+1 à égalité ; le mode humain delta imprime **tous** les items en ignorant budget et omissions (`main.rs:2201-2217`, `2253-2254`), contrairement au mode humain contexte.

### Z3-13 — Mineur, prouvé par lecture : races d'écriture hors verrou, verrou sans timeout, `NAME_MAX`

- `fmt` : lecture (`main.rs:1040`) puis `write_atomic` sans re-vérification (mtime/hash) ni verrou → une édition concurrente entre les deux est écrasée en silence, exit 0. Le verrou de sortie ne couvre ni `fmt`, ni le cache, ni build-vs-fmt sur le même fichier.
- Cache : deux requêtes concurrentes entrelacent `query.facts`/`index.facts` (`main.rs:1225` puis `1230`, aucun verrou) → paire incohérente sur disque ; conséquence dépend du décodage (hors zone), mécanisme prouvé.
- Verrou : `flock` bloquant sans timeout (`main.rs:1139-1149`), fichier `.lock` laissé en place (documenté `main.rs:1114-1119`), symlink de verrou suivi (verrouille la cible, sans troncature), répertoires parents créés en effet de bord même pour un `--verify` incomplet ou une cible cross rejetée après acquisition (`main.rs:315`, `379`). Nom de sortie proche de `NAME_MAX` (250 octets) : candidat/verrou/harnais dépassent la limite → build impossible alors que la sortie seule serait valide.

### Z3-14 — Mineur, prouvé par lecture : `link.rs` en API directe et runtime harnais

- Les fonctions publiques `link_executable`/`link_aarch64_*` écrivent **directement** dans `options.output` via `-o` (`link.rs:356-501`) : échec de link = ancien fichier tronqué/partiel. La CLI mitige par candidat, mais le contrat d'atomicité n'est pas dans la bibliothèque. Aucune validation du produit (ELF, bit exécutable, non-vide) : un `cc` qui sort 0 en produisant un fichier vide donne `passed` en build simple ; stderr du linker en cas de succès jeté (warnings invisibles).
- Répertoire temporaire `spyk-link-{pid}-{nanos}` (`link.rs:460-465`, `376-382`) : `create_dir_all` accepte un répertoire/symlink pré-posé, `fs::write` de `program.o`/`runtime.c` suit le symlink (exploitabilité faible vu les nanosecondes — hypothèse), permissions par défaut, fuites de répertoire sur erreurs précoces (`link.rs:386-391`, spawn clang `407` sans nettoyage). `Command::output()` sans timeout et sorties bufferisées sans borne : linker qui pend = CLI pendue, verrou de sortie tenu, builds suivants bloqués ; linker bavard = allocation non bornée.
- Runtime harnais x86 `atoi(argv[1])` (`link.rs:343`) : UB C pour un id > `INT_MAX` si le binaire harnais subsiste/est invoqué hors CLI ; le harnais AArch64 (`link.rs:196-316`) parse à la main mais laisse déborder `id` puis tronque en `int`. La CLI ne passe que des index valides.

### Z3-15 — Mineur, prouvé par lecture (complétude du différentiel, aucun faux verdict) : plafond RT, indice constant suffixé, trap inconnu en MIR forgée

- Plafond de sortie RT par défaut 64 Kio (`crates/spyk-rt/src/lib.rs:47`), lecture plafonnée et troncature → `HarnessError` (`lib.rs:468-495`, `693-694`). Un payload de 65 536 octets (agrégat au plafond documenté) plus l'en-tête dépasse toujours le plafond : identité sur `[u8; 65536]` passe en CT, RT reste `Unknown`/`Inconclusive` sauf relèvement de `SPYK_RT_MAX_OUTPUT_BYTES`. Le différentiel est structurellement impossible au voisinage de la taille maximale d'agrégat admise par la sema.
- Constante d'index suffixée rejetée en `Skipped` : `const_value` évalue l'indice avec l'attente `usize` (`harness.rs:629-650`) et un littéral suffixé différent est « type de constante incompatible » (`harness.rs:545-571`). Donc `([10, 20][1u8]) => 20` en cas de test de `id(x: i32)` est sauté des deux côtés, verdict `Incomplete`, alors que `[10, 20][cast[u8](1)]` passe (la branche `Cast` ignore l'attente). Hypothèse forte, non exécutée : la sema accepte bien ce cas comme en corps/contrat.
- Terminator `Trap` à code inconnu en MIR forgée : le vérificateur ne contrôle pas le code (`verify.rs:1002`, hors zone) ; CT produit `TrapReason::Unknown` (`interp.rs:599-606`), codegen émet le code 0 (`codegen.rs:1384-1388`, `1636-1646`), le marqueur `spyk: trap 0 unknown` est ambigu pour le scan RT (`lib.rs:216-245`) → `HarnessError`, différentiel `Inconclusive`. L'abaissement source n'émet jamais ce terminator. À rejeter au vérificateur ou à supporter de bout en bout.

### Z3-16 — Mineur, prouvé par lecture : syntaxe, portée de `MAX_CHAIN`, précision de spans, API publique

- Budget `MAX_CHAIN` par instruction/cas, pas par racine d'expression : `limits.rs:9-10` annonce « chained nodes in one expression root », mais `chain_nodes` n'est remis à zéro qu'à l'entrée d'un statement, d'un cas de test ou d'une clause de contrat (`crates/spyk-syntax/src/parser.rs:387`, `460`, `580`) et s'accumule sur toutes les sous-expressions. Faux rejet : `return g(1+1+… , 1+1+…)` avec ~1 500 `+` par argument est rejeté `SYN-008` alors que chaque racine et la profondeur sont sous les limites. Plus strict que documenté (sûr côté pile, faux rejet côté langage) ; trancher : corriger le code ou la doc.
- `format_module_semantic`/`format_fn_semantic` ignorent `too_deep` (`format.rs:30-42`) : un AST construit à la main (champs `pub`) plus profond que 4096 est silencieusement tronqué dans l'empreinte sémantique, là où `format_source` émet `FMT-001` (`format.rs:77-86`). Inatteignable depuis un AST parsé. `Span::len` (`crates/spyk-syntax/src/span.rs:27-29`) : `end - start` sur champs publics non validés → panic debug / wrap release si span inversé construit par l'appelant ; le lexer/parser n'en produit jamais.
- Précision de spans : `Place::Deref.span()` couvre l'identifiant seul, pas le `*` (`crates/spyk-syntax/src/ast.rs:128-135`) ; span de `FnDecl`/`TestDecl`/`Block` : fin = début du token suivant le `DEDENT` (`parser.rs:325`, `375`, `752`), donc inclut commentaires et lignes vides de queue jusqu'à la déclaration suivante — à connaître pour la SSE : un commentaire de queue appartient au span de la fonction précédente.
- Sobriété : `level_for` fait un `rposition` linéaire sur la pile d'indents (`format.rs:124-132`), profondeur ≤ ~129 en source valide : 10⁶ lignes `#c` en colonne 0 dans un bloc profond coûtent ~1,3×10⁸ comparaisons. Linéaire à constante élevée, pas quadratique ; à mesurer avant d'optimiser.

## Hypothèses à reproduire, non comptées comme défauts

- **Pile, pire cas combiné non testé sur 2 Mio** : les tests de régression prouvent séparément chaîne max et blocs profonds, pas la combinaison (~120 blocs `if` + chaîne binaire gauche de ~2 040 nœuds + segments parenthésés ; `derive(Clone, Debug, PartialEq)` de l'AST récursent aussi sur cette profondeur ~2 300). Générateur : 120 `if true:` imbriqués, au fond `return 1` + `+1`×2040 ; mesurer `format_source`, `drop`, `clone`, `{:?}` en debug sur thread 2 Mio. Même famille : consommateurs récursifs de contrats (`interp.rs:825-891`, `codegen.rs:1418-1513`, `harness.rs:543-732`) sur chaîne de 2 048 nœuds.
- **Injection d'arguments linker** : pas trouvée dans le chemin nominal (pas de shell, flags fixes, noms de sources jamais passés au linker, candidat préfixé `.`, cible comparée puis validée). Restent l'environnement hérité : `cc`/`clang`/`ld.lld`/`qemu-aarch64` en noms nus résolus par `PATH` (`link.rs:18-21`, `91-101`), `LD_PRELOAD`/`COMPILER_PATH`/`CPATH`/`TMPDIR` transmis aux outils ; `TMPDIR` relatif commençant par `-` ou `@` rendrait les chemins d'objets interprétables comme options/response-file (pas de `--` avant les entrées, `link.rs:403`, `422-423`, `482-483`). Modèle standard d'un compilateur ; défaut seulement si l'environnement d'agent est non fiable, ce que docs/09 (« environnement minimal », « chemins validés ») suggère sans l'imposer. Angles voisins : `SPYK_QEMU_AARCH64` exécuté avec `--version` sans timeout (`lib.rs:118-124`) ; `SPYK_RT_REQUIRE_ISOLATION` : toute valeur autre que `1/true/yes` devient silencieusement `false`, y compris une faute de frappe (`lib.rs:75-78`) — downgrade silencieux d'une exigence d'isolation.
- **`Binary Eq` sur `&T` en MIR forgée** : rejeté en source, accepté par le vérificateur ; CT compare l'identité `(frame, génération, local)` (`interp.rs:1041-1047`), RT compare les pointeurs (`codegen.rs:1080-1123`). Pour des cibles de taille 0 distinctes, Cranelift pourrait faire coïncider les adresses de slots → RT `true`, CT `false`. Allocation de slots non vérifiée.
- **Protocole RT laxiste sur le résultat** : `parse_result_line` accepte des octets arbitraires avant l'en-tête `spyk: result` (`lib.rs:269-290`, commentaire décrivant encore l'ancien format) et `stderr` non-trap est ignoré en sortie 0. Le programme généré ne peut pas produire cette sortie (pas d'E/S, effets exclus) ; la valeur observée reste correcte. Le protocole de trap, lui, est strict (voir ci-dessous).
- **`[unit; N]` très grand** : layout de taille 0, passe le plafond d'agrégat ; CT comptabilise la mémoire statique proportionnelle au nombre d'éléments, mais `spyk-rt` reconstruit un agrégat de `N` champs pour un payload de 0 octet (`lib.rs:337-349`). Atteignabilité CLI incertaine : l'attente constante exigerait littéralement `N` éléments dans le cas de test, descriptor probablement sauté avant RT. Défense en profondeur au plus.
- **Récursion native profonde** : CT borne `max_call_depth = 128`, RT peut segfaulter par pile selon profondeur et taille de frame ; le RT classe le signal en crash/échec, pas en pass. Différence d'environnement attendue, pas une divergence sémantique sans exigence documentée d'équivalence de profondeur.

## Ce qui est solidement correct

- **Arithmétique et casts CT/RT en parité complète relue** (`interp.rs:983-1115`, `codegen.rs:1666-1952`) : débordements signés/non signés par type destination, multiplication `u64` sans repli `i128`, division/reste tronqués vers zéro avec signe du dividende, `MIN / -1` et `MIN % -1` en trap `overflow`, diviseur nul en `div_zero` prioritaire, négation non signée en trap des deux côtés, matrice de casts complète y compris le bit haut `u64` comparé en non signé, comparaisons d'ordre signées selon le type opérande. Debug comme release, jamais d'UB sur ces chemins.
- **Traps non confusables avec une sortie normale** : trap natif = exit 70 **et** marqueur stderr exact `spyk: trap <code> <nom>` ; `scan_trap_markers` exige exactement un marqueur valide, code/nom cohérents, doublons ou marqueurs malformés ⇒ ambigu, jamais trap (`lib.rs:205-260`) ; exit 70 sans marqueur ⇒ sortie ordinaire échouée ; signal ⇒ crash, timeout ⇒ échec, harness error ⇒ inconnu, jamais pass. Codes 1–6 cohérents entre CT, codegen et RT ; origine/span/fichier côté CT, raison seule côté RT, le différentiel compare la raison. Sorties stdout/stderr plafonnées, lecture bornée, timeout, groupe de processus tué, `RLIMIT_CORE=0`, backstop CPU ; payload RT reconstruit selon le layout, booléen hors 0/1 rejeté, longueur exacte exigée.
- **Agrégats** : padding canonique partout (zéro-remplissage à la construction `codegen.rs:1128-1160`, harnais `codegen.rs:308-447`, copie du paramètre agrégat à l'entrée `codegen.rs:763-766`, `ensures` évaluées avant la copie `sret` `codegen.rs:805-843`), donc `memcmp` RT ≡ égalité structurelle CT ; auto-affectation agrégat sans `memcpy` chevauchant ; bornes d'index négatif/énorme en comparaison non signée (`codegen.rs:1316-1339`) ≡ trap CT (`interp.rs:1124-1128`), y compris éléments de taille 0 — hors le chemin contrat `unit` de Z3-01.
- **Références M2** : `Borrow` = adresse de slot stable, seuls les locaux empruntés/agrégats sont adressables (`codegen.rs:688-716`, `1162-1258`) ; CT à frames indexées avec génération, référence obsolète ou partagée-en-écriture en `Invalid` défensif (`interp.rs:440-516`) ; récursion sur référence ancêtre cohérente des deux côtés ; `EndBorrow` sans effet machine des deux côtés.
- **Verdicts** : aucun mensonge trouvé dans `check`/`build`/`build --verify`/`test`/`fmt --check`. `Complete` exige tous les cas exécutés et passés, diagnostics → `Failed`, `Unknown`/`Skipped` → `Incomplete` (`harness.rs:41-76`) ; cas non constants, cible inconnue, arité invalide, trap inconnu : descriptor sauté, verdict incomplet, pas faux succès ; effets externes atteignables : CT interdit et RT sauté, donc incomplet ; `proof = NotAttempted` toujours (`crates/spyk-eval/src/report.rs:33-36`). Erreurs `--ai` avant payload : enveloppe JSON `state:"failed"` et exit 2 (`main.rs:39-76`) ; options inconnues rejetées, `--verify` hors build rejeté, sources dupliquées rejetées après canonicalisation (`main.rs:91-111`).
- **Liaison** : aucun shell ni interpolation de noms dans des commandes ; `Command::new` + arguments séparés ; sortie passée comme valeur après `-o`, un nom commençant par `-` n'est pas interprété comme option dans les appels actuels ; objet/runtime dans un répertoire temporaire à noms internes fixes ; runner QEMU avec whitespace rejeté, pas d'exécution morcelée (`lib.rs:94-143`). Sortie symlink remplacée sans suivre la cible ; `fmt` suit le symlink source intentionnellement et préserve les permissions ; JSON échappé correctement, contrôles inclus (`main.rs:2495-2509`) ; environnement RT (`native`/`qemu-aarch64`) déclaré honnêtement.
- **Syntaxe** : aucun panic atteignable depuis la source trouvé (seuls `expect` sur invariants réels, indexations gardées, arithmétique bornée par la longueur source, pas de divergence debug/release identifiée) ; terminaison et récupération linéaires, gardes anti-boucle dans fichier/fonction/test/bloc, échec de profondeur/chaîne = 1 diagnostic puis récupération bornée ; limites non contournables par combinaison (budget `enter` partagé, chaîne cumulative par instruction, postfixes et comparaisons comptés, listes plates itératives) ; formatter sémantiquement fidèle sur les précédences (enfant droit de même précédence toujours reparenthésé, pas de réassociation `a+(b+c)` qui changerait les traps d'overflow ; comparaisons non associatives parenthésées des deux côtés ; parenthèses contenant un commentaire conservées) — hors l'idempotence des commentaires de Z3-08 ; lexer Unicode/UTF-8 avec spans en octets sur frontières de `char`, suffixes entiers au plus long d'abord, longueur de tableau vérifiée représentable via `u128`, diagnostics triés par span à codes stables, AST partiel jamais présenté comme valide.
