1. **`<article>`** : Représente un contenu indépendant et autonome, comme un article de blog ou une nouvelle.
2. **`<aside>`** : Contient du contenu indirectement lié au contenu principal, comme des publicités ou des informations supplémentaires.
3. **`<footer>`** : Représente le pied de page d'une section ou d'un document.
4. **`<header>`** : Représente l'en-tête d'une section ou d'un document.
5. **`<main>`** : Contient le contenu principal d'un document.
6. **`<nav>`** : Contient des liens de navigation.
7. **`<section>`** : Définit une section dans un document.


```html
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
