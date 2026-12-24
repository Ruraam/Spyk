# Audit indépendant SPYK M2 — zone 2 : SSE / query / persistance

Snapshot : `SPYK-M2-AUDIT-MUSE/repo`, commit `c76b823`, branche
`fix/m2-independent-audit`. Audit **statique en lecture seule** (aucun
`cargo` lancé, conformément à la consigne) : les scénarios ci-dessous sont
des protocoles de reproduction déduits du code, avec résultat attendu vs
résultat déduit ; ils restent à confirmer par exécution. Modèle de
référence : `verified` = analyse de fonction exécutée, complète, sans
diagnostic (corps + signature projetée) sur le snapshot courant, ni preuve
MIR ni preuve de sécurité ; le cache est une optimisation locale, pas une
autorité ; un cache forgé *cohérent* par un acteur local est hors modèle et
n'est pas compté comme défaut ci-dessous.

## Verdict ANO-13…19

| ID | Verdict | Réserve principale |
|---|---|---|
| ANO-13 | **Partiel** | Correct en `build` sur base fraîche ; faux en incrémental (F2, F3) et diagnostics module/import jamais projetés (F11). |
| ANO-14 | **Partiel** | Statut explicite correct en `build` ; `update`/faits chargés peuvent resservir un ancien `Verified` (F1, F3). |
| ANO-15 | **Corrigé, réserve mineure** | Effets dans l'empreinte, mais triés/dédupliqués alors que la projection conserve ordre et doublons (F3c). |
| ANO-16 | **Partiel** | Remappage et appariement par identité présents ; spans de diagnostics de signature périmés via Resolution sémantique (F2), remappage non idempotent (F10), cibles inconnues non rafraîchies. |
| ANO-17 | **Corrigé dans son périmètre** | Distinction place/valeur réelle (`index.rs:1092-1138`). Réserve : moves des contrats non comptés (corps seul, `index.rs:1044-1046`). |
| ANO-18 | **Corrigé pour les paramètres** | Borne à 1 octet/type correcte ; asymétries restantes F9, F13. |
| ANO-19 | **Partiel** | v3 + rejet `Verified`+diagnostic réels ; cohérence limitée à ce seul axe (F6), et `query.facts` a ses propres failles (F1, F4). |

## Constats

### F1 — Majeur — Faits chargés validés d'office (marqueur 0 = révision 0)

`query.rs:312-325` (révision initiale 0), `query.rs:735-753`
(`insert_fact` pose `validated_semantic: 0, validated_exact: 0`),
`query.rs:491-528` (`exact_is_valid`/`semantic_is_valid` court-circuitent
si marqueur == révision, sans passer par `entry_is_valid` : ni config, ni
input, ni dépendances), `query.rs:766-785` (`load_facts` ne bumpe pas la
révision).

Mécanisme : sur une `QueryDb` fraîche — le chemin normal de chargement —
tout fait chargé est réputé validé. `request_semantic`/`read_exact`
renvoient l'empreinte stockée sans aucune validation contre le snapshot
courant. Le test `facts_round_trip_and_reuse_without_values`
(`tests/persistence.rs:34-55`) passe donc trivialement, sans prouver la
validation.

Scénario : construire index + `save_facts` sur
`fn f() -> i32: return 1` ; nouvelle `QueryDb` sur le snapshot modifié
`return y` (erreur), `load_facts`, puis `index.update(&mut db)` avec
l'ancien index. `Resolution` est réévaluée (valeur absente) mais son
empreinte sémantique et son exact (calculé depuis des dépendances
elles-mêmes servies périmées) sont inchangés, révision toujours 0 ;
`request_semantic(FunctionCheck(f))` renvoie l'ancien fait, égal à
`old.provenance.semantic` (`index.rs:304-306`) : entrée réutilisée,
`verified: true` servi sur un corps en erreur, sans jamais évaluer
`FunctionCheck`. Même faille pour une entrée forgée dont le champ
`config` contredit l'en-tête (`persist.rs:166,186-193` ne le vérifie pas ;
`load_facts` ne contrôle que l'en-tête).

