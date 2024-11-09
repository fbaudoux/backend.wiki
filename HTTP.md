Le protocole HTTP est un choix très repandu pour faire communiquer le frontend et le backend.
En effet tous les sites Web sont diffusés via un navigateur et ce dernier connait nativement le protocole HTTP. 

Avant même que la notion de programmation backend n'apparaissent, les premières version des navigateurs émettait des requetes HTTP et recevaient une réponse qui contenait une page HTML statique qui était affichée par le navigateur.
C'etait donc déja le protocole HTTP.

Dans l'utilisation de ce protocole, on distingue 2 rôles

Client : Le client est généralement un navigateur web ou une application qui envoie des requêtes HTTP au serveur.
Serveur : Le serveur est un programme qui écoute les requêtes HTTP, les traite et renvoie des réponses.

Une requête HTTP est envoyée par le client au serveur pour demander une ressource ou effectuer une action.
Une requête HTTP comprend plusieurs éléments :
* Méthode HTTP : Indique l'action à effectuer (GET, POST, PUT, DELETE, etc.).
* URL : L'adresse de la ressource demandée.
* Version HTTP : La version du protocole HTTP utilisée (HTTP/1.1, HTTP/2, etc.).
* En-têtes HTTP : Des paires clé-valeur qui fournissent des informations supplémentaires sur la requête (comme les cookies, le type de contenu, etc.).
* Corps de la requête : Contient les données envoyées au serveur (utilisé principalement avec les méthodes POST et PUT).


GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Réponse HTTP :



Fonctionnement de HTTP
Modèle Client-Serveur :

Client : Le client est généralement un navigateur web ou une application qui envoie des requêtes HTTP au serveur.
Serveur : Le serveur est un programme qui écoute les requêtes HTTP, les traite et renvoie des réponses.
Requête HTTP :

Une requête HTTP est envoyée par le client au serveur pour demander une ressource ou effectuer une action.
Une requête HTTP comprend plusieurs éléments :
Méthode HTTP : Indique l'action à effectuer (GET, POST, PUT, DELETE, etc.).
URL : L'adresse de la ressource demandée.
Version HTTP : La version du protocole HTTP utilisée (HTTP/1.1, HTTP/2, etc.).
En-têtes HTTP : Des paires clé-valeur qui fournissent des informations supplémentaires sur la requête (comme les cookies, le type de contenu, etc.).
Corps de la requête : Contient les données envoyées au serveur (utilisé principalement avec les méthodes POST et PUT).
Exemple de requête HTTP :

<img width="1708" alt="image" src="https://github.com/user-attachments/assets/ae08a264-0805-460a-bf32-343ff2c2a5da">



Une réponse HTTP est envoyée par le serveur au client en réponse à une requête.
Une réponse HTTP comprend plusieurs éléments :
Version HTTP : La version du protocole HTTP utilisée.
Code de statut : Un code numérique indiquant le résultat de la requête (200 OK, 404 Not Found, etc.).
Message de statut : Une description textuelle du code de statut.
En-têtes HTTP : Des paires clé-valeur qui fournissent des informations supplémentaires sur la réponse (comme le type de contenu, la longueur du contenu, etc.).
Corps de la réponse : Contient les données renvoyées au client (comme le contenu HTML d'une page web).


Une réponse HTTP est envoyée par le serveur au client en réponse à une requête.
Une réponse HTTP comprend plusieurs éléments :
* Version HTTP : La version du protocole HTTP utilisée.
* Code de statut : Un code numérique indiquant le résultat de la requête (200 OK, 404 Not Found, etc.).
* Message de statut : Une description textuelle du code de statut.
* En-têtes HTTP : Des paires clé-valeur qui fournissent des informations supplémentaires sur la réponse (comme le type de contenu, la longueur du contenu, etc.).
* Corps de la réponse : Contient les données renvoyées au client (comme le contenu HTML d'une page web).
Exemple de réponse HTTP :


HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 137

<html>
<head><title>Example</title></head>
<body><h1>Hello, world!</h1></body>
</html>

Méthodes HTTP courantes
* GET : Utilisé pour récupérer des ressources du serveur. Les paramètres de la requête sont généralement inclus dans l'URL.
* POST : Utilisé pour envoyer des données au serveur, souvent pour créer ou mettre à jour des ressources. Les données sont incluses dans le corps de la requête.
* PUT : Utilisé pour mettre à jour une ressource existante ou créer une nouvelle ressource si elle n'existe pas.
* DELETE : Utilisé pour supprimer une ressource sur le serveur.
* HEAD : Similaire à GET, mais le serveur ne renvoie que les en-têtes de la réponse, sans le corps.
* OPTIONS : Utilisé pour demander les méthodes HTTP supportées par une ressource.
* PATCH : Utilisé pour appliquer des modifications partielles à une ressource.


Codes de statut HTTP courants
* 200 OK : La requête a réussi.
* 201 Created : La requête a réussi et une nouvelle ressource a été créée.
* 204 No Content : La requête a réussi, mais il n'y a pas de contenu à renvoyer.
* 301 Moved Permanently : La ressource a été déplacée de manière permanente à une nouvelle URL.
* 302 Found : La ressource a été déplacée temporairement à une nouvelle URL.
* 400 Bad Request : La requête est mal formée ou incorrecte.
* 401 Unauthorized : L'authentification est requise pour accéder à la ressource.
* 403 Forbidden : L'accès à la ressource est interdit.
* 404 Not Found : La ressource demandée n'a pas été trouvée sur le serveur.
* 500 Internal Server Error : Une erreur interne s'est produite sur le serveur.
* 503 Service Unavailable : Le serveur est temporairement indisponible.




