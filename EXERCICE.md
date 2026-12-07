# EXERCICE — Apprendre Rust : un compresseur RLE en ligne de commande

Fil rouge du projet. **Tu codes, je challenge.** Je ne fournis aucun code Rust : tu peux me demander des indices, pas des solutions.

Budget : **9 h 30**, en blocs de 45 à 60 min.

## 0. Règles du jeu

- **Rust stable**, bibliothèque standard uniquement : aucune crate externe.
- **Un jalon à la fois.** Tu me dis « Jalon N terminé » → j'audite → je valide ou je refuse. Pas de jalon N+1 avant validation.
- **Un commit (ou plus) par jalon**, et un tag `jalon-N` sur le commit soumis à l'audit.
- **Tu n'entres dans un commit que ce que tu sais expliquer et réécrire sans aide.**
- **Commentaires dans le code** : uniquement le *pourquoi* (contrainte, arbitrage), jamais le *quoi*.
- **Les réponses de [ARCHITECTURE.md](ARCHITECTURE.md) sont personnelles** : elles citent *ton* code (fonctions, types, fichiers) ou *tes* essais. Une réponse qui pourrait être copiée d'un blog est refusée.
- **Une entrée de [JOURNAL.md](JOURNAL.md) par session.**

---

## 1. Cahier des charges

| Commande | Effet |
|---|---|
| `cargo run -- compress fichier.txt` | Lit le fichier, le compresse en RLE, écrit `fichier.rle`. |
| `cargo run -- decompress fichier.rle` | Restaure le fichier original **à l'identique, octet pour octet**. |

**RLE** (*run-length encoding*) : une suite de valeurs identiques est remplacée par l'information « cette valeur, tant de fois ». La façon de l'écrire dans le fichier, c'est **toi** qui la conçois.

### Règles strictes

- **R1 — Fidélité** : `decompress(compress(x))` redonne `x` pour **n'importe quel** fichier, quels que soient sa taille et son contenu.
- **R2 — Jamais de plantage** : toute erreur produit un message compréhensible sur la sortie d'erreur et un code de sortie non nul.
- **R3 — Pas de demi-résultat** : une commande qui échoue ne crée aucun fichier de sortie.

### Erreurs à gérer

- argument manquant (aucune commande, ou aucun fichier) ;
- commande inconnue ;
- fichier introuvable ;
- `decompress` sur un fichier que ton programme n'a pas produit ;
- `.rle` tronqué, quel que soit l'endroit de la coupure.

Hors périmètre : détecter un octet altéré au milieu du fichier, traiter des dossiers, lire en flux des fichiers plus gros que la mémoire.

---

## 2. Structure attendue du dépôt

```
Cargo.toml          (à créer par toi, jalon 0, à la racine)
src/
  main.rs           arguments, fichiers, affichage
  lib.rs            la logique RLE (jalon 3)
tests/              tests d'intégration (jalon 5)
EXERCICE.md         ce fichier : les attendus
ARCHITECTURE.md     tes choix et leurs justifications
JOURNAL.md          ton suivi de sessions
README.md           mode d'emploi (jalon 5)
```

Tu peux découper davantage (un module pour les erreurs, par exemple) si tu le justifies.

**La règle de séparation** : la logique RLE ne touche ni aux fichiers, ni aux arguments, ni à l'écran. Elle reçoit des données en mémoire et en renvoie. Tout le reste vit dans `main.rs`.

## 3. Ce que « la base en Rust » veut dire ici

| Notion | Jalon |
|---|---|
| Cargo, variables, types, fonctions, boucles | 0, 1 |
| Ownership, emprunts, slices, `Vec` | 1 |
| `struct`, `enum`, `match` | 2 |
| `Result`, `Option`, `?`, modules, traits (les bases), `String` / `&str` | 3 |
| Itérateurs (aperçu) | 4 |
| Tests unitaires et d'intégration | 5 |

Volontairement absents : lifetimes explicites, génériques avancés, smart pointers, concurrence, `async`. Ils ne tiennent pas dans 10 h.

---

## 4. Jalons

Rustlings s'installe et s'initialise **hors de ce dépôt**.

### Jalon 0 — Mise en route (45 min)

**Objectif** : un environnement qui marche.

**À étudier**

- [ ] Rust Book, chapitre 1
- [ ] Rustlings : `00_intro`

**Rendu technique**

