# Documentation de l'API Python pour l'addon Phones
L'addon Phones est un addon du plugin MINIGAMELOLCOW permettant l'utilisation et le développement entièrement en jeu d'applications utilisables sur un appareil portable.

## Variables
- [__app](#__app)

## Classes
- [GUI](#GUI)
- [Item](#Item)
- [InteractiveHandlers](#InteractiveHandlers)
- [Sounds](#Sounds)
- [Server](#Server)

# __app
Variable globale de type DICTIONNAIRE stockant des informations sur l'application.
## Clés d'accès
- `name`: L'identifiant de l'application

# GUI
Classe utilisable pour interagir avec l'interface graphique du téléphone

## Méthodes
### `void GUI.setItem(int index, ItemStack item)`
**Bref:** Place l'objet `item` à l'index `index` sur l'interface graphique  
**Paramètres:**
- `index` - L'index auquel l'objet sera placé. Ne peut être compris seulement dans l'interval [1;54[
- `item` - L'objet placé. Doit être un objet de type `ItemStack` (voir [Item](#Item))

# Item
Classe utilisable pour interagir avec des objets du jeu

## Méthodes
### `ItemStack Item.createItem(string material)`
**Bref:** Crée un objet à partir de son [emplacement de ressource](https://fr.minecraft.wiki/w/Emplacement_de_ressource) `material` et le redonne en tant que variable.  
**Paramètres:**
- `material` - L'emplacement de ressource (donc identifiant, donc quelque chose en '<namespace>:<objet>' tel que 'minecraft:diamond') de l'objet désiré.

**Renvois:** une variable de type `ItemStack` représentant un objet qui peut être modifié ou utilisé à d'autres fins.  
  
### `ItemStack Item.attachHandler(ItemStack item, String handler)`
**Bref:** Attaches un identifiant de [handler](#InteractiveHandlers) à un objet `item` et renvois le nouvel objet.  
**Attention:** Un objet ne peut avoir qu'un seule handler à tout moment. Exécuter cette fonction sur un objet ayant déjà un handler va supprimer l'identifiant de l'ancien handler dans la mémoire de l'objet.  
**Paramètres:**
- `item` - Un objet qui va servir de base pour l'objet renvoyé par la fonction
- `handler` - L'identifiant du [handler](#InteractiveHandlers) qui va être attaché.

**Renvois:** Le même objet que `item` mais dont un handler a été attaché.

# InteractiveHandlers
Classe utilisée pour des fonctions permettant d'ajouter de la fonctionnalité et de l'interactivité à l'interface de l'appareil.

## Méthodes
### `string InteractiveHandlers.createInteractiveButton(string appName, string id, lambda:void runnable)`
**Bref:** Crée un identifiant de bouton interactif pouvant être utilisé en conjonction avec [Item.attachHandler](#Item).  
**Paramètres:**
- `appName` - L'identifiant de l'application. Voir [Variables#__app](#__app)
- `id` - L'identifiant de la fonction. Peut être n'importe lequel que vous en désirez.
- `runnable` - Une fonction qui ne prend aucun paramètre et qui ne renvois rien permettant de décider du comportement du bouton interactif.
  
**Renvois:** Un identifiant unique de la fonction qui peut être ensuite attaché à un objet via [Item.attachHandler](#Item)

# Sounds
Classe utilisée pour interagir avec les sons du joueur

## Méthodes
### `Sound Sounds.use(string id)`
**Bref:** Renvois le son qui a pour identifiant `id`
**Attention:** L'identifiant `id` doit être l'une des valeurs MAJUSCULES de [org.bukkit.Sound](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)  
**Paramètres:**
- `id` - L'identifiant du son
  
**Renvois:** La variable correspondante de type `Sound`

### `void Sounds.play(Sound id, float volume, float pitch)`
**Bref:** Joues le son spécifié à un volume et hauteur spécifiée au joueur qui a ouvert le téléphone.  
**Paramètres:**
- `id` - Le son
- `volume` - Un volume. Par défaut 1.0
- `pitch` - La hauteur, comprise entre 0.0 et 2.0. Par défaut 1.0

### `void Sounds.play(Sound id)`
**Bref:** Joues le son spécifié à un volume par défaut et hauteur par défaut.  
**Paramètres:**
- `id` - Le son

# Server
Classe utilisée pour interagir avec le serveur

## Méthodes
### `void Server.dispatchCommand(string cmd)`
**Bref:** Envois la commande spécifiée pour que le serveur l'exécute.  
**Paramètres:**
- `cmd` - La commande à exécuter