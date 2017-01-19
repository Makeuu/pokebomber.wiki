#API REST
Toutes les requêtes REST de ce projet sont des `GET`. En effet, l'idée étant d'avoir une interface de statistique sur un jeu, il n'est pas nécessaire d'utiliser les autres type de requêtes (qui pourraient compromettre l'intégrité de la base de données et la justesse du jeu). 

* Pour les parties :
    * `'/games' `: Récupère l'ensemble des parties
    * `'/games/:idgame/time'` : Récupère le temps passé sur une partie
    * `'/games/:idgame/winner' `: Récupère le gagnant d'une partie
    * `'/games/:idgame/map'` : Récupère l'état de la carte d'une partie
    * `'/games/:idgame/wall' `: Récupère les murs indestructibles 
    * `'/games/:idgame/block'` : Récupère les murs destructibles 

* Pour les joueurs
    * `'/player/:iduser'` : Récupère les participations de l'utilisateur au jeu
    * `'/player/:iduser/winrate'` : Récupère toutes les parties gagnées de l'utilisateur