# Commandes
- création d'un projet cargo : `cargo new`
- compiler un projet : `cargo build`
- compiler un projet pour release : `cargo build --release`
- compiler et run : `cargo run`
- check si c'est compilable : `cargo check`

# Chapitres du Rust Book

## Chap 1 : Prise en main

- Cargo : système de compilation et de gestion de paquets de Rust
- Cargo.toml : package de l'application et ses dépendances

## Chap 3 : Les concepts courants
### 3.1 : Les variables et la mutabilité
- `let` : créer une variable immuable
- `let mut` : permet de créer une variable modifiable
- `const` : créer une constante, type de la valeur obligatoire, constante => expression constante, pas de valeur calculée à l'exécution
  - Ex : `const x: u32 = 6*6`
- Convention des const : snake case en majuscule
- On peut redéclarer une `let` avec le même nom qu'une ancienne, la deuxième masque la première
- Portée : sous ensemble du code
- 

### 3.2 : Les types de données
- 2 types de données : **scalaires** et **composées**
- Parfois il faut préciser le type pour aider le compilateur
    - Ex : `let supposition: u32 = "42".parse().expect("Ce n'est pas un nombre !");`
- Type **scalaire** :
    - Représente une seule valeur
    - 4 principaux types scalaires : *entiers*, *nombres à virgule*, *booléens* et *caractères*.
    
    - **Les entiers** :
        - Commencent par **u** ou **i** (u quand le signe n'est pas important, i sinon)
        - Ex : `u8,i16,i32,i64,i128` ou `isize/usize` (dépend de l'architecture de l'ordinateur)
        - Les nombres peuvent avoir un suffixe pour être plus lisibles. 1_000 = 1000
    - **Les nombres à virgule** :
        - `f32` ou `64`
        - Stockées sous le format x.y. Ex: ` let x = 2.0; // f64` 

    - **Opérations arithmétiques** :
        - +, -, *, / (si chiffres à virgule retournera virgule sinon arrondi avec des entiers) et %.
    
    - **Type booléen**
        - `bool` : true/false
    
    - **Type caractère** :
        - `char` : type immuable, guillements simples pour un littéral seule, double pour une chaine

- Type **composé** :
    - **Les tuples** :
        - `tup`: permet de déclarer un tuple. Ex : `let tup = (500, 6.4, 1);`
        - Préciser le type : `(i32, f64, u8)`
        - Destructuration pour assigner des valeurs : `let (x, y, z) = tup;`
        - Accès aux valeurs du tuple avec un point. Ex : `x.0`

    - **Les tableaux** :
        - `let a = [1,2,3]` : permet de déclarer un tableau de valeur
        - Chaque élément doit être du même type
        - Tableaux => allouent les données sur la pile (*stack*) plutôt que sur le tas (*heap*).
        - Le nombre d'éléments dedans est fixe
        - Type d'un tableau : `let a: [i32;5]`. Type de la liste puis longueur.
        - Init un tableau avec la même valeur x fois : `let a = [3;5]`
        - Accéder aux éléments d'un tableau : `let premier = tableau[0]`.

### 3.3 : Les fonctions
- Fonction main : point d'entrée
- Pas besoin de return dans une fonction pour avoir une valeur;
- Instructions vs expressions :
    - Instruction : effectue une action sans retourner de valeur
    - Expression : évaluées pour retourner une valeur comme résultat
    - Exemple d'expression : `fn plus_un(x: i32) -> i32 {x + 1;}` : sans point virgule return automatique

### 3.4 : Les commentaires
- `//` : Commentaire de base

### 3.5 : Les structures de contrôle
- `if/else`
    - `if x {}`: ne compile pas, pas comme en TS où la variable est convertie en bool
    - `else if`
    - On peut mettre un `if` dans une déclaration de variable.
        ```rust
        let condition = true
        let nombre = if condition { 5 } else { 6 }
        ```
    - Les valeurs du `if/else` doivent être du même type

- 3 types de boucles en Rust : `loop, while, for` :
    - `loop` : permet d'exécuter un bloc jusqu'à l'infini ou l'arrêt. Utile dans les cas où l'on doit réessayer après un échec.
        - `break` : permet d'arrêter, peut retourner une valeur
        - `continue` : permet de sauter une partie du code
        - `break` peut retourner une valeur. Ex : 
            ```rust
            let result = loop { break 4};
            ```
    - `while` : boucle conditionnelle qui s'arrête avec `break`
    ```rust
    while a < 5 {
        //todo
    }
    ```
    - `for`: boucle itérative.
    ```rust
    for element in a{
        //todo
    }
    ```

## Chap 4 : La possession (ownership)
### 4.1 Qu'est ce que la possession ?

- Possession : jeu de règles qui gouvernent la gestion de la mémoire par un programme Rust.

- 2 emplacements mémoire pour le code : Pile (stack) vs stack (heap)

- **Pile** (*stack*) : LIFO
    - Toute donnée stockée dans la pile doit avoir une taille connue et fixe
    - Les données avec une taille inconnue -> le tas

- **Tas** (*heap*)
    - On demande une quantité d'espace mémoire -> le gestionnaire de mémoire va trouver un tas assez grand -> il retourne le pointeur qui est l'adresse de l'emplacement
    - Le pointeur a une taille connue et fixe donc il est stocké sur la pile, mais pour la vraie donnée il faut suivre le pointeur

- Empiler est plus rapide qu'allouer sur le tas. Et accéder aux données du tas est plus lent car il faut suivre le pointeur.

- **Les règles de la possession** :
    - Chaque variable a une variable qui s'appelle son propriétaire
    - Un seul propriétaire
    - Quand le propriétaire sort de la portée, la valeur sera supprimée

- **Portée de la variable** :
    - Une **portée** est une zone d'un programme dans laquelle un élément est en vigueur
    ```rust
    {                    // s n'est pas en vigueur ici, elle n'est pas encore déclarée
        let s = "hello"; // s est en vigueur à partir de ce point

        // on fait des choses avec s ici
    }                    // cette portée est maintenant terminée, et s n'est plus en vigueur
    ```
    - Quand s rentre dans la portée elle est en vigueur jusqu'à ce qu'elle sorte de la portée.

- **Le type String** :
    - Type mutable pour les chaines de caractères (mutable comparé à char)
    ```rust
    let mut s = String::from('hello')
    s.push_str(", world")
    ```

- **Mémoire et allocation** :
    - Pour char, on connait le contenu de la compilation, pas pour string.
    - En Rust, la mémoire est automatiquement libéré dès que la variable sort de la portée.
    ```rust
    {
        let s = String::from("hello"); // s est en vigueur à partir de ce point
    
        // on fait des choses avec s ici
    }                                  // cette portée est désormais terminée, et s
                                       // n'est plus en vigueur maintenant
    ```

- Exemples :
    - Ci-dessous, on a 2 valeurs avec une taille connue et fixe, donc elles sont dans la pile. 
        ```rust
            let x = 5;
            let y = x;
        ```
    - Maintenant avec des valeurs comme `String`:
        ```rust
            let s1 = String::from("hello");
            let s2 = s1;
        ```
        - La seconde ligne fait une copie de la première, mais en réalité, elle sauvegarde une copie de l'emplacement mémoire, pas de la valeur
        - <img src="https://jimskapt.github.io/rust-book-fr/img/trpl04-01.svg" width="200">
        - <img src="https://jimskapt.github.io/rust-book-fr/img/trpl04-02.svg" width="200">
        - Comme Rust appelle automatiquement drop, donc s1 et s2 essayeraient de libérer la même mémoire (erreur de *double libération*)
        ```rust
        let s1 = String::from("hello");
        let s2 = s1;
        
        println!("{}, world!", s1); //Erreur de compilation, car après s2 = s1, 
        //la mémoire est libérée par sécurité
        ```

        - Dans ce cas on a un **déplacement** (pas une copie profonde car la variable est supprimée), le pointeur est copié (taille/capacité sans copier les données). S1 a été déplacé dans S2.
        - <img src="https://jimskapt.github.io/rust-book-fr/img/trpl04-04.svg" width="200">

- **Interactions entre les variables et les données**
    - Pour faire une vraie copie de données sur le tas on utilise `clone`
    ```rust
    let s1 = String::from("hello");
    let s2 = s1.clone();
    ```
    - Le comportement attendu est donc le suivant : 
    - <img src='https://jimskapt.github.io/rust-book-fr/img/trpl04-03.svg' width='200'>

- **Donnée de la pile : la copie**
    - Pour les types comme les entiers, ils ont une taille connue au moment de la compilation, donc ils sont stockés dans la pile. Donc il n'y a pas de raison d'appeler clone ici.

    - Rust a une annotation, le trait `Copy`, si un type implémente ce trait, une variable sera toujours en vigueur après avorir été affectée à une autre variable.

    - Les types qui implémentent le trait `Copy` sont (globalement) tout groupe de valeur scalaire, et tout ce qui ne nécessite pas d'allocation mémoire