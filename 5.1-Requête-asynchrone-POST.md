# Exemple d'Endpoint PHP recevant des données de formulaire et retournant une structure JSON



## Appelant en JavaScript

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulaire JSON</title>
</head>
<body>
    <h1>Formulaire JSON</h1>
    <form id="dataForm">
        <label for="name">Nom:</label>
        <input type="text" id="name" name="name" required><br><br>
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required><br><br>
        <button type="submit">Envoyer</button>
    </form>
    <pre id="response"></pre>

    <script>
        document.getElementById('dataForm').addEventListener('submit', function(event) {
            event.preventDefault();

            // Récupérer les valeurs du formulaire
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;

            // Constituer le corps de la requête avec un objet JavaScript
            const data = {
                name: name,
                email: email
            };

            // Envoyer les données au serveur
            fetch('endpoint.php', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json'
                },
                body: JSON.stringify(data)
            })
            .then(response => response.json())
            .then(data => {
                document.getElementById('response').textContent = JSON.stringify(data, null, 2);
            })
            .catch(error => {
                console.error('Erreur:', error);
            });
        });
    </script>
</body>
</html>
```

## Endpoint PHP (`endpoint.php`)

```
<?php
header('Content-Type: application/json');

// Vérifier si la méthode de requête est POST
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Récupérer les données du formulaire
    $input = json_decode(file_get_contents('php://input'), true);
    $name = isset($input['name']) ? $input['name'] : '';
    $email = isset($input['email']) ? $input['email'] : '';

    // Exemple de réponse JSON
    $response = [
        'status' => 'success',
        'message' => 'Données reçues avec succès',
        'data' => [
            'name' => $name,
            'email' => $email
        ]
    ];

    // Retourner la réponse en JSON
    echo json_encode($response);
} else {
    // Réponse en cas de méthode non supportée
    $response = [
        'status' => 'error',
        'message' => 'Méthode non supportée'
    ];
    echo json_encode($response);
}
?>
```


## Explication

1. **Endpoint PHP (`endpoint.php`)** :
   - Le script PHP vérifie si la méthode de requête est POST.
   - Il récupère les données du formulaire à partir du corps de la requête en utilisant `file_get_contents('php://input')` et `json_decode`.
   - Il crée un tableau associatif `$response` contenant les données reçues et un message de succès.
   - Il utilise `json_encode` pour convertir le tableau en une chaîne JSON et l'envoie à l'appelant.
   - Si la méthode de requête n'est pas POST, il retourne une réponse d'erreur.

2. **Appelant en JavaScript** :
   - Le fichier HTML contient un formulaire avec des champs pour le nom et l'email.
   - Lorsque le formulaire est soumis, une requête `fetch` est envoyée à `endpoint.php` avec la méthode POST et les données du formulaire.
   - Les valeurs du formulaire sont récupérées et utilisées pour constituer un objet JavaScript simple.
   - La réponse est convertie en JSON et affichée dans un élément `<pre>` pour une meilleure lisibilité.

Cet exemple montre comment créer un endpoint PHP qui reçoit des données de formulaire et retourne une structure JSON, ainsi que comment envoyer ces données et afficher la réponse avec JavaScript.
