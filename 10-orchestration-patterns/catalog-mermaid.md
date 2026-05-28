# 🧠 Patterns d'orchestration d'agents IA — Version Mermaid

> **Version** : 3.0 Mermaid — Avril 2026 (30 patterns)
> **Auteur** : Damien × Claude
> **Usage** : Obsidian avec Mermaid natif activé
> **Tags** : #deep #agentic #architecture #patterns #mermaid

---

## 📋 Table des matières

- [[#Vue globale — Carte des patterns]]
- [[#Matrice de décision]]
- [[#1 — Chain]]
- [[#2 — Router]]
- [[#3 — Retry / Self-Correction]]
- [[#4 — Orchestrator → Workers]]
- [[#5 — Pipeline Parallèle]]
- [[#6 — Supervisor / Evaluator]]
- [[#7 — Adversarial]]
- [[#8 — Debate / Multi-Perspective]]
- [[#9 — Specialist Swarm]]
- [[#10 — MapReduce]]
- [[#11 — Plan → Execute → Verify]]
- [[#12 — Reflexion]]
- [[#13 — ReAct]]
- [[#14 — LATS]]
- [[#15 — Hierarchical Multi-Agent]]
- [[#16 — Guardian Agent]]
- [[#17 — Meta-Guardian]]
- [[#18 — Plan-Execute Cost Split]]
- [[#19 — Handoff]]
- [[#20 — Event-Driven]]
- [[#21 — ADW]]
- [[#22 — Puppeteer Swarm]]
- [[#23 — HITL]]
- [[#24 — Blackboard]]
- [[#25 — Market-Based]]
- [[#26 — Agent-as-Tool]]
- [[#27 — Dynamic Spawning]]
- [[#28 — Round Robin]]
- [[#29 — Agentic RAG]]
- [[#30 — Memory-Augmented]]

---

## Vue globale — Carte des patterns

```mermaid
mindmap
  root((Orchestration<br/>Patterns))
    Single Agent
      1 Chain
      3 Self-Correction
      12 Reflexion
      13 ReAct
      14 LATS
      30 Memory-Augmented
    Multi-Agent Centralisé
      2 Router
      4 Orchestrator/Workers
      5 Pipeline Parallèle
      6 Supervisor/Evaluator
      15 Hierarchical
      18 Cost Split
      19 Handoff
      22 Puppeteer Swarm
      26 Agent-as-Tool
      27 Dynamic Spawning
      28 Round Robin
    Multi-Agent Décentralisé
      9 Specialist Swarm
      20 Event-Driven
      24 Blackboard
      25 Market-Based
    Qualité & Sécurité
      7 Adversarial
      8 Debate
      16 Guardian
      17 Meta-Guardian
      23 HITL
    Data & Knowledge
      10 MapReduce
      11 Plan-Execute-Verify
      21 ADW
      29 Agentic RAG
```

---

## Matrice de décision

```mermaid
flowchart TD
    START{{"🧠 De quoi ai-je besoin ?"}}
    
    START --> LINEAR["Workflow linéaire ?"]
    START --> ROUTE["Router vers spécialistes ?"]
    START --> QUALITY["Améliorer la qualité ?"]
    START --> MULTI["Orchestrer N agents ?"]
    START --> DATA["Traiter du volume ?"]
    START --> CODE["Code fiable ?"]
    START --> TOOLS["Agent + outils ?"]
    START --> SECU["Sécurité / Governance ?"]
    START --> COST["Optimiser coûts ?"]
    START --> KNOWLEDGE["Knowledge work ?"]
    START --> MEMORY["Mémoire persistante ?"]
    START --> CRITICAL["Décision critique ?"]

    LINEAR --> P1["#1 Chain"]
    ROUTE --> P2["#2 Router"]
    ROUTE --> P19["#19 Handoff"]
    
    QUALITY --> Q1["Auto-correction ?"]
    QUALITY --> Q2["Juge externe ?"]
    QUALITY --> Q3["Opposition critique ?"]
    Q1 --> P3["#3 Self-Correction"]
    Q1 --> P12["#12 Reflexion"]
    Q2 --> P6["#6 Supervisor"]
    Q3 --> P7["#7 Adversarial"]
    
    MULTI --> M1["Hiérarchie simple ?"]
    MULTI --> M2["Hiérarchie profonde ?"]
    MULTI --> M3["Peer-to-peer ?"]
    MULTI --> M4["Event-driven ?"]
    MULTI --> M5["État partagé ?"]
    MULTI --> M6["Enchères ?"]
    M1 --> P4["#4 Orchestrator/Workers"]
    M2 --> P15["#15 Hierarchical"]
    M3 --> P9["#9 Specialist Swarm"]
    M4 --> P20["#20 Event-Driven"]
    M5 --> P24["#24 Blackboard"]
    M6 --> P25["#25 Market-Based"]
    
    DATA --> P10["#10 MapReduce"]
    DATA --> P5["#5 Pipeline Parallèle"]
    
    CODE --> P11["#11 Plan→Execute→Verify"]
    
    TOOLS --> P13["#13 ReAct"]
    
    SECU --> P16["#16 Guardian"]
    SECU --> P17["#17 Meta-Guardian"]
    
    COST --> P18["#18 Cost Split"]
    
    KNOWLEDGE --> P21["#21 ADW"]
    KNOWLEDGE --> P29["#29 Agentic RAG"]
    
    MEMORY --> P30["#30 Memory-Augmented"]
    
    CRITICAL --> P23["#23 HITL"]
    CRITICAL --> P8["#8 Debate"]

    style START fill:#1a1a2e,color:#fff
    style P1 fill:#16213e,color:#fff
    style P2 fill:#16213e,color:#fff
    style P3 fill:#16213e,color:#fff
    style P4 fill:#16213e,color:#fff
    style P5 fill:#16213e,color:#fff
    style P6 fill:#16213e,color:#fff
    style P7 fill:#e94560,color:#fff
    style P8 fill:#e94560,color:#fff
    style P9 fill:#16213e,color:#fff
    style P10 fill:#16213e,color:#fff
    style P11 fill:#0f3460,color:#fff
    style P12 fill:#16213e,color:#fff
    style P13 fill:#16213e,color:#fff
    style P15 fill:#16213e,color:#fff
    style P16 fill:#e94560,color:#fff
    style P17 fill:#e94560,color:#fff
    style P18 fill:#533483,color:#fff
    style P19 fill:#16213e,color:#fff
    style P20 fill:#0f3460,color:#fff
    style P21 fill:#0f3460,color:#fff
    style P23 fill:#e94560,color:#fff
    style P24 fill:#0f3460,color:#fff
    style P25 fill:#0f3460,color:#fff
    style P29 fill:#0f3460,color:#fff
    style P30 fill:#533483,color:#fff
```

---

## 1 — Chain

```mermaid
flowchart LR
    IN([📥 Input]) --> A[Agent A<br/>Extract]
    A --> B[Agent B<br/>Transform]
    B --> C[Agent C<br/>Enrich]
    C --> OUT([📤 Résultat])
    
    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style A fill:#0984e3,color:#fff
    style B fill:#0984e3,color:#fff
    style C fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫⚫ Prod | **Complexité** : 🟢 Faible | **Coût** : 💰 Bas
> **Meilleur pour** : Pipelines ETL, content creation, preprocessing

---

## 2 — Router

```mermaid
flowchart TD
    IN([📥 Input]) --> R{{"🔀 Router<br/>(classifier)"}}
    R -->|"intent: code"| A[🖥️ Agent Code]
    R -->|"intent: texte"| B[📝 Agent Texte]
    R -->|"intent: data"| C[📊 Agent Data]
    
    A --> OUT([📤 Résultat])
    B --> OUT
    C --> OUT

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style R fill:#fdcb6e,color:#000
    style A fill:#0984e3,color:#fff
    style B fill:#0984e3,color:#fff
    style C fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫⚫ Prod | **Complexité** : 🟢 Faible | **Coût** : 💰 Bas
> **Meilleur pour** : Chatbots multi-compétences, triage, API gateways

---

## 3 — Retry / Self-Correction

```mermaid
flowchart TD
    IN([📥 Input]) --> A[🧠 Agent<br/>Génère output]
    A --> V{{"✅ Validateur<br/>(tests, schema, rules)"}}
    V -->|"❌ Échec"| A
    V -->|"✅ Succès"| OUT([📤 Résultat])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style A fill:#0984e3,color:#fff
    style V fill:#fdcb6e,color:#000
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟡 Moyen | **Coût** : 💰💰
> **Meilleur pour** : Code gen + tests, JSON validation, SQL gen

---

## 4 — Orchestrator → Workers

```mermaid
flowchart TD
    IN([📥 Tâche]) --> O[🎯 Orchestrateur<br/>Décompose]
    O --> W1[⚙️ Worker A<br/>Backend]
    O --> W2[⚙️ Worker B<br/>Frontend]
    O --> W3[⚙️ Worker C<br/>Tests]
    W1 --> AGG[🔗 Agrégation]
    W2 --> AGG
    W3 --> AGG
    AGG --> OUT([📤 Résultat])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style O fill:#e17055,color:#fff
    style W1 fill:#0984e3,color:#fff
    style W2 fill:#0984e3,color:#fff
    style W3 fill:#0984e3,color:#fff
    style AGG fill:#6c5ce7,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫⚫ Prod | **Complexité** : 🟡 Moyen | **Coût** : 💰💰
> **Meilleur pour** : Multi-compétences, Claude Code subagents, Sentinel pipeline

---

## 5 — Pipeline Parallèle

```mermaid
flowchart TD
    IN([📥 Input]) --> FO[📤 Fan-out]
    FO --> A[Agent A]
    FO --> B[Agent B]
    FO --> C[Agent C]
    A --> FI[📥 Fan-in<br/>Agrégateur]
    B --> FI
    C --> FI
    FI --> OUT([📤 Résultat])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style FO fill:#fdcb6e,color:#000
    style FI fill:#6c5ce7,color:#fff
    style A fill:#0984e3,color:#fff
    style B fill:#0984e3,color:#fff
    style C fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟡 Moyen | **Coût** : 💰💰
> **Meilleur pour** : Security scanning multi-outils, analyses concurrentielles

---

## 6 — Supervisor / Evaluator

```mermaid
flowchart TD
    IN([📥 Input]) --> W[⚙️ Worker<br/>Produit]
    W --> S{{"👨‍⚖️ Supervisor<br/>Évalue"}}
    S -->|"🔄 Révise"| W
    S -->|"✅ Approuvé"| OUT([📤 Résultat])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style W fill:#0984e3,color:#fff
    style S fill:#e17055,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟡 Moyen | **Coût** : 💰💰
> **Meilleur pour** : Quality gate, code review auto, validation contenu sensible

---

## 7 — Adversarial

```mermaid
flowchart TD
    IN([📥 Input]) --> P[💡 Proposant<br/>Génère solution]
    P --> C[😈 Critique<br/>Devil's Advocate]
    C -->|"🔄 Contre-arguments"| P
    C -->|"✅ Convergence"| OUT([📤 Résultat robuste])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style P fill:#0984e3,color:#fff
    style C fill:#e94560,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟠 Élevé | **Coût** : 💰💰💰
> **Meilleur pour** : Sécurité, specs critiques, threat modeling — **Pattern Sentinel**

---

## 8 — Debate / Multi-Perspective

```mermaid
flowchart TD
    IN([📥 Input]) --> A[🅰️ Agent A<br/>Perspective 1]
    IN --> B[🅱️ Agent B<br/>Perspective 2]
    IN --> C[🅲 Agent C<br/>Perspective 3]
    A --> J{{"⚖️ Juge / Vote"}}
    B --> J
    C --> J
    J --> OUT([📤 Meilleure réponse])

    A -.->|"Rounds<br/>optionnels"| B
    B -.-> C
    C -.-> A

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style A fill:#0984e3,color:#fff
    style B fill:#0984e3,color:#fff
    style C fill:#0984e3,color:#fff
    style J fill:#e17055,color:#fff
```

> **Maturité** : ⚫⚫⚫ Mature | **Complexité** : 🟠 Élevé | **Coût** : 💰💰💰
> **Meilleur pour** : Décisions stratégiques, ADR, diagnostic multi-experts

---

## 9 — Specialist Swarm

```mermaid
flowchart TD
    A[🔐 Agent Sécu] <-->|peer| B[💻 Agent Dev]
    B <-->|peer| C[🔧 Agent Ops]
    C <-->|peer| D[🧪 Agent Test]
    D <-->|peer| A
    A <-->|peer| C
    B <-->|peer| D

    style A fill:#e94560,color:#fff
    style B fill:#0984e3,color:#fff
    style C fill:#00b894,color:#fff
    style D fill:#fdcb6e,color:#000
```

> **Maturité** : ⚫⚫⚫ Mature | **Complexité** : 🔴 Très élevé | **Coût** : Variable
> **Meilleur pour** : Recherche exploratoire, systèmes autonomes

---

## 10 — MapReduce

```mermaid
flowchart TD
    DATA[(📦 Données)] --> MAP[🗂️ MAP<br/>Découpe en chunks]
    MAP --> W1[⚙️ Worker chunk 1]
    MAP --> W2[⚙️ Worker chunk 2]
    MAP --> W3[⚙️ Worker chunk 3]
    W1 --> RED[📊 REDUCE<br/>Synthèse]
    W2 --> RED
    W3 --> RED
    RED --> OUT([📤 Résultat consolidé])

    style DATA fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style MAP fill:#fdcb6e,color:#000
    style RED fill:#6c5ce7,color:#fff
    style W1 fill:#0984e3,color:#fff
    style W2 fill:#0984e3,color:#fff
    style W3 fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟡 Moyen | **Coût** : 💰💰
> **Meilleur pour** : Résumé de docs longs, audit de codebase, analyse de logs

---

## 11 — Plan → Execute → Verify

```mermaid
flowchart TD
    IN([📥 Input]) --> P[🧠 Planner<br/>Décompose & stratégie]
    P --> E[⚡ Executor<br/>Implémente]
    E --> V{{"🔍 Verifier<br/>Audit & tests"}}
    V -->|"❌ Re-plan"| P
    V -->|"✅ Validé"| OUT([📤 Résultat vérifié])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style P fill:#6c5ce7,color:#fff
    style E fill:#0984e3,color:#fff
    style V fill:#e17055,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟠 Élevé | **Coût** : 💰💰💰
> **Meilleur pour** : Code production, IaC, data pipelines — **Pattern Sentinel**

---

## 12 — Reflexion

```mermaid
flowchart TD
    IN([📥 Input]) --> GEN[🧠 Generate<br/>Draft]
    GEN --> CRIT[🔎 Self-Critique<br/>Évalue son output]
    CRIT -->|"🔄 Amélioration<br/>+ critique"| GEN
    CRIT -->|"✅ Qualité OK<br/>ou max iters"| OUT([📤 Résultat affiné])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style GEN fill:#0984e3,color:#fff
    style CRIT fill:#e17055,color:#fff
```

> **Maturité** : ⚫⚫⚫ Mature | **Complexité** : 🟡 Moyen | **Coût** : 💰💰💰
> **Meilleur pour** : Raisonnement mathématique, rédaction itérative, prompt engineering

---

## 13 — ReAct

```mermaid
flowchart TD
    IN([📥 Input]) --> T1[🧠 Thought<br/>Raisonnement]
    T1 --> A1[🔧 Action<br/>Tool call]
    A1 --> O1[👁️ Observation<br/>Résultat]
    O1 --> T2[🧠 Thought<br/>Analyse]
    T2 -->|"Besoin de plus"| A2[🔧 Action]
    A2 --> O2[👁️ Observation]
    O2 --> T3[🧠 Thought]
    T2 -->|"Suffisant"| OUT([📤 Réponse])
    T3 --> OUT

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style T1 fill:#6c5ce7,color:#fff
    style T2 fill:#6c5ce7,color:#fff
    style T3 fill:#6c5ce7,color:#fff
    style A1 fill:#0984e3,color:#fff
    style A2 fill:#0984e3,color:#fff
    style O1 fill:#fdcb6e,color:#000
    style O2 fill:#fdcb6e,color:#000
```

> **Maturité** : ⚫⚫⚫⚫⚫ Prod | **Complexité** : 🟢 Faible | **Coût** : 💰💰
> **Meilleur pour** : Tout agent tool-use — **Le pattern de base de Claude Code**

---

## 14 — LATS

```mermaid
flowchart TD
    IN([📥 Input]) --> ROOT[🌳 Root]
    ROOT --> BA[Branch A]
    ROOT --> BB[Branch B]
    BA --> A1[A.1 ❌<br/>Score: 0.3]
    BA --> A2[A.2 ⭐<br/>Score: 0.7]
    BB --> B1[B.1 ❌<br/>Score: 0.2]
    BB --> B2[B.2 ⭐⭐<br/>Score: 0.9]
    
    A1 -.->|"backtrack"| BA
    B1 -.->|"backtrack"| BB
    B2 --> OUT([📤 ★ Best global])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style ROOT fill:#e17055,color:#fff
    style BA fill:#0984e3,color:#fff
    style BB fill:#0984e3,color:#fff
    style A1 fill:#636e72,color:#fff
    style A2 fill:#00b894,color:#fff
    style B1 fill:#636e72,color:#fff
    style B2 fill:#00cec9,color:#fff
```

> **Maturité** : ⚫⚫ Recherche | **Complexité** : 🔴 Très élevé | **Coût** : 💰💰💰💰
> **Meilleur pour** : Problèmes combinatoires, puzzles algorithmiques

---

## 15 — Hierarchical Multi-Agent

```mermaid
flowchart TD
    META[🏢 Méta-Orchestrateur] --> OA[📦 Orchestr. Backend]
    META --> OB[📦 Orchestr. Frontend]
    META --> OC[📦 Orchestr. DevOps]
    
    OA --> W1[⚙️ W1]
    OA --> W2[⚙️ W2]
    OB --> W3[⚙️ W3]
    OB --> W4[⚙️ W4]
    OC --> W5[⚙️ W5]
    OC --> W6[⚙️ W6]

    style META fill:#e17055,color:#fff
    style OA fill:#6c5ce7,color:#fff
    style OB fill:#6c5ce7,color:#fff
    style OC fill:#6c5ce7,color:#fff
    style W1 fill:#0984e3,color:#fff
    style W2 fill:#0984e3,color:#fff
    style W3 fill:#0984e3,color:#fff
    style W4 fill:#0984e3,color:#fff
    style W5 fill:#0984e3,color:#fff
    style W6 fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫ Mature | **Complexité** : 🔴 Très élevé | **Coût** : 💰💰💰
> **Meilleur pour** : Monorepo migration, ERP automation, multi-product release

---

## 16 — Guardian Agent

```mermaid
flowchart LR
    subgraph PROD["🏭 Production Zone"]
        A[Agent A] --> B[Agent B] --> C[Agent C]
    end
    
    A -.-> G
    B -.-> G
    C -.-> G
    
    G{{"🛡️ GUARDIAN<br/>👁️ Reviewer<br/>📡 Monitor<br/>🚫 Protector"}}
    
    G -->|"✅ Pass"| OK([Continue])
    G -->|"❌ Block"| ALERT([🚨 Alerte])
    G -->|"🔄 Corrige"| RETRY([Retry])

    style PROD fill:#1a1a2e,color:#fff
    style G fill:#e94560,color:#fff
    style OK fill:#00b894,color:#fff
    style ALERT fill:#d63031,color:#fff
    style RETRY fill:#fdcb6e,color:#000
```

> **Maturité** : ⚫⚫⚫ Émergent→Prod | **Complexité** : 🟡 Moyen | **Coût** : 💰💰
> **Meilleur pour** : Gouvernance, sécurité, conformité — **Hot pattern 2025-2026**

---

## 17 — Meta-Guardian

```mermaid
flowchart TD
    subgraph AGENTS["🏭 Agents de production"]
        A1[Agent] --> A2[Agent] --> A3[Agent]
    end
    
    AGENTS --> G[🛡️ Guardian Agent]
    G --> MG[🛡️🛡️ Meta-Guardian<br/>Supervise le Guardian<br/>Immutable logs<br/>Drift detection]
    
    MG -.->|"Audit"| G
    
    style AGENTS fill:#1a1a2e,color:#fff
    style G fill:#e94560,color:#fff
    style MG fill:#d63031,color:#fff
```

> **Maturité** : ⚫⚫ Recherche | **Complexité** : 🔴 Très élevé | **Coût** : 💰💰💰
> **Meilleur pour** : Conformité AI Act, systèmes critiques — *Quis custodiet ipsos custodes?*

---

## 18 — Plan-Execute Cost Split

```mermaid
flowchart LR
    IN([📥 Input]) --> PLAN["🧠 PLANNER<br/>Modèle Frontier<br/>(Opus)"]
    PLAN -->|"Plan détaillé"| EXEC["⚡ EXECUTOR<br/>Modèle Cheap<br/>(Haiku)"]
    EXEC --> OUT([📤 Résultat])
    
    PLAN -.->|"💰 Coût élevé<br/>mais 1 seul call"| PLAN
    EXEC -.->|"💰 Coût bas<br/>× N sous-tâches"| EXEC

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style PLAN fill:#6c5ce7,color:#fff
    style EXEC fill:#00b894,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟡 Moyen | **Coût** : 💰 Bas (−90%)
> **Meilleur pour** : Pipelines à fort volume, batch processing, optimisation budget

---

## 19 — Handoff

```mermaid
flowchart LR
    IN([📥 Input]) --> A[🌐 Agent A<br/>Généraliste]
    A -->|"Transfert contexte<br/>+ contrôle"| B[🎯 Agent B<br/>Spécialiste]
    B --> OUT([📤 Résultat])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style A fill:#636e72,color:#fff
    style B fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟢 Faible | **Coût** : 💰 Bas
> **Meilleur pour** : Escalade support, transition entre phases, bascule chatbot

---

## 20 — Event-Driven

```mermaid
flowchart TD
    subgraph BUS["📡 EVENT BUS"]
        E1([code.pushed])
        E2([test.failed])
        E3([deploy.ready])
    end
    
    A[💻 Agent Code] -->|publish| E1
    E1 -->|subscribe| B[🧪 Agent Test]
    B -->|publish| E2
    B -->|publish| E3
    E2 -->|subscribe| A
    E3 -->|subscribe| C[🚀 Agent Deploy]

    style BUS fill:#1a1a2e,color:#fff
    style A fill:#0984e3,color:#fff
    style B fill:#fdcb6e,color:#000
    style C fill:#00b894,color:#fff
    style E1 fill:#6c5ce7,color:#fff
    style E2 fill:#e94560,color:#fff
    style E3 fill:#00b894,color:#fff
```

> **Maturité** : ⚫⚫⚫ Émergent | **Complexité** : 🔴 Très élevé | **Coût** : Variable
> **Meilleur pour** : CI/CD intelligent, SOAR security, infra autonome

---

## 21 — ADW

```mermaid
flowchart TD
    DOCS[(📄 Documents<br/>PDF, DOCX, etc.)] --> ING[📥 Ingestion<br/>+ Parsing]
    ING --> RET[🔍 Retrieval<br/>Vector + Hybrid]
    
    subgraph AGENTS["🤖 Agentic Orchestration"]
        EXT[🔍 Agent Extraction]
        STR[📊 Agent Structuration]
        VAL[✅ Agent Validation]
        SYN[📝 Agent Synthèse]
        EXT --> STR --> VAL --> SYN
    end
    
    RET --> AGENTS
    SYN --> OUT([📤 Structured Output])

    style DOCS fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style AGENTS fill:#1a1a2e,color:#fff
    style EXT fill:#0984e3,color:#fff
    style STR fill:#0984e3,color:#fff
    style VAL fill:#e17055,color:#fff
    style SYN fill:#6c5ce7,color:#fff
```

> **Maturité** : ⚫⚫⚫ Émergent | **Complexité** : 🟠 Élevé | **Coût** : 💰💰💰
> **Meilleur pour** : Sentinel findings, contract analysis, regulatory compliance

---

## 22 — Puppeteer Swarm

```mermaid
flowchart TD
    IN([📥 Tâche]) --> P[🎭 PUPPETEER<br/>Choisit dynamiquement]
    P -->|"besoin recherche"| R[🔬 Chercheur]
    P -->|"besoin code"| C[💻 Codeur]
    P -->|"besoin validation"| V[✅ Valideur]
    
    R -->|"résultat"| P
    C -->|"résultat"| P
    V -->|"résultat"| P
    
    P -->|"terminé"| OUT([📤 Résultat])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style P fill:#e17055,color:#fff
    style R fill:#0984e3,color:#fff
    style C fill:#0984e3,color:#fff
    style V fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟠 Élevé | **Coût** : 💰💰💰
> **Meilleur pour** : Claude Code multi-agent, IDE agents, DevSecOps

---

## 23 — HITL

```mermaid
flowchart TD
    IN([📥 Input]) --> A[🤖 Agent<br/>Travaille]
    A --> CP{{"🚦 CHECKPOINT"}}
    CP --> H[👤 Humain]
    H -->|"✅ Approuve"| NEXT[⏩ Suite pipeline]
    H -->|"✏️ Modifie"| A
    H -->|"❌ Rejette"| STOP([🛑 Stop])

    style IN fill:#2d3436,color:#fff
    style STOP fill:#d63031,color:#fff
    style CP fill:#fdcb6e,color:#000
    style H fill:#e17055,color:#fff
    style A fill:#0984e3,color:#fff
    style NEXT fill:#00b894,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫⚫ Prod | **Complexité** : 🟢 Faible | **Coût** : 💰 Bas
> **Meilleur pour** : Toute action irréversible — **Pattern universel**

---

## 24 — Blackboard

```mermaid
flowchart TD
    subgraph BB["📋 BLACKBOARD<br/>(Shared Knowledge Base)"]
        STATE[("Faits, hypothèses,<br/>résultats partiels")]
    end
    
    A[📊 Agent Data] -->|write| STATE
    STATE -->|read| B[🔎 Agent Analyst]
    B -->|write| STATE
    STATE -->|read| C[📝 Agent Synth]
    C -->|write| STATE
    STATE -->|read| A

    style BB fill:#1a1a2e,color:#fff
    style STATE fill:#6c5ce7,color:#fff
    style A fill:#0984e3,color:#fff
    style B fill:#0984e3,color:#fff
    style C fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫ Mature | **Complexité** : 🟡 Moyen | **Coût** : 💰💰
> **Meilleur pour** : Diagnostic collaboratif, monitoring multi-sources, incident response

---

## 25 — Market-Based

```mermaid
flowchart TD
    TASK([📋 Tâche]) --> AUC[📢 Auctioneer<br/>Broadcast]
    AUC --> A["Agent A<br/>Bid: 0.85"]
    AUC --> B["Agent B<br/>Bid: 0.72"]
    AUC --> C["Agent C<br/>Bid: 0.91 ⭐"]
    
    A -->|bid| SEL{{"🏆 Sélection<br/>Meilleur bid"}}
    B -->|bid| SEL
    C -->|bid| SEL
    
    SEL --> WIN[✅ Agent C exécute]
    WIN --> OUT([📤 Résultat])

    style TASK fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style AUC fill:#fdcb6e,color:#000
    style SEL fill:#e17055,color:#fff
    style A fill:#636e72,color:#fff
    style B fill:#636e72,color:#fff
    style C fill:#00b894,color:#fff
    style WIN fill:#00b894,color:#fff
```

> **Maturité** : ⚫⚫ Émergent | **Complexité** : 🔴 Très élevé | **Coût** : 💰💰💰
> **Meilleur pour** : Allocation dynamique, load balancing, fleet hétérogène

---

## 26 — Agent-as-Tool

```mermaid
flowchart TD
    IN([📥 Input]) --> MAIN[🧠 Agent Principal]
    
    MAIN -->|"tool call"| T1[🔧 web_search]
    MAIN -->|"tool call"| T2[🔧 execute_code]
    MAIN -->|"tool call"| T3["🤖 agent_security_review()<br/>(Agent encapsulé)"]
    MAIN -->|"tool call"| T4["🤖 agent_sql_expert()<br/>(Agent encapsulé)"]
    
    T1 -->|return| MAIN
    T2 -->|return| MAIN
    T3 -->|return| MAIN
    T4 -->|return| MAIN
    
    MAIN --> OUT([📤 Résultat])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style MAIN fill:#e17055,color:#fff
    style T1 fill:#0984e3,color:#fff
    style T2 fill:#0984e3,color:#fff
    style T3 fill:#6c5ce7,color:#fff
    style T4 fill:#6c5ce7,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟢 Faible | **Coût** : 💰💰
> **Meilleur pour** : Composition modulaire, micro-services agents — **Pattern OpenAI SDK**

---

## 27 — Dynamic Spawning

```mermaid
flowchart TD
    IN([📥 Input<br/>Domaine inconnu]) --> O[🧠 Orchestrateur]
    O -->|"Pas de spécialiste<br/>pour ce domaine"| GEN[⚙️ Génère prompt<br/>spécialisé]
    GEN --> SPAWN["🆕 Agent Temporaire<br/>Spécialiste auto-généré"]
    SPAWN --> RESULT[📤 Résultat]
    SPAWN -->|"💀 Détruit<br/>après usage"| DEAD([♻️ Recyclé])
    RESULT --> OUT([📤 Résultat final])

    style IN fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style O fill:#e17055,color:#fff
    style GEN fill:#fdcb6e,color:#000
    style SPAWN fill:#00cec9,color:#fff
    style DEAD fill:#636e72,color:#fff
```

> **Maturité** : ⚫⚫⚫ Émergent | **Complexité** : 🟠 Élevé | **Coût** : Variable
> **Meilleur pour** : Large spectre de domaines, prototypage, surge staffing

---

## 28 — Round Robin

```mermaid
sequenceDiagram
    participant Input
    participant A as 🅰️ Agent A
    participant B as 🅱️ Agent B
    participant C as 🅲 Agent C
    
    Input->>A: Tâche initiale
    
    rect rgb(26, 26, 46)
        Note over A,C: Boucle Round Robin
        A->>B: Tour 1 → Output A
        B->>C: Tour 2 → Output A+B
        C->>A: Tour 3 → Output A+B+C
        A->>B: Tour 4 → Raffinement
        B->>C: Tour 5 → Raffinement
    end
    
    C-->>Input: ✅ Consensus ou max rounds
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟢 Faible | **Coût** : 💰💰💰
> **Meilleur pour** : Brainstorming structuré, revue collaborative, AutoGen GroupChat

---

## 29 — Agentic RAG

```mermaid
flowchart TD
    Q([📥 Query]) --> AGENT[🧠 Agent<br/>Orchestre le retrieval]
    
    AGENT -->|"decide"| VS[🔍 Vector Search]
    AGENT -->|"decide"| SQL[🔍 SQL Query]
    AGENT -->|"decide"| WEB[🔍 Web Search]
    
    VS -->|results| AGENT
    SQL -->|results| AGENT
    WEB -->|results| AGENT
    
    AGENT -->|"Suffisant ?"| CHECK{{"🤔 Assez<br/>d'info ?"}}
    CHECK -->|"❌ Non"| AGENT
    CHECK -->|"✅ Oui"| GEN[📝 Génère réponse<br/>grounded]
    GEN --> OUT([📤 Réponse sourcée])

    style Q fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style AGENT fill:#e17055,color:#fff
    style VS fill:#0984e3,color:#fff
    style SQL fill:#0984e3,color:#fff
    style WEB fill:#0984e3,color:#fff
    style CHECK fill:#fdcb6e,color:#000
    style GEN fill:#6c5ce7,color:#fff
```

> **Maturité** : ⚫⚫⚫⚫ Prod | **Complexité** : 🟡 Moyen | **Coût** : 💰💰
> **Meilleur pour** : Knowledge base Q&A, Sentinel findings, legal research — **Nouveau standard RAG**

---

## 30 — Memory-Augmented

```mermaid
flowchart TD
    subgraph AGENT["🧠 Agent"]
        WM["💭 Working Memory<br/>Context window actif<br/>~128K tokens"]
        MM["📝 Main Memory<br/>Résumés récents<br/>Faits clés extraits"]
        AM["🗄️ Archive Memory<br/>Vector store<br/>Tout l'historique"]
        
        WM -->|overflow| MM
        MM -->|archive| AM
        AM -->|retrieval| WM
        MM -->|recall| WM
    end

    style AGENT fill:#1a1a2e,color:#fff
    style WM fill:#e94560,color:#fff
    style MM fill:#6c5ce7,color:#fff
    style AM fill:#0984e3,color:#fff
```

> **Maturité** : ⚫⚫⚫ Émergent | **Complexité** : 🟠 Élevé | **Coût** : 💰💰
> **Meilleur pour** : Assistants long terme, **NeuroFlux**, agents sur monorepo

---

## Pipeline Sentinel — Mapping complet

```mermaid
flowchart TD
    INPUT([📥 User Story]) --> SV["✅ Spec-Validator<br/>#6 Supervisor"]
    SV --> DA["😈 Devil-Advocate<br/>#7 Adversarial"]
    DA -->|"🔄 Itération"| SV
    DA -->|"✅ Convergé"| IMPL
    
    subgraph IMPL["⚡ Implémentation #5 Parallèle"]
        IB[💻 Implementer<br/>Backend]
        IF[🎨 Implementer<br/>Frontend]
    end
    
    IMPL --> PA["🔍 Post-Auditor<br/>#11 Verify"]
    PA -->|"❌ Rejet"| IMPL
    PA -->|"✅ OK"| SW["📝 Story-Writer<br/>#1 Chain final"]
    SW --> OUT([📤 Livrable])

    style INPUT fill:#2d3436,color:#fff
    style OUT fill:#00b894,color:#fff
    style SV fill:#6c5ce7,color:#fff
    style DA fill:#e94560,color:#fff
    style IB fill:#0984e3,color:#fff
    style IF fill:#0984e3,color:#fff
    style PA fill:#e17055,color:#fff
    style SW fill:#00b894,color:#fff
```

---

> **Note** : Tous les diagrammes sont rendus nativement dans Obsidian (Settings → Core plugins → Mermaid). Dernière mise à jour : Avril 2026.
