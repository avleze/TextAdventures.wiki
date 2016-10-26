# TextAdventures #

We have the following classes:

* Game. (ScreenManager, Map, Character interface mainCharacter)
* Character
* Player.
* Enemy.
* Monster.
* Option.
* ScreenManager.
* Room.(messages, options, monsters, items...)
* Map.(set of rooms)
* Inventory
* Item.
* Character.

***

## Game ##

The Game class has the responsability to move the player around the **Map**, capture the **Option** introduced by the user and update the state of the **Player**

![](https://github.com/avleze/TextAdventures/blob/master/pics/game.png)

##Character##

Interface. It is *implemented* by **Enemy** and **Player** 

![](https://github.com/avleze/TextAdventures/blob/master/pics/character.png)

##Player##

Contains the information about the Player

![](https://github.com/avleze/TextAdventures/blob/master/pics/player.png)

##Enemy##

Interface. It is *implemented* by **Monster**

![](https://github.com/avleze/TextAdventures/blob/master/pics/enemy.png)

##Monster##

Contains the information about the type of enemy: Monster

![](https://github.com/avleze/TextAdventures/blob/master/pics/monster.png)

##Option##

Has the responsability of save the type of option.

![](https://github.com/avleze/TextAdventures/blob/master/pics/option.png)

##Map##
Bidimensional array of **Rooms**. The **Player** is going to travel it.

![](https://github.com/avleze/TextAdventures/blob/master/pics/map.png)

##Room##
Contains information about each cell of the **Map**. The **Message**, **Option** and the **Enemy** who is going to face the **Player**. 

![](https://github.com/avleze/TextAdventures/blob/master/pics/room.png)

##Inventory##
Collection of **Item**

![](https://github.com/avleze/TextAdventures/blob/master/pics/inventory.png)

##Item##
Contains the type and use of the item.

![](https://github.com/avleze/TextAdventures/blob/master/pics/item.png)

##Message##
Contains the tittle and the text that has to be showed on a **Room**

![](https://github.com/avleze/TextAdventures/blob/master/pics/message.png)
