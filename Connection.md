## Connection

Cette classe a pour but de simplifier la gestion de la connexion Master - Slave en enregistrant chaque objet de Connection dans une liste accessible

Tout d'abord, voici le fichier Connection.py dans son entièreté:

<details>

<summary>Connection.py</summary>

```python
import socket
import threading
import time

registered_connections = list()


class Connection(object):

    def __init__(self, cli_socket, addr):
        self.socket = cli_socket
        self.addr = addr
        registered_connections.append(self)
        threading.Thread(target=self.receiver).start()

    def send_message(self, msg):
        try:
            self.socket.send(msg.encode('utf-8'))
        except OSError:
            print("Unable to contact", self.addr)

    # Used to remove registered connections when shut down to prevent attempts to non existing slaves
    def unregister(self):
        # Using an index to prevent a concurrent modification
        i = 0
        for connection in registered_connections:
            if connection == self:
                break
            i = i + 1

        # We check if such a Connection has been found to prevent an out of bound exception
        if i < len(registered_connections):
            del registered_connections[i]

        print("Removed")

    def receiver(self):
        while True:
            try:
                msg = self.socket.recv(1024)
                if not msg:
                    break
                print(time.ctime(), self.addr, ":", msg.decode())
            except socket.error:
                print("Connection with", self.addr, "ceased. Removing...")
                self.unregister()
                break

    @staticmethod
    def send_all(msg):
        for connection in registered_connections:
            connection.send_message(msg)

    @staticmethod
    def get_connection(addr):
        for connection in registered_connections:
            if connection.addr == addr:
                return connection

```

</details>

***

### Champs

* socket, le socket établi pour cette connexion
* addr, l'adresse de la machine Slave

***

### L'initialisation

```python
    def __init__(self, cli_socket, addr):
        self.socket = cli_socket
        self.addr = addr
        registered_connections.append(self)
        threading.Thread(target=self.receiver).start()
```

Lorsqu'une instance de 'Connection' est crée, en plus de l'attribution des champs, l'object en lui-même est ajoutée à la liste 'registered_connections' afin d'enregistrer et d'utiliser facilement chaque connexion établie. Un nouveau thread est également démarré, le 'receiver', afin de recevoir tous les messages envoyés par le Slave impliqué dans cette connexion

***

### Méthodes

* ### send_message(self, msg)

Cette méthode est là dans le seule but de réduire le temps nécessaire à l'envoie de message en évitant la répétition de l'encodage de chaine de caractères

<details>

<summary>send_message</summary>

```python
    def send_message(self, msg):
        try:
            self.socket.send(msg.encode('utf-8'))
        except OSError:
            print("Unable to contact", self.addr)
```

</details>

* ### unregister(self)

Cette méthode est appelée lorsque la connexion est perdue. Elle supprime immédiatement de la liste des connexions celle qui vient d'être interrompue, afin d'éviter l'envoi de messages sur une connexion inexistante

<details>

<summary>unregister</summary>

```python
        def unregister(self):
        # Using an index to prevent a concurrent modification
        i = 0
        for connection in registered_connections:
            if connection == self:
                break
            i = i + 1

        # We check if such a Connection has been found to prevent an out of bound exception
        if i < len(registered_connections):
            del registered_connections[i]

        print("Removed")
```

</details>

Dans cette méthode, la liste 'registered_connections' est parcourue jusqu'à ce que l'objet exécutant la méthode se trouve elle-même (self). Lorsque c'est le cas, la boucle est interrompue en retenant l'index à laquelle elle s'est arrêtée. L'objet est ensuite supprimé de la liste

* ### receiver(self)

Cette méthode a un fonctionnement similaire à la fonction du même nom dans le fichier Slave. Elle est néanmoins simplifiée car il n'y a pas besoin d'un système de tentative de connexion, celui-ci étant géré par le Slave lui-même

<details>

<summary>receiver</summary>

```python
def receiver(self):
    while True:
        try:
            msg = self.socket.recv(1024)
            if not msg:
                break
            print(time.ctime(), self.addr, ":", msg.decode())
        except socket.error:
            print("Connection with", self.addr, "ceased. Removing...")
            self.unregister()
            break
```

</details>

***

### Méthodes static

'Connection' possède 2 méthodes static (dont une seule est réellement utilisée pour l'instant), signifiant que ces méthodes peuvent être appelée directement depuis la classe Connection et non une de ses instances (car ne faisant référence à aucun champs d'une connexion particulière)

* ### send_all(msg)

Cette méthode a un fonctionnement très simple: Elle boucle dans la liste 'registered_connections' en exécutant la méthode 'send_message' pour chacun de ses éléments. Ici aussi, le but est simplement de raccourcir et simplifier le code du reste du programme

```python
@staticmethod
def send_all(msg):
    for connection in registered_connections:
        connection.send_message(msg)
```

* ### get_connection(addr)

```python
@staticmethod
def get_connection(addr):
    for connection in registered_connections:
        if connection.addr == addr:
            return connection
```

Cette méthode prend en paramètre une adresse et renvoie la première instance de 'Connection' possédant cette adresse. Finalement, cette méthode n'a jamais servi, mais j'ai préféré la garder