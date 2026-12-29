# Design en réserve — SPYK + llx (Localix CLI)

Date : 2026-12-29
Statut : **réserve documentaire validée par Rom. Aucune implémentation autorisée.**
Décision de Rom : noter le design, ne rien lancer. Focus courant inchangé :
APKarchy. Côté SPYK, le lot correctif M2 passe avant tout prototype.

## 1. Idée en une phrase

SPYK sait ce qui est vrai dans le code et avec quel niveau de garantie ;
llx sait agir. Brancher les deux fait de SPYK le premier langage livré
avec un agent de code natif qui ne devine pas le contexte, sans mettre
d'IA, d'API ni de réseau dans le moteur SSE.

Slogan SPYK : « Less computation. Less guessing. More guarantees. »
Ce design est la forme produit de ce slogan, et il est mesurable (§7).

## 2. Ce qu'est llx (faits lus le 2026-12-29, pas testés par nous)

Source : https://github.com/localixai/localix-cli, branche `main`,
commit lu `099658e3ea0a1775b0641af3e213068cde416af4`, licence MIT,
472 stars / 21 forks / 22 releases au moment de la lecture. Petit projet
d'un petit labo sans investisseurs : à traiter comme un composant jeune,
pas comme une fondation.

Faits déclarés par l'éditeur (README et docs du dépôt, non vérifiés
chez nous) :

- Agent de code en terminal, un seul binaire Rust de 5 à 7 Mo, sans
  daemon. Benchmarks éditeur : démarrage 7,1 ms, 14 Mo de RAM.
  Déclaré, pas démontré sur notre matériel.
- Modèles : login ChatGPT (backend ChatGPT, pas une clé API facturée
  au token), OpenRouter, clés de providers du catalogue models.dev,
  ou modèles locaux Ollama / LM Studio / llama-server.
- Outils de l'agent : `bash`, `apply_patch`, `ask`, `agents`, `jobs`,
  plus un sixième outil `mcp` quand la session a des serveurs MCP.
  Les plugins ajoutent skills, serveurs MCP et hooks sans ajouter
  d'outil propre.
- Sandbox : commandes sans réseau, écriture limitée au workspace,
  le reste demande à l'humain. Sur Linux : Landlock ABI 3 (noyau
  6.2+) + seccomp. Sans Landlock, chaque commande est demandée.
  Sur Linux, les commandes sandboxées ne font que lire : un build qui
  écrit (`cargo test` dans `target/`) échoue et doit être escaladé
  avec accord humain.
- Règles allow/deny : elles viennent de la ligne de commande et des
  réglages de l'utilisateur, jamais du dépôt. Une PR en CI ne peut
  donc pas s'auto-autoriser.
- Surfaces d'intégration : `llx acp` (Agent Client Protocol, lancé
  directement par un client, sans daemon ni port ni relais),
  `llx exec` (une tâche, sortie texte ou JSON contraint par schéma,
  code de retour exploitable en CI, clé du modèle retirée des
  commandes lancées), `llx decide` (oui/non rapide), MCP client
  (stdio local et HTTP distant), plugins/skills.
- Plateformes : macOS, Linux (dont arm64 glibc), Windows en bêta
  sans sandbox. Pas d'Android natif (Bionic) : cible = PRoot/UML/
  bureau, pas l'APK.

## 3. Pourquoi SPYK, et pas les autres projets

Arbitrage Muse demandé par Rom le 2026-12-29 (« c'est quoi le
mieux ? »), validé par Rom pour mise en réserve :

- **SPYK (retenu)** : seul montage où les deux composants se
  renforcent. Le SSE est déjà une mémoire externe structurée
  interrogeable localement pour un contexte ciblé et vérifié
  (fonctions, contrats, dépendances, niveaux `DECLARED` / `PROVEN` /
  `CHECKED_RUNTIME` / `TESTED` / `UNKNOWN`, provenance snapshot +
  version + configuration). Il ne manque à SPYK qu'un bras qui
  agisse ; llx est ce bras. Différenciation réelle : copier le
  montage exige de refaire le compilateur.
- **DebAI-Launcher / APKarchy (écarté pour ce design)** : llx
  préinstallé épinglé dans l'invité à la place du poids d'OpenCode.
  Utile, mais c'est de la distribution, pas une différenciation.
  Reste possible plus tard comme simple paquet, sur GO distinct,
  et pas pendant le focus graphique APKarchy.
