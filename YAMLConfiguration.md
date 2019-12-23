## YAMLConfiguration

YAMLConfiguration (ainsi que ConfigurationSection) a été créé afin de grandement simplifier l'utilisation des fichiers YAML. la bibliothèque [yaml](https://pyyaml.org/wiki/PyYAMLDocumentation) simplifiant un peu son utilisation, l'utilisation des dictionnaires générés par 'yaml' lors de la lecture de fichiers peut rester complex

#### Choses à savoir avant de commencer la lecture de ces 2 classes:

* La bibliothèque 'yaml', permet d'ouvrir les fichiers YAML d'une manière similaire à n'importe quel autre fichier (avec open()) en générant un dictionnaire comme "fichier", contenant ses clés-valeurs (car il s'agit de clés-valeurs dans les fichiers YAML). Donc:

```python
with open(self.file_name, 'r') as _file_:
    file = yaml.load(_file_, Loader=yaml.FullLoader)
```

initialise la variable 'file' à un dictionnaire, et non un objet quelconque représentant le fichier (c'est donc le but de YAMLConfiguration de transformer ce dictionnaire en objet plus "malin")

* YAMLConfiguration représente le contenu/fichier dans sa totalité

* ConfigrationSection représente une section (donc un sous dictionnaire du dictionnaire principale) de YAMLConfiguration

* Dans l'état actuel, il n'est pas encore possible de créer une section à partir d'une autre

Tutoriel facile à comprendre pour l'utilisation de yaml: https://stackabuse.com/reading-and-writing-yaml-to-a-file-in-python/

Maintenant, la totalité du fichier YAMLConfiguration.py:

<details>

<summary>YAMLConfiguration.py</summary>

```python
import yaml


"""
The YAMLConfiguration class has been created in order to save time and effort when using yaml files

The purpose of it is to create easy to understand methods with obvious names to get rid of the dictionary manipulations
when we need to edit such files

Instead of going in a (maybe) complex dictionary structure, we just need to use methods such as
get_configuration_section(key) or create_configuration_section(key) to access and edit the dictionary and so the file

Things to know when using YAMLConfiguration and ConfigurationSection:
    A YAMLConfiguration = a dictionary
    A section = another dictionary inside the main dictionary (the YAMLConfiguration)
"""

from YAMLLib import ConfigurationSection


# Info over YAML configuration file use found at https://martin-thoma.com/configuration-files-in-python/
class YAMLConfiguration(object):

    def __init__(self, file_name):
        self.file_name = file_name
        self.content = self.__get_content()

    # Returns all the primary keys of the file
    def get_keys(self):
        keys = []
        for key in self.content:
            keys.append(key)

        return keys

    # Returns the content of the primary key (which is another dictionary) to easily manipulate it
    def get_configuration_section(self, key):
        configuration_section = None

        with open(self.file_name, 'r') as _file_:
            file = yaml.load(_file_, Loader=yaml.FullLoader)

        if file is not None:
            for section in file:
                if section == key:
                    configuration_section = ConfigurationSection.ConfigurationSection(file[section], self, key)

        return configuration_section

    # This method creates and returns a new section with 'key' as a primary key
    def create_configuration_section(self, key):
        with open(self.file_name, 'r') as _file_:
            file = yaml.load(_file_, Loader=yaml.FullLoader)

        # We assign another variable name so it's easier to understand what's done
        content = file
        content[key] = {}

        with open(self.file_name, 'w') as _file_:
            yaml.dump(content, _file_)

        return ConfigurationSection.ConfigurationSection(content[key], self, key)

    def get(self, key):
        try:
            return self.content.get(key)
        except:
            print("Unable to get key value")

    def save(self):
        with open("ddos.yml", 'w') as _file_:
            yaml.dump(self.content, _file_)

    def modify_content(self, keymap):
        for key in keymap:
            self.content[key] = keymap[key]

    def __get_content(self):
        with open(self.file_name, 'r') as _file_:
            file = yaml.load(_file_, Loader=yaml.FullLoader)

        return file

```

</details>

***

### Champs

file_name, le nom du fichier (une chaine de caractères)
content, le contenu du fichier (la totalité du dictionnaire)

***

### Initialisation

Lors de l'initialisation de YAMLConfiguration, seules les champs sont définis (notamment par l'utilisation de la méthode '__Get_content())

```python
def __init__(self, file_name):
    self.file_name = file_name
    self.content = self.__get_content()
```

***

### Méthodes

* ### __get_content(self)

Cette méthode renvoi le contenu total du fichier en utilisant son nom. La création de cette méthode (private) permet à l'utilisateur de n'avoir besoin que de donner le nom du fichier lors de l'initialisation de YAMLConfiguration

```python
def __get_content(self):
    with open(self.file_name, 'r') as _file_:
        file = yaml.load(_file_, Loader=yaml.FullLoader)

    return file
```

* ### get_keys(self)

get_keys renvoi toutes les clés du fichier sous forme d'une liste (permettant donc l'utilisation de for-loop). Son implémentation est très simple:

