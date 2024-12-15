Maintenant que vous êtes plus à l'aise avec le code HTML, vous pouvons reprendre le PHP étape par étape.

Nous allons commencer par créer une page HTML dans notre répertoire htdocs/isme.
Cette page sera nommée "simple.html"
Le code HTML de cette page sera le suivant:

```
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hello World</title>
</head>
<body>
    <header>
        <h1>Hello, World!</h1>
    </header>
    <nav>
        <ul>
            <li><a href="#introduction">Introduction</a></li>
            <li><a href="#semantics">Pourquoi utiliser des balises sémantiques ?</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
    <main>
        <section id="introduction">
            <h2>Introduction</h2>
            <p>Bienvenue sur cette page de démonstration. Cette page utilise des balises sémantiques pour structurer le contenu de manière plus significative.</p>
        </section>
        <section id="semantics">
            <h2>Pourquoi utiliser des balises sémantiques ?</h2>
            <p>Les balises sémantiques améliorent l'accessibilité, le référencement (SEO) et la lisibilité du code. Elles permettent aux navigateurs et aux moteurs de recherche de mieux comprendre le contenu de la page.</p>
        </section>
        <aside>
            <h2>Informations supplémentaires</h2>
            <p>Cette section contient des informations supplémentaires ou des publicités qui sont indirectement liées au contenu principal.</p>
        </aside>
    </main>
    <footer>
        <p>&copy; 2023 Hello World. Tous droits réservés.</p>
    </footer>
</body>
</html>
```

Si on demande l'affichage de la page dans le navigateur via l'url : 
<img width="246" alt="image" src="https://github.com/user-attachments/assets/90c50f17-8a0a-4c68-bc68-8cd2961961bb" />
 
on doit obtenir ceci : 

<img width="1342" alt="image" src="https://github.com/user-attachments/assets/432b9db4-3521-4bf1-bd9f-affded8f6f15" />

Nous allons renommer le fichier pour qu'il s'appelle désormais "simple.php".
Si vous ne savez pas renommer un fichier, vous pouvez aussi créer un nouveau fichier "simple.php" et y coller le code.

Si on demande l'affichage de la page dans le navigateur via l'url : 
<img width="227" alt="image" src="https://github.com/user-attachments/assets/6afbff4c-ab1f-48ca-ab33-eaebc26a70f7" />

On obtient exactement la même page que précédemment.




