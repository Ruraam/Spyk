<div align="center">
<img src="https://raw.githubusercontent.com/Ruraam/Spyk/9a8f21c3f002549aadde750d2d0c95019dc63066/.assets/spyk-banner.svg" width="700" alt="SPYK — Write less. Verify more." />


**Less computation. Less guessing. More guarantees.**

*A native programming language designed with AI, for AI-assisted development, under human control.*

A project by **Ruraam Technologies**.

[English](#english) · [Français](#français)

</div>

> **Development status:** Early native compiler prototype. This repository is currently a project presentation; source code and releases have not yet been published.

## English

### Why SPYK?

AI-assisted development should not require repeatedly reading entire codebases, guessing language semantics, rebuilding unchanged components, or fixing avoidable CI failures.

SPYK is designed to reduce the **total cost of developing correct, safe and maintainable software**, rather than simply minimizing execution time.

Its three guiding principles are:

- **Disambiguated familiarity:** a canonical and familiar syntax with explicit, predictable semantics.
- **Traceable guarantees:** clearly distinguish what is declared, proven, checked at runtime and tested.
- **Measurable efficiency:** reduce tokens, computation, energy and unnecessary validation without sacrificing correctness.

### A taste of SPYK

```text
module math

pub fn divide(a, b: i32) -> i32:
    require b != 0
    require not (a == -2147483648 and b == -1)
    ensure result == a / b
    return a / b

test divide:
    (10, 2) => 5
    (-9, 2) => -4
    (10, 0) => trap(require)
```

This example illustrates the language design, including explicit contracts, checked integer arithmetic and integrated tests. Contract execution and the complete test harness are still under development.

### Architecture

```text
SPYK source
     |
     v
Canonical syntax / AST
     |
     v
Semantic analysis / typed HIR
     |
     v
Verified MIR ---> SPYK Semantic Engine (SSE)
     |                      |
     v                      v
Cranelift AOT       Targeted AI context
     |              + semantic changes
     v
Native executable
```

SPYK's compiler is written in Rust and uses Cranelift for native code generation. Its native semantic index is designed to make definitions, dependencies, effects and changes available to development tools without requiring an AI service.

### Progress

| Component | Status |
| --- | --- |
| Lexer, parser and canonical formatter | Prototype implemented |
| Static typing, symbol resolution and effects | Initial scalar subset |
| Typed MIR and independent verification | Prototype implemented |
| Incremental semantic index and persistent cache | Prototype implemented |
| Targeted and differential AI context | Prototype implemented |
| Native Linux x86-64 compilation with Cranelift | Initial execution validated in local development |
| Runtime contracts, integrated verification and test harness | Planned / under development |
| Ownership, borrowing and broader memory safety | Planned |
| AArch64, multilingual interoperability and MCP | Planned |
| Comparative token, energy and CI benchmarks | Planned |

SPYK is an experimental language. Performance, security and efficiency goals are not yet general guarantees.

### The long-term goal

One local validation command, reproducible toolchains, offline operation without mandatory AI, and a compiler that provides precise, budget-aware context to any AI coding agent.

We intend to measure success across the complete software lifecycle: creation, validation, audit, maintenance and handover to another developer or AI agent.

---

## Français

### Pourquoi SPYK ?

Un langage conçu pour réduire le coût réel du développement assisté par IA : moins de contexte à relire, moins d'ambiguïtés, moins de corrections, de calculs et de relances CI inutiles.

SPYK repose sur trois principes :

- **Familiarité désambiguïsée** : syntaxe canonique, lisible et sémantique explicite.
- **Traçabilité des garanties** : distinguer déclaration, preuve, contrôle à l'exécution et tests.
- **Sobriété mesurable** : réduire les tokens et l'énergie consommés sans dégrader la fiabilité.

### État du projet

Le compilateur, écrit en Rust, dispose d'un premier prototype de génération de code machine natif Linux x86-64 avec Cranelift. Le frontend, la MIR typée, l'index sémantique incrémental et le contexte différentiel sont déjà présents dans le développement local.

Les contrats exécutés, la sécurité mémoire avancée, le système complet de tests et de validation, l'interopérabilité et les benchmarks comparatifs seront développés progressivement.

Le dépôt sert actuellement de vitrine au projet. Le code source et les versions publiées ne sont pas encore disponibles.

### Notre ambition

Permettre aux humains et aux IA de produire, auditer et maintenir des logiciels corrects avec moins de ressources, tout en conservant le contrôle humain et la possibilité de travailler entièrement hors ligne.

Les économies de tokens, d'énergie et de relances CI devront être démontrées par des benchmarks reproductibles à qualité fonctionnelle comparable.

---

**SPYK — Less computation. Less guessing. More guarantees.**

**Ruraam Technologies**