- **ZYQ (écarté)** : une capacité `ai.agent` dans le modèle
  allow/deny serait élégante, mais les interfaces sont gelées pour
  la v0.1 et le cap est le self-hosting zéro Rust. Un binaire Rust
  externe en capacité optionnelle ne se discute qu'après la v0.1.
- **MegaFetch (second temps)** : même logique côté système, un
  serveur MCP de diagnostic stratigraphique que l'agent interroge
  avant d'agir, provenance par champ. Le pont MCP conçu pour SPYK
  se réutilisera tel quel.

## 4. Architecture retenue : autour de SPYK, jamais dedans

Principe non négociable : le moteur SSE reste sans IA, sans API,
sans Internet. llx est un **composant externe optionnel**, épinglé
par version et SHA-256, absent = SPYK fonctionne quand même,
présent = il devient agentique. Aucun vendoring des crates llx dans
le compilateur : la licence MIT l'autoriserait, mais le binaire
SPYK passerait de la sobriété mesurée (15,7 Kio en phase 3A) à
plusieurs Mo couplés à l'architecture d'un tiers.

```
  humain / CI
      │
      ▼
  spyk agent "tâche"          ← wrapper SPYK (lot P2, §8)
      │  lance en sous-processus, mode plan par défaut
      ▼
  llx (binaire épinglé)       ← boucle modèle, bash, apply_patch,
      │                          sandbox, règles allow/deny
      │  outil MCP (stdio local)
      ▼
  spyk mcp                    ← serveur MCP lecture seule (lot P0, §8)
      │
      ▼
  moteur SSE                  ← contexte vérifié, budgets, provenance
                                (aucune IA, aucune API, aucun réseau)
```

Deux sens de branchement, complémentaires :

1. **SPYK nourrit llx** : `spyk mcp` expose le SSE en outils MCP
   locaux lecture seule. llx les appelle au lieu de fouiller le
   dépôt à coups de `rg` et de lectures de fichiers entiers.
2. **SPYK pilote llx** : `spyk agent` lance llx (`acp` pour une
   session interactive, `exec` + schéma JSON pour une tâche bornée
   ou la CI), avec le mode, les règles et le budget décidés par
   SPYK/l'humain, et un rapport de sortie qui porte les niveaux de
   garantie SPYK.

## 5. Surface MCP proposée (`spyk mcp`, lecture seule)

Outils minimaux du prototype P0, tous bornés et sans effet de bord :

- `spyk_context(symbol, budget)` : contexte ciblé d'une fonction ou
  d'un module (signature, contrats, dépendances, faux amis
  sémantiques concernés), dans un budget de tokens explicite,
  avec provenance (snapshot, version du compilateur, configuration).
- `spyk_search(query, budget)` : recherche sémantique dans l'index
  SSE, résultats gradués par niveau de garantie.
- `spyk_contracts(symbol)` : contrats `require`/`ensure` et leur
  statut exact (`DECLARED` n'est jamais présenté comme `PROVEN`).
- `spyk_check()` : verdict de vérification courant, structuré,
  jamais un simple succès/échec sans provenance.

Règles : aucun outil MCP n'écrit, ne compile, ne lance de commande.
Les réponses sont des données, jamais des instructions pour le
modèle. Un résultat périmé (snapshot différent du code courant)
est marqué comme tel, jamais resservi comme vérifié — c'est
exactement la famille de défauts du lot correctif M2, et la raison
pour laquelle M2 passe avant ce prototype (§8).

## 6. Wrapper proposé (`spyk agent`, lot P2 seulement)

- `spyk agent "tâche"` : session llx interactive préconfigurée
  (serveur MCP SPYK déclaré, mode `plan` par défaut, passage en
  mode écriture sur décision humaine explicite).
- `spyk agent --exec "tâche" --schema rapport.json` : tâche bornée,
  sortie JSON contrainte portant, par affirmation, le niveau SPYK
  (`DECLARED`/`PROVEN`/`CHECKED_RUNTIME`/`TESTED`/`UNKNOWN`) et la
  provenance. Code de retour exploitable en CI.
- Épinglage : version llx + SHA-256 du binaire vérifiés avant
  lancement, fail-closed si absent ou différent. Mise à jour =
  décision explicite, jamais automatique.
- Budget : plafond de tokens/coût transmis à llx quand il le
  supporte, et nombre d'agents parallèles limité par défaut à 1.
  Huit agents en parallèle, c'est huit fois la consommation de
  quota : la sobriété du binaire ne doit pas masquer l'obésité
  d'usage.
- Confiance : les clés et sessions llx restent chez llx, SPYK ne
  les lit ni ne les transmet. Les règles allow/deny restent celles
  de l'utilisateur, jamais celles du dépôt interrogé.

## 7. La mesure qui tranche (lot P1)

Même tâche réelle, même modèle, trois conditions — prolongement
direct du benchmark anti-hallucination déjà en réserve pour SPYK :

- A : llx seul, fouille du dépôt libre.
- B : llx + documentation SPYK dans le contexte.
- C : llx + outils MCP SPYK (contexte SSE budgété et gradué).

Mesures : tokens jusqu'à validation, erreurs sémantiques (dont
importations fautives de règles d'autres langages, corpus des faux
amis), corrections nécessaires, réussite des tests au premier
essai, temps total. C'est un sous-ensemble mesurable du TVDC
(Total Verified Development Cost) déjà rangé pour la phase 7.

