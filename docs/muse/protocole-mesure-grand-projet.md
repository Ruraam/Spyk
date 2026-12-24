# SPYK — Protocole de mesure « grand projet incrémental »

> Préparé le 2026-12-19, à garder en réserve jusqu'à la clôture de l'audit de la phase 3A.
> Ne pas transmettre à SubQ avant validation de Rom : d'abord le moteur, ensuite la démonstration.
> Aucun seuil de réussite n'est inventé ici ; ils sont à fixer **avant** la mesure.

## Question à trancher

Compiler rapidement un petit programme est une bonne performance.
Ne pas avoir à recompiler inutilement un gros programme serait une excellente architecture.

Le test doit donc établir, sur un projet de plusieurs milliers de fonctions et sur l'i7-860 de 2009 (machine de référence anti-obésité logicielle), quelle part du travail chaque couche refait réellement après une modification — et quelle part elle évite.

État des couches au 2026-12-19, à ne pas confondre avec le résultat du test :

| Couche | État avant mesure |
|---|---|
| Analyse sémantique incrémentale | Opérationnelle |
| Index SSE incrémental | Opérationnel |
| Contexte différentiel pour les IA | Opérationnel |
| Génération native incrémentale | À démontrer |
| Linkage incrémental | À étudier |
| Validation incrémentale des garanties | Prévue |

## À enregistrer avant de lancer la mesure

- Version exacte du compilateur (commit ou hash), version de la toolchain et du linker.
- Configuration cible (x86-64-v1) et mode (debug / release), sans les mélanger dans un même tableau.
- Machine : i7-860, RAM, stockage, système ; état du cache au départ de chaque scénario.
- Projet mesuré : nombre de fonctions, lignes, taille des sources, graphe de dépendances (profondeur, fonction la plus dépendante et son nombre d'appelants).
- Nature du projet : réel ou synthétique. Si synthétique, le dire ; un générateur régulier peut flatter le cache.
- Seuils de réussite fixés à l'avance par Rom (voir dernière section), avant de voir les chiffres.

## Scénarios, dans cet ordre

Chaque scénario part du même état de référence, sauf mention contraire. Répéter chaque mesure plusieurs fois et rapporter la médiane ainsi que la dispersion, pas seulement le meilleur temps.

1. **Compilation complète à froid** — aucun cache, aucun objet réutilisable.
2. **Recompilation sans changement** — cache chaud, sources inchangées. C'est le plancher : tout travail refait ici est du travail inutile par définition.
3. **Modification du corps d'une fonction feuille** — aucun appelant, signature inchangée. Cas le plus favorable à l'invalidation minimale.
4. **Modification du corps d'une fonction centrale** — beaucoup d'appelants, signature inchangée. Teste si l'invalidation suit les dépendances réelles ou si elle se propage par prudence.
5. **Modification de la signature d'une fonction centrale** — le vrai test d'invalidation : les appelants sont réellement affectés.
6. **Modification d'un contrat** (`require` / `ensure`) sans changer le corps, si le périmètre M0 le permet — pour observer quelles garanties et quels tests sont marqués à re-vérifier.
7. **Retour à l'état initial** — annuler la modification et recompiler : le cache reconnaît-il un état déjà vu ?

## Mesures par scénario

- Temps mural total, et sa décomposition : analyse sémantique, MIR, génération du code machine, linkage. La part du linker externe doit apparaître séparément : sur le petit programme de la phase 3A, il dominait déjà les 62 ms.
- Temps CPU et consommation mémoire maximale (pic, pas moyenne).
- Nombre de fonctions réanalysées, régénérées en code machine, et objets réutilisés — rapportés au nombre total de fonctions.
- Tests et garanties : combien sont marqués affectés, combien sont réellement re-vérifiés, combien restent valides sans re-vérification.
- Contexte différentiel SSE : taille du delta transmis pour la modification, rapportée à la taille des sources.
- Taille du binaire produit et, quand le résultat doit être identique, son SHA-256.

## Ratios qui rendent le résultat parlant

- Temps incrémental (scénarios 3 à 6) rapporté au temps à froid (scénario 1).
- Fonctions régénérées rapportées au total, par scénario.
- Part du linkage dans le temps incrémental : si SPYK ne régénère qu'une fonction mais que le linker relie tout, c'est là que se jouera la suite.
- Delta SSE rapporté à la taille des sources (à comparer, sans les confondre, aux 673 octets pour 462 793 octets mesurés en phase 2D.2 sur 5 000 fonctions).

## Caveats à écrire dans le rapport, pas après

- Une réduction de volume transmis ou de fonctions recompilées n'est pas encore une économie réelle de tokens sur une tâche complète, ni une mesure énergétique. Cela relèvera du TVDC (phase 7).
- Les projections pour CPU moderne (génération native 150–400 µs, compilation complète 15–35 ms, SSE à chaud 4–10 ms) restent des projections tant qu'elles ne sont pas mesurées sur une telle machine.
- Distinguer, comme pour l'audit de clôture 3A, ce qui relève du code SPYK, du runtime et des dépendances système.
- Si un scénario invalide plus que nécessaire, le noter comme résultat, pas comme échec à cacher : c'est précisément ce que la mesure doit révéler.

## Seuils à fixer avant la mesure (à remplir par Rom)

- Temps incrémental maximal acceptable après modification d'une fonction feuille : ______
- Part maximale du linkage dans ce temps : ______
- Nombre maximal de fonctions régénérées pour une modification de corps sans changement de signature : ______
- Mémoire maximale acceptable pendant la compilation à froid : ______

## Phrase de conclusion attendue, dans un sens ou dans l'autre

« Sur N fonctions, modifier une fonction feuille coûte X ms, régénère Y fonctions sur N, relie Z % du temps dans le linker, et ne re-vérifie que les obligations affectées — mesuré sur i7-860 de 2009. »

La meilleure optimisation reste le calcul qu'on n'a pas besoin d'effectuer : ce protocole sert à compter, couche par couche, le calcul effectivement évité.