Correctif attendu : marqueurs initialisés « jamais validé »
(p. ex. `u64::MAX`) et/ou bump de révision dans `load_facts` ; test de
chargement sur snapshot *modifié*.

### F2 — Majeur — Valeur Resolution sémantique périmée consommée pour les diagnostics

`queries.rs:697-700,738-785` (`resolution_semantics` : modules, imports,
signatures, **codes** de diagnostics triés/dédupliqués — ni spans, ni
attribution, ni fichier, ni multiplicité), `queries.rs:104-121`
(dépendances : `ProjectFiles` sémantique, `SourceHash` **exact**,
`ModuleSemantics` sémantique), `query.rs:530-556` (validation sémantique
ignore les deps exactes), `query.rs:431-443` (`request_semantic_value`
renvoie la valeur cachée, spans possiblement périmés — documenté),
`index.rs:236-246,553-625` (consommateur : `resolution.diagnostics` et
leurs spans sont projetés par confinement dans le span courant,
`index.rs:614-624`).

Scénario A (cosmétique) : `fn nested(x: &&i32) -> i32: return 0`
(SEM-038 en Resolution, corps propre) indexé `Failed` ; ajouter un long
commentaire **avant** la fonction, `set_snapshot`, `SemanticIndex::build`
sur la même base. `ModuleSemantics` inchangée, dep exacte ignorée en
validation sémantique : Resolution servie périmée, span SEM-038 ancien
hors du nouveau span de fonction → diagnostic filtré, diagnostics du
corps vides → `Verified` (`index.rs:655-660`). Un rebuild sur base
fraîche donne `Failed` : divergence incrémental/complet, ANO-13/16
rouverts sur ce chemin.

Scénario B (doublon) : ajouter une copie identique de `f` dans le même
fichier. `FileFacts.functions` est une map par nom (`queries.rs:66-73`,
dernier gagne), `module_semantics_hash` ne voit qu'un `f`
(`queries.rs:343-369`) : Resolution sémantique « valide », valeur périmée
sans SEM-013 ni second symbole ; l'index reste `Verified`. Base fraîche :
`Failed` (le span du doublon tombe dans la déclaration retenue par la
map). Même racine pour `Signature` (deps : Resolution sémantique seule,
`queries.rs:187-208`) : ordre/doublons d'effets, fichier et span du
symbole peuvent être servis périmés.

### F3 — Majeur — Réutilisation d'entrée indexée sur la seule empreinte FunctionCheck

`index.rs:304-364` : si `old.provenance.semantic == semantic`
(FunctionCheck), l'entrée entière est réutilisée (seuls location, spans
de contrats/appels/diagnostics sont rafraîchis). Or la projection dépend
d'entrées absentes de `function_check_semantics`
(`queries.rs:787-819` : codes dédupliqués, effets triés/dédupliqués, HIR
sans spans) :

a) **Diagnostics de signature / validité du fichier** : ajouter un
doublon identique de `f` (SEM-013), ou une erreur de syntaxe **après**
`f` dans le même fichier (module encore parsé, `f` intacte) : empreinte
FunctionCheck inchangée → entrée `Present/Verified` réutilisée, alors
qu'un rebuild donne `Failed` (doublon) ou `Invalid/Incomplete`
(`file_valid == false`, `index.rs:573,633-640`). `verified` mensonger en
`update`, correct en `build` frais — exactement la classe ANO-13/14.

b) **Identité des cibles d'appel** : `hash_hir_expr` encode l'appel par
`FunctionId` numérique seul (`queries.rs:933-940`), contrairement à
`hash_expr` qui encode module+nom (`queries.rs:1185-1194`). Renommer
`b.g` en `b.x` et mettre à jour le site d'appel `b.g()` → `b.x()` (même
déclaration, même id, même signature) : HIR, diagnostics, effets
inchangés, empreinte identique → arête réutilisée vers `b.g` (disparu,
reclassé `Removed` en fin d'update) au lieu de `b.x` ; empreinte de
contrat contenant l'appel également périmée. `callers/impact` faux.

c) **Effets ordre/doublons** : `effects io, fs` → `fs, io`, ou ajout d'un
doublon `io, io` : empreinte inchangée (tri+dedup), projection réutilisée
avec l'ancienne liste ; rebuild différent. Divergence `cross_check`,
réserve ANO-15. Même famille : multiplicité des diagnostics (codes
dédupliqués) et spans `related` non couverts hors remappage.

