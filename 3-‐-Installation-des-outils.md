Pour créer des sites web dynamiques, nous avons besoin : 

* d'un serveur Web pour distribuer les ressources statiques (pages HTML, css, images,...)
* d'un serveur applicatif pour les services backend
* d'une base de données

Il existe donc des packages logiciels qui regroupent ces 3 composants.
Dans le cadre de ce module, nous allons utiliser le package XAMPP

 <img width="1376" alt="image" src="https://github.com/user-attachments/assets/e11c8fcb-8eaa-4f45-bca6-5d88b8885874">

L'installation est différente selon le type de système d'exploitation. On ne pourra pas ici détailler les étapes pour chaque système d'exploitation. 
Donc, vous allez essayer d'installer le package sur vos ordinateurs personnels. 
Si vous ne parvenez  pas à installer XAMPP sur un ordinateur, alors vous devrez travailler avec un binôme

Une fois le package installé et les logiciels démarrés, on peut accèder à une interface d'administration de XAMPP

<img width="661" alt="image" src="https://github.com/user-attachments/assets/02377ea3-9e03-41df-8163-300ddd9540d5">

L'onglet "Manager Servers" nous permet de voir quels sont les logiciels du package qui sont démarrés.
Pour le moment, nous allons utiliser uniquement Apache Web Server donc on peut stopper les autres composants.

<img width="643" alt="image" src="https://github.com/user-attachments/assets/a64ed600-4928-4027-9c27-f6e2580c69c3">

Depuis l'onglet "Welcome", nous avons accès à plusieurs boutons.
Il y a notamment "Go to Application" qui démarre le navigateur sur l'adresse http://localhost
Il y a également "Open Application Folder" qui ouvre le navigateur de fichier et nous amène dans un répertoire dont le contenu ressemble à ça : 

<img width="750" alt="image" src="https://github.com/user-attachments/assets/43ae7fee-f2f5-4bfc-ac52-9f93082c91fe">
 

Le répertoire qui va nous intéresser se nomme "htdocs". Le package XAMPP installe un serveur Apache et ce serveur distribue les fichiers qui se trouvent dans htdocs. 

Nous pouvons donc créer dans le repertoire "htdocs" un répertoire "isme" qui sera notre répertoire de travail.

<img width="740" alt="image" src="https://github.com/user-attachments/assets/d39b123e-d3da-4a96-b96c-59391605eb34">

Dans ce répertoire de travail, nous pouvons créer un fichier hello.html qui affiche juste "Hello !"
```
<html>
<body>
 <h1>Hello !</h1>
</body>
</html>
```

Si on ouvre le navigateur sur l'URL http://localhost/isme/hello.html, on voit notre page s'afficher

<img width="372" alt="image" src="https://github.com/user-attachments/assets/9a1266ef-dd30-4d4c-bd20-83a01c1419e1">

Les plus observateurs auront remarqué qu'à la racine de "htdocs", on trouve un fichier "index.php"
Cela voudrait il dire que le serveur Apache peut aussi délivrer des pages PHP ? 
Oui, le package XAMPP vient avec un serveur Apache déja configuré avec les extensions permettant de développer des pages php.

Dans notre répertoire "isme", nous pouvons créer un fichier hello.php qui contient 

```
<html>
<body>
 <h1>Hello ! <?php
  <?php
echo 'PHP version: ' . phpversion();
  ?> 
 </h1>
</body>
</html>
```

Si on ouvre le navigateur sur l'URL http://localhost/isme/hello.php, on voit notre page s'afficher et elle dispose d'une partie dynamique

<img width="588" alt="image" src="https://github.com/user-attachments/assets/536c9b92-8332-414f-9b28-12126e412ddf">

Nous avons désormais tout ce qu'il nous faut pour en apprendre un peu plus sur PHP
 



