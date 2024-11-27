# Gestion des requêtes HTTP POST en PHP

## 1. Création d'un formulaire HTML

Pour envoyer des données via une requête POST, vous devez d'abord créer un formulaire HTML avec la méthode `POST`.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulaire POST</title>
</head>
<body>
    <form action="process_form.php" method="POST">
        <label for="name">Nom :</label>
        <input type="text" id="name" name="name"><br><br>
        <label for="email">Email :</label>
        <input type="email" id="email" name="email"><br><br>
        <input type="submit" value="Envoyer">
    </form>
</body>
</html>
```

## 2. Traitement des données POST en PHP

Lorsque le formulaire est soumis, les données sont envoyées au fichier spécifié dans l'attribut `action` du formulaire (`process_form.php` dans cet exemple). Vous pouvez accéder à ces données en utilisant la superglobale `$_POST` en PHP.

```
// process_form.php
<?php
// Vérifier si le formulaire a été soumis
if (\$_SERVER["REQUEST_METHOD"] == "POST") {
    // Récupérer les données du formulaire
    \$name = \$_POST['name'];
    \$email = \$_POST['email'];

    // Afficher les données récupérées
    echo "Nom : " . \$name . "<br>";
    echo "Email : " . \$email . "<br>";
} else {
    echo "Le formulaire n'a pas été soumis.";
}
?>
```

## 3. Réponse à la requête POST

Après avoir traité les données, vous pouvez renvoyer une réponse au client. Cela peut être une simple confirmation ou des données JSON pour une API.

```
// Exemple de réponse JSON
header('Content-Type: application/json');
echo json_encode(array("status" => "success", "message" => "Données reçues avec succès"));
```

## 4. Exemple complet

Voici un exemple complet avec un formulaire HTML et un script PHP pour traiter les données POST sans accès à la base de données :

### Formulaire HTML (`form.html`)

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulaire POST</title>
</head>
<body>
    <form action="process_form.php" method="POST">
        <label for="name">Nom :</label>
        <input type="text" id="name" name="name"><br><br>
        <label for="email">Email :</label>
        <input type="email" id="email" name="email"><br><br>
        <input type="submit" value="Envoyer">
    </form>
</body>
</html>
```

### Script PHP (`process_form.php`)

```
<?php
// Vérifier si le formulaire a été soumis
if (\$_SERVER["REQUEST_METHOD"] == "POST") {
    // Récupérer les données du formulaire
    \$name = \$_POST['name'];
    \$email = \$_POST['email'];

    // Afficher les données récupérées
    echo "Nom : " . \$name . "<br>";
    echo "Email : " . \$email . "<br>";

    // Exemple de réponse JSON
    header('Content-Type: application/json');
    echo json_encode(array("status" => "success", "message" => "Données reçues avec succès"));
} else {
    echo "Le formulaire n'a pas été soumis.";
}
?>
```

En suivant ces étapes, vous pouvez gérer les requêtes HTTP POST en PHP de manière simple et efficace, sans accès à une base de données. Les données du formulaire seront simplement affichées après soumission.
