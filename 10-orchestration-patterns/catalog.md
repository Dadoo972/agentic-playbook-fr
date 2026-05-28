# 🧠 Patterns d'orchestration d'agents IA — Guide complet

> **Version** : 3.0 — Avril 2026 (30 patterns)
> **Auteur** : Damien × Claude
> **Contexte** : Référence Obsidian pour l'architecture de systèmes multi-agents
> **Tags** : #deep #agentic #architecture #patterns

---

## 📋 Table des matières

- [[#Matrice de synthèse globale]]
- [[#Matrice de décision rapide]]
- [[#1 — Chain (Séquentiel)]]
- [[#2 — Router (Dispatch conditionnel)]]
- [[#3 — Retry / Self-Correction]]
- [[#4 — Orchestrator → Workers]]
- [[#5 — Pipeline Parallèle (Fan-out / Fan-in)]]
- [[#6 — Supervisor / Evaluator]]
- [[#7 — Adversarial (Devil's Advocate)]]
- [[#8 — Debate / Multi-Perspective]]
- [[#9 — Specialist Swarm (Peer-to-Peer)]]
- [[#10 — MapReduce]]
- [[#11 — Plan → Execute → Verify]]
- [[#12 — Reflexion]]
- [[#13 — ReAct (Reason + Act)]]
- [[#14 — LATS (Language Agent Tree Search)]]
- [[#15 — Hierarchical Multi-Agent]]
- [[#16 — Guardian Agent]]
- [[#17 — Meta-Guardian (Guards for Guards)]]
- [[#18 — Plan-and-Execute Cost Split]]
- [[#19 — Handoff Pattern]]
- [[#20 — Event-Driven Multi-Agent]]
- [[#21 — Agentic Document Workflows (ADW)]]
- [[#22 — Puppeteer + Specialist Swarm]]
- [[#23 — Human-in-the-Loop (HITL)]]
- [[#24 — Blackboard (Shared State)]]
- [[#25 — Market-Based / Competitive Bidding]]
- [[#26 — Agent-as-Tool]]
- [[#27 — Dynamic Agent Spawning]]
- [[#28 — Round Robin]]
- [[#29 — Agentic RAG]]
- [[#30 — Memory-Augmented Agent (Tiered Memory)]]
- [[#Frameworks vs Patterns — Matrice de couverture]]
- [[#Glossaire]]

---

## Matrice de synthèse globale

| # | Pattern | Maturité | Complexité | Coût tokens | Qualité output | Latence | Meilleur pour |
|---|---------|----------|------------|-------------|---------------|---------|---------------|
| 1 | Chain | ⚫⚫⚫⚫⚫ Prod | 🟢 Faible | 💰 Bas | ⭐⭐ | 🟢 Faible | Pipelines linéaires |
| 2 | Router | ⚫⚫⚫⚫⚫ Prod | 🟢 Faible | 💰 Bas | ⭐⭐⭐ | 🟢 Faible | Dispatch vers spécialistes |
| 3 | Self-Correction | ⚫⚫⚫⚫ Prod | 🟡 Moyen | 💰💰 Moyen | ⭐⭐⭐⭐ | 🟡 Moyen | Fiabilité sans infra lourde |
| 4 | Orchestrator/Workers | ⚫⚫⚫⚫⚫ Prod | 🟡 Moyen | 💰💰 Moyen | ⭐⭐⭐⭐ | 🟡 Moyen | Standard multi-agent |
| 5 | Pipeline Parallèle | ⚫⚫⚫⚫ Prod | 🟡 Moyen | 💰💰 Moyen | ⭐⭐⭐⭐ | 🟢 Faible* | Tâches indépendantes |
| 6 | Supervisor/Evaluator | ⚫⚫⚫⚫ Prod | 🟡 Moyen | 💰💰 Moyen | ⭐⭐⭐⭐ | 🟡 Moyen | Quality gate |
| 7 | Adversarial | ⚫⚫⚫⚫ Prod | 🟠 Élevé | 💰💰💰 Élevé | ⭐⭐⭐⭐⭐ | 🔴 Élevé | Robustesse critique |
| 8 | Debate | ⚫⚫⚫ Mature | 🟠 Élevé | 💰💰💰 Élevé | ⭐⭐⭐⭐⭐ | 🔴 Élevé | Consensus multi-perspective |
| 9 | Specialist Swarm | ⚫⚫⚫ Mature | 🔴 Très élevé | 💰💰💰 Variable | ⭐⭐⭐⭐ | 🟡 Variable | Problèmes émergents |
| 10 | MapReduce | ⚫⚫⚫⚫ Prod | 🟡 Moyen | 💰💰 Moyen | ⭐⭐⭐ | 🟢 Faible* | Données volumineuses |
| 11 | Plan→Execute→Verify | ⚫⚫⚫⚫ Prod | 🟠 Élevé | 💰💰💰 Élevé | ⭐⭐⭐⭐⭐ | 🔴 Élevé | Code production |
| 12 | Reflexion | ⚫⚫⚫ Mature | 🟡 Moyen | 💰💰💰 Élevé | ⭐⭐⭐⭐⭐ | 🔴 Élevé | Auto-amélioration |
| 13 | ReAct | ⚫⚫⚫⚫⚫ Prod | 🟢 Faible | 💰💰 Moyen | ⭐⭐⭐⭐ | 🟡 Moyen | Tool-use standard |
| 14 | LATS | ⚫⚫ Recherche | 🔴 Très élevé | 💰💰💰💰 Très élevé | ⭐⭐⭐⭐⭐ | 🔴 Très élevé | Problèmes combinatoires |
| 15 | Hierarchical | ⚫⚫⚫ Mature | 🔴 Très élevé | 💰💰💰 Élevé | ⭐⭐⭐⭐ | 🟡 Moyen | Projets enterprise |
| 16 | Guardian Agent | ⚫⚫⚫ Émergent→Prod | 🟡 Moyen | 💰💰 Moyen | N/A (sécu) | 🟢 Faible | Gouvernance, sécurité |
| 17 | Meta-Guardian | ⚫⚫ Recherche | 🔴 Très élevé | 💰💰💰 Élevé | N/A (sécu) | 🟡 Moyen | Oversight récursif |
| 18 | Plan-Execute Split | ⚫⚫⚫⚫ Prod | 🟡 Moyen | 💰 Bas** | ⭐⭐⭐⭐ | 🟡 Moyen | Optimisation coût |
| 19 | Handoff | ⚫⚫⚫⚫ Prod | 🟢 Faible | 💰 Bas | ⭐⭐⭐ | 🟢 Faible | Spécialisation simple |
| 20 | Event-Driven | ⚫⚫⚫ Émergent | 🔴 Très élevé | 💰💰 Variable | ⭐⭐⭐⭐ | 🟢 Faible* | Systèmes réactifs |
| 21 | ADW | ⚫⚫⚫ Émergent | 🟠 Élevé | 💰💰💰 Élevé | ⭐⭐⭐⭐ | 🟡 Moyen | Knowledge work |
| 22 | Puppeteer Swarm | ⚫⚫⚫⚫ Prod | 🟠 Élevé | 💰💰💰 Élevé | ⭐⭐⭐⭐⭐ | 🟡 Moyen | Codebase complexe |
| 23 | HITL | ⚫⚫⚫⚫⚫ Prod | 🟢 Faible | 💰 Bas | ⭐⭐⭐⭐⭐ | 🔴 Humain | Décisions critiques |
| 24 | Blackboard | ⚫⚫⚫ Mature | 🟡 Moyen | 💰💰 Moyen | ⭐⭐⭐⭐ | 🟡 Moyen | Résolution collaborative |
| 25 | Market-Based | ⚫⚫ Émergent | 🔴 Très élevé | 💰💰💰 Élevé | ⭐⭐⭐⭐ | 🟡 Variable | Allocation optimale |
| 26 | Agent-as-Tool | ⚫⚫⚫⚫ Prod | 🟢 Faible | 💰💰 Moyen | ⭐⭐⭐⭐ | 🟢 Faible | Composition modulaire |
| 27 | Dynamic Spawning | ⚫⚫⚫ Émergent | 🟠 Élevé | 💰💰💰 Variable | ⭐⭐⭐⭐ | 🟡 Moyen | Domaines inconnus a priori |
| 28 | Round Robin | ⚫⚫⚫⚫ Prod | 🟢 Faible | 💰💰💰 Élevé | ⭐⭐⭐⭐ | 🔴 Élevé | Raffinement itératif |
| 29 | Agentic RAG | ⚫⚫⚫⚫ Prod | 🟡 Moyen | 💰💰 Moyen | ⭐⭐⭐⭐⭐ | 🟡 Moyen | Knowledge-grounded tasks |
| 30 | Memory-Augmented | ⚫⚫⚫ Émergent | 🟠 Élevé | 💰💰 Moyen | ⭐⭐⭐⭐⭐ | 🟡 Moyen | Contexte long terme |

> \* Faible grâce au parallélisme
> \*\* Le gain de coût est le but du pattern

---

## Matrice de décision rapide

```
Tu as besoin de quoi ?
│
├─ Workflow simple et linéaire ?
│   └─→ #1 Chain
│
├─ Router vers des spécialistes ?
│   └─→ #2 Router ou #19 Handoff
│
├─ Améliorer la qualité d'un output ?
│   ├─ Auto-correction autonome → #3 Self-Correction / #12 Reflexion
│   ├─ Validation par un juge  → #6 Supervisor / Evaluator
│   └─ Opposition critique     → #7 Adversarial
│
├─ Orchestrer plusieurs agents ?
│   ├─ Hiérarchie simple   → #4 Orchestrator/Workers
│   ├─ Hiérarchie profonde → #15 Hierarchical
│   ├─ Peer-to-peer        → #9 Specialist Swarm
│   └─ Event-driven        → #20 Event-Driven
│
├─ Traiter des données volumineuses ?
│   ├─ Chunks indépendants → #10 MapReduce
│   └─ Tâches parallèles  → #5 Pipeline Parallèle
│
├─ Produire du code fiable ?
│   └─→ #11 Plan→Execute→Verify + #7 Adversarial
│
├─ Agent avec outils (tool-use) ?
│   └─→ #13 ReAct
│
├─ Problème combinatoire complexe ?
│   └─→ #14 LATS
│
├─ Sécurité / gouvernance ?
│   ├─ Supervision de flotte → #16 Guardian Agent
│   └─ Qui surveille le gardien ? → #17 Meta-Guardian
│
├─ Optimiser les coûts ?
│   └─→ #18 Plan-Execute Cost Split
│
├─ Traitement documentaire intelligent ?
│   └─→ #21 ADW
│
├─ Collaboration via état partagé ?
│   ├─ Tableau commun     → #24 Blackboard
│   ├─ Enchères / compétition → #25 Market-Based
│   └─ Tour par tour      → #28 Round Robin
│
├─ Composer des agents simplement ?
│   └─→ #26 Agent-as-Tool
│
├─ Domaine inconnu à l'avance ?
│   └─→ #27 Dynamic Agent Spawning
│
├─ Besoin de mémoire persistante ?
│   └─→ #30 Memory-Augmented Agent
│
├─ Retrieval + raisonnement + action ?
│   └─→ #29 Agentic RAG
│
└─ Décision critique / risque élevé ?
    └─→ #23 HITL + #8 Debate
```

---

## 1 — Chain (Séquentiel)

### Schéma
```
┌─────────┐    ┌─────────┐    ┌─────────┐    ┌──────────┐
│ Agent A  │───▶│ Agent B  │───▶│ Agent C  │───▶│ Résultat │
└─────────┘    └─────────┘    └─────────┘    └──────────┘
   Input          Transform       Enrich         Output
```

### Description
Le pattern le plus élémentaire. Chaque agent reçoit l'output du précédent, le transforme et le passe au suivant. Pas de branchement, pas de boucle.

### Avantages
- Trivial à implémenter et debugger
- Prévisible : le flux est déterministe
- Traçabilité totale de chaque étape
- Faible coût en tokens (un seul passage par agent)

### Inconvénients
- Aucune parallélisation possible
- Un agent défaillant bloque toute la chaîne
- Pas de mécanisme de correction
- La qualité est plafonnée par le maillon le plus faible

### Utilisation recommandée
- Pipelines ETL (Extract → Transform → Load)
- Workflows de content creation : Outline → Draft → Edit → Format
- Preprocessing de données avant analyse

### Popularité : ⭐⭐⭐⭐⭐
> Le "Hello World" de l'orchestration multi-agents. Tout le monde commence ici.

### Use cases
1. **Pipeline de blog** : Recherche → Rédaction → SEO optimization → Publication
2. **Traitement de CV** : Extraction texte → Parsing structuré → Scoring
3. **Pipeline CI/CD textuel** : Lint → Test generation → Code review

---

## 2 — Router (Dispatch conditionnel)

### Schéma
```
                    ┌─────────────┐
                 ┌─▶│ Spécialiste │
                 │  │    Code     │
┌────────┐    ┌──┴──┴──┐         │
│ Input  │───▶│ Router │         │
└────────┘    └──┬──┬──┘         │
                 │  │  ┌─────────────┐
                 │  └─▶│ Spécialiste │
                 │     │   Texte     │
                 │     └─────────────┘
                 │  ┌─────────────┐
                 └─▶│ Spécialiste │
                    │   Données   │
                    └─────────────┘
```

### Description
Un agent dispatcher analyse la requête entrante et la redirige vers l'agent le plus pertinent. Le routing peut être basé sur des règles, du NLP, ou un LLM classifier.

### Avantages
- Chaque spécialiste est optimisé pour son domaine
- Extensible : ajouter un spécialiste = ajouter une route
- Économique : un seul agent travaille par requête
- Latence faible (un seul hop de routing)

### Inconvénients
- Le router est un SPOF (Single Point of Failure)
- Erreur de routing = mauvais spécialiste = mauvais résultat
- Ne gère pas les requêtes multi-domaines
- Nécessite une bonne taxonomie des capacités

### Utilisation recommandée
- Chatbots multi-compétences (support technique vs commercial vs facturation)
- API gateways intelligents
- Systèmes de triage automatisé

### Popularité : ⭐⭐⭐⭐⭐
> Pattern fondamental. Implicite dans presque toute architecture multi-agents.

### Use cases
1. **Support client** : Router détecte l'intention → agent technique / agent billing / agent RH
2. **Assistant dev** : Analyse la question → agent Python / agent .NET / agent SQL
3. **Triage sécurité** : Alerte entrante → agent réseau / agent endpoint / agent identité

---

## 3 — Retry / Self-Correction

### Schéma
```
┌─────────┐    ┌──────────┐    ┌───────────┐
│  Input  │───▶│  Agent   │───▶│ Validateur│
└─────────┘    └──────────┘    └─────┬─────┘
                    ▲                │
                    │    ❌ Échec     │
                    └────────────────┘
                         │
                         │ ✅ Succès
                         ▼
                    ┌──────────┐
                    │ Résultat │
                    └──────────┘
```

### Description
L'agent génère un output, le valide (via règles, tests, ou LLM-as-judge), et se corrige en boucle jusqu'à validation ou max retries.

### Avantages
- Améliore la fiabilité sans ajouter d'agents
- Le validateur peut être déterministe (tests, regex, type-check)
- Simple à implémenter
- Coût incrémental contrôlable (max retries)

### Inconvénients
- Risque de boucle infinie sans garde-fous
- Chaque retry consomme des tokens
- L'agent peut tourner en rond sans amélioration
- Pas de perspective externe (l'agent corrige ses propres biais)

### Utilisation recommandée
- Génération de code avec exécution de tests
- Output structuré (JSON, XML) avec schema validation
- Tout contexte où la validation est automatisable

### Popularité : ⭐⭐⭐⭐
> Pattern implicite dans la plupart des agents de code. La base de la fiabilité.

### Use cases
1. **Génération SQL** : Query générée → exécutée → erreur → reformulation → re-test
2. **Code generation** : Code → tests unitaires → échec → correction → re-test
3. **JSON extraction** : Parse → schema validation → échec → re-prompt avec erreur

---

## 4 — Orchestrator → Workers

### Schéma
```
                    ┌──────────────┐
                 ┌─▶│  Worker A    │──┐
                 │  │  (Backend)   │  │
┌────────┐  ┌───┴──┴───┐         │  │  ┌────────────┐
│ Tâche  │─▶│Orchestrator│         │  ├─▶│ Agrégation │
└────────┘  └───┬──┬───┘         │  │  └────────────┘
                 │  │  ┌──────────────┐  │
                 │  └─▶│  Worker B    │──┘
                 │     │ (Frontend)   │
                 │     └──────────────┘
                 │  ┌──────────────┐  │
                 └─▶│  Worker C    │──┘
                    │   (Tests)    │
                    └──────────────┘
```

### Description
Un agent central (orchestrateur) décompose une tâche complexe en sous-tâches, les assigne à des workers spécialisés, puis agrège les résultats.

### Avantages
- Séparation claire des responsabilités
- Workers parallélisables
- Orchestrateur = point de contrôle unique
- Scalable (ajouter des workers)

### Inconvénients
- L'orchestrateur est un bottleneck et un SPOF
- Overhead de coordination
- La qualité de la décomposition conditionne tout
- Context passing entre orchestrateur et workers peut perdre de l'info

### Utilisation recommandée
- Projets multi-compétences (backend + frontend + tests)
- Tâches décomposables en sous-tâches indépendantes
- Équipes de code agents (Claude Code subagents)

### Popularité : ⭐⭐⭐⭐⭐
> **Le pattern dominant en production en 2025-2026.** Standard de facto pour le multi-agent.

### Use cases
1. **Pipeline Sentinel** : Orchestrateur → spec-validator + devil-advocate + implementers + auditor
2. **Feature development** : Orchestrateur → agent design + agent code + agent test + agent doc
3. **Rapport d'analyse** : Orchestrateur → agent data collection + agent analysis + agent rédaction

---

## 5 — Pipeline Parallèle (Fan-out / Fan-in)

### Schéma
```
                    ┌──────────┐
                 ┌─▶│ Agent A  │──┐
                 │  └──────────┘  │
┌────────┐  ┌───┴───┐            │  ┌────────────┐
│ Input  │─▶│Fan-out│            ├─▶│  Fan-in    │─▶ Résultat
└────────┘  └───┬───┘            │  │ (Agrégateur)│
                 │  ┌──────────┐  │  └────────────┘
                 ├─▶│ Agent B  │──┤
                 │  └──────────┘  │
                 │  ┌──────────┐  │
                 └─▶│ Agent C  │──┘
                    └──────────┘
```

### Description
Les agents travaillent en parallèle sur des sous-tâches indépendantes. Un agrégateur collecte et synthétise tous les outputs.

### Avantages
- Latence = max(agents) au lieu de sum(agents)
- Scalabilité horizontale parfaite
- Chaque agent travaille sans dépendance
- Idéal pour les batch operations

### Inconvénients
- Ne fonctionne que pour des tâches réellement indépendantes
- L'agrégation est non triviale (conflits, doublons)
- Consommation de tokens simultanée élevée
- Si un agent échoue, la stratégie de fallback est complexe

### Utilisation recommandée
- Analyse multi-source simultanée
- Tests parallèles sur différentes configurations
- Collecte d'information depuis plusieurs APIs

### Popularité : ⭐⭐⭐⭐
> Pattern mature et très utilisé dans les pipelines de données et d'analyse.

### Use cases
1. **Security scanning** : SAST + DAST + SCA + secrets scan en parallèle → rapport unifié
2. **Benchmark concurrentiel** : 5 agents analysent chacun un concurrent → synthèse
3. **Code review** : Agent style + agent sécu + agent perf + agent tests → verdict consolidé

---

## 6 — Supervisor / Evaluator

### Schéma
```
┌─────────┐    ┌──────────┐    ┌────────────┐
│  Input  │───▶│  Worker  │───▶│ Supervisor │
└─────────┘    └──────────┘    └─────┬──────┘
                    ▲                │
                    │   🔄 Révise    │
                    └────────────────┘
                         │
                         │ ✅ Approuvé
                         ▼
                    ┌──────────┐
                    │ Résultat │
                    └──────────┘
```

### Description
Variante de Self-Correction où le juge est un **agent séparé** du producteur. Le supervisor évalue, note, et renvoie des instructions de correction au worker.

### Avantages
- Séparation des préoccupations (production ≠ évaluation)
- Le supervisor peut avoir un prompt/modèle différent (plus critique)
- Réduit le biais d'auto-évaluation
- Traçabilité des évaluations

### Inconvénients
- Coût doublé (deux agents par itération)
- Le supervisor peut être trop strict ou trop laxiste
- La communication supervisor → worker peut manquer de spécificité
- Nombre d'itérations à plafonner

### Utilisation recommandée
- Quality gate avant production
- Code review automatisé
- Validation de contenu sensible (juridique, médical, financier)

### Popularité : ⭐⭐⭐⭐
> Pattern clé pour tout système qui ne peut pas se permettre d'envoyer un output sans validation.

### Use cases
1. **Code review** : Agent coder → Agent reviewer avec checklist qualité
2. **Rédaction juridique** : Agent rédacteur → Agent conformité
3. **Post-auditor Sentinel** : Vérifie que l'implémentation respecte la spec après le devil-advocate

---

## 7 — Adversarial (Devil's Advocate)

### Schéma
```
┌─────────┐    ┌───────────┐    ┌─────────────┐
│  Input  │───▶│ Proposant │───▶│   Critique  │
└─────────┘    └───────────┘    │(Devil's Adv)│
                    ▲           └──────┬──────┘
                    │                  │
                    │  🔄 Contre-      │
                    │  arguments       │
                    └──────────────────┘
                         │
                         │ Convergence
                         ▼
                    ┌──────────┐
                    │ Résultat │
                    │ robuste  │
                    └──────────┘
```

### Description
Deux agents en opposition dialectique. Le proposant génère une solution, le critique attaque systématiquement ses faiblesses. Les itérations forcent le proposant à adresser chaque vulnérabilité.

### Avantages
- Produit des outputs très robustes
- Détecte les edge cases et failles logiques
- Réduit le "yes-man" bias des LLMs
- Excellent pour la sécurité et l'audit

### Inconvénients
- Coûteux en tokens (N itérations × 2 agents)
- Le critique peut être bloquant (trouve toujours quelque chose)
- Nécessite un critère de convergence clair
- Latence élevée (dialogue itératif)

### Utilisation recommandée
- Architecture de sécurité
- Spécifications critiques
- Code destiné à la production
- Audit de design

### Popularité : ⭐⭐⭐⭐
> **Pattern signature des systèmes haute qualité.** Ton devil-advocate dans Sentinel est une implémentation directe.

### Use cases
1. **Pipeline Sentinel** : Spec-validator propose → devil-advocate attaque → itération
2. **Threat modeling** : Agent architecte propose un design → agent red-team attaque
3. **Contract review** : Agent rédacteur → agent "avocat adverse" qui cherche les failles

---

## 8 — Debate / Multi-Perspective

### Schéma
```
┌─────────┐
│  Input  │
└────┬────┘
     │
     ├──▶ Agent A (perspective 1) ──┐
     │                               │
     ├──▶ Agent B (perspective 2) ──┼──▶ ┌───────────┐
     │                               │    │  Juge /   │──▶ Résultat
     └──▶ Agent C (perspective 3) ──┘    │  Vote     │
                                          └───────────┘
     Optionnel : rounds de réponse entre agents
```

### Description
N agents produisent des réponses indépendantes depuis des perspectives différentes, puis délibèrent (optionnel) et un juge ou un vote détermine la meilleure réponse.

### Avantages
- Réduit le biais d'un seul modèle/prompt
- Explore un espace de solutions plus large
- Le débat inter-agents fait émerger des nuances
- Particulièrement efficace avec des modèles différents

### Inconvénients
- Très coûteux (N agents × M rounds)
- Le mécanisme de consensus est difficile à calibrer
- Risque de "groupthink" si les agents convergent trop vite
- Le juge a un pouvoir disproportionné

### Utilisation recommandée
- Décisions stratégiques à fort impact
- Problèmes ambigus avec plusieurs solutions valides
- Recherche de consensus qualitatif

### Popularité : ⭐⭐⭐
> Pattern académiquement prouvé, adopté en prod pour les décisions critiques.

### Use cases
1. **Investment analysis** : Agent bull + agent bear + agent quant → comité de décision
2. **Architecture decision** : Agent perf + agent maintenabilité + agent coût → ADR
3. **Diagnostic médical** : 3 agents avec spécialités différentes → consensus

---

## 9 — Specialist Swarm (Peer-to-Peer)

### Schéma
```
     ┌───────────┐
     │ Agent Sécu │◄──────────────┐
     └─────┬─────┘               │
           │                     │
           ▼                     │
     ┌───────────┐         ┌───────────┐
     │ Agent Dev │◄───────▶│ Agent Ops │
     └─────┬─────┘         └─────┬─────┘
           │                     │
           ▼                     ▼
     ┌───────────┐         ┌───────────┐
     │ Agent Test│◄───────▶│ Agent Data│
     └───────────┘         └───────────┘
     
     Pas de hiérarchie fixe — communication peer-to-peer
```

### Description
Pas d'orchestrateur central. Les agents se coordonnent entre eux selon leurs compétences déclarées. Chaque agent peut solliciter n'importe quel autre agent.

### Avantages
- Pas de SPOF (pas d'orchestrateur central)
- Émergence de solutions créatives
- Résilient (un agent down n'arrête pas le système)
- Reflète la collaboration humaine réelle

### Inconvénients
- Très difficile à débugger
- Risque de boucles infinies entre agents
- Pas de vision globale du progrès
- La coordination émergente est imprévisible

### Utilisation recommandée
- Recherche exploratoire
- Systèmes autonomes sans supervision humaine
- Problèmes où la solution optimale est inconnue a priori

### Popularité : ⭐⭐
> Pattern séduisant conceptuellement, mais encore peu déployé en production à cause de l'imprévisibilité.

### Use cases
1. **Autonomous research** : Agents qui explorent un sujet en se demandant mutuellement des infos
2. **Game AI** : NPCs qui collaborent/négocient entre eux
3. **DevOps autonome** : Agents monitoring, alerting, remediation qui se coordonnent

---

## 10 — MapReduce

### Schéma
```
                    ┌──────────┐
                 ┌─▶│Worker(a) │──┐
                 │  └──────────┘  │
┌────────┐  ┌───┴───┐            │  ┌──────────┐
│  Data  │─▶│  MAP  │            ├─▶│  REDUCE  │─▶ Résultat
│ chunks │  └───┬───┘            │  │(Synthèse)│
└────────┘      │  ┌──────────┐  │  └──────────┘
                 ├─▶│Worker(b) │──┤
                 │  └──────────┘  │
                 │  ┌──────────┐  │
                 └─▶│Worker(c) │──┘
                    └──────────┘
```

### Description
Inspiré du paradigme big data. Les données sont découpées en chunks, chaque worker traite un chunk en parallèle, puis un agent "reduce" consolide les résultats partiels.

### Avantages
- Passe à l'échelle sur des volumes importants
- Contourne les limites de context window
- Parallélisation massive possible
- Chaque chunk est indépendant

### Inconvénients
- La stratégie de chunking est critique (et non triviale)
- Le reduce peut perdre des informations inter-chunks
- Pas adapté aux tâches nécessitant une vue globale
- L'agrégation finale est un goulot d'étranglement

### Utilisation recommandée
- Résumé de documents longs
- Analyse de grandes codebases
- Extraction d'information depuis des corpus

### Popularité : ⭐⭐⭐⭐
> Pattern éprouvé, directement emprunté au monde big data.

### Use cases
1. **Résumé de rapport 500 pages** : Chunks de 50 pages → résumé par chunk → synthèse globale
2. **Code audit** : Chaque module audité séparément → rapport consolidé
3. **Analyse de logs** : Chunks de logs → extraction d'anomalies → corrélation globale

---

## 11 — Plan → Execute → Verify

### Schéma
```
┌─────────┐    ┌──────────┐    ┌───────────┐    ┌──────────┐
│  Input  │───▶│ Planner  │───▶│ Executor  │───▶│ Verifier │
└─────────┘    └──────────┘    └───────────┘    └────┬─────┘
                    ▲                                 │
                    │           🔄 Re-plan si échec   │
                    └─────────────────────────────────┘
                                    │
                                    │ ✅ Validé
                                    ▼
                              ┌──────────┐
                              │ Résultat │
                              └──────────┘
```

### Description
Séparation stricte entre trois phases : un agent planifie (décompose, stratégie), un autre exécute (code, actions), un troisième vérifie (tests, audit). Le feedback peut remonter au planner pour ajustement.

### Avantages
- Chaque phase est optimisable indépendamment
- Le planner peut utiliser un modèle frontier, l'executor un modèle cheap
- Vérification systématique avant livraison
- Correspond au workflow humain naturel (think → do → check)

### Inconvénients
- Overhead de coordination entre 3 phases
- Le planner peut produire un plan irréalisable
- Le verifier peut rejeter indéfiniment
- Latence totale = sum des 3 phases + itérations

### Utilisation recommandée
- Développement logiciel avec CI/CD
- Workflows réglementés (audit trail obligatoire)
- Tout projet où la qualité prime sur la vitesse

### Popularité : ⭐⭐⭐⭐
> **Pattern de référence pour le code production.** Ton pipeline Sentinel est une extension de ce pattern.

### Use cases
1. **Claude Code pipeline** : Planner (spec) → Implementers (backend/frontend) → Post-auditor (verify)
2. **Infrastructure as Code** : Plan Terraform → Apply → Smoke tests
3. **Data pipeline** : Design schema → ETL execution → Data quality checks

---

## 12 — Reflexion

### Schéma
```
┌─────────┐    ┌──────────┐    ┌────────────┐
│  Input  │───▶│  Actor   │───▶│  Critic    │
└─────────┘    └──────────┘    │ (même agent│
                    ▲           │  ou séparé)│
                    │           └─────┬──────┘
                    │                 │
                    │  🔄 Critique    │
                    │  + amélioration │
                    └─────────────────┘
                         │
                         │ Max iterations atteint
                         │ ou qualité suffisante
                         ▼
                    ┌──────────┐
                    │ Résultat │
                    │ affiné   │
                    └──────────┘
```

### Description
L'agent génère une réponse, puis génère une **critique de sa propre réponse** dans un second pass, puis se corrige en incorporant la critique. Le cycle se répète. Contrairement au Supervisor, c'est souvent le **même agent** qui joue les deux rôles via des prompts différents.

### Avantages
- Ne nécessite qu'un seul agent/modèle
- L'auto-critique force une introspection structurée
- Amélioration significative prouvée par la recherche (paper Reflexion, 2023)
- Adaptatif : la critique s'adapte au problème

### Inconvénients
- L'agent peut avoir des angles morts sur ses propres erreurs
- Coûteux en tokens (N passes × taille complète)
- Risque de dégradation après trop d'itérations
- Pas de perspective externe réelle

### Utilisation recommandée
- Raisonnement mathématique
- Rédaction itérative (essais, articles)
- Résolution de problèmes algorithmiques

### Popularité : ⭐⭐⭐⭐
> Pattern académique devenu pratique. Intégré implicitement dans les chaînes de "self-refinement".

### Use cases
1. **Résolution de code challenges** : Solution → critique → meilleure solution → re-critique
2. **Rédaction académique** : Draft → auto-review → révision → final
3. **Prompt engineering** : Prompt → test → critique du résultat → prompt amélioré

---

## 13 — ReAct (Reason + Act)

### Schéma
```
┌─────────┐
│  Input  │
└────┬────┘
     ▼
┌─────────────────────────────┐
│        Boucle ReAct         │
│                             │
│  🧠 Thought (raisonnement) │
│        │                    │
│        ▼                    │
│  🔧 Action (appel outil)   │
│        │                    │
│        ▼                    │
│  👁️ Observation (résultat)  │
│        │                    │
│        ▼                    │
│  🧠 Thought (analyse)      │
│        │                    │
│  Continuer ? ──▶ OUI ──┐   │
│        │                │   │
│       NON               │   │
│        │                │   │
│        ▼           ─────┘   │
│  ┌──────────┐               │
│  │ Réponse  │               │
│  └──────────┘               │
└─────────────────────────────┘
```

### Description
Le pattern fondamental des agents tool-use. L'agent alterne entre raisonnement explicite (Thought), exécution d'actions (tool calls), et observation des résultats, en boucle jusqu'à résolution.

### Avantages
- Le raisonnement explicite réduit les hallucinations
- Grounded dans des observations réelles (outils)
- Flexible : s'adapte dynamiquement selon les résultats
- Pattern natif de la plupart des LLMs modernes

### Inconvénients
- Chaque boucle ajoute de la latence
- L'agent peut se perdre dans trop de tool calls
- Consommation de tokens proportionnelle au nombre de boucles
- La qualité dépend de la qualité des outils disponibles

### Utilisation recommandée
- Agents de recherche (web search, database queries)
- Agents de code (lire fichiers, exécuter, tester)
- Tout agent qui interagit avec des outils externes

### Popularité : ⭐⭐⭐⭐⭐
> **Le pattern de base de tous les agents modernes.** Si tu utilises Claude avec des tools, tu fais du ReAct.

### Use cases
1. **Claude Code** : Thought → bash command → observation → next thought
2. **Agent de recherche** : Raisonnement → web_search → lecture résultats → synthèse
3. **Agent DevOps** : Analyse alerte → query métriques → diagnostic → remédiation

---

## 14 — LATS (Language Agent Tree Search)

### Schéma
```
                         ┌─────────┐
                         │  Input  │
                         └────┬────┘
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
              ┌──────────┐        ┌──────────┐
              │ Branch A │        │ Branch B │
              └────┬─────┘        └────┬─────┘
                   │                   │
              ┌────┴────┐         ┌────┴────┐
              ▼         ▼         ▼         ▼
           ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐
           │ A.1 │  │ A.2 │  │ B.1 │  │ B.2 │
           └──┬──┘  └──┬──┘  └──┬──┘  └──┬──┘
              │ ❌      │ ⭐     │ ❌      │ ⭐⭐
              │  Back-  │        │  Back-  │
              │  track  │        │  track  │
              │         ▼        │         ▼
              │    Best local    │    ★ BEST GLOBAL
              │                  │
              └── Élagué ────────┘
```

### Description
Extension du ReAct inspirée de MCTS (Monte Carlo Tree Search). L'agent explore un arbre de possibilités, évalue chaque branche, fait du backtracking sur les impasses, et converge vers la meilleure solution.

### Avantages
- Explore systématiquement l'espace des solutions
- Backtracking permet de sortir des impasses
- Trouve des solutions optimales (pas juste la première)
- Évaluation explicite de chaque branche

### Inconvénients
- Extrêmement coûteux en tokens (exploration combinatoire)
- Latence très élevée
- Complexité d'implémentation significative
- Overkill pour la plupart des problèmes

### Utilisation recommandée
- Problèmes combinatoires (planning, scheduling)
- Code challenges compétitifs
- Situations où la première solution n'est pas suffisante

### Popularité : ⭐⭐
> Pattern de recherche, pas encore courant en production. Réservé aux cas où la qualité justifie le coût.

### Use cases
1. **Résolution de puzzles algorithmiques** : Explorer plusieurs approches, backtrack si impasse
2. **Planning logistique** : Tester N itinéraires, évaluer chacun, garder l'optimal
3. **Génération de preuves mathématiques** : Explorer différentes stratégies de preuve

---

## 15 — Hierarchical Multi-Agent

### Schéma
```
                    ┌─────────────────┐
                    │   Meta-Orchestr. │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
     ┌────────────┐  ┌────────────┐  ┌────────────┐
     │Orchestr. A │  │Orchestr. B │  │Orchestr. C │
     │ (Backend)  │  │ (Frontend) │  │  (DevOps)  │
     └─────┬──────┘  └─────┬──────┘  └─────┬──────┘
           │               │               │
      ┌────┼────┐     ┌────┼────┐     ┌────┼────┐
      ▼    ▼    ▼     ▼    ▼    ▼     ▼    ▼    ▼
     W1   W2   W3    W4   W5   W6    W7   W8   W9
```

### Description
Orchestration à plusieurs niveaux. Un méta-orchestrateur délègue à des sous-orchestrateurs, qui eux-mêmes gèrent leurs propres workers. Analogie : CEO → VP → Managers → Engineers.

### Avantages
- Gère la complexité par décomposition récursive
- Chaque sous-orchestrateur a une vision locale optimisée
- Scalable pour des projets très larges
- Mimique les structures organisationnelles humaines

### Inconvénients
- Complexité de coordination exponentielle
- Latence de cascade (information remonte/descend la hiérarchie)
- Overhead de communication entre niveaux
- Difficile à débugger (quel niveau a causé l'erreur ?)

### Utilisation recommandée
- Projets enterprise multi-équipes
- Refactoring de monorepo large
- Automatisation de processus métier end-to-end

### Popularité : ⭐⭐⭐
> Nécessaire pour les très gros projets, mais à éviter si Orchestrator/Workers simple suffit.

### Use cases
1. **Monorepo migration** : Orchestr. principal → orchestr. par couche (WPF/API/.NET) → workers par module
2. **ERP automation** : Orchestr. métier → orchestr. par domaine (finance, RH, supply) → workers par tâche
3. **Multi-product release** : Meta-orchestr. → orchestr. par produit → agents par feature

---

## 16 — Guardian Agent

### Schéma
```
┌─────────────────────────────────────────┐
│              PRODUCTION ZONE            │
│                                         │
│  Agent A ──▶ Agent B ──▶ Agent C       │
│      │           │           │          │
│      ▼           ▼           ▼          │
│  ┌─────────────────────────────────┐    │
│  │        🛡️ GUARDIAN AGENT        │    │
│  │                                 │    │
│  │  👁️ REVIEWER : vérifie outputs  │    │
│  │  📡 MONITOR : observe actions   │    │
│  │  🚫 PROTECTOR : bloque si risk  │    │
│  └─────────────────────────────────┘    │
│           │                             │
│           ▼                             │
│     ✅ Passe  │  ❌ Bloqué + alerte    │
│               │  🔄 Corrigé + retry    │
└─────────────────────────────────────────┘
```

### Description
Un agent dédié qui supervise toute la flotte en temps réel. Il a trois rôles : reviewer (vérifie la qualité et la conformité des outputs), monitor (observe les actions et détecte les dérives), et protector (bloque ou corrige les comportements dangereux).

### Avantages
- Couche de sécurité indépendante des agents métier
- Runtime enforcement (pas juste des règles statiques)
- Détecte les dérives que les agents ne voient pas eux-mêmes
- Essentiel pour la conformité réglementaire

### Inconvénients
- Ajoute de la latence à chaque action supervisée
- Le guardian lui-même peut être compromis ou bugué
- Faux positifs = blocage de workflows légitimes
- Coût additionnel non négligeable

### Utilisation recommandée
- Déploiements multi-agents en production
- Systèmes manipulant des données sensibles
- Environnements réglementés (finance, santé, défense)

### Popularité : ⭐⭐⭐ (émergent → mainstream 2026)
> **Le pattern le plus "hot" de 2025-2026.** Gartner prédit qu'il capturera 10-15% du marché agentic AI d'ici 2030.

### Use cases
1. **Sentinel** : Guardian qui vérifie que les agents ne leakent pas de données sensibles dans les rapports
2. **Trading agents** : Guardian qui bloque les ordres aberrants (cf. Flash Crash 2010)
3. **Customer-facing bots** : Guardian qui filtre les réponses inappropriées avant envoi

---

## 17 — Meta-Guardian (Guards for Guards)

### Schéma
```
┌──────────────────────────────────────────────┐
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │          🛡️ Guardian Agent             │  │
│  │  (supervise les agents de production)  │  │
│  └──────────────┬─────────────────────────┘  │
│                 │                             │
│                 ▼                             │
│  ┌────────────────────────────────────────┐  │
│  │       🛡️🛡️ Meta-Guardian               │  │
│  │  (supervise le Guardian lui-même)      │  │
│  │  - Immutable logs                      │  │
│  │  - Drift detection                     │  │
│  │  - Policy compliance du guardian       │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  "Quis custodiet ipsos custodes?"            │
└──────────────────────────────────────────────┘
```

### Description
Le gardien des gardiens. Un système qui supervise les guardian agents eux-mêmes pour prévenir la dérive, la compromission ou les erreurs des agents de supervision. Approche "defense-in-depth" appliquée à l'orchestration.

### Avantages
- Ferme la boucle de confiance récursive
- Logs immuables et horodatés pour audit
- Détecte la dérive du guardian dans le temps
- Requis par certains cadres réglementaires

### Inconvénients
- Complexité architecturale élevée
- Régression infinie potentielle (qui garde le meta-guardian ?)
- Coût opérationnel significatif
- En pratique, souvent résolu par du déterministe (règles, pas LLM)

### Utilisation recommandée
- Systèmes critiques (finance, santé, défense)
- Conformité EU AI Act
- Quand le guardian agent a un pouvoir de blocage en production

### Popularité : ⭐⭐
> Pattern de recherche et governance. Encore peu implémenté mais poussé par Gartner et les régulateurs.

### Use cases
1. **Conformité AI Act** : Meta-guardian vérifie que le guardian respecte les critères de l'AI Act
2. **SOC/SIEM AI** : Meta-guardian audite les actions du guardian de sécurité
3. **Audit financier** : Double supervision des agents de trading automatisé

---

## 18 — Plan-and-Execute Cost Split

### Schéma
```
┌─────────┐    ┌─────────────────┐    ┌──────────────────┐
│  Input  │───▶│   🧠 PLANNER    │───▶│   ⚡ EXECUTOR     │
└─────────┘    │  Modèle Frontier│    │  Modèle Cheap    │
               │  (Claude Opus)  │    │  (Claude Haiku)  │
               │                 │    │                  │
               │  Décompose,     │    │  Exécute chaque  │
               │  stratégise     │    │  sous-tâche      │
               └─────────────────┘    └──────────────────┘
                                              │
                                              ▼
                                        ┌──────────┐
                                        │ Résultat │
                                        └──────────┘
               
               💡 Réduction de coût : jusqu'à 90%
```

### Description
Exploite l'asymétrie de capacité entre modèles. Un modèle frontier coûteux (ex: Claude Opus) crée le plan stratégique et la décomposition. Des modèles peu coûteux (ex: Claude Haiku, GPT-4o-mini) exécutent les sous-tâches mécaniques.

### Avantages
- Réduction drastique des coûts (jusqu'à 90%)
- La qualité du plan pilote tout
- L'exécution cheap est scalable massivement
- Combine le meilleur des deux mondes

### Inconvénients
- Le modèle cheap peut ne pas comprendre le plan
- Nécessite un plan suffisamment explicite et détaillé
- Pas adapté si chaque sous-tâche requiert du raisonnement complexe
- Latence de planning initiale

### Utilisation recommandée
- Pipelines à fort volume
- Tâches avec beaucoup d'exécution mécanique
- Optimisation budgétaire en production
- Batch processing de données

### Popularité : ⭐⭐⭐⭐
> **Pattern clé pour la viabilité économique** du multi-agent en production. De plus en plus standard.

### Use cases
1. **Sentinel à l'échelle** : Opus planifie la stratégie d'audit → Haiku exécute les checks par repo
2. **Content factory** : Opus outline → Haiku rédige chaque section
3. **Test generation** : Opus analyse le code → Haiku génère les tests unitaires

---

## 19 — Handoff Pattern

### Schéma
```
┌─────────┐    ┌───────────┐    ┌───────────┐
│  Input  │───▶│  Agent A  │───▶│  Agent B  │
└─────────┘    │ Généraliste│    │Spécialiste│
               └───────────┘    └───────────┘
               
               A transfère le contexte complet
               + le contrôle à B
               
               Pas de retour à A (one-way handoff)
```

### Description
Un agent délègue le contrôle complet à un autre agent quand la tâche sort de son périmètre. Contrairement au Router (qui dispatche dès le départ), le Handoff se produit **en cours de traitement**. Formalisé par le SDK OpenAI Agents.

### Avantages
- Très simple à implémenter
- Transfert de contexte explicite
- Spécialisation sans orchestrateur central
- Faible overhead (un seul transfert)

### Inconvénients
- Le contexte peut être perdu ou tronqué au handoff
- Pas de retour facile à l'agent précédent
- Difficile à chaîner pour des workflows complexes
- L'agent source doit savoir quand handoff (et à qui)

### Utilisation recommandée
- Escalade de complexité (tier 1 → tier 2 → tier 3)
- Transition entre phases distinctes d'un workflow
- Chatbots multi-compétences avec bascule

### Popularité : ⭐⭐⭐⭐
> Pattern formalisé par OpenAI en 2025, mais pratiqué depuis longtemps sous d'autres noms.

### Use cases
1. **Support client** : Bot tier 1 ne sait pas → handoff à agent spécialisé avec tout le contexte
2. **Pipeline de code** : Agent planification → handoff à agent implémentation
3. **Vente** : Agent qualification → handoff à agent closing

---

## 20 — Event-Driven Multi-Agent

### Schéma
```
┌─────────────────────────────────────────────┐
│               EVENT BUS / MESSAGE QUEUE     │
│                                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐    │
│  │ Agent A │  │ Agent B │  │ Agent C │    │
│  │subscribe│  │subscribe│  │subscribe│    │
│  │ events: │  │ events: │  │ events: │    │
│  │ [code.  │  │ [test.  │  │ [deploy.│    │
│  │  pushed]│  │  failed]│  │  ready] │    │
│  └────┬────┘  └────┬────┘  └────┬────┘    │
│       │            │            │          │
│       ▼            ▼            ▼          │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐    │
│  │ publish │  │ publish │  │ publish │    │
│  │[test.   │  │[deploy. │  │[monitor.│    │
│  │ ready]  │  │  ready] │  │  start] │    │
│  └─────────┘  └─────────┘  └─────────┘    │
│                                             │
└─────────────────────────────────────────────┘
```

### Description
Les agents ne sont pas appelés séquentiellement ou en parallèle — ils **réagissent à des événements**. Chaque agent subscribe à des types d'événements et publie de nouveaux événements. L'orchestration émerge des événements, pas d'un chef d'orchestre.

### Avantages
- Découplage total entre agents
- Scalabilité naturelle (ajouter un agent = nouveau subscriber)
- Résilience (si un agent tombe, les autres continuent)
- Asynchrone par nature

### Inconvénients
- Très difficile à tracer/débugger (flux distribué)
- "Event storm" possible (cascade incontrôlée)
- Ordering des événements non garanti
- Complexité opérationnelle (infrastructure event bus)

### Utilisation recommandée
- Systèmes distribués à grande échelle
- Pipelines CI/CD automatisés
- Monitoring et remédiation autonomes
- Systèmes IoT et edge computing

### Popularité : ⭐⭐⭐ (émergent, en forte croissance)
> Pattern poussé par AutoGen v0.4 et les architectures microservices. Le futur du multi-agent large-scale.

### Use cases
1. **CI/CD intelligent** : Event "PR merged" → agent test → event "tests passed" → agent deploy
2. **Security SOAR** : Event "alerte SIEM" → agent enrichment → event "IOC confirmed" → agent response
3. **Infra autonome** : Event "CPU 95%" → agent diagnostic → event "memory leak" → agent remediation

---

## 21 — Agentic Document Workflows (ADW)

### Schéma
```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Documents   │───▶│  Ingestion   │───▶│   Retrieval  │
│  (PDF, DOCX, │    │  + Parsing   │    │  (Vector +   │
│   contracts) │    │  + Chunking  │    │   Hybrid)    │
└──────────────┘    └──────────────┘    └──────┬───────┘
                                               │
                                               ▼
┌──────────────────────────────────────────────────────┐
│              AGENTIC ORCHESTRATION LAYER             │
│                                                      │
│  🔍 Agent Extraction  ──▶  📊 Agent Structuration   │
│         │                         │                  │
│         ▼                         ▼                  │
│  ✅ Agent Validation  ──▶  📝 Agent Synthèse        │
│                                   │                  │
│                                   ▼                  │
│                          Structured Output           │
└──────────────────────────────────────────────────────┘
```

### Description
Combine le traitement documentaire, le RAG, les outputs structurés et l'orchestration multi-agents pour automatiser le travail de connaissance end-to-end. Développé par LlamaIndex en 2025 comme évolution au-delà du RAG classique.

### Avantages
- End-to-end : de l'ingestion à l'output structuré
- Combine le meilleur du RAG et du multi-agent
- Adapté aux corpus documentaires complexes
- Outputs vérifiables et traçables

### Inconvénients
- Infra RAG requise (vector store, embeddings)
- Complexité significative du pipeline
- Qualité dépendante du chunking et de l'indexation
- Coûteux pour de grands corpus

### Utilisation recommandée
- Analyse de contrats et conformité réglementaire
- Knowledge extraction depuis des corpus non structurés
- Synthèse de recherche multi-documents
- Due diligence automatisée

### Popularité : ⭐⭐⭐ (émergent)
> Pattern en forte montée, directement pertinent pour Sentinel (agrégation de findings multi-sources).

### Use cases
1. **Sentinel** : Ingestion findings SonarQube/Xray/DefectDojo → structuration → rapport unifié
2. **Contract analysis** : Extraction clauses → comparaison → alertes de non-conformité
3. **Regulatory compliance** : Corpus réglementaire → extraction exigences → gap analysis

---

## 22 — Puppeteer + Specialist Swarm

### Schéma
```
                    ┌──────────────────┐
                    │   🎭 PUPPETEER   │
                    │  (Orchestrateur  │
                    │   intelligent)   │
                    └────────┬─────────┘
                             │
            Choisit dynamiquement le prochain agent
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
     ┌────────────┐  ┌────────────┐  ┌────────────┐
     │ 🔬 Chercheur│  │ 💻 Codeur  │  │ ✅ Valideur│
     │            │  │            │  │            │
     │ Fine-tuned │  │ Fine-tuned │  │ Fine-tuned │
     │ pour son   │  │ pour son   │  │ pour son   │
     │ domaine    │  │ domaine    │  │ domaine    │
     └────────────┘  └────────────┘  └────────────┘
     
     Chaque spécialiste a son propre contexte dédié
```

### Description
Évolution de l'Orchestrator/Workers. Le puppeteer ne suit pas un plan fixe — il choisit dynamiquement quel spécialiste appeler ensuite en fonction de l'état courant. Chaque spécialiste est un agent avec son propre context window dédié.

### Avantages
- Orchestration adaptative (pas de plan rigide)
- Chaque agent a un contexte non pollué par les autres
- Combine la direction centralisée et la spécialisation
- Le pattern dominant des coding agents 2026

### Inconvénients
- Le puppeteer doit maintenir l'état global
- Coûteux en tokens (contextes multiples)
- Difficile d'anticiper le flow exact
- Le puppeteer peut faire de mauvais choix de routing

### Utilisation recommandée
- Agents de développement logiciel complexe
- Systèmes où les tâches émergent dynamiquement
- Workflows non déterministes

### Popularité : ⭐⭐⭐⭐
> **Le pattern qui monte en 2026.** Gartner a enregistré +1445% de requêtes sur les multi-agent systems entre Q1 2024 et Q2 2025.

### Use cases
1. **Claude Code multi-agent** : Orchestrateur → subagents spécialisés (backend, frontend, tests)
2. **IDE agent** : Puppeteer → agent refactoring, agent debug, agent docs selon le besoin
3. **DevSecOps pipeline** : Puppeteer → agent SAST, agent DAST, agent remediation dynamiquement

---

## 23 — Human-in-the-Loop (HITL)

### Schéma
```
┌─────────┐    ┌──────────┐    ┌─────────────┐
│  Input  │───▶│  Agent   │───▶│  Checkpoint │
└─────────┘    └──────────┘    │   HITL      │
                               └──────┬──────┘
                                      │
                               ┌──────┴──────┐
                               │   Humain    │
                               │             │
                               │ ✅ Approuve  │
                               │ ✏️ Modifie   │
                               │ ❌ Rejette   │
                               └──────┬──────┘
                                      │
                                      ▼
                               ┌──────────┐
                               │  Suite   │
                               │ pipeline │
                               └──────────┘
```

### Description
Pas un pattern d'orchestration entre agents à proprement parler, mais un **meta-pattern** qui s'insère dans n'importe quel autre pattern. L'humain intervient à des points de contrôle prédéfinis pour valider, corriger ou rediriger le workflow.

### Avantages
- Sécurité maximale (l'humain a le dernier mot)
- Réduit les risques d'actions irréversibles
- Permet l'apprentissage progressif (relâcher le contrôle au fil du temps)
- Obligatoire dans certains contextes réglementaires

### Inconvénients
- L'humain est le bottleneck (latence, disponibilité)
- Ne scale pas (un humain pour N agents)
- L'humain peut rubber-stamper par fatigue
- Expérience utilisateur à soigner (quand interrompre ?)

### Utilisation recommandée
- Toute action irréversible (deploy, email, transaction)
- Phase de mise au point d'un système multi-agents
- Environnements réglementés
- Quand la confiance dans le système est encore en construction

### Popularité : ⭐⭐⭐⭐⭐
> **Pattern universel.** Présent dans tous les déploiements enterprise sérieux. La question est toujours "où placer les checkpoints ?", pas "faut-il un HITL ?".

### Use cases
1. **Sentinel** : Validation humaine avant publication du rapport de sécurité
2. **Claude Code** : Review humain du plan avant exécution d'un refactoring large
3. **Pipeline de recrutement** : Agent shortlist → validation humaine → agent scheduling

---

## 24 — Blackboard (Shared State)

### Schéma
```
┌──────────────────────────────────────────┐
│            📋 BLACKBOARD                 │
│         (Shared Knowledge Base)          │
│                                          │
│  ┌──────────────────────────────────┐    │
│  │ Faits, hypothèses, résultats    │    │
│  │ partiels, observations...       │    │
│  └──────────────────────────────────┘    │
│       ▲ write  │ read  ▲ write  │ read  │
└───────┼────────┼───────┼────────┼────────┘
        │        ▼       │        ▼
   ┌─────────┐      ┌─────────┐
   │ Agent A │      │ Agent B │
   │ (Data)  │      │(Analyst)│
   └─────────┘      └─────────┘
        ▲                ▲
        │   read         │  read
        │        ┌───────┘
        │        ▼
   ┌─────────┐
   │ Agent C │
   │ (Synth) │
   └─────────┘
   
   Aucune communication directe entre agents
   Toute coordination via le blackboard
```

### Description
Les agents partagent un espace de connaissances commun (le "blackboard") où chacun peut lire et écrire. Les agents ne communiquent jamais directement entre eux — toute coordination passe par l'état partagé. Chaque agent réagit aux changements du blackboard et contribue ses résultats partiels.

### Avantages
- Découplage total entre agents (aucune dépendance directe)
- Collaboration asynchrone naturelle
- Facile d'ajouter/retirer des agents sans modifier les autres
- Permet des contributions incrémentales au problème

### Inconvénients
- Risque de conflits d'écriture (race conditions)
- Pas de garantie d'ordre de traitement
- Le blackboard peut devenir un goulot si mal conçu
- Debugging difficile (qui a écrit quoi et quand ?)

### Utilisation recommandée
- Problèmes nécessitant des contributions multi-expertises incrémentales
- Systèmes de monitoring multi-sources
- Diagnostic collaboratif (médical, industriel)

### Popularité : ⭐⭐⭐
> Pattern classique en IA (pré-LLM), qui connaît un retour en force avec les architectures event-driven et Kafka.

### Use cases
1. **Oil rig monitoring** : Agent géologue + agent ingénieur + agent capteurs écrivent sur le blackboard → décision maintenance
2. **Incident response** : Agents enrichissement, corrélation, remediation lisent/écrivent sur un état d'incident partagé
3. **AgentMesh (paper)** : Agents dev partagent codebase + specs + erreurs via blackboard commun

---

## 25 — Market-Based / Competitive Bidding

### Schéma
```
┌─────────┐    ┌────────────────────┐
│  Tâche  │───▶│   📢 AUCTIONEER   │
│ à faire │    │  (Annonce la tâche)│
└─────────┘    └────────┬───────────┘
                        │
            Appel d'offres broadcast
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
   ┌────────────┐ ┌────────────┐ ┌────────────┐
   │  Agent A   │ │  Agent B   │ │  Agent C   │
   │ Bid: 0.85  │ │ Bid: 0.72  │ │ Bid: 0.91  │
   │ (confiance)│ │ (confiance)│ │ (confiance)│
   └──────┬─────┘ └──────┬─────┘ └──────┬─────┘
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                  ┌─────────────┐
                  │ ★ Agent C   │  ← Meilleur bid
                  │  exécute    │
                  └─────────────┘
```

### Description
Inspiré des mécanismes de marché. Les tâches sont "mises aux enchères" et les agents "enchérissent" avec un score de confiance. L'agent le plus confiant (ou le moins cher, ou le plus rapide) remporte la tâche. Des rounds de négociation entre agents peuvent affiner les bids.

### Avantages
- Allocation optimale des tâches (meilleur agent pour chaque tâche)
- Auto-organisé (pas d'orchestrateur omniscient)
- Scalable (ajouter des agents = plus de compétiteurs)
- Mécanisme naturel de load balancing

### Inconvénients
- Overhead de bidding (chaque agent doit évaluer chaque tâche)
- Risque de "winner's curse" (l'agent surconfiant gagne)
- Complexité du protocole d'enchères
- Pas adapté aux tâches urgentes (latence de bidding)

### Utilisation recommandée
- Systèmes distribués avec agents hétérogènes
- Allocation de ressources dynamique
- Task routing dans des flottes d'agents à compétences variables

### Popularité : ⭐⭐
> Pattern issu de l'IA multi-agents classique (robotique, simulation), en phase d'exploration dans le monde LLM.

### Use cases
1. **Fleet de coding agents** : Tâche "fix CSS bug" → agents frontend bid haut, agents backend bid bas → frontend gagne
2. **Trading multi-stratégie** : Signaux de marché → agents stratégie bid avec confiance → meilleure stratégie exécutée
3. **Customer routing** : Ticket client → agents spécialisés bid selon leur compétence → meilleur agent prend le ticket

---

## 26 — Agent-as-Tool

### Schéma
```
┌─────────────────────────────────────────┐
│          🧠 AGENT PRINCIPAL             │
│                                         │
│  "J'ai besoin d'analyser ce code..."   │
│                                         │
│  Tools disponibles :                    │
│  ├─ 🔧 web_search()                    │
│  ├─ 🔧 execute_code()                  │
│  ├─ 🤖 agent_security_review()  ◄──┐   │
│  └─ 🤖 agent_sql_expert()       ◄──┤   │
│                                     │   │
└─────────────────────────────────────┘   │
                                          │
   Agents encapsulés comme des tools ─────┘
   L'agent principal les appelle comme
   n'importe quel autre outil
```

### Description
Un agent est encapsulé comme un "tool" (outil) callable par un autre agent. L'agent principal ne sait même pas qu'il appelle un autre LLM — pour lui, c'est juste une fonction parmi ses outils. Contrairement au Handoff, l'agent principal **garde le contrôle** de la conversation.

### Avantages
- Composition extrêmement simple (un agent = un tool)
- L'agent principal maintient le contexte global
- Modularité maximale (swap d'agent = swap de tool)
- Pas besoin d'orchestrateur dédié

### Inconvénients
- L'agent-tool n'a pas accès au contexte complet de la conversation
- Pas de dialogue entre les agents (call-and-return uniquement)
- Le contexte passé au sous-agent est limité par le tool schema
- Risque de latence empilée (agent → sous-agent → sous-sous-agent)

### Utilisation recommandée
- Ajout de capacités spécialisées à un agent généraliste
- Micro-services agents
- Quand un agent a besoin d'un "avis d'expert" ponctuel

### Popularité : ⭐⭐⭐⭐
> **Pattern promu par OpenAI Agents SDK** comme alternative au Handoff. Très pragmatique et production-ready.

### Use cases
1. **Agent dev généraliste** : Appelle agent_security_review() comme un outil quand il touche à de l'auth
2. **Agent support** : Appelle agent_billing_lookup() pour vérifier un compte client
3. **Agent rédacteur** : Appelle agent_fact_checker() pour valider les affirmations avant publication

---

## 27 — Dynamic Agent Spawning

### Schéma
```
┌─────────┐    ┌───────────────────────┐
│  Input  │───▶│   🧠 ORCHESTRATEUR   │
│ (domaine│    │                       │
│ inconnu)│    │  "Je n'ai pas de     │
└─────────┘    │   spécialiste pour   │
               │   ce domaine..."     │
               │                       │
               │  ➡️ create_specialist(│
               │    domain="legal",    │
               │    prompt=generated)   │
               └───────────┬───────────┘
                           │
                    Spawn dynamique
                           │
                           ▼
               ┌───────────────────────┐
               │  🆕 AGENT TEMPORAIRE  │
               │  Spécialiste juridique│
               │  (prompt auto-généré) │
               │                       │
               │  Exécute → Résultat   │
               │                       │
               │  💀 Détruit après usage│
               └───────────────────────┘
```

### Description
L'orchestrateur ne dispose pas d'un roster fixe d'agents. Quand une tâche nécessite une compétence absente, il **génère dynamiquement** un agent temporaire en créant un system prompt spécialisé à la volée. L'agent est détruit après usage.

### Avantages
- Adaptabilité infinie (pas limité aux spécialistes prédéfinis)
- Pas de maintenance d'un roster d'agents fixes
- Chaque agent temporaire a un prompt optimisé pour sa tâche
- "Surge staffing" on-demand

### Inconvénients
- Qualité du prompt généré = qualité de l'agent spawné
- Pas de fine-tuning ou d'apprentissage entre sessions
- Overhead de création (génération du prompt + warm-up)
- Risque de prompts sous-optimaux pour des domaines complexes

### Utilisation recommandée
- Systèmes devant couvrir un large spectre de domaines
- Prototypage rapide de nouvelles capacités
- Quand le catalogue de spécialités est trop large pour être prédéfini

### Popularité : ⭐⭐⭐ (émergent, en forte croissance)
> Pattern de plus en plus vu dans les systèmes enterprise qui ne peuvent pas anticiper tous les cas d'usage.

### Use cases
1. **Enterprise assistant** : Requête juridique inattendue → spawn agent juriste temporaire
2. **DevOps multi-stack** : Technologie inconnue détectée → spawn agent spécialisé avec prompt généré
3. **Recherche exploratoire** : Nouveau sujet découvert → spawn agent chercheur dédié

---

## 28 — Round Robin

### Schéma
```
┌─────────┐
│  Input  │
└────┬────┘
     ▼
┌────────────────────────────────────┐
│         BOUCLE ROUND ROBIN        │
│                                    │
│  Tour 1: Agent A parle            │
│     │                              │
│     ▼                              │
│  Tour 2: Agent B répond à A       │
│     │                              │
│     ▼                              │
│  Tour 3: Agent C répond à A+B     │
│     │                              │
│     ▼                              │
│  Tour 4: Agent A répond à B+C     │
│     │  ...                         │
│     ▼                              │
│  Condition d'arrêt :               │
│  - Max rounds atteint             │
│  - Consensus détecté              │
│  - Agent dit "FINAL ANSWER"       │
└────────────────────────────────────┘
                │
                ▼
         ┌──────────┐
         │ Résultat │
         │ raffiné  │
         └──────────┘
```

### Description
Les agents parlent à tour de rôle dans un ordre fixe (A → B → C → A → B → C...). Chaque agent voit tout l'historique des tours précédents et construit dessus. Le cycle continue jusqu'à consensus ou max rounds. Pattern simple et déterministe de conversation multi-agents.

### Avantages
- Très simple à implémenter et débugger
- Ordre déterministe (facile à tracer)
- Chaque agent bénéficie du contexte de tous les précédents
- Bon pour le raffinement itératif

### Inconvénients
- Rigide (l'ordre ne s'adapte pas au contexte)
- Coûteux en tokens (contexte cumulatif à chaque tour)
- Un agent peu pertinent parle quand même à son tour
- Pas optimal si certains agents n'ont rien à ajouter

### Utilisation recommandée
- Brainstorming structuré multi-perspectives
- Revue collaborative de documents
- Raffinement itératif d'un livrable

### Popularité : ⭐⭐⭐⭐
> Pattern natif dans AutoGen GroupChat et Semantic Kernel Group Chat. Simple et efficace.

### Use cases
1. **Code review 3 perspectives** : Agent sécu → agent perf → agent maintenabilité → re-tour pour consensus
2. **Story refinement** : Agent PO → agent dev → agent QA → itérations jusqu'à acceptance criteria validés
3. **Rédaction collaborative** : Agent recherche → agent rédacteur → agent éditeur → rounds de polish

---

## 29 — Agentic RAG

### Schéma
```
┌─────────┐    ┌───────────────┐
│  Query  │───▶│  🧠 AGENT     │
└─────────┘    │  ORCHESTRATEUR│
               └───────┬───────┘
                       │
         Décide dynamiquement quoi retriever
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
   ┌────────────┐ ┌────────────┐ ┌────────────┐
   │ 🔍 Vector  │ │ 🔍 SQL     │ │ 🔍 Web     │
   │   Search   │ │   Query    │ │   Search   │
   └──────┬─────┘ └──────┬─────┘ └──────┬─────┘
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                  ┌─────────────┐
                  │  🧠 Agent   │
                  │  Raisonne   │──▶ Besoin de plus ?
                  │  sur les    │        │
                  │  résultats  │    OUI → re-retrieve
                  └──────┬──────┘    NON ↓
                         │
                         ▼
                  ┌─────────────┐
                  │  Réponse    │
                  │  grounded   │
                  └─────────────┘
```

### Description
Évolution du RAG classique. Au lieu d'un pipeline fixe retrieve→generate, un agent décide **dynamiquement** quoi retriever, depuis quelle source, et peut lancer des retrieval itératifs en fonction des résultats. Combine retrieval, raisonnement et action dans une boucle agentique.

### Avantages
- Retrieval adaptatif (pas de pipeline fixe)
- Multi-source (vector store + SQL + web + APIs)
- Réduit drastiquement les hallucinations (grounded)
- L'agent peut reformuler ses queries si les résultats sont insuffisants

### Inconvénients
- Plus lent que le RAG classique (boucle de décision)
- Complexité d'intégration multi-sources
- Coût plus élevé (agent reasoning + multiple retrievals)
- Qualité dépendante de l'indexation des sources

### Utilisation recommandée
- Systèmes Q&A sur bases de connaissances complexes
- Recherche multi-sources avec raisonnement
- Assistants enterprise grounded dans la documentation interne

### Popularité : ⭐⭐⭐⭐
> **Pattern mainstream en 2025-2026.** Le RAG classique est considéré comme "statique" — l'Agentic RAG est le nouveau standard.

### Use cases
1. **Sentinel** : Agent query SonarQube API + DefectDojo API + docs internes → synthèse contextualisée
2. **Legal research** : Agent recherche dans jurisprudence + codes + doctrine → analyse juridique grounded
3. **Support technique** : Agent cherche dans docs, tickets JIRA, et Slack historique → réponse contextualisée

---

## 30 — Memory-Augmented Agent (Tiered Memory)

### Schéma
```
┌─────────────────────────────────────────┐
│              🧠 AGENT                   │
│                                         │
│  ┌─────────────────────────────────┐    │
│  │  💭 WORKING MEMORY              │    │
│  │  (Context window actif)         │    │
│  │  Capacité : limitée             │    │
│  └──────────────┬──────────────────┘    │
│                 │                        │
│  ┌──────────────▼──────────────────┐    │
│  │  📝 MAIN MEMORY                 │    │
│  │  (Historique récent)            │    │
│  │  Résumés des conversations      │    │
│  │  récentes, faits clés           │    │
│  └──────────────┬──────────────────┘    │
│                 │                        │
│  ┌──────────────▼──────────────────┐    │
│  │  🗄️ ARCHIVE MEMORY              │    │
│  │  (Long terme, retrieval-based)  │    │
│  │  Vector store, embeddings       │    │
│  │  Toute l'histoire               │    │
│  └─────────────────────────────────┘    │
│                                         │
│  Inspiré de la mémoire humaine :        │
│  Working ≈ RAM, Main ≈ cache,           │
│  Archive ≈ disque dur                   │
└─────────────────────────────────────────┘
```

### Description
Architecture mémoire à trois niveaux inspirée des systèmes d'exploitation. La working memory contient le contexte immédiat (context window). La main memory stocke des résumés récents et les faits importants. L'archive memory utilise un vector store pour tout l'historique, avec retrieval sélectif.

### Avantages
- Dépasse la limite du context window
- Continuité de contexte entre sessions
- Personnalisation qui s'améliore avec le temps
- L'agent "apprend" de ses interactions passées

### Inconvénients
- Complexité d'implémentation (3 couches à gérer)
- La summarization pour la main memory peut perdre des détails
- Le retrieval depuis l'archive n'est pas garanti d'être pertinent
- Gestion du cycle de vie des souvenirs (quand oublier ?)

### Utilisation recommandée
- Assistants personnels long terme
- Agents qui interagissent avec les mêmes utilisateurs/projets dans la durée
- Systèmes nécessitant un apprentissage contextuel continu

### Popularité : ⭐⭐⭐ (émergent → mainstream)
> **Pattern qui définira les agents 2026-2027.** NeuroFlux est une implémentation concrète de ce pattern.

### Use cases
1. **NeuroFlux** : Claude Memory (main) + Apple Reminders (working) + conversation history (archive)
2. **Medical assistant** : Historique patient en archive → résumé récent en main → consultation en working
3. **Agent dev sur monorepo** : Architecture codebase en archive → tickets récents en main → tâche courante en working

---

## Frameworks vs Patterns — Matrice de couverture

| Pattern \ Framework | LangGraph | CrewAI | AutoGen v0.4 | Semantic Kernel | OpenAI Agents SDK | LlamaIndex | Claude Code | Haystack |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Chain | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Router | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | — | ✅ |
| Self-Correction | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Orchestrator/Workers | ✅ | ⭐ natif | ✅ | ✅ | ✅ | ✅ | ⭐ natif | ✅ |
| Pipeline Parallèle | ✅ | ✅ | ⭐ natif | ✅ | — | ✅ | ✅ | ✅ |
| Supervisor/Evaluator | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Adversarial | ⭐ natif (cycles) | ✅ | ⭐ GroupChat | — | — | — | ✅ | — |
| Debate | ⭐ natif | ✅ | ⭐ natif | — | — | — | — | — |
| Specialist Swarm | ✅ | ⭐ natif | ⭐ natif | — | — | — | — | — |
| MapReduce | ✅ | — | ✅ | — | — | ✅ | — | ✅ |
| Plan→Execute→Verify | ⭐ natif | ✅ | ✅ | ✅ | — | ✅ | ⭐ natif | ✅ |
| Reflexion | ⭐ natif | — | ✅ | — | — | — | ✅ | — |
| ReAct | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ⭐ natif | ✅ |
| LATS | ⭐ natif | — | — | — | — | — | — | — |
| Hierarchical | ✅ | ⭐ natif | ⭐ natif | ✅ | — | — | ✅ | — |
| Guardian Agent | ✅ (custom) | — | ✅ (custom) | ✅ (custom) | — | — | — | — |
| Meta-Guardian | ✅ (custom) | — | — | — | — | — | — | — |
| Plan-Execute Split | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Handoff | ✅ | ✅ | ✅ | ✅ | ⭐ natif | — | — | — |
| Event-Driven | ✅ | — | ⭐ natif | — | — | ⭐ natif | — | — |
| ADW | — | — | — | — | — | ⭐ natif | — | ✅ |
| Puppeteer Swarm | ✅ | ⭐ natif | ⭐ natif | — | — | — | ⭐ natif | — |
| HITL | ⭐ natif | ✅ | ✅ | ✅ | ✅ | ✅ | ⭐ natif | ✅ |
| Blackboard | ✅ (state) | — | ⭐ natif | — | — | — | — | — |
| Market-Based | ✅ (custom) | — | ✅ (custom) | — | — | — | — | — |
| Agent-as-Tool | ✅ | ✅ | ✅ | ✅ | ⭐ natif | ✅ | ✅ | ✅ |
| Dynamic Spawning | ✅ (custom) | ✅ | ✅ | — | — | — | ✅ | — |
| Round Robin | ✅ | ✅ | ⭐ natif | ⭐ natif | — | — | — | — |
| Agentic RAG | ✅ | ✅ | ✅ | ✅ | ✅ | ⭐ natif | — | ⭐ natif |
| Memory-Augmented | ⭐ natif | — | ✅ | ✅ | — | ✅ | ⭐ natif* | — |

> **Légende** : ✅ = supporté (implémentable) | ⭐ = support natif (first-class, API dédiée) | — = non supporté / non pertinent
> \* Claude Code Memory-Augmented = via le système de mémoire natif de Claude

---

## Glossaire

| Terme | Définition |
|---|---|
| **Agent** | Système autonome combinant un LLM, des outils, et une boucle de décision |
| **Orchestrateur** | Agent central qui coordonne d'autres agents |
| **Worker** | Agent spécialisé qui exécute une tâche déléguée |
| **Guardian** | Agent de supervision qui vérifie la conformité et la sécurité |
| **Handoff** | Transfert de contexte et de contrôle entre agents |
| **HITL** | Human-in-the-Loop — intervention humaine dans le workflow |
| **Context window** | Taille maximale d'information qu'un agent peut traiter en une fois |
| **Tool-use** | Capacité d'un agent à appeler des outils externes (API, bash, etc.) |
| **Backtracking** | Retour à un état précédent après une impasse |
| **Fan-out / Fan-in** | Distribution (fan-out) puis agrégation (fan-in) de tâches parallèles |
| **SPOF** | Single Point of Failure — composant dont la panne arrête tout le système |
| **ADW** | Agentic Document Workflows — pipelines documentaires orchestrés par agents |
| **LATS** | Language Agent Tree Search — exploration arborescente avec backtracking |
| **ReAct** | Reason + Act — alternance raisonnement/action/observation |
| **Frontier model** | Modèle le plus capable (et le plus coûteux) disponible |
| **Event bus** | Infrastructure de messaging pour la communication event-driven |
| **Defense-in-depth** | Stratégie de sécurité multicouche |
| **MCTS** | Monte Carlo Tree Search — algorithme d'exploration arborescente probabiliste |
| **TRiSM** | Trust, Risk and Security Management — framework Gartner pour la gouvernance AI |
| **Blackboard** | Espace de connaissances partagé entre agents sans communication directe |
| **Bidding / Enchère** | Mécanisme où les agents proposent un score de confiance pour obtenir une tâche |
| **Agent-as-Tool** | Encapsulation d'un agent comme un outil callable par un autre agent |
| **Spawning** | Création dynamique d'un agent temporaire spécialisé à la volée |
| **Round Robin** | Tour de parole séquentiel fixe entre agents |
| **Agentic RAG** | Retrieval-Augmented Generation avec un agent qui décide dynamiquement quoi retriever |
| **Tiered Memory** | Architecture mémoire à niveaux (working / main / archive) pour dépasser le context window |
| **Grounded** | Réponse ancrée dans des données factuelles récupérées, réduisant les hallucinations |

---

> **Note** : Ce document est une référence vivante — 30 patterns couverts. Les patterns émergents (Guardian, Market-Based, Dynamic Spawning, Memory-Augmented) évoluent rapidement. Dernière mise à jour : Avril 2026.
