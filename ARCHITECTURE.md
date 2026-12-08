# ARCHITECTURE — mes choix et leurs justifications

Règles :

- Je réponds avec **mes** mots, en citant **mon** code (fichier, fonction, type) ou **mes** essais.
- Une réponse = le choix, **l'alternative écartée**, et **ce qui se passerait** avec elle.
- 2 à 6 lignes suffisent. Une définition recopiée est refusée.

---

## Jalon 0 — Mise en route

### 0.1 Qu'est-ce que mon `.gitignore` exclut pour Rust, et que se passerait-il si je le versionnais ?

> Gitignore exclu target et debug car ce sont des exécutables créé à la compilation, donc à ne pas versionner. Si on versionnais ces fichiers on aurait tout,le cache des versions dev de l'application et les builds de release dans le repo.

### 0.2 `Cargo.toml` et `Cargo.lock` : qui écrit quoi ? Est-ce que je versionne `Cargo.lock` pour ce projet, et pourquoi ?

> Cargo.toml est écrit manuellement et sert pour spécifier les dépendances de l'application, le .lock est généré par Cargo et sert simplement à récupérer la version exacte des dépendances lors de la compilation. Cargo.lock est à versionner pour m'assurer d'avoir les bonnes versions des dépendances.

---

## Jalon 1 — Ownership (livre fermé)

### 1.1 En 5 lignes : *move*, emprunt `&`, emprunt `&mut`.

>

### 1.2 Pourquoi le compilateur refuse-t-il deux `&mut` en même temps ? Quel bug concret cela empêche-t-il ?

>

### 1.3 Un extrait à moi qui ne compile pas, le message d'erreur, et la raison.

```rust

```

>

### 1.4 Une fonction doit seulement lire une liste de valeurs. Que mets-tu comme type de paramètre, et que perd l'appelant avec les autres choix ?

>

---

## Jalon 2 — Modèle de données (avant tout code)

### Mon format, octet par octet

Photo du schéma possible : `img/02-plan.jpg`.

| Position | Taille | Contenu |
|---|---|---|
| | | |

Exemple à la main (entrée → octets de sortie) :

>

### Mon flux et mes erreurs

arguments → lecture → traitement → écriture

>

### 2.1 Pourquoi ce codage des répétitions ? Quelle autre option ai-je écartée, et sur quelle entrée aurait-elle posé problème ?

>

### 2.2 Quelle est la plus longue répétition qu'une unité de mon format sait représenter ? Que se passe-t-il au-delà ?

>

### 2.3 Comment `decompress` sait-il qu'on lui donne un fichier que mon programme n'a pas produit ?

>

### 2.4 Si on coupe mon `.rle` à n'importe quel endroit, est-ce que je le détecte toujours ? Démonstration.

>

### 2.5 Quel nom `decompress` donne-t-il au fichier restauré ? Que se passe-t-il si un fichier de ce nom existe déjà ?

>

### 2.6 Quels `enum` et `struct` ? Pour chacun, pourquoi ce choix plutôt que des `String`, des booléens ou des nombres ?

>

### 3 cas où mon plan pourrait échouer

1.
2.
3.

---

## Jalon 3 — CLI, fichiers, erreurs

### 3.1 Dans quel type je charge le contenu du fichier ? Quel autre type était possible, et quel fichier de test l'aurait fait échouer ?

>

### 3.2 Choisis une ligne de ton code avec `?`. Que fait-elle exactement quand ça échoue, et où l'erreur finit-elle par devenir un message ?

>

### 3.3 Pourquoi mon propre type d'erreur ? Qu'est-ce que `panic!`, `String` ou l'erreur d'entrée/sortie seule m'auraient fait perdre ?

>

### 3.4 Prends deux signatures de fonctions à moi : pour chaque paramètre, pourquoi je le prends par valeur ou par référence ?

>

### 3.5 Qu'est-ce qui est dans `lib.rs` et pas dans `main.rs` ? Qu'est-ce que je ne pourrais pas faire si tout était dans `main.rs` ?

>

---

## Jalon 4 — compress / decompress

### Mon pseudo-code (écrit avant le code)

```

```

### 4.1 Les signatures de `compress` et `decompress` : pourquoi ces types en entrée et en sortie ?

>

### 4.2 Laquelle des deux peut échouer, et pourquoi leur type de retour le reflète-t-il (ou non) ?

>

### 4.3 Boucle `for` ou itérateurs : qu'ai-je choisi, et qu'est-ce qui serait plus lisible ou moins lisible avec l'autre ?

>

### 4.4 Quel contenu donne la meilleure compression avec mon format, et lequel la pire ? Calcule les deux ratios.

>

### 4.5 Que se passe-t-il avec un fichier de 10 Go ? Quelle ligne de mon code impose cette limite, et pourquoi je l'accepte ?

>

### Écarts avec le plan du jalon 2

>

---

## Jalon 5 — Tests

### 5.1 Pour chaque test, quel bug précis attraperait-il ?

| Test | Bug attrapé |
|---|---|
| | |

### 5.2 Quels tests sont dans `src/`, lesquels dans `tests/`, et qu'est-ce que chaque emplacement a le droit de voir ?

>

### 5.3 Quel bug pourrait passer tous mes tests d'aller-retour, et quel test l'arrête ?

>

### 5.4 Qu'ai-je cassé volontairement, et quel test est devenu rouge ?

>

### Journal de debug (mon hypothèse **avant** de vérifier)

| Test qui échoue | Mon hypothèse | Vérification | Vraie cause |
|---|---|---|---|
| | | | |

---

## Bilan final (jalon 6)

- Temps de réécriture de `compress` à froid : ____ min
- Note de défense : __ / 20

### Différences entre ma réécriture et ma première version

>

### Si je recommençais, quel choix de ce fichier je changerais, et pourquoi ?

>

### Ce que Rust m'a forcé à faire qu'un autre langage m'aurait laissé ignorer

>
