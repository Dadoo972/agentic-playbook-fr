# Agentic Coding Guide

Guide francophone sur l'agentic coding — de ton premier agent à l'orchestration multi-agents.

---

## C'est quoi

Un parcours progressif pour apprendre à bosser avec des agents de code. Pas juste de la complétion ou du chat — de vrais agents qui lisent un codebase, raisonnent, utilisent des outils, délèguent à d'autres agents.

Le contenu est en français. Les noms de dossiers sont en anglais (standard GitHub). Les termes techniques restent en anglais quand c'est l'usage courant (hook, skill, token, prompt...).

Les exemples utilisent Claude Code mais les concepts sont transférables à n'importe quel framework (LangGraph, CrewAI, AutoGen, etc.). Ce qui est spécifique à Claude Code est isolé dans les [annexes](appendices/claude-code-specifics.md).

---

## Sommaire

### Partie 1 — Comprendre

| # | Chapitre | Contenu |
|---|----------|---------|
| 00 | [Paradigm Shift](00-paradigm-shift/) | Un agent n'est pas un autocomplete |
| 01 | [First Contact](01-first-contact/) | Premier agent, premier ReAct, premier déclic |
| 02 | [Context Engineering](02-context-engineering/) | CLAUDE.md, rules, context window |
| 03 | [Tool Use](03-tool-use/) | Comment un agent raisonne et utilise des outils |

### Partie 2 — Construire

| # | Chapitre | Contenu |
|---|----------|---------|
| 04 | [Commands](04-commands/) | Prompts réutilisables |
| 05 | [Hooks](05-hooks/) | Automatisation du lifecycle |
| 06 | [Skills](06-skills/) | Expertise spécialisée packagée |
| 07 | [MCP](07-mcp/) | Connecter l'agent à des services externes |
| 08 | [Subagents](08-subagents/) | Déléguer à des agents spécialisés |
| 09 | [Agent Teams](09-agent-teams/) | Agents qui collaborent entre eux |

### Partie 3 — Maîtriser

| # | Chapitre | Contenu |
|---|----------|---------|
| 10 | [Orchestration Patterns](10-orchestration-patterns/) | 30 patterns d'orchestration documentés |
| 11 | [Building a Pipeline](11-building-a-pipeline/) | Construire un pipeline multi-agents |

### Partie 4 — Déployer

| # | Chapitre | Contenu |
|---|----------|---------|
| 12 | [Cost & Tokens](12-cost-and-tokens/) | Comprendre et maîtriser les coûts |
| 13 | [Security](13-security/) | Sécuriser un pipeline d'agents |
| 14 | [Evaluation](14-evaluation/) | Mesurer la qualité |
| 15 | [Adoption](15-adoption/) | Embarquer une équipe — retour d'expérience |

### Projet fil rouge

→ [Review Bot](fil-rouge/) — un système de code review multi-agents que tu construis chapitre après chapitre. Un seul agent au départ, un pipeline adversarial complet à la fin.

---

## Par où commencer

Jamais touché à un agent → [chapitre 00](00-paradigm-shift/)

Tu utilises déjà Claude Code ou Cursor → [chapitre 02](02-context-engineering/)

Tu veux comprendre les patterns multi-agents → [chapitre 10](10-orchestration-patterns/)

Tu dois faire adopter l'agentic à ton équipe → [chapitre 15](15-adoption/)

---

## Contexte

J'ai écrit ce guide parce qu'il n'existait pas en français. En anglais il y a des encyclopédies, des harnesses à 100K stars, des catalogues de skills. En français, quasiment rien de structuré.

C'est écrit depuis les tranchées — Tech Lead DevSecOps, ~40 développeurs .NET/Angular, monorepo de 10+ ans. Les retours d'expérience, les galères et les "j'aurais aimé savoir ça avant" sont réels.

Chaque chapitre a des exercices. Le fil rouge donne un projet concret à construire. L'objectif c'est que tu comprennes ce que tu fais, pas que tu copies des configs.

La [charte de style](STYLE.md) explique le ton du repo. Version courte : direct, des avis, pas de langue de bois.

---

## Contribuer

Les contributions sont bienvenues. Lis la [charte de style](STYLE.md) et le [guide de contribution](CONTRIBUTING.md) avant.

Bienvenu : corrections, exercices, retours d'expérience, traductions, diagrammes.
Refusé : texte qui sonne IA, contenu sans exercice, marketing.

---

## État

🚧 En construction — Avril 2026

| Élément | État |
|---|---|
| Structure & voix | ✅ |
| Chapitre 10 (30 patterns) | ✅ Draft |
| Chapitres 00-09, 11-15 | 📋 Structurés |
| Fil rouge | 📋 Brief prêt |

---

## Licence

Contenu : [CC BY-SA 4.0](LICENSE) — Réutilise avec attribution.
Code : [MIT](LICENSE-CODE)

---

*Maintenu par [Damien](https://github.com/xxx). Contributions bienvenues.*
