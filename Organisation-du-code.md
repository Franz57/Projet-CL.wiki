## Voici les différents package de l'application : 

- appGui : contient l'interface de login, de register ainsi que la fenêtre principale de chat
- appGui_Tab : contient les classes permettant de créer des onglets de conversation, et toute la gestion qui va avec (ouverture, fermeture, etc.)
- appGui_User : Gestion des utilisateurs à droite de la fenêtre principale, permet de créer des conversations avec un nouvel utilisateur (icone de message bleu foncé) ou bien d'ajouter un autre utilisateur à une conversation (symbole "plus" jaune)
- chat : contient le client de discussion ainsi que le protocole permettant à deux utilisateurs de communiquer entre eux directement
- client : contient le fichier clientTCP présent de base
- context : contient la classe LeContext permettant de gérer les contextes des utilisateurs
- groups : contient la classe clientGestionGroupe et tous les protocoles associés pour permettre aux utilisateurs de créer des groupes et de chatter entre eux
- lauchPattern : contient la classe MainServeur qui permet de lancer le serveur, ainsi que le MonGrosClient et le MonGrosProtocole qui sont dynamiques
- login : contient le client et le protocole qui permettent de se login ainsi qu'une classe ToolsIds qui permet de modifier le fichier d'identifiants si on ajoute un autre utilisateur ou bien de vérifier qu'on login/mdp est bon. Contient également le fichier ids contenant les identifiants
- non_utilisés : contient les classes inutiles présentes au début du projet, entre autre l'exemple de protocolePingPong ou le UnContext initial)
- servPattern : package a ne pas toucher contenant le IContext, IProtocole, le ProcessusTransaction et le ServeurTCP

Hors des packages, nous pouvons également retrouver : 
- Les diagrammes de classe (un complet, un seulement côté client et un côté serveur). Les diagrammes sont présents à la fois au format .uml et au format .png

