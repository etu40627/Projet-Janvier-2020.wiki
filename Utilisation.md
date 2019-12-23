## Utilisation

Pour démarrer le programme Master, qui sert de serveur, il faut exécuter le fichier Master.py (une seule fois sur une sseule machine). Ce sera depuis ce programme que les commandes peuvent être envoyées

Pour démarrer le programme Slave, il faut exécuter le fichier Slave.py. Autant de programme Slave souhaités (sur des machines différentes) peuvent être démarrés

***

### Commandes

Les commandes ne peuvent être entrées que par le programme Master.py

* **start log**

Ordonne aux machines Slaves de démarrer le key logger

* **stop log**

Ordonne aux machines Slaves d'arrêter le key logger

* **send log \<lines\>**

Ordonne aux machines Slaves d'envoyer les logs du key logger\
\<lines\> est un argument non obligatoire désignant le nombre de lignes à envoyer (depuis la fin)

* **dos**

Démarre l'assistant de création d'attaque DOS à envoyer aux Slaves

***

### Fonctionnement

Une fois le programme Master démarré, il suffit d'attendre que des Slaves s'y connectent. Si le programme Master devait se couper, le redémarrer suffira pour récupérer les Slaves précédemment connectés (endéans les 10 secondes)