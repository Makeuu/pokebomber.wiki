#API REST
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