d) **Config** : `SemanticIndex` ne porte pas la config ; après
`set_snapshot` avec config différente (invalidation totale côté
`QueryDb`, `query.rs:346-353`), `update` compare une empreinte
FunctionCheck qui n'inclut pas la config et réutilise l'entrée de
l'ancienne config.

### F4 — Majeur — Cycle de dépendances dans `query.facts` : récursion non bornée

`persist.rs:151-198` décode sans contrôler doublons de clés,
auto-dépendance ni cycles ; `query.rs:530-556` valide récursivement
(`entry_is_valid` → `request_semantic/exact` → `entry_is_valid`…) sans
ensemble de visités ; `in_progress` ne garde que `evaluate`
(`query.rs:570-594`).

Scénario : `query.facts` artisanal (checksum recalculé) avec deux entrées
`FunctionCheck(f)` ↔ `FunctionCheck(g)` en dépendance mutuelle (ou une
auto-dépendance, ou une chaîne de 100k deps), chargé dans une base à
révision > 0 — ou base fraîche après un premier `insert` ayant bumpé la
révision (p. ex. Resolution dont l'empreinte stockée diffère) — puis
`request_semantic`/`request_value` sur `f` : débordement de pile, abort
du processus. Un cache hostile/corrompu doit être rejeté et reconstruit,
pas tuer le CLI (le modèle local n'excuse pas le crash).

### F5 — Majeur — `decode_ty` récursif sans borne de profondeur

`index_persist.rs:495-534` : `Array`/`Tuple`/`Ref` récursent par octet
(1–2 octets par niveau). Un `index.facts` artisanal avec ~100k `Ref`
imbriqués (checksum valide, ~200 Kio, très sous le plafond 256 Mio du
CLI) fait déborder la pile au décodage, avant tout contrôle
snapshot/config. Même récursion ensuite dans `encode_ty`, `Ty::name()`
(Display) et le `Drop` du type décodé. Les types issus des sources sont
bornés par le frontend (`MAX_NESTING = 128`) ; le cache ne l'est pas.
Correctif : profondeur max explicite au décodage (alignée frontend).

### F6 — Moyen — Auto-cohérence d'index limitée au seul axe diagnostics/statut

`index_persist.rs:351-381` ne rejette que diagnostics + statut ≠ `Failed`
(le second test, `Verified` + diagnostics, est redondant). Acceptés et
servis en warm hit snapshot+config (chemin CLI) : `Verified` avec
`SymbolStatus::Invalid/Unknown`, `reason` présent, `signature: None`,
`returns_reference: true` (invariant M2 « toujours faux »,
`index.rs:115`), `moves` hors bornes/dupliqués/non triés,
`memory.params` de longueur différente de la signature ou incohérents
avec la mutabilité des `Ty::Ref`, `effects ≠ signature.effects`, spans
inversés (`start > end`, `decode_span` ne contrôle pas,
`index_persist.rs:536-540`) ou hors source, `location.file` arbitraire,
clés dupliquées (dernier gagne, `index_persist.rs:363-381`), ordre non
canonique, `Failed` sans diagnostic. Ce n'est pas le cache forgé
cohérent du modèle : ce sont des contradictions **internes** détectables
sans les sources, alors que doc 29 §4 revendique l'« auto-cohérence des
entrées ». À trancher : étendre la validation ou restreindre la
revendication.

### F7 — Moyen — Entrées produites par `build_entry` rejetées au décodage

`index.rs:614-640` : si le fichier est invalide, le statut mémoire est
`Incomplete`, mais `diagnostics` contient déjà les diagnostics projetés
par confinement (dont les erreurs de parse dans le corps). Exemple :
`f` valide + `g` avec erreur de syntaxe dans le corps, même fichier →
entrée `g` : `Incomplete` + diagnostic(s). `encode_index` réussit,
`decode_index` rejette (`InconsistentEntry`, `index_persist.rs:355-357`)
: roundtrip impossible pour cette classe, cache reconstruit à chaque
invocation, et l'affirmation « decoded == rebuild » (doc 29 §7.2) est
fausse hors des 4 cas testés. Même zone : entrées `Invalid`/`Unknown`
portant une `signature` mais `effects`/`memory.params` vides
(`index.rs:633-682`) — projection intérieurement incohérente.

### F8 — Moyen — Chemins absolus et `FunctionId` interne persistés

Contrairement à doc 16 §2/§8 (« ne jamais écrire les IDs internes dans
un cache durable », « aucun chemin absolu dans le cache ») :
`persist.rs:201-239` encode les clés `SourceHash/FileSource/…` avec le
chemin verbatim (absolu si l'utilisateur passe un chemin absolu — fuite
dans `.spyk/cache/query.facts`, et snapshot dépendant de la forme du
chemin : `a.spyk` ≠ `./a.spyk` ≠ absolu, `snapshot.rs:78-93`) ;
`index_persist.rs:148-151,393` persiste `CallTarget::Unknown(FunctionId)`,
id positionnel sans signification après rechargement, pouvant
collisionner avec un id réel du nouveau snapshot.

### F9 — Moyen — Amplification d'allocation au décodage

Les bornes comptent des octets restants, pas la taille des éléments
pré-alloués : `Vec::with_capacity(param_count)` avec
`param_count ≤ remaining` (`index_persist.rs:216-223`) pré-alloue
`param_count × size_of::<Ty>()` (~32 o) — un fichier de quelques Mio
annonçant `param_count = remaining` force une allocation ~32× sa taille
avant l'échec de troncature ; même schéma tuple
(`index_persist.rs:510-519`), effets (`String`, borne /4,
`index_persist.rs:228-235,271-278`), diagnostics (borne /12,
`index_persist.rs:328-342`), entrées/deps de `persist.rs:151-171`.
Avec le plafond CLI de 256 Mio, l'allocation tentée peut atteindre
plusieurs Gio → abort/OOM au lieu d'un rejet propre.

### F10 — Moyen — Remappage de spans non idempotent et dépendant d'un seul prédécesseur

`index.rs:342-356,1142-1150` + `query.rs:346-361` : le remappage suppose
que les spans de l'entrée sont ceux du snapshot `previous` et que
`update` est appelé exactement une fois par snapshot. Deux `update`
sans `set_snapshot` intermédiaire ré-appliquent le décalage (spans
dérivent à chaque appel) ; deux `set_snapshot` sans `update`
intermédiaire remappent des spans du snapshot A avec l'alignement B→C.
Aucune garde (snapshot source des spans non enregistré dans l'entrée
réutilisée, `provenance.snapshot` est écrasé dès `index.rs:308`).
Scénario : édition cosmétique décalant un diagnostic, `update` ×2 →
span faux, divergence vs rebuild (ANO-16 résiduel). Réserve associée :
cible d'appel inconnue (`CallTarget::Unknown`) jamais appariée aux sites
AST (`index.rs:745-773` vs `ast_call_target` qui rend `None`), span
périmé après cosmétique.

### F11 — Moyen — Diagnostics module/import jamais projetés : `verified` sur résolution incomplète

`index.rs:614-624` ne projette que les diagnostics contenus dans le span
de la fonction et du même fichier. Restent invisibles dans l'entrée :
module dupliqué (SEM-014, second fichier), import inconnu (SEM-008),
cycle d'import (SEM-009) — la fonction reste `Present/Verified` alors
que l'identité/résolution du module est contestée ou incomplète. À
défaut d'attribution à chaque fonction, le modèle devrait dire
explicitement que `verified` ignore l'état du module ; en l'état, la
définition « sans diagnostic sur le snapshot courant (corps et signature
projetée) » laisse ce trou entre les deux lectures.

### F12 — Mineur — Tombstones : éviction lexicographique, renommage figé

`index.rs:415-419` évince au-delà de 1024 par plus petite `SymbolKey`
(ordre BTree), pas par ancienneté : un symbole `a.*` fraîchement retiré
peut être évincé immédiatement. `Renamed { to }` n'est jamais révisé si
la cible est ensuite renommée/supprimée (`index.rs:402-414`), et une
arête `Removed` ne redevient jamais `Known` si la cible réapparaît
(`index.rs:421-431`), donc `impact` (Known seul, `index.rs:465-495`)
peut manquer des appelants après réapparition via cache persisté.

### F13 — Mineur — Asymétries encode/decode

`persist.rs:249-252,300-307` : l'encodeur ne borne pas les chaînes,
le décodeur rejette > 1 Mio — un identifiant (module/fonction) de plus
de 1 Mio dans la source produit un cache illisible (classe ANO-18).
Idem code de diagnostic hors table fermée via l'API publique
(`DiagnosticRef.code: &'static str` libre vs `decode_static_string`),
compteurs tronqués en `u32` à l'encode (`as u32` partout), tag d'input
invalide rapporté comme `Truncated` (`persist.rs:161-165`).

### F14 — Mineur / risque — Coûts quadratiques et messages d'erreur volumineux

`remap_entry_spans` re-lexe ancien+nouveau texte **par entrée** à
diagnostics (`index.rs:1142-1150,1168-1185`) : O(symboles × taille du
fichier) sur un fichier à nombreuses erreurs ; `sites.remove(position)`
en O(n²) par fonction à nombreux appels (`index.rs:763-772`) ;
`cross_check` formate les deux entrées complètes en `Debug` par symbole
divergent (`index.rs:530-550`) — message potentiellement énorme sur
gros index. Aucun non-déterminisme d'ordre relevé par ailleurs
(BTree partout ; `HashSet` limité à l'appartenance).

## Ce qui est solidement correct

- **Statut explicite** : `Verified` n'est produit qu'en un seul endroit
  (`index.rs:655-660`), corps + signature projetée sans diagnostic, sur
  analyse réellement évaluée ; `verified` est une projection stricte du
  statut à la construction et au décodage v3
  (`index.rs:122-139`, `index_persist.rs:315-321`). Format 2 rejeté en
  bloc, tags de statut inconnus rejetés.
- **Empreintes** : séparation de domaines, champs préfixés en longueur,
  tags explicites, ensembles triés là où la sémantique est ensembliste
  (`fingerprint.rs`, `queries.rs:658-736`) ; `Ty::name()` est injective
  sur les types M2 (agrégats/références structurés) ; effets, contrats,
  locaux (nom/type/mutabilité/kind), corps et diagnostics (codes) dans
  l'empreinte FunctionCheck — ANO-15 fermé sur le fond.
- **ANO-17** : place vs valeur correctement distingués, y compris
  `Deref`/`Index` imbriqués et sous-expressions évaluées.
- **ANO-16 (mécanismes)** : appariement des appels par identité +
  occurrence (pas par position), alignement de jetons pour les spans de
  diagnostics, fallback préfixe/suffixe sans invention de position,
  arithmétique de `SpanMap` sans débordement.
- **Décodage borné en structure** : checksum vérifié avant parsing,
  version/magic/tags/UTF-8/trailing bytes rejetés, longueurs de chaînes
  bornées avant lecture, compteurs bornés par les octets restants
  (ANO-18), codes de diagnostics en table fermée, aucun `unwrap` sur
  entrée hostile hors longueurs déjà vérifiées.
- **Déterminisme** : BTreeMap/BTreeSet de bout en bout, snapshot sans
  timestamp, diagnostics de corps triés/dédupliqués côté sema,
  tombstones bornés, impact cycle-safe en O(V+E).
- **Modèle de confiance** : la frontière locale est explicitée et le
  compromis ANO-19 assumé ; rien dans la zone ne présente le checksum
  comme une preuve, et `proof = not_attempted` n'est contredit nulle
  part dans le code lu.

## Comptage

5 Majeur (F1–F5), 6 Moyen (F6–F11), 3 Mineur
(F12–F14). Aucun Critique. Les trois premiers majeurs (F1, F2, F3) sont
trois faces du même thème : la réutilisation incrémentale peut resservir
un `verified` ou des faits qu'un rebuild contredit — c'est là que la
promesse SSE se joue, et les tests actuels ne couvrent ni le chargement
sur snapshot modifié, ni la cosmétique devant une erreur de signature,
ni le doublon/syntaxe-hors-fonction en `update`.
