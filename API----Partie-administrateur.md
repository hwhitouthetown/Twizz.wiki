Nous avons mis en place un générateur de quizz à l'adresse suivante qui normalement n'est pas accessible aux utilisateurs lambdas mais réservé aux administrateurs à l'adresse suivante : GET http://1-dot-webproject-156107.appspot.com/admin/connect il est important d'ajouter un header : 'theme' avec une des 3 valeurs suivantes : "Chanteurs" , "Politiques", "Humoristes"ci-dessus. Cet url permet de générer 5 questions pour le thème spécifié. 

Egalement concernant notre API il est possible de mettre à jours le datastore des personnalités (compte twitter) ainsi que les thèmes via l'url suivante GET http://1-dot-webproject-156107.appspot.com/admin/update qui va mettre à jours le datastore via les deux fichiers persoTheme.csv & theme.csv visible ici https://github.com/hwhitouthetown/Twizz/tree/master/Twizz/war/WEB-INF/ressources. 

Par ailleurs, afin d'avoir un affichage avec les noms des comptes twitter nous avons mis en place un WS qui permet de mettre à jour avec les noms affichés à l'écran, le WS est disponible à l'adresse suivante: http://1-dot-webproject-156107.appspot.com/admin/updateName

Les différentes taches sont exécutés à minuit 3 fois (espacé de 5 min) par catégorie pour la génération des quizz. 15 minutes après se lance la mise à jours des personnalités et des thèmes et pour finir 15 min plus tard se déroule la mise à jours des noms des comptes twitter ajoutés. Cet ordonnancement permet de s'assurer de ne pas épuiser les quottas mis en place par twitter. 

