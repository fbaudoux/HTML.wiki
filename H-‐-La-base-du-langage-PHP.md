# Présentation du Langage PHP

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

Mais le caractère espace est un caractère comme un autre...  
Cela veut dire que je peux afficher des chaines de caractère et des variables ? 

```
<?php
  $prenom = "John";
  $nom = "Doe";
  echo "<h3>".$prenom . " " . $nom."</h3>";
?>
```

### Les types des variables

PHP supporte plusieurs types de données pour ces variables, y compris les chaînes de caractères, les nombres, les tableaux, etc.

```
<?php
  $string = "Hello, World!";
  $integer = 123;
  $float = 123.45;
  $boolean = true;
  $array = array("apple", "banana", "cherry");
?>
```

### Structures de Contrôle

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