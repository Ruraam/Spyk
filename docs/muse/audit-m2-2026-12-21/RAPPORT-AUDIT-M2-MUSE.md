# SPYK M2 — Audit indépendant Muse (ré-audit après consolidation)

- **Archive auditée** : `SPYK-M2-AUDIT-MUSE.tar.gz` envoyée par Rom le
  2026-12-21, SHA-256
  `f35a1c21998833ecc68e819ef56edb2862ec2073085debbc21aae6b5d5de0f1b`.
  Ce n'est pas l'archive 3B annoncée : c'est le snapshot M2 / phase 5B
  préparé pour audit.
- **Révision** : commit `c76b82315ca8dc66f6d209f0d092f6067021703a`,
  branche `fix/m2-independent-audit` (« C8 : MIR-027 ratifié et
  persistance SSE au format 3 »), d'après `REVISION.txt`.
- **Intégrité** : manifeste SHA-256 vérifié, 2 703 fichiers OK, aucun
  chemin absolu ni traversée dans l'archive, aucun lien.
- **Environnement** : VM Linux x86-64, rustc/cargo 1.99.1 (toolchain
  épinglée, installée pour l'audit), clang/lld 23.1.8, **pas de
  qemu-aarch64** dans cette VM. Aucun matériel ARM64.
- **Méthode** : relecture complète des trois zones (sema/MIR,
  SSE/query/persistance, CLI/CT/codegen/RT/syntaxe), soit ~22 800 lignes
  de sources et ~11 500 lignes de tests hors vendor ; rejeu des suites ;
  reproductions dynamiques des constats majeurs par la CLI ou par une
  sonde API `spyk-query` écrite pour l'audit (copie extraite uniquement,
  sources de l'archive non modifiées). Constats détaillés par zone :
  `findings-1-sema-mir.md`, `findings-2-sse.md`, `findings-3-cli-rt.md`.

## Verdict

**M2 n'est pas clôturable en l'état.** Les correctifs ANO-01…19 de
l'audit Codex sont réellement présents dans le code — vérifiés un par un,
pas seulement déclarés dans `docs/29` — et la base annoncée tient
(suites, clippy, fmt). Mais le ré-audit trouve **10 défauts majeurs
nouveaux ou résiduels**, dont plusieurs dans exactement les classes que
la consolidation devait fermer : un `verified: true` mensonger, un ordre
d'évaluation violé invisible au différentiel CT/RT, un échappement de
référence accepté par la sema. Aucune insécurité mémoire de bout en bout
depuis un programme source n'est démontrée : le vérificateur MIR rattrape
le cas d'échappement, et aucun binaire publié n'accède hors frame vivante
dans les cas testés. C'est la **traçabilité des garanties** qui est
démentie, pas encore la sûreté mémoire.

Comptage synthétisé : **0 Critique, 10 Majeur, 20 Moyen, 15 Mineur**
(détail et preuves par zone dans les trois fichiers findings ; deux
constats de zone classés Majeur sont reclassés Moyen ici : crash sur
cache hostile, robustesse plutôt que garantie centrale).

## Base annoncée : vérifiée, avec une réserve d'environnement

| Annonce | Observation |
|---|---|
| 472 tests debug, 0 échec | **466 passés, 6 échecs, tous AArch64/QEMU** (`qemu-aarch64` absent de cette VM ; les tests paniquent avec un message explicite au lieu de se déclarer NA). 466 + 6 = 472 : le compteur est exact, aucun échec hors QEMU. Réserve : le README présente QEMU comme « optionnel » alors que `cargo test` est rouge sans lui. |
| 472 tests release, 0 échec | **466 passés, 6 échecs QEMU**, identique au debug. |
| Clippy strict, `cargo fmt --check` | **Confirmés** (exit 0). |
| Kit Codex inchangé : mir 40/40, mir2 23/23, cli 107/107, sse 25/27 | **Conforme hors environnement** : 0 écart mir/mir2, sse 2 écarts = les deux exceptions documentées `docs/29` §7.2, cli 11 écarts tous `arm-*` faute de `qemu-aarch64`. |
| Kit interne 11 PASS | Non rejoué tel quel (exige `--arm64`/QEMU) ; ses étapes x86-64 sont couvertes par les suites ci-dessus. |

## Défauts majeurs confirmés par exécution

### M1 — `r = r` efface les origines : échappement accepté, `verified: true`

`check.rs:1318-1320` : l'auto-affectation supprime `origins[r]` puis
réactive le local. Le programme suivant passe `spyk check` (exit 0) et
`lookup --ai` affiche `"verified":true` ; le même programme sans `r = r`
est rejeté SEM-035. Le build est ensuite refusé par le vérificateur MIR
(MIR-026), donc pas de binaire fautif — mais tout consommateur du verdict
sema/SSE (une IA via `lookup`/`context`, exactement le cas d'usage SPYK)
reçoit une garantie fausse. Analogue sema de l'ANO-08, corrigé côté
vérificateur seulement.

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

### M2 — Ordre d'évaluation : base d'index agrégat non matérialisée (résidu ANO-11)

`lower.rs:295-314` : la base d'index passe par `lower_expr`, pas
`lower_value` ; l'instruction `Project` lit la base **après**
l'évaluation de l'indice. `a[change(&var a)]` donne **9 au lieu de 1**,
CT = RT = 9, binaire natif = 9 : invisible au différentiel, exactement
la classe ANO-11. Aucun cas d'indexation dans `t5b_order.rs`.

### M3 — Graine de boucle exponentielle (déni de service sema)

`check.rs:2272-2288,2348-2354` : `loop_seed` rappelle récursivement la
graine des boucles imbriquées à chaque tour, sans mémoïsation. Avec une
réinitialisation avant chaque boucle interne, le coût double par niveau.
Mesuré sur `spyk check` : debug profondeur 16 → 0,68 s, 20 → 11,05 s,
22 → plus de 30 s (timeout) ; release 20 → 1,16 s, 22 → 4,09 s,
24 → 15,91 s (×4 par +2 niveaux). Le coût est payé avant le rejet du
programme, sur une source simplement parseable (profondeur licite : 128).

### M4/M5/M6 — SSE incrémental : `verified` périmé servi (ANO-13/14/16 partiels)

Trois faces du même thème, confirmées par sonde API `spyk-query`
(incrémental ≡ reconstruction complète est la propriété revendiquée) :

- **Faits chargés validés d'office** (`query.rs:312-325,491-528,735-785`) :
  le marqueur `validated = 0` égale la révision initiale d'une base
  fraîche, donc `load_facts` puis `update` resservent l'ancien fait sans
  validation. Corps passé en erreur (`return y`) : `verified=true`
  servi, reconstruction fraîche : `Failed [SEM-003]`.
- **Resolution sémantique périmée** (`queries.rs:697-785`,
  `index.rs:553-625`) : un long commentaire ajouté avant
  `fn nested(x: &&i32)` fait tomber le diagnostic SEM-038 hors du span
  courant ; `build` sur la même base donne `Verified`, base fraîche
  `Failed [SEM-038]`.
- **Réutilisation sur la seule empreinte FunctionCheck**
  (`index.rs:304-364`) : doublon identique ajouté (SEM-013) ou erreur de
  syntaxe après la fonction : `update` conserve `Present/Verified`,
  reconstruction : `Failed` / `Invalid/Incomplete`. Même famille :
  identité de cible d'appel hashée par `FunctionId` numérique
  (renommage `b.g`→`b.x` laisse une arête périmée), ordre/doublons
  d'effets, config absente de l'empreinte.

Précision importante : **la CLI ne reproduit pas ces trois cas** —
`lookup` après édition reconstruit et donne `verified:false` correct,
cache chaud comme froid (vérifié). L'exposition est l'API incrémentale
`SemanticIndex::update` / `QueryDb` réutilisée, c'est-à-dire le futur
consommateur type LSP/OpenCode. La garantie SSE est fausse à ce niveau,
vraie par le chemin CLI actuel.

### M7 — Contrat sur champ `unit` : CT passe, RT trappe

`codegen.rs:1483-1491` : l'indexation de contrat charge un octet sans la
garde `unit` présente dans le `Project` de corps (`:1300-1303`).
`require p[0] == u` sur `(unit, i32)` : CT = 1 passé, binaire natif =
trap `require` exit 70. Variante `(i32, unit)` : lecture d'un octet après
la fin du slot. Divergence CT/RT sur programme licite.

### M8 — `lookup`/`context` écrivent à travers un symlink de cache

`main.rs:1203-1232,2444-2470` : `write_atomic` canonicalise la cible.
Reproduit : repo contenant `.spyk/cache/query.facts ->
../../../important.txt`, un simple `spyk lookup` (commande de lecture,
exit 0) remplace `important.txt` par les faits binaires du cache. Le
modèle de confiance de `docs/29` §4 (« qui écrit le cache peut modifier
les sources ») ne couvre pas le repo non fiable lu par un agent — le cas
d'usage même de `lookup`/`context`. `docs/09` exigeait le confinement
symlink ; la canonicalisation est là, le confinement non.

## Défauts majeurs prouvés par lecture (non exécutés)

### M9 — Signature MIR forgée retournant une référence acceptée

`verify.rs:25-44` ne contrôle jamais les types des signatures. Une
signature forgée `f() -> &i32` sans corps, appelée dans `main`, passe le
vérificateur : une référence d'origine inconnue atteint le codegen,
analogue ANO-05 par la signature. Même famille : constante terminateur
retournant un agrégat contenant `&`, `ret = Error`, tuple d'arité 1.

### M10 — Candidat/harnais à nom prévisible par PID, sans `O_EXCL`

`main.rs:708-714,1098-1112` : `.{nom}.candidate-{pid}` passé en `-o` au
linker sans contrôle d'existence ni de symlink ; en répertoire partagé,
un symlink pré-posé fait tronquer sa cible par `cc`, puis est publié
comme sortie `passed`. `TempArtifacts` supprime aussi un fichier tiers
jamais créé par SPYK (cible cross rejetée). Mécanisme établi par lecture ;
l'exploitation exige de pré-poser le nom, donc répertoire partagé.

## Moyens (sélection ; détail complet dans les findings)

- **Cache hostile = crash** : cycle de dépendances dans `query.facts`
  (validation récursive sans visités, `query.rs:530-556`) et
  `decode_ty` récursif non borné (~100k `Ref` imbriqués,
  `index_persist.rs:495-534`) : débordement de pile au lieu d'un rejet
  propre. Un cache corrompu doit être reconstruit, pas tuer le CLI.
- **Auto-cohérence d'index limitée** à l'axe diagnostics/statut
  (`index_persist.rs:351-381`) : `Verified` + `Invalid`, `signature:
  None`, `returns_reference: true`, spans inversés acceptés — alors que
  `docs/29` §4 revendique l'auto-cohérence des entrées. Et des entrées
  produites par `build_entry` (`Incomplete` + diagnostic) sont rejetées
  au décodage : roundtrip impossible, « decoded == rebuild » faux hors
  des cas testés.
- **Chemins absolus et `FunctionId` persistés** dans le cache, contre
  `docs/16` §2/§8.
- **Delta `--since` non idempotent** (confirmé par exécution) : le
  premier appel détruit la base, le même appel répété donne
  `reset_required` exit 0. Retry IA impossible ; localisation des
  symboles supprimés fausse ; préfixe d'un caractère accepté.
- **Aucune garde sortie = source** (confirmé) : `spyk build main.spyk
  -o main.spyk` remplace la source par l'ELF, exit 0.
- **Formatter non idempotent** (confirmé) : commentaire en ligne propre
  dans des parenthèses descend d'un niveau à chaque `fmt` ;
  `fmt --check` échoue sur une sortie de `fmt`.
- **Faux rejets sema** : move dans une branche qui retourne (confirmé
  SEM-039 indu), temporaire nu en court-circuit `and`/`or` (confirmé
  SEM-032 indu, le lowering émet déjà le bon `EndBorrow`).
- **Vérificateur MIR, résidus ANO-06/07** : paramètre `mutable` falsifié
  écrivable directement, constantes entières hors plage acceptées,
  égalité de références acceptée, plafond d'itérations des prêts mal
  dimensionné (MIR licite rejetée MIR-019), destination de `Project` non
  contrôlée si indice constant hors bornes.
- **Lectures non bornées** : source et cache lus intégralement avant
  toute limite (`spyk check /dev/zero`, cache symlink vers `/dev/zero`),
  amplification diagnostics ~88 octets par octet hostile.
- **Diagnostics module/import jamais projetés** dans l'index :
  `verified` sur résolution de module contestée (SEM-008/009/014
  invisibles).
- **CT : clones d'agrégats non bornés par `max_steps`** ; un pas peut
  coûter O(n) là où RT lit un octet.

## Mineurs

15 constats, dont : panics CLI sur argv non-UTF8 et EPIPE (exit 101,
artefact publié puis verdict perdu), durabilité/permissions de
publication non garanties, exit 0 sur `reset_required`/contexte partiel,
options répétées silencieuses, races d'écriture hors verrou, plafond RT
64 Kio rendant le différentiel impossible près de la taille maximale
d'agrégat, `MAX_CHAIN` plus strict que documenté, message de diagnostic
périmé dans le lowering (« M2 non encore implémenté »), tombstones
évincés par ordre lexicographique, asymétries encode/decode
(identifiant > 1 Mio → cache illisible), coûts quadratiques de
remappage de spans.

## Ce qui est solidement correct

- Les correctifs ANO-01…12 et R-01 sont présents et complets dans leur
  périmètre (preuves fichier:ligne dans `findings-1`) ; ANO-15 et ANO-17
  corrigés ; ANO-18 corrigé pour les paramètres ; persistance v3 et
  rejet `Verified`+diagnostic réels.
- Arithmétique/casts/traps CT/RT en parité complète relue, protocole de
  trap strict et non confusable, agrégats à padding canonique,
  références M2 à slots stables.
- Verdicts `check`/`build`/`build --verify`/`test` : aucun mensonge
  trouvé ; `Complete` exige tous les cas exécutés et passés,
  `proof = not_attempted` partout.
- Aucun `unwrap()` dans les sources, aucun `panic!` ; `unsafe` limité au
  `flock` CLI et au runtime harnais. Dépendances directes minimales et
  épinglées exactement (Cranelift 0.138.0, blake3 1.8.9), vendorisées.
- Déterminisme BTree de bout en bout dans le SSE ; modèle de confiance
  du cache explicité, checksum jamais présenté comme preuve.

## Recommandation

Ne pas clôturer M2, ne pas ouvrir M3. Un lot correctif ciblé, dans
l'ordre des frontières de confiance :

1. **Verdict** : M1 (origines sema), M4/M5/M6 (réutilisation SSE :
   marqueurs « jamais validé », empreinte couvrant diagnostics de
   signature/validité de fichier/identité des cibles, ou revalidation
   complète avant réutilisation) avec tests incrémental ≡ reconstruction
   sur les cas de cette sonde.
2. **Sémantique** : M2 (matérialiser la base d'index), M7 (garde `unit`
   en contrat), M9 (signatures MIR), faux rejets de branche divergente
   et court-circuit.
3. **Robustesse** : M3 (mémoïsation de la graine + borne de travail),
   décodages bornés en profondeur et en cycles, lectures bornées.
4. **CLI/confiance** : M8 (confinement symlink du cache), M10
   (`O_EXCL`/noms imprévisibles), garde sortie = source, delta
   idempotent.

Puis ré-audit ciblé sur ces zones, et seulement ensuite validation
physique ARM64 sur S24+ de la révision stabilisée — valider
physiquement une révision dont le verdict SSE incrémental est faux
n'apprendrait rien sur la garantie centrale.

## Validation

Exécuté dans cette VM (x86-64, rustc 1.99.1, clang/lld 23.1.8, sans
qemu-aarch64) :

- `cargo test --offline --workspace --no-fail-fast` : **466 passés,
  6 échecs** (les 6 tests AArch64/QEMU, message explicite), 0 ignoré.
  Total 472, compteur annoncé exact.
- `cargo test --offline --workspace --release --no-fail-fast` :
  **466 passés, 6 échecs QEMU**, identique.
- `cargo clippy --offline --workspace --all-targets -- -D warnings` :
  exit 0. `cargo fmt --all -- --check` : exit 0.
- Kit indépendant Codex inchangé (`--skip-baseline`, debug) : mir et
  mir2 0 écart ; sse 2 écarts, exactement les exceptions documentées
  `M2-82` et `corruption_troncatures_version` (`docs/29` §7.2) ; cli
  96 OK, 11 écarts tous `arm-*` (`qemu-aarch64 introuvable`,
  `state=incomplete`, rien de publié — le verdict reste honnête sans
  QEMU).
- Reproductions dynamiques de cet audit : M1, M2, M3, M7, M8 par la CLI
  et le binaire natif ; M4/M5/M6 par sonde API `spyk-query`
  (`sonde-sse-incremental.rs`, ajoutée à la copie extraite le temps de
  la mesure puis retirée) ; delta `--since` non idempotent, garde
  sortie = source absente, formatter non idempotent, faux rejets
  branche divergente et court-circuit, tous confirmés par exécution.
  M9 et M10 sont prouvés par lecture, non exécutés.
- Non conclu : AArch64/QEMU et matériel ARM64 réel (aucun des deux dans
  cette VM), kit interne `--arm64`, mesures de performance comparables
  à l'i7-860 (VM partagée, chiffres de M3 donnés en ordre de grandeur
  et en ratio, pas en absolu transposable).
