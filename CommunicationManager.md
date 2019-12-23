## CommunicationManager

Ce fichier regroupe toutes les fonctions et méthodes relatives à la gestion de la communication entre un Slave et le Master

La totalité du fichier CommunicationManager.py:

<details>

<summary>CommunicationManager.py</summary>

```python
import threading

from managers import LogManager


def save_connection(ip):
    file = open("connection_data.txt", "a")
    try:
        file.write(ip + '\n')
    except OSError:
        print("Unable to open 'connection_data.txt' file. The resource is probably busy")
    finally:
        file.close()


class CommunicationManager(object):

    def __init__(self, socket):
        self.socket = socket
        self.hostname, self.ip = LogManager.get_data()
        self.lock = threading.Lock()

    def send_message(self, msg):
        acquire = self.lock.acquire()
        try:
            if acquire:
                self.socket.send((self.hostname + "/" + self.ip + ": " + msg).encode('utf-8'))
            else:
                print("Unable to acquire socket")
        finally:
            self.lock.release()

    # Method used to send a bunch of information instead of just one message
    def send_all(self, messages):
        acquire = self.lock.acquire()
        try:
            if acquire:
                for msg in messages:
                    self.socket.send((self.hostname + "/" + self.ip + ": " + msg).encode('utf-8'))
            else:
                print("Unable to acquire socket")
        finally:
            self.lock.release()

```

</details>

***

### Fonctions

* ### save_connection(ip)

Cette fonction va simplement écrire dans le fichier connection_data.txt l'adresse ip de la nouvelle machine Slave lors de la connexion. Etant donné que presque toutes les machine infectées posséderont une adresse ip non routable vers internet (du genre 192.168), elles risquent d'être forts identiques les unes par rapport aux autres

```python
def save_connection(ip):
    file = open("connection_data.txt", "a")
    try:
        file.write(ip + '\n')
    except OSError:
        print("Unable to open 'connection_data.txt' file. The resource is probably busy")
    finally:
        file.close()
```

***

### Classe CommunicationManager

Cette classe permet la simplification de la communication entre le Slave et le Master grâce à la ré utilisabilité de son code

### Champs

* socket, le socket de la connexion Slave-Master
* hostname, le nom d'hôte du Slave
* ip, l'adresse ip du Slave
* lock, un objet Lock permettant de vérifier la disponibilité de la ressource

### Initialisation

L'initialisation ne fait rien de plus que de définir les champs

```python
def __init__(self, socket):
    self.socket = socket
    self.hostname, self.ip = LogManager.get_data()
    self.lock = threading.Lock()
```

### Méthodes

* ### send_message(self, msg)

Cette méthode va simplement réserver le socket et l'utiliser pour envoyer un message au serveur (en y ajoutant le hostname et l'adresse ip pour pouvoir différencier les machines)

```python
self.lock.acquire()
```

et

```python
self.lock.release()
```

permet d'acquérir et de libérer le socket afin d'empêcher toutes utilisation simultanée de celui-ci

```python
    def send_message(self, msg):
        acquire = self.lock.acquire()
        try:
            if acquire:
                self.socket.send((self.hostname + "/" + self.ip + ": " + msg).encode('utf-8'))
            else:
                print("Unable to acquire socket")
        finally:
            self.lock.release()
```

* ### send_all(self, message)

send_all utilise send_message et est par conséquent une sorte d'extension de cette méthode. send_all est prévu pour envoyer une liste de messages en réservant le socket tout au long de l'expédition de **tous** les messages contenu dans la liste

```python
    def send_all(self, messages):
        acquire = self.lock.acquire()
        try:
            if acquire:
                for msg in messages:
                    self.socket.send((self.hostname + "/" + self.ip + ": " + msg).encode('utf-8'))
            else:
                print("Unable to acquire socket")
        finally:
            self.lock.release()
```