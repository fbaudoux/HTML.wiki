Reprenez la page PHP que vous avez réalisé lors de l'étape 1.

Lors de cette étape, on voulait récupérer la valeur des nombres et l'opération qui étaient passé l'URL.
Il fallait alors utiliser l'instruction :  

$num1 = $_GET['num1'];

désormais les valeurs vont être passées par le form html de l'étape précédente et il faudra les récupérer via l'instruction :  

$num1 = $_POST['num1'];


1) Faites une nouvelle version de votre page PHP qui récupère la valeurs des 2 nombres et de l'opération depuis les valeurs postées par le form de l'étape 2.

2) La valeur de l'attribut "action" du form que nous avions laissé vide à l'étape deux doit maintenant appeler votre nouvelle page PHP

