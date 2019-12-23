## CommandsManager

Ce fichier regroupe toutes les fonctions et méthodes ayant un lien avec la gestion de commande

***

### Fonctions

* ### is_valid(msg)

Le rôle de cette fonction est de vérifier que la commande entrée depuis le serveur (ou Master) est correcte, qu'elle existe. Elle est utilisée dans le fichier Master.py pour analyser ce que l'utilisateur tape au clavier

La fonction va simplement passer le paramètre 'msg' dans un gros if-statement pour vérifier si la commande est valide

Il est à noté qu'on ne vérifie pas l'exacte égalité de la chaine de caractère mais seulement si le début est valide. En effet, certaines commandes possèdent des arguments

<details>

<summary>is_valid</summary>

```python
def is_valid(msg):
    valid = True

    if not (msg.startswith('start log') or msg.startswith('stop log') or msg.startswith('send log')
            or msg.startswith('dos') or msg.startswith('reload')):
        print("Unknown command")
        valid = False

    return valid
```

</details>

* ### server_read_command(msg)

Une fois la commande vérifiée, elle est ensuite relue pour prendre action en fonction de celle-ci. Il n'y a que 2 commandes qui sont lues **et exécutées** par le serveur: dos et reload. Toutes les autres sont exécutées par les clients (Slaves)

Dans le cas de 'dos', des informations supplémentaires seront demandées à l'utilisateur (et vérifiées par la fonction is_dos_input)

```python
Connection.Connection.send_all("dos " + msg)
```

L'entrée validée est ensuite envoyée à tous les Slaves

```python
ConfigManager.set_config()
```

Dans le cas de la commande reload, les paramètres par défauts sont rechargés via le fichier ConfigManager.py

<details>

<summary>server_read_command</summary>

```python
def server_read_command(msg):
    if msg == 'dos':
        print("Please enter the target url and the datetime, separated by a comma:")
        print("<url>, <year>-<month>-<day> <hour>:<minute>")
        msg = str(input('*>'))

        while not is_dos_input(msg):
            msg = str(input('!>'))

        print("Sending dos informations:", ("dos " + msg))
        Connection.Connection.send_all("dos " + msg)

    elif msg == 'reload':
        ConfigManager.set_config()
        print("Configuration reloaded")
```

</details>

* ### is_dos_input(msg)

Cette fonction vérifie si ce qui a été tapé au clavier correspond bien au format nécessaire pour créer une requête de dos auprès des clients

Le message est séparé en deux via la virgule

```python
entry = msg.split(", ")
```

pour ensuite vérifié le contenu de chacune de ces parties

La première moitié, censé être l'url de la cible, est testé afin de confirmer son utilisabilité

```python
    try:
        requests.get(entry[0])
    except requests.exceptions.InvalidURL:
        print("Invalid URL")
        valid = False
    except:
        print("Unable to request url")
```

L'autre moitié est formaté en datetime selon le format année-mois-jour heure:minute pour s'assurer que la date est utilisable

```python
    try:
        datetime.datetime.strptime(entry[1], '%Y-%m-%d %H:%M')
    except:
        print("Please enter date time in the following format: <year>-<month>-<day> <hour>:<minute>")
        valid = False
```

<details>

<summary>is_dos_input</summary>

```python
def is_dos_input(msg):
    entry = msg.split(", ")
    valid = True

    if len(entry) < 1:
        print("please specify the target url")
        valid = False

    if len(entry) < 2:
        print("Please specify the datetime")
        valid = False

    try:
        requests.get(entry[0])
    except requests.exceptions.InvalidURL:
        print("Invalid URL")
        valid = False
    except:
        print("Unable to request url")

    try:
        datetime.datetime.strptime(entry[1], '%Y-%m-%d %H:%M')
    except:
        print("Please enter date time in the following format: <year>-<month>-<day> <hour>:<minute>")
        valid = False

    return valid
```

</details>