Bienvenue sur le Wiki de PokeBomber.

Ce projet a été développé en deux phases : 
* Une première pour le développement d'un jeu de Bomberman avec des Pokémon + une API REST;
* Et une seconde pour développer une application qui se sert de l'API REST que fournie le jeu pour calculer des statistiques dessus. 

Le wiki de l'application décrit l'ensemble des requêtes REST qu'il est possible de faire depuis un autre périphérique / application ...

* [API REST](https://github.com/Makeuu/pokebomber/wiki/API-REST)

L'API REST est accessible depuis un autre poste à partir du moment où le serveur meteor est en marche.
Plusieurs exemples d'utilisation :
* La partie Stats de l'application qui utilise directement l'API REST pour calculer des statistiques de jeux (les requêtes sont faites en AJAX sur le serveur plutôt que d'utiliser le Framework meteor)
* À partir d'une console (grâce à CURL par exemple)