```python
def get_keys(self):
    keys = []
    for key in self.content:
        keys.append(key)

    return keys
```

* ### get(self, key)

get permet simplement de récupérer une valeur à la clé passée en paramètre. Cela revient au même que de passer par un dictionnaire, cette méthode est donc là par facilité. Elle est cependant "protégée" par un try-and-catch dans le cas où, par example, on tenterait de récupérer une valuer d'une clé inexistante

```python
def get(self, key):
    try:
        return self.content.get(key)
    except:
        print("Unable to get key value")
```

* ### get_configuration_section(self, key)

C'est là que l'intérêt d'utiliser YAMLConfiguration est visible: get_configuration_section permet, d'une manière intuitive (et en une seule ligne), de récupérer un sous dictionnaire du fichier avec la clé passée en paramètre

```python
if file is not None:
    for section in file:
        if section == key:
```

Ce bout de code permet donc de comparer chaque clé du fichier à celle passée en paramètre, jusqu'à ce qu'elle soient identique

```python
configuration_section = ConfigurationSection.ConfigurationSection(file[section], self, key)

return configuration_section
```

Une ConfigurationSection est donc créée et renvoyé lorsque la clé a été trouvé

<details>

<summary>get_configuration_section</summary>

```python
    def get_configuration_section(self, key):
        configuration_section = None

        with open(self.file_name, 'r') as _file_:
            file = yaml.load(_file_, Loader=yaml.FullLoader)

        if file is not None:
            for section in file:
                if section == key:
                    configuration_section = ConfigurationSection.ConfigurationSection(file[section], self, key)

        return configuration_section
```

</details>

On constate donc facilement le gain de temps...

* ### create_configuration_section(self, key)

Un autre bon example de gain de temps. create_configuration_section permet de créer un nouveau sous dictionnaire (vide), avec comme clé celle passée en paramètre, et de la renvoyer (afin d'éviter de devoir utiliser la méthode précédente dans le cas où on désirerait l'éditer immédiatement)

<details>

<summary>create_configuration_section</summary>

```python
def create_configuration_section(self, key):
    with open(self.file_name, 'r') as _file_:
        file = yaml.load(_file_, Loader=yaml.FullLoader)

    # We assign another variable name so it's easier to understand what's done
    content = file
    content[key] = {}

    with open(self.file_name, 'w') as _file_:
        yaml.dump(content, _file_)

    return ConfigurationSection.ConfigurationSection(content[key], self, key)
```

</details>

* ### modify_content(self, keymap)

Cette méthode n'est utilisé que entre ConfigurationSection -> YAMLConfiguration. Elle permet, lors d'une modification d'une ConfigurationSection (=sous dictionnaire), de "donner" au YAMLConfiguration correspondant les changement de celle-ci

```python
def modify_content(self, keymap):
    for key in keymap:
        self.content[key] = keymap[key]
```

* ### save(self)

Comme son nom l'indique, cette méthode permet d'écrire les changements dans le fichier. En effet, lorsque des changements sont faits dans des ConfigurationSection, ils ne sont pas immédiatement écrits

```python
def save(self):
    with open("ddos.yml", 'w') as _file_:
        yaml.dump(self.content, _file_)
```