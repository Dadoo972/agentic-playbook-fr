# Ce que ça change dans ta tête

## Tu micro-manages ?

```
❌  Ouvre src/controllers/UserController.ts, va ligne 42, 
    ajoute un try-catch autour de l'appel à createUser()

✅  L'endpoint POST /api/users ne gère pas les erreurs. 
    Ajoute du error handling avec des tests.
```

Dans le premier cas, c’est toi qui fais le diagnostic et l’agent qui tape. Dans le second, tu décris le problème et l’agent trouve où, quoi et comment. Il va peut-être traiter 5 endpoints que tu n’aurais pas vus.

## Tu soignes tes prompts mais pas ton contexte ?

Le même prompt donne un résultat médiocre sur un projet sans doc et un résultat solide avec un bon CLAUDE.md.

```markdown
# CLAUDE.md
Architecture : Clean Architecture, 3 couches (API / Application / Domain)
Tests : xUnit, FluentAssertions, Moq. Convention : {Classe}Tests.cs
Logging : Serilog, structured logging, pas de console.log
```

Avec ces 3 lignes, l’agent sait où mettre le code, comment nommer les tests, quel logger utiliser. Sans, il devine. Voir [chapitre 02](../02-context-engineering/).

## Tu interromps la boucle ?

L’agent raisonne, agit, observe le résultat, recommence. Entre 5 et 15 étapes sur un bug moyen.

```
🧠 "Je cherche le bug dans l'auth"
🔍 Lecture de src/auth/tokenService.ts
🧠 "validateToken() peut throw mais n'est pas dans un try-catch"
🔧 Ajout du try-catch + log d'erreur
🏃 npm test
❌ Un test casse — le mock attendait un throw non catché
🔧 Correction du mock
🏃 npm test
✅ Tout passe
```

Si tu corriges à chaque étape tu casses ce mécanisme. Il faut le laisser finir et review après.

## Tu commences trop gros ?

Commence petit. Un bug clair, des tests à écrire, de la doc à générer. Tu calibres, tu montes. Filer un projet complet à un agent que tu n’as jamais testé c’est comme filer un projet d’archi à quelqu’un que tu ne connais pas.

-----

→ [Exercices](exercises.md)