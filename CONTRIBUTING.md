# Contribuer

Ce repo est open source. Si tu veux améliorer un truc, corriger une erreur ou ajouter du contenu, c'est bienvenu.

Quelques règles avant de te lancer.

---

## Lis d'abord

1. Le [README](README.md) pour comprendre la structure
2. Le [STYLE.md](STYLE.md) pour comprendre le ton

Le STYLE.md n'est pas optionnel. Si ta PR sonne comme du ChatGPT, elle sera refusée. Pas par snobisme — parce que la crédibilité du repo repose là-dessus.

---

## Ce qui est bienvenu

**Corrections** — typos, erreurs factuelles, liens morts, code qui marche plus. Ouvre une PR directement, pas besoin d'issue.

**Exercices supplémentaires** — un exercice par chapitre c'est le minimum. Si tu en as un bon à proposer, fonce. Un bon exercice c'est : faisable en 15-30 min, sur un cas concret, avec un résultat vérifiable.

**Retours d'expérience** — tu as appliqué un pattern dans un vrai projet ? Tu as galéré à faire marcher un truc ? Ça intéresse tout le monde. Format libre, dans un bloc `> 💬 Retour terrain` en fin de section.

**Traductions** — le contenu est en français, mais à terme il pourra être traduit. Si tu veux porter un chapitre en anglais, ouvre une issue d'abord pour qu'on se coordonne.

**Diagrammes** — Mermaid uniquement (rendu natif GitHub + Obsidian). Si tu améliores ou ajoutes un diagramme, vérifie qu'il rend bien sur GitHub.

---

## Ce qui sera refusé

**Du texte qui sonne IA.** Relis le [STYLE.md](STYLE.md). Si tu trouves "il est important de noter que" ou "n'hésitez pas à" dans ta PR, réécris avant de soumettre.

**Du contenu sans exercice.** Chaque concept nouveau doit être accompagné d'au moins un exercice. Pas d'exception. Un chapitre sans exercice c'est un article de blog, pas un guide d'apprentissage.

**Du marketing.** Pas de "cette technologie révolutionnaire", pas de "solution de pointe", pas de liens affiliés, pas de promo déguisée.

**Des PR massives non discutées.** Si tu veux ajouter un chapitre entier ou restructurer quelque chose, ouvre une issue d'abord. On en discute, on se met d'accord, et ensuite tu codes.

---

## Structure d'un chapitre

Chaque chapitre suit la même structure :

```
XX-nom-du-chapitre/
├── README.md          ← Le concept principal (c'est quoi, pourquoi s'y intéresser)
├── [pages].md         ← Pages détaillées (une page = un sous-sujet)
└── exercises.md       ← Exercices pratiques
```

Le README.md du chapitre commence toujours par du concret — un exemple, un bout de code, un résultat. Jamais par trois paragraphes de théorie.

---

## Conventions

### Fichiers et dossiers
- Dossiers en anglais, lowercase, tirets : `08-subagents/`
- Fichiers en anglais, lowercase, tirets : `model-routing.md`
- Contenu en français

### Code
- Toujours avec le langage spécifié (````json`, ````bash`, ````yaml`)
- Commenté si c'est pas évident
- Testé avant de soumettre (si c'est exécutable)

### Termes techniques
La règle : utilise le mot que tu dirais à l'oral à un collègue dev.

```
hook, skill, token, prompt, context window,    ← on garde en anglais
pattern, pipeline, subagent, Guardian Agent

sécurité, coût, commande, exercice,            ← on garde en français
orchestration, diagramme
```

### Commits
Format libre mais clair. Pas besoin de conventional commits. Un message qui dit ce que t'as fait, c'est suffisant.

```
fix: lien mort dans chapitre 03
ajout exercice hook pre-commit chapitre 05
réécriture intro chapitre 00 — trop verbeux
```

---

## Process

1. Fork le repo
2. Crée une branche (`fix/lien-mort-ch03` ou `feat/exercice-hooks`)
3. Fais tes modifs
4. Relis avec le test du STYLE.md : "est-ce que je dirais ça à un collègue devant la machine à café ?"
5. Ouvre une PR avec une description courte de ce que tu as fait et pourquoi

Les PR sont relues manuellement. Pas de bot, pas de CI sur le contenu. Un humain lit, valide le fond et le ton, et merge.

---

## Signaler un problème

Une erreur, un lien mort, un truc pas clair ? Ouvre une issue. Pas besoin de template formel — décris le problème et où tu l'as trouvé.

---

## Code de conduite

Sois respectueux. Critique les idées, pas les personnes. Si tu es pas d'accord avec un avis du guide, argumente — les PR qui challengent un choix technique avec de bons arguments sont les meilleures.
