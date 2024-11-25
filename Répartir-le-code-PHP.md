
# Utilisation de `include` et `require`

Utilisez les fonctions `include` et `require` pour inclure des fichiers PHP dans votre script principal. La différence principale entre les deux est que `require` génère une erreur fatale et arrête l'exécution du script si le fichier n'est pas trouvé, tandis que `include` génère seulement un avertissement.

# Exemple de fichier de fonctions utilitaires

```
// includes/functions.php
<?php
// Fonction pour afficher un message de bienvenue
function welcome_message(\$name) {
    return "Bienvenue, " . \$name . "!";
}

// Fonction pour vérifier si une chaîne est vide
function is_empty_string(\$string) {
    return empty(trim(\$string));
}

// Fonction pour formater une date
function format_date(\$date) {
    return date("d/m/Y", strtotime(\$date));
}

// Fonction pour générer un lien HTML
function generate_link(\$url, \$text) {
    return '<a href="' . \$url . '">' . \$text . '</a>';
}
?>
```

# Exemple de fichier qui appelle ces fonctions via un `include`

```
// index.php
<?php
// Inclure le fichier de fonctions utilitaires
include 'includes/functions.php';

// Exemple d'utilisation des fonctions
\$name = "Alice";
\$date = "2023-10-05";
\$url = "https://www.example.com";
\$link_text = "Visitez notre site";

echo welcome_message(\$name) . "<br>";
echo "La chaîne est-elle vide ? " . (is_empty_string(\$name) ? "Oui" : "Non") . "<br>";
echo "Date formatée : " . format_date(\$date) . "<br>";
echo "Lien généré : " . generate_link(\$url, \$link_text) . "<br>";
?>
```

# Explications

1. **Fichier de fonctions utilitaires (`functions.php`)** :
   - Ce fichier contient des fonctions simples pour des tâches courantes :
     - `welcome_message` : Affiche un message de bienvenue personnalisé.
     - `is_empty_string` : Vérifie si une chaîne de caractères est vide.
     - `format_date` : Formate une date au format "d/m/Y".
     - `generate_link` : Génère un lien HTML à partir d'une URL et d'un texte.

2. **Fichier principal (`index.php`)** :
   - Utilisez `include` pour inclure le fichier `functions.php`.
   - Appelez les fonctions définies dans `functions.php` pour effectuer des tâches spécifiques.
   - Affichez les résultats à l'aide de la fonction `echo`.

En suivant ces étapes, vous pouvez organiser votre code PHP de manière modulaire et maintenable, ce qui facilite la gestion et l'évolution de votre projet, même pour les débutants.
