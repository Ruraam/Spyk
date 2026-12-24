# SPYK face à Rattle (Anthropic) — note de comparaison

> Préparée le 2026-12-19 à partir du README public de `anthropics/rattle`
> (aperçu de recherche publié le 2026-12-17, non maintenu).
> Réserve d'idées : ne pas disperser le développement en cours.

## Ce que Rattle démontre

- Langage proche de Rust, à types dépendants, avec contrats `requires` / `ensures`
  exprimés dans AnTT, sa théorie des types et son assistant de preuve.
- Sémantique formelle définie sur la MIR ; les contrats deviennent des obligations
  de preuve sur la MIR, puis des backends vérifiés abaissent la MIR vers un
  exécutable x86-64 Linux en prouvant la préservation de la sémantique.
- Objectifs affichés : vérification de bout en bout jusqu'aux octets de
  l'exécutable, compilation rapide (incrémental < 100 ms visé), binaires rapides
  (backend O3 vérifié et auto-hébergé, compétitif avec LLVM O3 selon Anthropic).
- Motivation explicite : la vérification formelle comme technologie critique
  quand les LLM écrivent la plupart du code, avec des modèles plus intelligents
  assistant la mécanisation des preuves.
- Limites assumées : aperçu de recherche non maintenu, non audité en sécurité,
  trous connus, frontend source→MIR de confiance (sémantique de surface non
  définie), preuves jusqu'à un modèle de x86/Linux dont la correspondance au
  réel est testée et non prouvée, hypothèses d'environnement non vérifiées à
  l'exécution, cible unique x86-64 Linux sans glibc, pas de registre de paquets.

## Questions ouvertes de Rattle qui recoupent SPYK

- **Effets** : les contrats peuvent décrire appels système, panique et
  non-terminaison, mais chaque énoncé a son mécanisme ; unification par un
  système d'effets de surface encore ouverte. SPYK a déjà un système d'effets
  déclaratif vérifié transitivement (`io`, `fs`, `net`, `clock`, `random`),
  même si les primitives réelles ne sont pas encore implémentées.
- **Lisibilité des contrats** : comment les rendre lisibles sans connaître
  AnTT, et créer un « pit of success » pour les méthodes formelles. Réponse
  SPYK : syntaxe familière désambiguïsée, tests intégrés comme exemples
  exécutables, contexte SSE ciblé.
- **Bornes de ressources** : débordements de pile/tas modélisés mais pas encore
  exclus ; forme des bornes dans les contrats à définir. Recoupe les contrats
  de ressources de la réserve d'idées SPYK.
- **Cibles multiples et paquets** : x86-64 Linux seul, monorepo Bazel, pas de
  registre. SPYK vise ARM64 (phase 3B) et l'écosystème Ruraam a ULPM/LPK.

## Différences de positionnement

| Axe | Rattle | SPYK |
|---|---|---|
| Question centrale | Le programme est-il prouvé correct jusqu'au binaire ? | Combien coûte, au total, de produire un programme correct avec une IA ? (TVDC) |
| Garanties | Preuve formelle profonde, types dépendants | Garanties graduées : `DECLARED`, `PROVEN`, `CHECKED_RUNTIME`, `TESTED`, `UNKNOWN`, avec provenance |
| Contexte IA | Skills pour agents, preuves assistées par modèles | SSE : contexte différentiel, incrémental, budgété, interrogeable localement |
| Effets | Question ouverte | Système d'effets déclaratif déjà vérifié transitivement |
| Sobriété | Compilation rapide visée, coût des preuves non mis en avant | Mesurée sur i7-860 de 2009, machine de référence anti-obésité |
| Cibles | x86-64 Linux sans glibc | x86-64-v1, ARM64 envisagé, écosystème Debian/Android |
| État | Aperçu de recherche, non maintenu, démos vérifiées impressionnantes | Prototype actif, 229 tests, audit de clôture 3A en cours |

## Leçons à retenir pour SPYK (sans changer de cap)

1. **Définir la portée exacte de `PROVEN`.** Rattle prouve jusqu'au modèle du
   processeur ; SPYK devra dire jusqu'où va sa preuve : MIR, code machine,
   binaire lié ? Et nommer sa base de confiance : frontend, Cranelift, linker,
   runtime C — exactement ce que l'audit de clôture 3A commence à documenter.
2. **Énoncer les hypothèses d'environnement.** Rattle les liste explicitement ;
   la provenance SSE de SPYK (snapshot, version, cible) peut accueillir la même
   honnêteté.
3. **Ne pas courir après la preuve dépendante maintenant.** La différenciation
   de SPYK est le coût total vérifié : contexte, effets, familiarité
   désambiguïsée, sobriété mesurable, garanties graduées avec repli runtime.
4. **La convergence valide la direction.** Contrats, MIR sémantique, compilation
   incrémentale rapide, self-hosting, vérification pensée pour l'ère des LLM :
   Anthropic explore le même territoire par l'autre bout — la profondeur de
   preuve. SPYK l'explore par le coût de développement.
