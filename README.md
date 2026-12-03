# Base Ex Loop

Exercice Java sur les boucles et la validation de saisie. Les deux programmes classent des entiers selon leur signe et leur parité. Dans les deux cas, zéro est traité comme positif et pair.

## Utilisation

Avec un JDK, depuis la racine :

```bash
javac -d out src/TestLoopUser.java src/TestNumberLoop.java
java -cp out TestLoopUser
java -cp out TestNumberLoop 10 -3 0
```

- [TestLoopUser.java](src/TestLoopUser.java) lit les entiers au clavier, signale les saisies invalides et s’arrête avec `q` ou `Q`.
- [TestNumberLoop.java](src/TestNumberLoop.java) traite un entier par argument. Il affiche un message s’il manque les arguments ; une valeur non entière provoque une `NumberFormatException`.

Aucune dépendance externe. Le dossier `out/` contient les fichiers compilés à partir des sources.
