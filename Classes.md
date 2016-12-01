Here is a quick overview of the Class distribution. Each class will be expanded later. **A dashed-line class represents an abstract class**.

![](https://github.com/avleze/TextAdventures/blob/master/pics/Schema.png)

***
##DecisionEngine##

### DecisionEngine ###

The DecisionEngine class has the responsability to move the player around the **Map**, capture the **Action** introduced by the user (**InputManager**) and update the state of the **PlayerCharacter**.

![](https://github.com/avleze/TextAdventures/blob/master/pics/DecisionEngine.png)

##Output##

### OutputManager ###
The OutputManager class has the responsability to manage the input via the **InputHandler**s

![](https://github.com/avleze/TextAdventures/blob/master/pics/OutputManager.png)

### OutputHandler ###
Abstract class. It has to be **inherited** by all the classes that will be managed by the **OutputManager**.

![](https://github.com/avleze/TextAdventures/blob/master/pics/OutputHandler.png)

### ConsoleOutput ###
The ConsoleInput class has the responsability to print the whole information about the game in the console.

![](https://github.com/avleze/TextAdventures/blob/master/pics/ConsoleOutput.png)

## Input ##

### InputManager ###
The InputManager class has the responsability to manage the input via the **InputHandler**s

![](https://github.com/avleze/TextAdventures/blob/master/pics/InputManager.png)

### InputHandler ###
Abstract class. It has to be inherited by all the classes that will be managed by the InputManager.

![](https://github.com/avleze/TextAdventures/blob/master/pics/InputHandler.png)

### ConsoleInput ###
The ConsoleInput class has the responsability to read the user input from the console.

![](https://github.com/avleze/TextAdventures/blob/master/pics/ConsoleInput.png)

##es.uca.player##

###Player###

Abstract class. It is *inherited* by **PlayerCharacter** and **Enemy**.

![](https://github.com/avleze/TextAdventures/blob/master/pics/Player.png)

###PlayerCharacter###

Contains the information about the Player's Character.

![](https://github.com/avleze/TextAdventures/blob/master/pics/PlayerCharacter.png)

###Enemy###

Abstract class. It is *inherited* by **Monster**

![](https://github.com/avleze/TextAdventures/blob/master/pics/Enemy.png)

###Monster###

Contains the information about the type of enemy: Monster

![](https://github.com/avleze/TextAdventures/blob/master/pics/Monster.png)

##es.uca.item##

###Item###
Contains the type and use of the item.

![](https://github.com/avleze/TextAdventures/blob/master/pics/Item.png)

##Other##

###Map###
Bidimensional array of **Rooms**. The **Player** is going to travel it.

![](https://github.com/avleze/TextAdventures/blob/master/pics/Map.png)

###Room###
Contains information about each cell of the **Map**. The **Message**, **Action** and the **Enemy** who is going to face the **Player**. 

![](https://github.com/avleze/TextAdventures/blob/master/pics/Room.png)

###Action###

Has the responsability of save the type of action.

![](https://github.com/avleze/TextAdventures/blob/master/pics/Action.png)

###Message###
Contains the tittle and the text that has to be showed on a **Room**

![](https://github.com/avleze/TextAdventures/blob/master/pics/Message.png)
