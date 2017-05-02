Bienvenue dans le Twizz wiki!

Comment fonctionne notre application ? Rien de plus simple : nous utilisons des fichiers csv afin d'alimenter notre datastore en compte twitter ! Nous associons manuellement chaque compte à un thème spécifique :) Les 3 thèmes disponible au niveau de notre API sont : 
*Politiques
*Humoristes
*Chanteurs

Il est possible de récupérer un quizz de 5 questions via notre api à l'adresse suivante : 
GET http://1-dot-webproject-156107.appspot.com/quizz il est important d'ajouter un header : 'theme' avec une des 3 valeurs énoncée ci-dessus. 

Les scores ne sont pas persistés en base du fait que le front n'appel pas les services endpoints mis en place coté serveur. 