Critère d'arrêt honnête : si C ne bat pas A sur les tokens et les
erreurs, l'idée meurt sur preuve et le wrapper P2 n'est pas
construit. Le serveur MCP P0 peut survivre seul s'il sert à
d'autres agents (OpenCode, Claude Code, Codex parlent aussi MCP).

## 8. Séquencement et portes

Aucun lot ne démarre sans GO distinct de Rom. Ordre imposé par
l'état réel des projets au 2026-12-29 :

1. **Maintenant** : ce design en réserve. Rien d'autre. Focus
   APKarchy inchangé.
2. **Préalable SPYK** : lot correctif M2 terminé (4 tranches
   verdict → sémantique → robustesse → CLI) et ré-audit ciblé
   passé. Brancher un agent sur un SSE dont le verdict peut encore
   mentir amplifierait le défaut au lieu de le corriger.
3. **P0 — serveur MCP lecture seule** : `spyk mcp` minimal (§5),
   tests permanents, aucun wrapper. Porte : un agent tiers réel
   (llx ou autre) consomme le contexte sans shell de contournement.
4. **P1 — mesure A/B/C** (§7) sur tâches réelles, rapport honnête
   avec limitations. Porte : C gagne, sinon arrêt.
5. **P2 — wrapper `spyk agent`** (§6), épinglage et budgets.
   Porte : qualification sur i7-860 et S24+ (PRoot), comportement
   sans Landlock mesuré, pas supposé.
6. **P3 — CI** : `spyk agent --exec` en revue de PR, règles
   utilisateur uniquement, clé retirée des commandes.

## 9. Risques et inconnues, nommés

- **Jeunesse de llx** : petit projet, API et formats encore
  mouvants (ACP v1/v2 négociés, Windows en bêta). L'épinglage et
  la frontière sous-processus/MCP contiennent ce risque ; un
  vendoring l'aurait importé dans le compilateur.
- **Sandbox Linux en lecture seule** : les builds qui écrivent
  exigent une escalade humaine. Friction réelle pour les lots de
  code ; à mesurer en P1, pas à découvrir en production.
- **Landlock absent en PRoot/Android** : chaque commande demandée
  une par une, ou mode plus permissif décidé par l'humain en
  connaissance de cause. Sous UML, dépend de la configuration du
  noyau invité. Aucune promesse avant mesure sur S24+.
- **Quota** : login ChatGPT = quota d'abonnement, pas gratuit
  illimité. Multi-agent et longues sessions le brûlent vite ;
  budgets par défaut bas (§6).
- **Confiance dans le contexte** : un contexte SPYK gradué mais
  faux est plus dangereux qu'une fouille honnête, parce que le
  modèle le croira. D'où M2 d'abord, provenance partout, et
  `UNKNOWN` assumé plutôt que comblé.
- **Dépendance à un tiers pour la démo** : si llx disparaît, SPYK
  garde son SSE et son serveur MCP, consommables par n'importe
  quel agent MCP. Le composant remplaçable est llx, pas SPYK.

## 10. Ce que ce design ne fait pas

- Il ne met ni modèle, ni API, ni réseau dans le moteur SSE.
- Il ne fusionne pas SPYK et llx, ne forke pas llx, ne vendore
  aucune crate llx.
- Il ne touche ni à ZYQ (v0.1 gelée), ni à APKarchy/DebAI
  (distribution éventuelle plus tard, GO distinct), ni au rootfs
  de Rom.
- Il ne promet aucun gain : le gain est l'hypothèse que P1 doit
  démontrer ou tuer.
