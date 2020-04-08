# Séance du 28 février 

## Objectifs du sprint 1 (28 fév - 06 mars)

- Avoir un serveur sur lequel plusieurs clients peuvent se connecter à l'aide d'un login/password et pouvoir voir quels sont les utilisateurs en ligne en temps réel.
- Créer une IHM fonctionnelle pour pouvoir se connecter au serveur uniquement.


## Objectifs réalisés durant le sprint 1
Création des classes : 
- ProtocoleLogin (qui est une classe de type ClientTCP permettant d'envoyer les informations de connexion au serveur, login et mdp)
- ReceptionLogin (qui est une classe de type ServeurTCP permettant l'écoute d'une nouvelle connexion, et pouvant donc recevoir un login et un mot de passe)
- LoginUI (qui est une classe d'interface permettant au client d'entrer ses informations de login. Cette classe va créer une classe ProtocoleLogin qui servira à se loger au serveur)
- Création d'un fichier login contenant tous les login et mdp des utilisateurs

Les objectifs fixés lors de la première séance pour le sprint 1 on été tous accomplis. Nous envisageons de les revoir à la hausse pour le sprint 2