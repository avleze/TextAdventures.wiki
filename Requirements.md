Here we have to write the requirements of the system.

* There is only one **Game** per **Player**

* The **Player** can only have a certain amount of objects from his inventory. 

* There is only one **Map** per **Player**

* One **Enemy** per **Room**, fight with it is completely optional

* The number of **Rooms** and **Options** is preset

* Size of the map = 3x3

* One **Inventory** per **Player**

* The size of the inventory still have to be determined

* There are seven types of items: *WaterWeapon*, *WindWeapon*, *EarthWeapon*, *FireWeapon*, *TEPICWeapon*, *Potion* and *Talisman*

* If the item is one of the Weapons, the damage of the player could be increased, decreased or the basic damage of the weapon. This is determined by the following chart:

|   |Water|Fire|Wind|Earth|TEPIC|
|------|------|------|------|------|------|
|Water|Base|Increase|Decrease|Base|Decrease|
|Fire|Decrease|Base|Increase|Base|Decrease|
|Wind|Increase|Decrease|Base|Increase|Decrease|
|Earth|Decrease|Increase|Decrease|Base|Decrease|
|TEPIC|Increase|Increase|Increase|Increase|Base|

* The player can only have a weapon equipped at the same time

# Null restriction on atributes:
 * **Player class:**
    * name can't be null.
    * id can't be null.
    * healthPoints can be null.
 * **PlayerCharacter class:**
    * xPosition can't be null.
    * yPosition can't be null.
 * **Action class:**
    * type can't be null.
    * description can be null.
 * **Map class:**
    * rooms can't be null.
    * width can't be null.
    * height can't be null.
 * **Room class:**
    * message can't be null.
    * actions can't be null.
    * enemy can't be null.
 * **Inventory class:**
    * items can be null.
 * **Item class:**
    * id can't be null.
    * type can't be null.
 * **Message class:**
    * caption can't be null.
    * message can't be null.


# Main menu #
The player will find a main menu in which he/she can choose one of the following options:
 * **Create new game**: Create a new game overwriting the previous one.
 * **Continue game**: The system loads the game where the player left it the last time.
 * **Exit game**: The system is closed.

# Battle #

The battle system consist on a Player vs Enemy combat. The player has a certain amount of items to be used in the battle like swords (with different elements), potions and talismans. Instead , the enemy has only swords to battle. The Player has several options in the battle (attack, use a potion, escape and dialog) while the enemy has only one (attack). The battle ends when one of two contrincants die, that is, when the healthpoints has reached zero value.

# Options #

When the **Avatar** enters in a room, the message and the moving options are displayed. One of the five moving options is to Battle with the Enemy.

 * If the Player choose battle, four new battle options will be displayed on the screen:
    
     * Attack: Attack the Enemy
     * Use Potion
     * Dialog: If this option is selected a message from our Enemy will be displayed.   
     * Scape: If this option is selected you could scape from the battle or not. Depending on the Enemy that you are facing.

Once the battle have finished the moving options will be displayed on the screen and the player could move to the next room.

# Win/Lose #

The game ends when the player die or reach a determinated room (Treasure's room).

