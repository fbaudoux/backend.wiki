# Exemple d'appel asynchrone GET retournant une structure JSON

## Appelant en JavaScript

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Appelant JSON</title>
</head>
<body>
    <h1>Appelant JSON</h1>
    <button id="fetchData">Récupérer les données</button>
    <pre id="response"></pre>

    <script>
        document.getElementById('fetchData').addEventListener('click', function() {
            fetch('endpoint.php')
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
header('Content-Type: application/json');

// Exemple de données à retourner
$response = [
    'status' => 'success',
    'message' => 'Données récupérées avec succès',
    'data' => [
        'id' => 1,
        'name' => 'John Doe',
        'email' => 'john.doe@example.com'
    ]
];

// Retourner la réponse en JSON
echo json_encode($response);
```



## Explication

1. **Endpoint PHP (`endpoint.php`)** :
   - Le script PHP définit un en-tête `Content-Type` pour indiquer que la réponse sera en JSON.
   - Il crée un tableau associatif `$response` contenant les données à retourner.
   - Il utilise `json_encode` pour convertir le tableau en une chaîne JSON et l'envoie à l'appelant.

2. **Appelant en JavaScript** :
   - Le fichier HTML contient un bouton pour déclencher la récupération des données.
   - Lorsque le bouton est cliqué, une requête `fetch` est envoyée à `endpoint.php`.
   - La réponse est convertie en JSON et affichée dans un élément `<pre>` pour une meilleure lisibilité.

Cet exemple montre comment créer un endpoint PHP simple qui retourne des données JSON et comment les récupérer et les afficher avec JavaScript.
