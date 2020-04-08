# Séance du 20 mars

## Réalisations durant la séance
Suite à un entretien Skype avec les encadrants, la démarche à suivre est plus claire. Jusqu'à présent nous avions nos protocoles reliés à chaque tâche (le login, la création d'un compte, le chat, etc.), mais désormais, il nous faut passer à des changements de protocoles dynamiques afin de passer d'une tâche à une autre. 
- On peut désormais se connecter sur le serveur avec deux clients différents (deux PC différents)
- Mise en place du protocole MonGrosProtocole qui va permettre de switcher entre les différents protocoles. En effet, ce protocole de serveur sera en écoute, et attendra de recevoir des "ordres" pour savoir s'il passe execute un protocoleRegister, ou bien un protocoleLogin.

## Objectifs du sprint 3 (20 mars - 3 avril )
Les objectifs du sprint 3 doivent être vus à la hausse par rapport au dernier sprint. En effet, il ne reste plus que 2 semaines avant le rendu du projet, et les circonstances font que nous devons travailler plus. Cependant, il faut prendre en compte le fait que tous les membres ne pourront pas travailler sur le projet Lundi, Mardi ou Mercredi car nous serons pris toute la journée par le cours "Jeux d'entreprise".

- Établir un diagramme de classe de fin de sprint 3
- Faire en sorte qu'on l'on puisse passer du protocole login au protocole register sans que tout plante. Le tout en passant par MonGrosProtocole.
- Régler les problèmes de contexte.
- Affichage de la liste des utilisateurs

## Objectifs réalisés durant le sprint 3
- Le diagramme du sprint 3 a été fait.
- Les problèmes de protocole ont enfin été résolus. Nous pouvons désormais passer de login à resgister et inversement, et autant de fois qu'on le souhaite. Désormais, il n'y a que le MonGrosClient qui se connecte au serveur, les autres protocoles (login, register ou chat) sont appelés dans le MonGrosProtocole. 
- Une classe LeContext et une classe User ont été créé. LeContext implémente Icontext. 

Suite au sprint 3, nous avons une architecture de création de compte et de login totalement fonctionnelle. Nous avons également quelques bribes de code pour le chat, mais nous ne pouvons pas encore le tester afin de voir si tout fonctionne correctement. Nous verrons cela dans le dernier sprint.