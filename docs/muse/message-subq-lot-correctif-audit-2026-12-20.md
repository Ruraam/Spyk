# Message à SubQ — lot correctif SPYK, audit du 20 décembre 2026

> Préparé par Muse le 2026-12-20 à partir du rapport d'audit transmis par Rom.
> Rien n'a été transmis à SubQ. Coller ce message vaut validation du lot et de son ordre.

---

Audit indépendant du 20 décembre reçu : 272 tests verts, rustfmt et Clippy propres, mais 9 écarts reproduits, dont 4 prioritaires. On corrige avant toute nouvelle phase. Pas d'extension du langage, pas de publication, le dépôt GitHub reste une vitrine sans code.

## Lot correctif A — les 4 prioritaires, dans cet ordre

1. **01 · Conversion u64/usize → i32 hors plage acceptée par le binaire.**
   `range_check` (spyk-codegen, codegen.rs lignes 987–1002) interprète les bits d'un u64 comme un signé : les valeurs de 2⁶⁴ − 2³¹ à 2⁶⁴ − 1 passent pour des i32 négatifs valides, exit 255 ou même 0 au lieu de `spyk: trap 6 cast` + exit 70. L'interpréteur refuse correctement (spyk-eval, cast_value lignes 791–805).
   Correction : pour une source non signée, comparer en non signé à `i32::MAX` avant réduction. Ajouter les six valeurs frontières au corpus partagé x86-64/AArch64, vérifier code de sortie ET marqueur du trap. Les 24 comparaisons ciblées doivent concorder après correction.
   Au-delà du cas i32 : auditer toutes les conversions rétrécissantes signées/non signées pour le même motif d'erreur, et rapporter la matrice complète, pas seulement le cas reproduit.

2. **02 · Un diagnostic d'erreur peut coexister avec un succès.**
   `spyk check` renvoie 1 (SEM-002) là où `spyk test --ai` renvoie 0 et `state=complete` en incluant l'erreur dans le JSON. Une CI qui lit le code de sortie valide un projet mal typé.
   Correction : les erreurs de syntaxe et de typage ont priorité dans le verdict ; propager les diagnostics de génération MIR ; vérifier la MIR avant exécution. Verdict JSON et code de sortie signalent l'erreur même si tous les cas exécutés réussissent. Ajouter un test d'intégration sur le verdict de la CLI.
   Repères : spyk-eval CtRun::state lignes 58–69, run_project_tests lignes 84–124 ; CLI lignes 374–379.

3. **03 · Certaines boucles ne consomment aucun pas.**
   `while true` avec un corps en cycle de branchements échappe au compteur : les sauts et fins de bloc ne sont pas décomptés, le processus a dû être interrompu après 3 s.
   Correction : décompter chaque bloc visité ou chaque fin de bloc, sauts inclus. Avec un petit budget, le cas doit se terminer en `incomplete` / raison `steps` sans intervention externe. Actualiser les mesures de pas après le changement et signaler tout test dont le budget doit être relevé, avec justification.
   Repères : spyk-eval Interpreter::call_inner lignes 361–410 ; spyk-mir lower_while lignes 462–488.

4. **04 · L'ordre des fichiers peut inverser une précondition.**
   Même symbole `a.f`, même snapshot : `lookup` affiche `x > 0` (a.spyk) ou `x < 0` (z.spyk) selon l'ordre des arguments, avec et sans cache ; `context` annonce `complete` avec le mauvais contrat. C'est une atteinte directe à la traçabilité des garanties.
   Correction : attribuer et résoudre les identifiants de fichiers depuis la même liste canonique (aujourd'hui la résolution parcourt une table triée, la CLI relit dans l'ordre des arguments). Tester les deux permutations, cache froid et chaud, pour le texte, le chemin et les positions.
   Repères : spyk-query QueryKey::Resolution lignes 104–120 ; CLI load_index lignes 680–719, file_path/file_source lignes 777–787, contract_text lignes 813–819.

## Lot correctif B — écarts 05 à 09, après validation du lot A

5. **05 · Un build refusé remplace le binaire précédent.** `build --verify` en échec (exit 1) ou incomplet (exit 4) écrase quand même la destination (17 → 42, puis 23). Réserver la destination finale au succès complet, candidat conservé séparément si utile, octets du dernier binaire validé inchangés sur échec/incomplet. Le test CLI actuel qui exige un binaire en vérification incomplète doit être aligné sur la publication atomique du document 04. Repères : CLI run_build lignes 240–307, test lignes 467–489.

6. **06 · Valeurs minimales signées ignorées par les tests.** `-2147483648` et `-9223372036854775808` en écriture directe sont ignorés (« constante hors plage ») alors que le typage les accepte. Réutiliser la règle des littéraux négatifs directs ; les quatre cas passent, rejet explicite de la valeur immédiatement inférieure à chaque minimum. Repères : spyk-eval const_value lignes 298–340 ; spyk-sema check_neg_int lignes 1128–1164.

7. **07 · Un trap dans un autre module pointe vers l'appelant.** Les octets 46–51 sont associés au fichier du test au lieu du fichier de la fonction appelée. Enregistrer l'identifiant du fichier d'origine dans CtTrap et le conserver à la remontée des appels ; tester aussi un trap arithmétique dans une fonction appelée. Repères : spyk-eval CtTrap lignes 89–93 ; CLI report_json/ct_trap_json lignes 481–545.

8. **08 · Le JSON peut contenir un chemin local absolu.** `reports[].provenance.file` recopie le chemin absolu fourni. Appliquer `protocol_path` à la provenance comme aux positions ; contrôler tous les champs de chemin. Repères : CLI lignes 525 et 1820–1833 ; document 07.

9. **09 · Une précondition accepte un appel déclaré avec effet.** `require guard()` passe si la fonction et le prédicat déclarent tous deux `effects io`. Vérifier les clauses dans un contexte distinct du corps, sous-ensemble initial du document 04 (pas d'appels arbitraires), pour `require` et `ensure`, même si l'appelant déclare le même effet. Repères : spyk-sema check_fn lignes 509–536, check_call lignes 1322–1336.

## Documentation

Le README annonce encore une phase de conception sans compilateur et la description du module CLI ne parle que de syntaxe. Documenter les sept commandes, les limites du sous-ensemble M0 et le statut du moteur RT, au niveau des documents 19 et 20. Ne pas modifier les documents 17 et 18.

## Critères de clôture

- Les 9 contrôles du kit de régression passent (ils signalent aujourd'hui 9 écarts).
- Suite complète verte : les 272 tests préservés plus les nouveaux, 0 échec, 0 ignoré ; rustfmt et Clippy `-D warnings` propres ; hors ligne, dépendances verrouillées.
- Matrice de conversions concordante CT/RT sur x86-64 et AArch64 (QEMU), traps vérifiés par code de sortie et marqueur.
- Rapport honnête : ce qui est corrigé, ce qui reste, toute mesure de pas actualisée, aucune extension de périmètre.
- En attendant la correction, la CI ne se fie pas au seul verdict de `spyk test` : `spyk check` séparé, durée des tests limitée de l'extérieur, binaires de vérification dans un répertoire distinct.
