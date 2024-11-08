Developpement Backend

Nous allons voir ensemble ce que l'on appelle le développement backend et en quoi il intervient dans le développement de sites Web dynamiques.

Le backend gère toutes les opérations en arrière-plan qui permettent à une application ou à un site Web de répondre aux requêtes des utilisateurs.

Les opérations d'arrière-plan ? 
Oui , c'est à dire : 
* la gestion des données ( et de la communication avec les bases de données )
* la logique métier
* l'authentification
* les autorisations

Peut-on avoir un exemple pour mieux comprendre ? 
Oui , nous allons tout de suite voir un exemple en nous rendant sur le site de la FNAC et nous allons utiliser le champ de recherche pour trouver une playstation 5. Ce qui nous intéresse c'est que nous allons déclencher un appel backend.
Voyons cela en détails.


Pour observer l'appel vers le backend : 
* Ouvrir les "dev tools" en utilisant la touche F12 sous chrome (repère 1 dans la prise d'écran)
* Sélectionner l'onglet "Network" des devs tools. (repère 2)
* Saisir ps5 dans la partie filtre. (repère 3)
* Saisir ps5 dans le champ de recherche du site de la FNAC (repère 4)
* Un appel backend apparait alors dans les devs tools (repère 5)
* Sélectionner l'onglet "Response" de l'appel backend (repère 6)

On constate que les données affichées dans l'autocomplete du site, nous ont été retournées via le réseau à la suite de l'appel backend.

<img width="1343" alt="image" src="https://github.com/user-attachments/assets/4684cb57-7b4d-405d-a958-1ece156bd8fb">







