# SPYK — Idées pour le langage de rêve des modèles IA

Réserve d'idées pour les prochaines phases. Rien ici ne doit disperser le développement en cours : d'abord le moteur (phase 3A, Cranelift), ensuite la démonstration.

## Le compilateur comme interlocuteur

1. **Diagnostics structurés et réparables** : chaque erreur arrive en format machine — cause, faux ami suspecté, correction minimale proposée, garanties affectées — plutôt qu'en texte à interpréter.
2. **Contre-exemples automatiques** : quand un contrat échoue, le compilateur fournit l'entrée minimale qui le viole, prête à devenir un cas `test`.
3. **Protocole de clarification** : le SSE peut répondre `UNKNOWN` et formuler la question précise à poser, au lieu de laisser l'IA combler le vide.
4. **Registre d'hypothèses** : toute supposition faite par une IA pendant une modification est enregistrée, datée et rattachée au snapshot, puis confirmée ou invalidée.
5. **Transactions de modification** : l'IA propose un patch, le compilateur répond avec les garanties invalidées, à re-vérifier et nouvelles, avant application définitive.

## Identité et évolution du code

6. **Hachage sémantique** : identité d'une fonction calculée sur sa MIR, insensible au formatage et aux commentaires ; un renommage pur ne casse aucune garantie.
7. **Compatibilité sémantique des API** : comparer deux versions d'un module par contrats, effets et traps, et classer chaque changement en compatible, risqué ou cassant.
8. **Dépréciation machine-lisible** : chaque symbole déprécié porte son remplaçant, la transformation à appliquer et la version de retrait.
9. **Conflits de fusion sémantiques** : deux agents modifiant le même module produisent un conflit de contrats ou d'effets, pas seulement un conflit de lignes.
10. **Recherche par comportement** : retrouver une fonction par signature, effets, contrat ou exemples d'entrées-sorties, dans le projet ou dans un registre de paquets.

## Garanties plus riches

11. **Contrats de ressources** : complexité, allocations, pile, latence et budget énergétique déclarés, mesurés ou démontrés, avec le même statut épistémique que les autres garanties.
12. **Étiquettes de données** : secret, personnel, public — une donnée étiquetée ne peut pas fuiter vers `net` ou les journaux sans déclassification explicite.
13. **Capacités fines** : `fs.read` contre `fs.write`, réseau entrant contre sortant, budgets de temps et de mémoire par fonction ou par module.
14. **Totalité et terminaison** : distinguer fonction totale, fonction pouvant trapper et fonction pouvant ne pas terminer, dans le paquet SSE.
15. **Profils d'assurance gradués** : un module peut viser `TESTED`, un autre exiger `PROVEN` partout ; le SSE signale les écarts au profil.
16. **Synthèse de tests depuis les contrats** : génération de cas limites et de propriétés, couverture des contrats plutôt que des lignes, tests de mutation.

## Runtime qui nourrit le SSE

17. **Télémétrie des gardes** : les gardes runtime exécutées en production remontent leurs résultats ; `TESTED` s'enrichit de l'usage réel, avec provenance.
18. **Traces liées aux contrats** : chaque trap ou violation pointe vers le contrat, le snapshot et les garanties associées.
19. **Reproductibilité totale** : builds déterministes, dépendances épinglées par hachage sémantique, environnement décrit dans le snapshot.

## Surface du langage

20. **Une seule façon canonique** : formatage unique, constructions minimales, grammaire publiée en format exploitable pour le décodage contraint des modèles.
21. **Documentation exécutée** : tout exemple de documentation est un `test` ; la doc ne peut pas mentir sans casser la compilation.
22. **Intentions explicites** : blocs `why` ou annotations d'intention rattachés aux fonctions, transmis par le SSE avec les contrats, pour que l'IA sache ce qu'il ne faut pas « optimiser » par erreur.
23. **Concurrence déterministe** : concurrence structurée, absence de courses démontrée ou contrôlée, effets d'ordonnancement explicites.
24. **Frontières étrangères honnêtes** : tout `ffi` ou code non vérifié est marqué comme tel dans le graphe de confiance, jamais absorbé silencieusement.

## Priorités suggérées

À court terme, après la génération native : diagnostics structurés (1), contre-exemples (2), hachage sémantique (6) et compatibilité d'API (7) prolongent directement l'architecture existante. Le reste relève des phases ultérieures et du benchmark anti-hallucination.

## Benchmark comparatif multi-langages et multi-modèles

Lorsque SPYK sera suffisamment mature : faire développer le même projet, avec les mêmes exigences, par plusieurs IA dans Python, Rust, Go et SPYK, puis reproduire l'expérience avec plusieurs modèles pour vérifier que SPYK ne favorise pas seulement une IA particulière.

Mesures : tokens consommés jusqu'à validation, erreurs introduites, corrections nécessaires, taux de réussite CI au premier push, temps total de développement, énergie consommée, facilité d'audit et de maintenance.

Objectif affiché : SPYK ne cherche pas nécessairement à être le langage qui exécute le plus vite un programme, mais celui qui permet de produire le plus efficacement un programme correct, sûr et maintenable — distinction fondamentale à l'ère du code écrit par des IA. Des binaires rapides et légers restent un bonus bienvenu.

### TVDC — Total Verified Development Cost (phase 7)

Nom retenu pour ce benchmark comparatif, rangé pour la phase 7 : **TVDC — Total Verified Development Cost**, candidat au titre de benchmark de référence de SPYK.

Slogan retenu : **SPYK — Less computation. Less guessing. More guarantees.**