- [ ] rustup installé et rust-analyzer configuré dans ton éditeur, par toi
- [ ] Projet Cargo à la racine de ce dépôt (`Cargo.toml` à côté de ce fichier)
- [ ] `cargo run` affiche « Hello »
- [ ] `.gitignore` relu : tu sais ce qu'un projet Rust doit ignorer
- [ ] Première entrée dans `JOURNAL.md`

**Définition de terminé** : `cargo build` passe sans warning ; aucun fichier généré par la compilation n'est suivi par Git.

**Rendu documentaire** → *Jalon 0* de `ARCHITECTURE.md` (2 questions).

---

### Jalon 1 — Bases et ownership (2 h)

**Objectif** : comprendre comment Rust gère la mémoire. C'est ce qui le distingue des autres langages.

**À étudier**

- [ ] Rust Book, sections 3.1 à 3.5
- [ ] Rust Book, chapitre 4 en entier, en redessinant sur papier les schémas pile / tas

**Rendu technique**

- [ ] Rustlings `01_variables`, `02_functions`, `03_if`
- [ ] Rustlings `04_primitive_types`, `05_vecs`, `06_move_semantics`

**Définition de terminé** : tu sais prédire si un petit extrait compile **avant** de le lancer (je t'en soumettrai 3 à l'audit).

**Rendu documentaire** → *Jalon 1* (4 questions, **livre fermé**).

---

### Jalon 2 — Modèle de données, sur papier (1 h)

**Objectif** : concevoir le programme avant de l'écrire. C'est le cœur du projet : **aucun code de la solution à ce jalon**.

**À étudier**

- [ ] Rust Book, chapitres 5 et 6
- [ ] Rust Book, section 8.1
- [ ] Rustlings : `07_structs`, `08_enums`

**Rendu technique**

- [ ] Le format du fichier `.rle` décrit octet par octet
- [ ] Un exemple à la main : un contenu d'entrée de ton choix, puis les octets exacts de la sortie
- [ ] La liste des `enum` et `struct` envisagés (en français, pas en Rust)
- [ ] Le schéma du flux arguments → lecture → traitement → écriture, avec chaque erreur de la section 1 placée dessus
- [ ] Après une pause : 3 cas où **toi** tu penses que ton plan peut échouer

**Définition de terminé** : quelqu'un d'autre pourrait écrire un décompresseur compatible avec le tien à partir de ta seule description.

**Rendu documentaire** → *Jalon 2* (6 questions).

---

### Jalon 3 — Ligne de commande, fichiers, erreurs (1 h 45)

**Objectif** : `cargo run -- compress fichier.txt` lit le fichier et affiche sa taille. Pas encore de compression.

**À étudier**

- [ ] Rust Book, chapitre 9
- [ ] Rust Book, sections 12.1 à 12.3 et 12.6 : à lire pour comprendre, pas pour recopier
- [ ] Rust Book, chapitre 7 (modules) et section 10.2 (traits)
- [ ] Rustlings : `12_options`, `13_error_handling` ; 2 exercices de `09_strings`, `10_modules`, `15_traits`

**Rendu technique**

- [ ] `src/main.rs` et `src/lib.rs`
- [ ] La commande demandée est représentée par un `enum`
- [ ] Un type d'erreur à toi, dont chaque variante a un message lisible
- [ ] Fichier valide → sa taille en octets s'affiche
- [ ] Argument manquant, commande inconnue, fichier introuvable → message + code de sortie non nul

**Définition de terminé**

- Aucun `unwrap`, `expect` ni `panic!` dans `src/`.
- `cargo build` et `cargo clippy` sans warning, `cargo fmt` appliqué.
- Pas de section `[dependencies]` remplie dans `Cargo.toml`.

**Rendu documentaire** → *Jalon 3* (5 questions).

---

### Jalon 4 — compress et decompress (2 h)

**Objectif** : compresser, décompresser, retrouver l'original.

**À étudier**

- [ ] Rust Book, section 13.2 (coupable si ça déborde : une boucle `for` suffit)
- [ ] Doc std : les méthodes des slices et de `Vec`
- [ ] Rustlings : 2 ou 3 exercices de `18_iterators`

**Méthode** : pseudo-code **sur papier** d'abord, puis le code. Bloqué plus de 15 min → demande un indice.

**Rendu technique**

- [ ] `compress` produit un fichier `.rle` conforme au format du jalon 2
- [ ] `decompress` restaure l'original
- [ ] Les 5 erreurs de la section 1 sont gérées
- [ ] Le programme affiche la taille avant, la taille après et le ratio

