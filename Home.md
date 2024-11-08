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

Le backend a géré lors de cet appel : 
* la gestion des données ( et de la communication avec les bases de données ) => pour récupérer tous les articles qui correspondent 
* la logique métier => pour les ordonner

Nous n'étions pas identifié sur le site de la FNAC donc pas de gestion de l'identification et des autorisations ici, toutefois beaucoup d'informations peuvent être comprises en analysant cet appel.

Commençons par fermer le détail de la réponse via la croix.

<img width="769" alt="image" src="https://github.com/user-attachments/assets/f766c1b4-a052-43bf-a997-3960fbf44e69">

Nous obtenons quelques informations générales sur l'appel : 
<img width="1289" alt="image" src="https://github.com/user-attachments/assets/605afe90-5dad-42e9-a6c4-656314fd088b">

Ce qui va nous intéresser dans un premier temps, c'est la colonne type. Ici la valeur de la colonne type vaut "Fetch"
Dans les devs tools, nous sommes dans l'onglet nommé "Network" et nous voyons donc ici tous les appels faits sur le réseau.
On voit d'ailleurs que l'on peut filtrer les appels par type et que les différents type proposés sont les suivants : 

<img width="540" alt="image" src="https://github.com/user-attachments/assets/dc280ff0-407a-4f26-add9-cf5c66bb543e">

On voit que le type "Fetch" qui nous intéresse, est aussi appelé XHR.

XHR est l'acronyme de "XMLHttpRequest". Il s'agit d'une API (Application Programming Interface) intégrée dans les navigateurs web qui permet aux applications web de communiquer avec des serveurs en arrière-plan, sans avoir besoin de recharger la page web.

Cela parle de communiquer avec un serveur, donc la programmation backend se fait sur les serveurs ? Oui , c'est même un synonyme, on parlera de programmation backend ou de programmation serveur, c'est la même chose. D'ailleurs le fait d'appeler le backend depuis une page Web s'appelle faire un appel serveur ou faire une requête vers le serveur.

Mais alors pourquoi, il y a plein d'onglet permettant de filtrer les différents appels réseaux, ce ne sont pas tous les mêmes ? 
Non , il y a des appels qui permettent au navigateur de télécharger des fichiers, c'est le cas des images,des feuilles de style ou encore des pages HTML. 
Ceux sont bien des appels serveurs mais pour obtenir des ressources statiques qui sont généralement distribuées depuis un serveur Web.

La programmation backend ne se fait pas sur un serveur Web ? Non ,la majeur partie du temps, il s'agit d'un serveur applicatif. Il existe toutefois des serveurs Web qui font aussi serveurs Applicatifs via des extensions.

La programmation backend est dédiée aux sites Web ? Pas du tout, le backend peut être également appelé depuis une application mobile ou même depuis un logiciel installé sur un PC. Il est nécessaire que la partie qui appelle le backend sache comment s'y prendre pour dialoguer avec lui. En clair, le client doit connaître le protocole du backend.

Le protocole ? Oui, pas exemple si le client et le serveur connaissent tous les deux le protocole HTTP , alors ils peuvent dialoguer via ce protocole. C'est le cas dans énormément d'applications aujourd'hui. Mais HTTP n'est pas le seul protocole existant, on pourrait aussi utiliser SOAP par exemple 

 






