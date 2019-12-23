## DOSManager

Ce fichier regroupe toutes les fonctions servant à la gestion des attaques DOS. Il est à différencier du fichier DOSAttack, qui contient la classe d'une attaque DOS en elle-même

La totalité du fichier DOSManager.py:

<details>

<summary>DOSManager.py</summary>

```python
from objects import DOSAttack
from YAMLLib import YAMLConfiguration

"""
We are going to use our own YAMLConfiguration objects to easily access the data we need
That way, things are much easier to understand and there's no need to manually access the file every time we need to 
make changes
"""


def initialize_dos():
    # This variable represents the main content of the file
    yaml_configuration = YAMLConfiguration.YAMLConfiguration("ddos.yml")

    # the section_name is supposed to be the target url
    for section_name in yaml_configuration.get_keys():
        # We get the section from the yaml_configuration
        section = yaml_configuration.get_configuration_section(section_name)

        # We check if the section has the required keys
        if section.contains("date") and section.contains("time"):
            date = section.get("date")
            time = section.get("time")
            date_time = date + " " + time
            DOSAttack.DOSAttack(section_name, date_time).initialize()


def register_dos(info):
    entry = info.split(', ')
    # section_name stands for the new url
    section_name = entry[0]
    date = entry[1].split()[0]
    time = entry[1].split()[1]

    yaml_configuration = YAMLConfiguration.YAMLConfiguration("ddos.yml")
    new_section = yaml_configuration.create_configuration_section(section_name)
    new_section.set("date", date)
    new_section.set("time", time)
    yaml_configuration.save()

    date_time = date + " " + time
    DOSAttack.DOSAttack(section_name, date_time).initialize()

```

</details>

***

### Fonctions

* ### initialize_dos()

Cette fonction est appelée au démarrage du programme Slave et sert à initialiser les attaques DOS enregistrées dans le fichier. YAMLLib sera évidemment utilisé afin de nous faciliter la tâche

```python
yaml_configuration = YAMLConfiguration.YAMLConfiguration("ddos.yml")
```

Cette ligne permet de créer une instance de YAMLConfiguration, facilitant l'utilisation du fichier 'ddos.yml'

```python
for section_name in yaml_configuration.get_keys():
        # We get the section from the yaml_configuration
        section = yaml_configuration.get_configuration_section(section_name)
```

Via la méthode get_keys(), on récupère le nom de chaque section (dans notre cas l'url d'une cible) pour ensuite récupérer la section en utilisant la méthode get_configuration_section()

```python
date = section.get("date")
    time = section.get("time")
    date_time = date + " " + time
    DOSAttack.DOSAttack(section_name, date_time).initialize()
```

Il ne reste plus qu'à récupérer les infos nécessaire via '.get()' et de les utiliser pour initialiser une nouvelle attaque DOS

<details>

<summary>initialize_dos</summary>

```python
def initialize_dos():
    # This variable represents the main content of the file
    yaml_configuration = YAMLConfiguration.YAMLConfiguration("ddos.yml")

    # the section_name is supposed to be the target url
    for section_name in yaml_configuration.get_keys():
        # We get the section from the yaml_configuration
        section = yaml_configuration.get_configuration_section(section_name)

        # We check if the section has the required keys
        if section.contains("date") and section.contains("time"):
            date = section.get("date")
            time = section.get("time")
            date_time = date + " " + time
            DOSAttack.DOSAttack(section_name, date_time).initialize()
```

</details>

* ### register_dos(info)

register_dos est appelée lorsque la commande dos est lue par le CommandsManager d'un Slave. Cette fonction va écrire dans le fichier les infos nécessaires afin que son initialisation soit possible si le programme Slave devait être interrompu avant que l'attaque n'ait lieu. A la fin de la fonction, l'attaque est également initialisée

```python
entry = info.split(', ')
    # section_name stands for the new url
    section_name = entry[0]
    date = entry[1].split()[0]
    time = entry[1].split()[1]
```

Etant donné que les informations envoyées par le serveur sont "brutes", elles doivent être traitées afin de mieux comprendre la suite du code et d'éviter une éventuelle répétition

```python
yaml_configuration = YAMLConfiguration.YAMLConfiguration("ddos.yml")
    new_section = yaml_configuration.create_configuration_section(section_name)
    new_section.set("date", date)
    new_section.set("time", time)
    yaml_configuration.save()
```

On utilise YAMLLib afin de modifier aisément le fichier en créant une nouvelle section pour la nouvelle attaque

<details>

<summary>register_dos</summary>

```python
def register_dos(info):
    entry = info.split(', ')
    # section_name stands for the new url
    section_name = entry[0]
    date = entry[1].split()[0]
    time = entry[1].split()[1]

    yaml_configuration = YAMLConfiguration.YAMLConfiguration("ddos.yml")
    new_section = yaml_configuration.create_configuration_section(section_name)
    new_section.set("date", date)
    new_section.set("time", time)
    yaml_configuration.save()

    date_time = date + " " + time
    DOSAttack.DOSAttack(section_name, date_time).initialize()
```

</details>