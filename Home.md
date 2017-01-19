Bienvenue sur le Wiki de PokeBomber.

Ce projet a été développé en deux phases : 
* Une première pour le développement d'un jeu de Bomberman avec des Pokémon + une API REST;
* Et une seconde pour développer une application qui se sert de l'API REST que fournie le jeu pour calculer des statistiques dessus. 

Le wiki de l'application décrit l'ensemble des requêtes REST qu'il est possible de faire depuis un autre périphérique / application ...

* [API REST](https://github.com/Makeuu/pokebomber/wiki/API-REST)

L'API REST est accessible depuis un autre poste à partir du moment où le serveur meteor est en marche.
Plusieurs exemples d'utilisation :
* La partie Stats de l'application qui utilise directement l'API REST pour calculer des statistiques de jeux (les requêtes sont faites en AJAX sur le serveur plutôt que d'utiliser le Framework meteor)
* À partir d'une console (grâce à CURL par exemple) : 

`curl <adresseIPDuServeur>/games/4sanLZ8Hd7owz9Jvt/winner` (localhost:3000 si l'application n'est pas en production)

```json
[{"_id":"qcgpqR85BGMpeBL5X","createdAt":"2017-01-19T18:50:42.768Z","services":{"password":{"bcrypt":"a0$ggIK90gGzMGKlNfu6.mZXO/5gOqU47usHMYQ0kwR7dEiTcd7pQHbK"},"resume":{"loginTokens":[{"when":"2017-01-19T18:51:51.372Z","hashedToken":"DJE60VC4OSl2BO2O9ITf6WPY/C+4GrTJ+uYuVX+fwM4="}]}},"username":"MisterChti","emails":[{"address":"mattdu77@live.fr","verified":false}]}]
```
