# Présentation du Langage PHP

## Introduction

PHP (Hypertext Preprocessor) est un langage de script côté serveur largement utilisé pour le développement web. Il est particulièrement adapté pour la création de pages web dynamiques et interactives. PHP est intégré dans le code HTML et permet de générer du contenu dynamique en fonction des interactions de l'utilisateur.

## Syntaxe de Base

On vient de voir la commande echo

```
<?php
echo "<h2>Bienvenue</h2>";
?>
```

Cette commande va insérer dans le code HTML, la chaine de caractères qui lui est passée en paramètres.
Ce n'est pas très utile si cette chaine n'est pas construite dynamiquement.

Pour construire des chaines de caractères dynamiques, nous allons utiliser les variables.

### Variables

Une variable est composée d'un nom à qui l'on va associer une valeur.
Les variables en PHP commencent par le signe dollar (`$`) suivi du nom de la variable.

```
<?php
  $nom = "John Doe";
  echo $nom;
?>
```

Ajoutez ce code dans notre page, en dessous du "Bienvenue"

On peut utiliser la commande echo avec plusieurs variables.
Il suffit de mettre un point "." entre les variables.  
Exemple:  

```
<?php
  $prenom = "John";
  $nom = "Doe";
  echo $prenom.$nom;
?>
```

Essayez dans votre page.  
Zut, il n'y a pas l'espace entre le nom et le prénom  

```
<?php
  $prenom = "John";
  $nom = "Doe";
  echo $prenom . " " . $nom;
?>
```


### 4. Types de Données

PHP supporte plusieurs types de données, y compris les chaînes de caractères, les nombres, les tableaux, les objets, etc.

```
<?php
  $string = "Hello, World!";
  $integer = 123;
  $float = 123.45;
  $boolean = true;
  $array = array("apple", "banana", "cherry");
?>
```

### 5. Structures de Contrôle

#### a. Conditions

Les structures conditionnelles permettent d'exécuter du code en fonction de certaines conditions.

```
<?php
  $age = 20;

  if ($age >= 18) {
      echo "Vous êtes majeur.";
  } else {
      echo "Vous êtes mineur.";
  }
?>
```

#### b. Boucles

Les boucles permettent d'exécuter du code de manière répétitive.

```
<?php
  // Boucle for
  for ($i = 0; $i < 5; $i++) {
      echo "Numéro : " . $i . "<br>";
  }

  // Boucle while
  $i = 0;
  while ($i < 5) {
      echo "Numéro : " . $i . "<br>";
      $i++;
  }

  // Boucle foreach
  $fruits = array("apple", "banana", "cherry");
  foreach ($fruits as $fruit) {
      echo "Fruit : " . $fruit . "<br>";
  }
?>
```

### 6. Fonctions

Les fonctions permettent de regrouper du code réutilisable.

```
<?php
  function greet($name) {
      return "Hello, " . $name . "!";
  }

  echo greet("John");
?>
```

### 7. Tableaux

Les tableaux permettent de stocker plusieurs valeurs dans une seule variable.

```
<?php
  // Tableau indexé
  $fruits = array("apple", "banana", "cherry");
  echo $fruits[0]; // Affiche "apple"

  // Tableau associatif
  $person = array(
      "name" => "John Doe",
      "age" => 30,
      "city" => "New York"
  );
  echo $person["name"]; // Affiche "John Doe"
?>
```