**Définition de terminé**

- Sur un texte **et** sur une image, `Get-FileHash` donne la même empreinte pour l'original et le fichier restauré.
- La logique de `lib.rs` respecte la règle de séparation (section 2).
- Les critères du jalon 3 tiennent toujours.
- Si ton format a changé depuis le jalon 2, `ARCHITECTURE.md` le dit et explique pourquoi.

**Rendu documentaire** → *Jalon 4* (5 questions).

---

### Jalon 5 — Tests et cas limites (1 h 15)

**Objectif** : prouver que ça marche au lieu de le croire.

**À étudier**

- [ ] Rust Book, sections 11.1 et 11.3
- [ ] Rustlings : `17_tests`

**Rendu technique**

Aller-retour `decompress(compress(x)) == x` sur :

- [ ] un fichier vide
- [ ] un seul octet
- [ ] 300 octets identiques
- [ ] un contenu binaire (une image)

Erreur propre sur :

- [ ] un `.rle` tronqué
- [ ] un fichier qui n'est pas un `.rle` à toi

Et :

- [ ] au moins un test qui vérifie les **octets exacts** produits par `compress`
- [ ] `README.md` : les deux commandes et la principale limite du programme

**Définition de terminé**

- `cargo test` est vert.
- Tu as cassé volontairement `compress` et vérifié qu'au moins un test devient rouge.
- Si ça déborde : 4 tests minimum, dont au moins un cas d'erreur.

**Rendu documentaire** → *Jalon 5* (4 questions + journal de debug).

---

### Jalon 6 — Récupération et défense (45 min)

**À faire 3 à 5 jours après le jalon 5.** Objectif : vérifier que ça tient dans le temps. Jalon non coupable.

**Rendu technique**

- [ ] Dans un nouveau projet, réécrire `compress` **sans regarder** ton code, en chronométrant
- [ ] Refaire un exercice de `06_move_semantics` et un de `13_error_handling`, sans aide

**Défense orale** : code fermé, je pose les questions une à une, puis tu rouvres le code pour vérifier.

| Question | Note /4 |
|---|---|
| Où y a-t-il un *move* ou un emprunt dans ton code, et pourquoi ? | |
| Que se passe-t-il, étape par étape, quand le fichier est introuvable ? | |
| Pourquoi ce format, et quelle autre option as-tu écartée ? | |
| Quelle est la limite de ton programme ? | |
| Quel bug t'a le plus appris, et comment l'as-tu trouvé ? | |

Barème : 0 = je ne sais pas · 2 = hésitant ou imprécis · 4 = clair et vérifié dans le code.

**Définition de terminé** : au moins 14/20, et tu sais expliquer chaque ligne de ton dépôt.

**Rendu documentaire** → *Bilan final*.

---

## 5. Protocole d'audit (ce que je vérifie)

Quand tu annonces la fin d'un jalon, j'inspecte dans cet ordre :

1. **Contraintes** : pas de crate externe, pas de `unwrap` / `expect` / `panic!`, règle de séparation respectée.
2. **Build et tests** : `cargo build`, `cargo clippy`, `cargo fmt --check`, `cargo test`, et la pertinence des tests (pas seulement leur couleur).
3. **Comportement** : je lance les commandes, y compris les cas d'erreur.
4. **Cohérence** : ce que dit `ARCHITECTURE.md` correspond à ce que fait le code.
5. **Réponses écrites** : exactes, précises, ancrées dans ton code, avec les conséquences (le *pourquoi*, pas la définition).

Verdict : ✅ **Validé** · 🟡 **Validé avec réserves** (à reprendre au jalon suivant) · ❌ **Refusé** (défauts bloquants listés, tu corriges et re-soumets).

Je dis **ce qui** ne va pas, jamais comment le corriger.

---

## Bonus — Codage de Huffman (hors budget, ≈ 8 à 12 h)

Seulement après le jalon 6.

- [ ] Étudier : Rust Book chapitre 15, `std::collections::BinaryHeap`, opérateurs bit à bit, Rustlings `19_smart_pointers`
- [ ] Plan papier d'abord : comment représenter l'arbre ? Que stocker dans l'en-tête ? Comment écrire des codes de longueur variable dans des octets, et que faire des bits restants ?
- [ ] Huffman compresse un texte **mieux** que RLE, et tu sais expliquer pourquoi
