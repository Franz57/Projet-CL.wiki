# Séance du 06 mars
## Réalisations durant la séance
- La première interface est fonctionnelle. Elle permet à l'utilisateur de rentrer son login et son mot de passe. Ses informations sont ensuite envoyées au serveur qui vérifie qu'elles sont bien correctes. Le serveur renvoie un message à l'utilisateur pour lui dire si oui ou non les identifiants sont corrects.
- Le code a été restructuré. En effet, nous étions parti sur une mauvaise architecture en créeant plein de classes de ServeurTCP différentes. Désormais, nous avons un unique serveurTCP et nous créons simplement différents protocoles. 
- Le fichier d'identifiants a été réécrit en binaire pour faciliter la lecture et l'écriture.


## Objectifs du sprint 2 (06 mars - 20 mars)
- Mettre au point le protocole Register. Ce protocole permettra à l'utilisateur de se créer un login et un mot de passe.
- Commencer à mettre au point un début d'interface de chat.
- Établir un diagramme de classe de fin de sprint 2

## Objectifs réalisés durant le sprint 2
Les objectifs que nous nous étions fixés pour le sprint 2 étaient assez bas, ce qui s'avère être une bonne chose vu les circonstances actuelles. En effet, la dynamique de groupe s'est vue ralentie à cause de la fermeture de l'école, ainsi que l'état de santé de l'un de nos camarades. Du travail a tout de même été fourni, voici ce qui a été réalisé : 
- Une classe MainUI a été créée. Elle comprend une fenêtre à droite qui contiendra la liste des utilisateurs connectés. Dans cette fenêtre, nous trouvons des onglets qui correspondent aux différentes discussions ouvertes avec des utilisateurs. Ces onglets ont les propriétés de la classe GroupTab.
- L'esthétique des fenêtres a été largement améliorée.
- Le ProtocoleRegister a été mis en place et relié avec l'interface graphique. L'utilisateur peut se créer un nouveau compte depuis l'interface de login. L'implémentation d'erreurs lorsque le mot de passe et sa confirmation sont différents a également été faite.
- Diagramme de classe du sprint 2

Heureusement, les objectifs ont tous été réalisés durant ce sprint.