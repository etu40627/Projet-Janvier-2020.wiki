## ConfigManager

Ce petit fichier sert de gestionnaire de la configuration de base du programme. Il ne contient que 2 variables et 1 fonction

La totalité du fichier ConfigManager.py:

<details>

<summary>ConfigManager.py</summary>

```python
# import yaml

from YAMLLib.YAMLConfiguration import YAMLConfiguration

key_logger_on_startup = False
save_ip = False


def set_config():
    global key_logger_on_startup, save_ip

    """
    Here is what should've been done if we were not using YAMLConfiguration and ConfigurationSection:
    
    with open("config.yml", 'r') as config_file:
        file = yaml.load(config_file, Loader=yaml.FullLoader)

    if file is not None:
        key_logger_on_startup = file["keylogger-on-startup"]
        save_ip = file["save-ip-on-connection"]
    """

    # Instead we just have these 3 lines:
    yaml_configuration = YAMLConfiguration("config.yml")
    key_logger_on_startup = yaml_configuration.get("keylogger-on-startup")
    save_ip = yaml_configuration.get("save-ip-on-connection")

```

</details>

***

### Variables

* key_logger_on_startup, détermine si oui ou non le key_logger démarre dès qu'un nouveau Slave se connecte
* save_ip, détermine si oui ou non l'adresse ip du nouveau Slave doit être enregistré dans un fichier

***

### Fonctions

* ### set_config()

Cette fonction ne sert qu'à récupérer les valeurs du fichier de configuration pour les appliquées aux variables de ConfigManager. Il est à noter que YAMLLib est utilisé dans cette fonction

```python
def set_config():
    global key_logger_on_startup, save_ip

    yaml_configuration = YAMLConfiguration("config.yml")
    key_logger_on_startup = yaml_configuration.get("keylogger-on-startup")
    save_ip = yaml_configuration.get("save-ip-on-connection")
```