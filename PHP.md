# Présentation du Langage PHP

## Introduction

PHP (Hypertext Preprocessor) est un langage de script côté serveur largement utilisé pour le développement web. Il est particulièrement adapté pour la création de pages web dynamiques et interactives. PHP est intégré dans le code HTML et permet de générer du contenu dynamique en fonction des interactions de l'utilisateur.

## Syntaxe de Base

### 1. Balises PHP

Le code PHP est inséré dans des fichiers HTML en utilisant des balises spéciales. Les balises les plus courantes sont `<?php` et `?>`.

```php
<?php
  // Votre code PHP ici
?>
```php

### 2. Commentaires

Les commentaires en PHP peuvent être de deux types : les commentaires sur une seule ligne et les commentaires sur plusieurs lignes.

```php
// Commentaire sur une seule ligne

/*
   Commentaire sur
   plusieurs lignes
*/
```php

### 3. Variables

Les variables en PHP commencent par le signe dollar (`$`) suivi du nom de la variable.

```php
<?php
  $nom = "John Doe";
  $age = 30;
  echo "Nom : " . $nom . ", Âge : " . $age;
?>
```php

### 4. Types de Données

PHP supporte plusieurs types de données, y compris les chaînes de caractères, les nombres, les tableaux, les objets, etc.

```php
<?php
  $string = "Hello, World!";
  $integer = 123;
  $float = 123.45;
  $boolean = true;
  $array = array("apple", "banana", "cherry");
?>
```php

### 5. Structures de Contrôle

#### a. Conditions

Les structures conditionnelles permettent d'exécuter du code en fonction de certaines conditions.

```php
<?php
  $age = 20;

  if ($age >= 18) {
      echo "Vous êtes majeur.";
  } else {
      echo "Vous êtes mineur.";
  }
?>
```php

#### b. Boucles

Les boucles permettent d'exécuter du code de manière répétitive.

```php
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
```php

### 6. Fonctions

Les fonctions permettent de regrouper du code réutilisable.

```php
<?php
  function greet($name) {
      return "Hello, " . $name . "!";
  }

  echo greet("John");
?>
```php

### 7. Tableaux

Les tableaux permettent de stocker plusieurs valeurs dans une seule variable.

```php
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
```php

## Conclusion

PHP est un langage puissant et flexible pour le développement web. Il permet de créer des pages web dynamiques et interactives en intégrant du code PHP dans des fichiers HTML. La maîtrise des structures de base comme les variables, les conditions, les boucles, les fonctions et les tableaux est essentielle pour développer des applications web efficaces avec PHP.

## Ressources

- [Documentation officielle de PHP](https://www.php.net/manual/fr/)
- [Tutoriel PHP](https://www.w3schools.com/php/)
- [PHP: The Right Way](https://phptherightway.com/)
