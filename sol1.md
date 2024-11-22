##### Exemple de Solution

Créez un fichier PHP (par exemple, `exercice.php`) et ajoutez le code suivant :

```
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Exercice PHP</title>
</head>
<body>
    <h1>Exercice PHP</h1>

    <?php
    // Affichage de Variables
    $nom = "John Doe";
    ?>

    <p>Bienvenue, <?php echo $nom; ?>!</p>

    <?php
    // Utilisation de Conditions
    $age = 25;
    if ($age >= 18) {
        $messageAge = "Vous êtes majeur.";
    } else {
        $messageAge = "Vous êtes mineur.";
    }
    ?>

    <p><?php echo $messageAge; ?></p>

    <?php
    // Utilisation de Boucles
    $hobbies = ["Lecture", "Sport", "Cinéma", "Voyage"];
    ?>

    <h2>Mes Passe-temps</h2>
    <ul>
        <?php
        foreach ($hobbies as $hobby) {
            echo "<li>$hobby</li>";
        }
        ?>
    </ul>

</body>
</html>
```

#### Instructions

1. Créez un fichier nommé `exercice.php`.
2. Copiez et collez le code ci-dessus dans ce fichier.
3. Ouvrez le fichier `exercice.php` dans votre navigateur web pour voir les résultats.