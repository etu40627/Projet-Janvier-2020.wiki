## ConfigurationSection

ConfigurationSection(ainsi que YAMLConfiguration) a été créé afin de grandement simplifier l'utilisation des fichiers YAML. la bibliothèque [yaml](https://pyyaml.org/wiki/PyYAMLDocumentation) simplifiant un peu son utilisation, l'utilisation des dictionnaires générés par 'yaml' lors de la lecture de fichiers peut rester complex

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

Maintenant, la totalité du fichier ConfigurationSection.py:

<details>

<summary>ConfigurationSection.py</summary>

```python
"""
The ConfigurationSection class has been created in order to save time and effort when using yaml files

The purpose of it is to create easy to understand methods with obvious names to get rid of the dictionary manipulations
when we need to edit such files

Instead of going in a (maybe) complex dictionary structure, we just need to use methods such as get(key) or
set(key, value) to access and edit the dictionary and so the file
"""


class ConfigurationSection(object):

    def __init__(self, content, configuration, section_name):
        self.content = content
        self.configuration = configuration
        self.section_name = section_name

    # Returns the value at the specified key
    def get(self, key):
        try:
            return self.content.get(key)
        except:
            print("Unable to get key value")

    # Set a new pair of key-value
    def set(self, key, value):
        self.content[key] = value
        keymap = {self.section_name: self.content}

        # This method is used to let the YAMLConfiguration of this section (self) know that its content has changed
        self.configuration.modify_content(keymap)

    # Checks if the section contains the specified key
    def contains(self, key):
        contained = False

        if key in self.content:
            contained = True

        return contained

```

</details>

***

### Champs

* content, le contenu de cette section (= sous dictionnaire)
* configuration, le YAMLConfiguration auquel cette section est rattaché
* section_name, le nom de la section (= la clé de la valeur-sous-dictionnaire)

***

### Initialisation

ConfigurationSection n'est (normalement) jamais initialisé par l'utilisateur final car son instance est supposée toujours obtenue au travers de la méthode get_configuration_section de YAMLConfiguration

Lors de son initialisation, seul les champs sont définis

```python
def __init__(self, content, configuration, section_name):
    self.content = content
    self.configuration = configuration
    self.section_name = section_name
```

***

### Méthodes

* ### get(self, key)

Récupère simplement la valeur de la clé passé en paramètre

```python
def get(self, key):
    try:
        return self.content.get(key)
    except:
        print("Unable to get key value")
```

* ### set(self, key, value)

Cette méthode permet de créer une nouvelle paire de clé-valeur dans la section. Une chose à noté est:

```python
self.configuration.modify_content(keymap)
```

Cela permet donc de signaler au YAMLConfiguration de cette section que le contenu du fichier a donc changé

<details>

<summary>ConfigurationSection.py</summary>

```python
def set(self, key, value):
    self.content[key] = value
    keymap = {self.section_name: self.content}

    # This method is used to let the YAMLConfiguration of this section (self) know that its content has changed
    self.configuration.modify_content(keymap)
```

</details>

* ### contains(self, key)

contains renvoi True ou False si la clé passée en paramètre est présente dans la section

<details>

<summary>ConfigurationSection.py</summary>

```python
def contains(self, key):
    contained = False

    if key in self.content:
        contained = True

    return contained
```

</details>