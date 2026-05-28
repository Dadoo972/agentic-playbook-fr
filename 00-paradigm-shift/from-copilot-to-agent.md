# Ce que ça change concrètement

Un agent tourne dans ton terminal. Il a accès à tout le repo. Il peut lire et écrire des fichiers, lancer du bash, exécuter tes tests, parcourir l’arborescence, commiter.

Voilà ce que ça donne en vrai.

## Exemple : trouver un bug

Tu lances l’agent et tu tapes :

```
> L'endpoint POST /api/users renvoie une 500 quand l'email est vide.
```

L’agent fait ça tout seul :

```
🔍 Lecture de src/routes/users.ts
🔍 Lecture de src/controllers/UserController.ts
🧠 Le controller appelle createUser() sans valider l'input
🔍 Lecture de src/services/UserService.ts
🧠 createUser() fait un INSERT direct — ça crash sur la contrainte NOT NULL
🔧 Écriture de src/validators/userValidator.ts (nouveau fichier)
🔧 Modification de src/controllers/UserController.ts (ajout validation)
🔧 Écriture de src/tests/userValidation.test.ts
🏃 npm test
❌ 1 test échoue — le mock de UserService ne gère pas le cas vide
🔧 Modification de src/tests/userValidation.test.ts
🏃 npm test
✅ 12 tests passent
```

Toi tu n’as ouvert aucun fichier. Tu n’as pas dit où chercher. L’agent a navigué, diagnostiqué, corrigé, testé et re-corrigé. En quelques minutes.

## Exemple : refactoring sur 30 fichiers

```
> Tous nos logs utilisent console.log. Remplace par le logger Winston 
> qu'on a déjà configuré dans src/lib/logger.ts.
```

```
🔍 Lecture de src/lib/logger.ts — ok, Winston configuré avec niveaux info/warn/error
🔍 Recherche de console.log dans tout le projet...
🧠 34 occurrences dans 28 fichiers
🔧 Modification de src/controllers/UserController.ts (3 occurrences)
🔧 Modification de src/controllers/OrderController.ts (2 occurrences)
🔧 Modification de src/services/PaymentService.ts (4 occurrences)
   ... (25 fichiers de plus)
🏃 npm test
✅ 89 tests passent
🏃 grep -r "console.log" src/ — 0 résultat
```

Manuellement ça te prend une heure avec des find/replace et des vérifications. L’agent le fait en remplaçant chaque appel par le bon niveau de log (info, warn, error) selon le contexte.

## Les limites

Ça marche bien sur des tâches concrètes et vérifiables. Un bug avec un message d’erreur, des tests à écrire, un refactoring de pattern, de l’exploration de code, de la doc.

Les choix d’archi, le code algorithmique, le contexte métier, c’est toujours toi.

Et un fix qui passe les tests peut quand même être faux. Il faut review.

-----

→ [Ce que ça change dans ta tête](mental-models.md)